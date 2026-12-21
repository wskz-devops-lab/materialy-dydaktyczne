# Projekt 11. Własny Serwer AI — Lokalne Modele LLM i Akceleracja GPU

**DevOps & Virtualization Lab — WSKZ**  
Prowadzący: Przemysław Żarnecki · Wersja: 1.0

---

## 1. Cel i Założenia Projektu

Rozwój generatywnej sztucznej inteligencji sprawił, że coraz ważniejsza staje się umiejętność wdrażania, zabezpieczania i utrzymywania **lokalnych serwerów inferencji modeli językowych (LLM)**.  
Modele językowe uruchamiane lokalnie gwarantują pełną prywatność danych (zgodność z RODO), brak opłat za tokeny oraz brak limitów narzucanych przez dostawców komercyjnych.

Celem Projektu 11 jest zaprojektowanie i wdrożenie **serwera AI w pracowni uczelnianej**, który:
1. Wykorzystuje sprzętową akcelerację GPU za pośrednictwem mechanizmu **PCIe Passthrough (IOMMU / VFIO)**.
2. Uruchamia silnik inferencji **vLLM** lub **Ollama**.
3. Wystawia standardowe API zgodne z formatem OpenAI (`/v1/chat/completions`).
4. Udostępnia nowoczesny, bezpieczny interfejs webowy **Open WebUI** dla użytkowników.
5. Umożliwia dynamiczne zwalnianie karty graficznej (GPU preemption) na żądanie dla stanowisk graficznych VDI.

---

## 2. Architektura Systemowa

```mermaid
flowchart TD
    subgraph HypervisorHost ["Węzeł Fizyczny (Proxmox VE / AlmaLinux)"]
        FizyczneGPU["Karta Graficzna NVIDIA (RTX / Tesla)\nSterownik VFIO-PCI (IOMMU Group)"]
    end

    subgraph AIVirtualMachine ["Maszyna Wirtualna AI (Linux KVM)"]
        NvidiaDriver["Natywny sterownik NVIDIA + CUDA 12.x"]
        
        subgraph InferenceLayer ["Warstwa Inferencji"]
            vLLM["Silnik vLLM\n(PagedAttention, Port 8000)"]
            Ollama["Silnik Ollama\n(GGUF, Port 11434)"]
        end
        
        subgraph PresentationLayer ["Warstwa Prezentacji i API"]
            OpenWebUI["Interfejs Open WebUI (Port 8080)"]
            API_Endpoint["OpenAI-Compatible REST API"]
        end
    end

    FizyczneGPU -->|Bezpośrednie mapowanie PCIe| NvidiaDriver
    NvidiaDriver --> InferenceLayer
    InferenceLayer --> PresentationLayer
    Uzytkownik[Studenci i Naukowcy] -->|Przeglądarka WWW| OpenWebUI
    AplikacjeZewnetrzne[Skrypty i Agenci AI] -->|Żądania POST /v1| API_Endpoint
```

---

## 3. Realizacja Krok po Kroku

### Krok 1 — Weryfikacja i Konfiguracja IOMMU na Hoście
Weryfikujemy, czy karta graficzna ma odizolowaną grupę IOMMU:
```bash
for d in /sys/kernel/iommu_groups/*/devices/*; do
    n=${d#*/iommu_groups/*}; n=${n%%/*}
    printf 'IOMMU Group %s ' "$n"
    lspci -nns "${d##*/}"
done | grep -iE 'vga|3d|nvidia'
```
Włączamy IOMMU w `/etc/default/grub` (`intel_iommu=on iommu=pt`) i blokujemy przejmowanie karty przez jądro hosta w `/etc/modprobe.d/blacklist.conf` (`blacklist nouveau`).

### Krok 2 — Przypisanie GPU do Maszyny KVM
W panelu Proxmox dodajemy urządzenie PCI do maszyny:
* Wybór karty NVIDIA z opcjami: `All Functions`, `Primary GPU`, `PCI-Express`.

Wewnątrz maszyny wirtualnej weryfikujemy dostępność sprzętu:
```bash
nvidia-smi
```
Powinna wyświetlić się pełna nazwa karty, wersja sterownika CUDA oraz stan pamięci VRAM.

### Krok 3 — Uruchomienie Silnika vLLM
Instalujemy silnik vLLM, który dzięki technice PagedAttention efektywnie gospodaruje pamięcią VRAM:
```bash
pip install vllm

# Uruchomienie modelu Qwen 2.5 lub Llama 3 w trybie serwera API
python3 -m vllm.entrypoints.openai.api_server \
  --model Qwen/Qwen2.5-7B-Instruct \
  --port 8000 \
  --gpu-memory-utilization 0.90 \
  --max-model-len 8192
```

### Krok 4 — Bezpieczne uruchomienie Ollama + Open WebUI przez Docker Compose

Zamiast surowego `docker run` z tagiem `:main` i otwartym portem `11434`, zalecamy deklaratywny `compose.yaml` z przypiętymi wersjami obrazów, `healthcheck` oraz bindowaniem portu Ollamy wyłącznie do `127.0.0.1` (Ollama nie posiada własnego uwierzytelniania, a Open WebUI łączy się z nią po wewnętrznej sieci Dockera):

```yaml
services:
  ollama:
    image: ollama/ollama:0.5.7
    ports:
      - "127.0.0.1:11434:11434"
    volumes:
      - ../volumes/ollama:/root/.ollama
    healthcheck:
      test: ["CMD", "ollama", "list"]
      interval: 15s
      timeout: 5s
      retries: 5
    restart: unless-stopped

  open-webui:
    image: ghcr.io/open-webui/open-webui:v0.5.10
    depends_on:
      ollama:
        condition: service_healthy
    environment:
      - OLLAMA_BASE_URL=http://ollama:11434
    ports:
      - "127.0.0.1:8080:8080"
    volumes:
      - ../volumes/open-webui:/app/backend/data
    restart: unless-stopped
```

!!! warning "Mała partycja `/var` a obrazy AI i wagi modeli"
    Jeśli na serwerze Linux (np. Debian) partycja `/var` ma tylko 10–15 GB, obrazy Dockera szybko ją zapełnią. Przestaw `data-root` w `/etc/docker/daemon.json` na większą partycję oraz dopisz katalog `volumes/` do `.gitignore` — pełna instrukcja znajduje się w poradniku **[Najczęstsze Problemy Studentów](../przewodnik/rozwiazywanie-problemow-studentow.md)**.

Interfejs Open WebUI staje się dostępny w przeglądarce pod adresem: `http://127.0.0.1:8080` (lub zdalnie bezpiecznie przez tunel SSH / WireGuard / Reverse Proxy z HTTPS).

### Krok 5 — Współdzielenie GPU i Dynamiczne Zwalnianie (Preemption)
Gdy w pracowni ruszają zajęcia wymagające akceleracji 3D (VDI), karta GPU nie może być zablokowana przez proces AI:
1. Playbook `07_dynamiczne_przelaczanie_gpu.yml` wysyła żądanie zwolnienia pamięci do endpointu vLLM (`/v1/preempt`).
2. Karta zostaje odpięta ze sterownika hosta, zresetowana sprzętowo (FLR) i przekazana do maszyny wirtualnej studenta.
3. Po zakończeniu zajęć graficznych akcelerator wraca do obsługi zapytań modeli językowych.

---

## 4. Testy Wydajnościowe i Kryteria Oceny

Na prezentacji końcowej student demonstruje:
1. Wynik polecenia `nvidia-smi` potwierdzający natywne przekazanie karty graficznej.
2. Działanie modelu w przeglądarce (zadanie pytań w języku polskim i angielskim, generowanie kodu).
3. Test obciążeniowy API za pomocą prostego skryptu Pythona:
   * Pomiar czasu do pierwszego tokena (**Time-to-First-Token / TTFT**).
   * Pomiar szybkości generowania tekstu (**tokens per second**).
4. Omówienie różnicy w zużyciu pamięci RAM/VRAM pomiędzy silnikiem vLLM a Ollama.

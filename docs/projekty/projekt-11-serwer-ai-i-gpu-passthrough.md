# Projekt 11. Własny Serwer AI — Lokalne Modele LLM i Akceleracja GPU

**DevOps & Virtualization Lab — WSKZ**  
Prowadzący: Przemysław Żarnecki · Wersja: 1.0

---

## 1. Kontekst Inżynieryjny i Cel Projektu

Rozwój generatywnej sztucznej inteligencji stworzył ogromne zapotrzebowanie na inżynierów potrafiących wdrażać, zabezpieczać i utrzymywać **lokalne serwery inferencji modeli językowych (LLM)**.  
Wielkie modele językowe uruchamiane on-premise gwarantują 100% suwerenności danych (RODO/GDPR), brak kosztów per-token oraz brak limitów zapytań narzucanych przez komercyjne platformy.

Celem Projektu 11 jest zaprojektowanie i wdrożenie **uczelnianego serwera AI**, który:
1. Wykorzystuje sprzętową akcelerację GPU za pośrednictwem mechanizmu **PCIe Passthrough (IOMMU / VFIO)**.
2. Uruchamia wysokowydajny silnik inferencji **vLLM** (algorytm PagedAttention) lub **Ollama**.
3. Wystawia ustandaryzowane API zgodne ze specyfikacją OpenAI (`/v1/chat/completions`).
4. Udostępnia nowoczesny, bezpieczny interfejs webowy **Open WebUI** dla użytkowników końcowych.
5. Zapewnia monitoring zużycia pamięci VRAM oraz wydajności generowania tokenów.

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

### Krok 3 — Uruchomienie Silnika vLLM (Inżynieria Produkcyjna)
Instalujemy silnik vLLM, który dzięki algorytmowi PagedAttention drastycznie ogranicza fragmentację pamięci VRAM:
```bash
pip install vllm

# Uruchomienie modelu Qwen 2.5 lub Llama 3 w trybie serwera API
python3 -m vllm.entrypoints.openai.api_server \
  --model Qwen/Qwen2.5-7B-Instruct \
  --port 8000 \
  --gpu-memory-utilization 0.90 \
  --max-model-len 8192
```

### Krok 4 — Uruchomienie Interfejsu Open WebUI w Kontenerze
```bash
docker run -d -p 8080:8080 \
  -e OPENAI_API_BASE_URL="http://127.0.0.1:8000/v1" \
  -v open-webui:/app/backend/data \
  --name open-webui \
  --restart always \
  ghcr.io/open-webui/open-webui:main
```
Interfejs staje się dostępny w przeglądarce pod adresem: `http://<IP_MASZYNY>:8080`.

---

## 4. Testy Wydajnościowe i Kryteria Oceny

Na prezentacji końcowej student demonstruje:
1. Wynik polecenia `nvidia-smi` potwierdzający natywne przekazanie karty graficznej.
2. Działanie modelu w przeglądarce (zadanie pytań w języku polskim i angielskim, generowanie kodu).
3. Test obciążeniowy API za pomocą prostego skryptu Pythona:
   * Pomiar czasu do pierwszego tokena (**Time-to-First-Token / TTFT**).
   * Pomiar szybkości generowania tekstu (**tokens per second**).
4. Omówienie różnicy w zużyciu pamięci RAM/VRAM pomiędzy silnikiem vLLM a Ollama.

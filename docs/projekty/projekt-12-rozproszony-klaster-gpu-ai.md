# Projekt 12. Rozproszony Klaster GPU AI i Brama Campus AI Gateway

**DevOps & Virtualization Lab — WSKZ**  
Prowadzący: Przemysław Żarnecki · Wersja: 1.0

---

> [!NOTE]
> **Moduł powiązany z dedykowanym repozytorium:** [`repozytoria/07_klaster_gpu_ai`](https://github.com/wskz-devops-lab/klaster-gpu-ai) (Projekt w fazie inkubacji i rozwoju przez członków koła).

---

## 1. Kontekst Inżynieryjny i Problem Badawczy

Podczas gdy Projekt 11 skupia się na pojedynczej maszynie wirtualnej z przekazaną fizyczną kartą graficzną (PCIe Passthrough), Projekt 12 rozwiązuje wyzwanie **współdzielenia zasobów obliczeniowych w całej sali laboratoryjnej lub kampusie**.

Studenci koła naukowego stają przed problemem:
1. Posiadamy 5–10 komputerów stacjonarnych z kartami konsumenckimi NVIDIA (np. GeForce RTX 3060 12GB, RTX 4060, RTX 4090).
2. Żadna z tych kart pojedynczo nie pomieści modelu klasy 70B (wymagającego ~40 GB pamięci VRAM).
3. Gdy 20 studentów jednocześnie odpytuje jeden model na jednej maszynie, dochodzi do wyczerpania pamięci (*OOM*) i drastycznego spadku prędkości generacji.

Rozwiązaniem jest budowa **Campus AI Gateway** łączącej routing na warstwie 7 (LiteLLM Proxy + Open WebUI) oraz agregację VRAM po sieci LAN (Exo / llama.cpp RPC).

---

## 2. Architektura Rozwiązania

```mermaid
flowchart TD
    subgraph Studenci ["Uczestnicy Koła / Klienci"]
        VS["VS Code / Continue Plugin"]
        Browser["Przeglądarka / Open WebUI"]
    end

    subgraph HeadNode ["Serwer Zarządzający (Head Node)"]
        LiteLLM["LiteLLM Proxy Core\n(Load Balancing 'least-busy')"]
        AuthDB["Baza Kluczy Wirtualnych i Limitów Tokenów"]
    end

    subgraph GPUWorkers ["Rozproszone Stacje Robocze (GPU Nodes)"]
        N1["Węzeł 01 (RTX 4090)\nQwen 2.5 Coder 32B"]
        N2["Węzeł 02 (RTX 3060)\nLlama 3.1 8B (Instancja A)"]
        N3["Węzeł 03 (RTX 3060)\nLlama 3.1 8B (Instancja B)"]
        N4["Węzeł 04 (RTX 4060)\nDeepSeek-Coder 6.7B"]
        N5["Węzeł 05 (RTX 3060)\nBGE-M3 (Embeddings dla RAG)"]
    end

    Studenci -->|API Request /v1| LiteLLM
    LiteLLM <--> AuthDB
    LiteLLM -->|Kierowanie wg obciążenia| N1
    LiteLLM -->|Round-Robin| N2
    LiteLLM -->|Round-Robin| N3
    LiteLLM -->|Specjalizacja kodowania| N4
    LiteLLM -->|Wektorowanie wiedzy| N5
```

---

## 3. Realizacja Krok po Kroku

### Krok 1 — Automatyzacja Węzłów za pomocą Ansible
Wykorzystujemy przygotowane playbooki z repozytorium `07_klaster_gpu_ai/ansible`:
```bash
ansible-playbook -i inventory.ini 01_przygotuj_wezly_gpu.yml
```
Playbook weryfikuje sterowniki NVIDIA, instaluje NVIDIA Container Toolkit i uruchamia kontenery Ollama z flagami `--gpus all`.

### Krok 2 — Konfiguracja i Uruchomienie Bramy LiteLLM Proxy
Na serwerze nadrzędnym uruchamiamy stos Docker Compose:
```bash
docker compose -f docker-compose.head-node.yml up -d
```

### Krok 3 — Konfiguracja Klientów Studenckich
Każdy student otrzymuje wirtualny token API i konfiguruje wtyczkę `Continue.dev` w VS Code:
```json
{
  "models": [
    {
      "title": "WSKZ Campus AI - Coder",
      "provider": "openai",
      "model": "code-copilot-heavy",
      "apiBase": "http://ai.lab.wskz:4000/v1",
      "apiKey": "sk-student-token"
    }
  ]
}
```

### Krok 4 — Eksperyment: Łączenie Pamięci VRAM po Sieci LAN (Exo / llama.cpp RPC)
Dla modeli 70B uruchamiamy framework Exo:
```bash
# Na każdym węźle w labie:
exo --inference-engine tinygrad
```
Węzły łączą się automatycznie przez sieć LAN, tworząc wirtualną pulę ~68 GB VRAM, umożliwiając uruchomienie modelu `llama-3.3-70b` rozproszonego na 5 kartach graficznych.

!!! tip "Gotowe, zmierzone wdrożenie referencyjne na `llama.cpp` RPC (modele 35B–122B, kontekst 256k)"
    Szczegółową instrukcję budowy i strojenia klastra RPC na wielu układach graficznych i komputerach (wraz z pomiarami łączy 1 Gb/s kontra Thunderbolt 10 Gb/s, korektą zegarów kart, analizą wąskich gardeł i monitoringiem postępu w `/slots`) znajdziesz w osobnym opracowaniu: **[Klaster RPC dla lokalnego modelu językowego (llama.cpp)](../przewodnik/klaster-dla-lokalnego-modelu-rpc.md)** oraz w **[tutorialu PDF do pobrania](../pliki/klaster-llm.pdf)**.

---

## 4. Wyzwania Badawcze dla Studentów

1. **Wpływ przepustowości sieci na opóźnienia:** Porównanie prędkości generowania tokenów w klastrze Exo na sieci 1 Gbps vs 2.5 Gbps vs 10 Gbps.
2. **Dynamiczny Scheduler:** Napisanie modułu w Pythonie, który monitoruje temperaturę kart i wygasza instancje na przegrzewających się komputerach.


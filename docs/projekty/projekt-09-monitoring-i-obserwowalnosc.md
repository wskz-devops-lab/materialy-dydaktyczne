# Projekt 9. Obserwowalność Systemowa i Green Computing — Prometheus, Grafana i DCGM

**DevOps & Virtualization Lab — WSKZ**  
Prowadzący: Przemysław Żarnecki · Wersja: 1.0

---

## 1. Kontekst Inżynieryjny i Cel Projektu

W nowoczesnej infrastrukturze systemowej zasada inżynierska brzmi: *„Jeśli czegoś nie mierzysz, nie jesteś w stanie tym zarządzać”*. Uruchomienie klastra wirtualizacji (Proxmox VE / KVM) lub klastra akceleracji AI (NVIDIA GPU) bez ciągłego monitoringu telemetrycznego prowadzi do:
- Cichych awarii dysków w macierzach ZFS/Ceph.
- Wyczerpania pamięci RAM i zjawiska *OOM Killer*.
- Zjawiska *Thermal Throttling* kart graficznych oraz niekontrolowanego zużycia energii elektrycznej.

Projekt 9 wprowadza studentów w zagadnienia **pełnej obserwowalności (Full-Stack Observability)** oraz **Green Computing**. Łączymy tradycyjne metryki systemowe (CPU, RAM, I/O) z telemetrią sprzętową GPU za pomocą oficjalnego eksportera **NVIDIA DCGM (Data Center GPU Manager)**.

---

## 2. Architektura Telemetrii

```mermaid
flowchart LR
    subgraph Targets ["Monitorowane Węzły Laboratoryjne"]
        N1["Węzeł Proxmox VE\n(Node Exporter :9100)"]
        N2["Węzeł GPU Worker\n(DCGM Exporter :9400)"]
        N3["Brama AI LiteLLM\n(Prometheus Metrics :4000)"]
    end

    subgraph ObservabilityStack ["Centralny Stos Obserwowalności"]
        Prometheus["Prometheus Server\n(Scrape Interval: 10s, TSDB)"]
        Alertmanager["Alertmanager\n(Powiadomienia na Zulip / Email)"]
        Grafana["Grafana Dashboard\n(Wizualizacja, SLO/SLA, Green Metrics)"]
    end

    Targets -->|Scrape HTTP /metrics| Prometheus
    Prometheus -->|Ewaluacja reguł alertów| Alertmanager
    Prometheus -->|Źródło danych PromQL| Grafana
    Alertmanager -->|Alert: GPU Temp > 82C lub Throttling| Powiadomienie["Komunikator Koła (Zulip/Discord)"]
```

---

## 3. Realizacja Krok po Kroku

### Krok 1 — Wdrożenie Node Exportera na Węzłach
Na węzłach linuksowych uruchamiamy eksporter metryk bazowych:
```bash
sudo apt-get install -y prometheus-node-exporter
sudo systemctl enable --now prometheus-node-exporter
```

Weryfikujemy obecność metryk:
```bash
curl -s http://127.0.0.1:9100/metrics | head -n 15
```

### Krok 2 — Uruchomienie NVIDIA DCGM Exportera dla Kart Graficznych
Na stacjach roboczych wyposażonych w GPU NVIDIA uruchamiamy kontener zbierający metryki hardware'owe:
```bash
docker run -d --gpus all \
  --name nvidia-dcgm-exporter \
  --restart always \
  -p 9400:9400 \
  nvcr.io/nvidia/k8s/dcgm-exporter:3.3.5-3.4.1-ubuntu22.04
```

Eksporter udostępnia kluczowe metryki GPU:
- `DCGM_FI_DEV_GPU_UTIL` – wykorzystanie rdzeni CUDA (%).
- `DCGM_FI_DEV_MEM_COPY_UTIL` – wysycenie kontrolera pamięci VRAM (%).
- `DCGM_FI_DEV_GPU_TEMP` – temperatura rdzenia w °C.
- `DCGM_FI_DEV_POWER_USAGE` – chwilowy pobór mocy w Watach (W).

### Krok 3 — Konfiguracja Prometheus Server (`prometheus.yml`)
```yaml
global:
  scrape_interval: 10s
  evaluation_interval: 10s

scrape_configs:
  - job_name: 'proxmox-nodes'
    static_configs:
      - targets: ['192.168.10.1:9100', '192.168.10.2:9100']

  - job_name: 'gpu-clusters'
    static_configs:
      - targets: ['192.168.10.101:9400', '192.168.10.102:9400', '192.168.10.103:9400']

  - job_name: 'ai-gateway'
    static_configs:
      - targets: ['192.168.10.100:4000']
```

### Krok 4 — Złożone Zapytania PromQL do Analizy Green Computing
Studenci tworzą wskaźniki efektywności energetycznej:

* **Średnia wydajność energetyczna inferencji (Wat na generowany token):**
  ```promql
  sum(rate(DCGM_FI_DEV_POWER_USAGE[5m])) / sum(rate(litellm_tokens_generated_total[5m]))
  ```
* **Wykrycie Thermal Throttlingu na stacjach studenckich:**
  ```promql
  DCGM_FI_DEV_CLOCK_THROTTLE_REASONS > 0
  ```

---

## 4. Efekty Kształcenia

Student po ukończeniu modułu potrafi:
1. Zbudować bezobsługowy monitoring infrastruktury wirtualnej oraz akceleratorów AI.
2. Zdefiniować progi ostrzegawcze i eskalacji awarii (SLI, SLO, Error Budgets).
3. Ocenić rzeczywisty wpływ obliczeń AI na obciążenie cieplne i zużycie prądu stacji roboczych.


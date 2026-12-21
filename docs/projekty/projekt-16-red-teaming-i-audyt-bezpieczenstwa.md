# Projekt 16. Audyt Bezpieczeństwa, Red Teaming i SecOps AI Agent v2

**DevOps & Virtualization Lab — WSKZ**  
Prowadzący: Przemysław Żarnecki · Wersja: 2.0

---

## 1. Kontekst Inżynieryjny i Cel Projektu

Wirtualizacja, konteneryzacja oraz usługi sieciowe i webowe to fundamenty współczesnej infrastruktury IT. Błędy konfiguracyjne mogą prowadzić do poważnych incydentów:
* przejęcia serwera fizycznego przez ucieczkę z kontenera (*Container Escape*),
* paraliżu usług przez wyczerpanie tablicy procesów lub pamięci (*Fork Bomb / Resource Starvation*),
* ruchu lateralnego i podsłuchu ruchu sąsiednich maszyn (*Lateral Movement / LLMNR / NBT-NS*),
* ekspozycji niezabezpieczonych usług, paneli administracyjnych, słabych szyfrów TLS/SSH lub znanych podatności CVE z aktywnym wykorzystaniem (*CISA KEV*).

Celem Projektu 16 jest przeprowadzenie **zautomatyzowanego audytu bezpieczeństwa i kontrolowanych testów Red Teaming** z wykorzystaniem autorskiego repozytorium koła [`wskz-devops-lab/pakiet-red-teaming`](https://github.com/wskz-devops-lab/pakiet-red-teaming), które łączy dwa komplementarne moduły:

1. **SecOps AI Agent v2 (`secops_agent_v2.py` + `src/`)** — modularna platforma operacyjna z interfejsem **Textual TUI**, zaworem bezpieczeństwa (**PolicyEngine**), kaskadą narzędzi Kali Linux (sieć Enterprise, aplikacje WWW, NAS/IoT), deterministycznym mapowaniem zgodności (**NIS2, OWASP Top 10, CIS v8, ISO 27001, PCI-DSS, MITRE ATT&CK, EPSS/CISA KEV**) oraz lokalnym asystentem **LLM (Ollama / LM Studio)**.
2. **Audyt 5 Filarów Izolacji Proxmox VE & VDI (`security_redteam_audit.py`)** — dedykowany skrypt weryfikujący odporność hiperwizora i portalu studenckiego przed udostępnieniem środowiska użytkownikom.

---

## 2. Architektura Platformy SecOps AI Agent v2

```mermaid
flowchart TD
    Operator["Inżynier Bezpieczeństwa / Student"] --> UI["Konsola TUI (Textual, 6 zakładek) / Rich CLI"]
    UI --> Core["Orkiestrator SecOpsAgentV2"]
    Core --> Policy["Zawór Bezpieczeństwa (PolicyEngine + engagements/*.yaml)"]
    Policy --> SSH["SecureSSHClient -> Maszyna Kali Linux"]

    subgraph Cascade ["Kaskada Skanowania (Kali Linux)"]
        Net["Sieć & Enterprise: nmap, nbtscan, nxc/netexec, ssh-audit, tshark, onesixtyone"]
        Web["Tryb WWW: naabu -> httpx-toolkit -> katana -> nuclei, wpscan, ZAP, panele admin"]
        Plugins["4 Pluginy (Port Gate): protocol, web, credential, segmentation + 32 scenariusze"]
    end

    SSH --> Cascade
    Cascade --> Parsers["Deterministyczne parsery + NVD CVE / EPSS / CISA KEV / searchsploit"]
    Parsers --> Compliance["Mapowanie: NIS2, OWASP Top 10, CIS v8, ISO 27001, PCI-DSS, MITRE ATT&CK"]
    Parsers --> LLM["Lokalny LLM (Ollama / LM Studio / Dual-Model)"]
    Compliance --> Reports[("Raporty: HTML (SVG/Gauge), MD, JSON, CSV + Diff")]
    LLM --> Reports
```

### Kluczowe mechanizmy v2 (dlaczego to podejście działa produkcyjnie?)

* **Zawór bezpieczeństwa (`PolicyEngine`):** bez aktywnego pliku `engagements/active.yaml` aplikacja działa w **trybie laboratoryjnym** — dopuszcza wyłącznie adresy prywatne **RFC1918** (`10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16`) i blokuje aktywne ataki na poświadczenia (tier 3+). Dla autoryzowanego zlecenia YAML określa okno czasowe, `scope.include` / `scope.exclude`, sufit `allowed_tiers` (`0..4`) oraz limity `max_rate_pps` i `host_timeout`.
* **Zero halucynacji AI:** twarde fakty (100% wykrytych hostów, porty, wyniki SMB/SSH/RDP/VNC/TLS/Web/DB, statystyki `tshark`, macierz ryzyka i werdykt NIS2) generuje deterministycznie Python (`src/core/enterprise_parsers.py`). Model językowy przygotowuje syntezę zarządczą i plan naprawczy **wyłącznie** na podstawie dostarczonych faktów.
* **Port Gate w pluginach:** każdy plugin pentestowy weryfikuje otwartość portu przed raportowaniem braku zabezpieczeń (np. STARTTLS, NLA, nagłówków HTTP), eliminując fałszywe alarmy (*false positives*).
* **Human-in-the-Loop i natychmiastowe anulowanie:** okna potwierdzenia startu, bramki decyzyjne po fazie rekonesansu oraz skrót `Ctrl+X` kończący zdalny proces SSH (`SIGTERM`/`SIGKILL`) w ułamku sekundy.

---

## 3. Ścieżka A — Praktyczny Audyt z SecOps AI Agent v2

### Krok 1 — Instalacja i testy samokontroli
```bash
git clone git@github.com:wskz-devops-lab/pakiet-red-teaming.git
cd pakiet-red-teaming

python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt

# Weryfikacja poprawności instalacji i zaworu bezpieczeństwa (300+ testów)
pytest -q
```

### Krok 2 — Konfiguracja połączenia z maszyną Kali Linux i Ollamą
Skopiuj wzorzec konfiguracji i uzupełnij adres swojej maszyny wirtualnej Kali Linux (w KVM / `virt-manager` lub Proxmox VE):
```bash
cp config.example.json config.json
```

Minimalny zakres `config.json`:
```json
{
  "kali_vm": {
    "host": "192.168.122.250",
    "port": 22,
    "user": "kali",
    "key_file": "~/.ssh/id_ed25519"
  },
  "ollama": {
    "provider": "ollama",
    "api_url": "http://localhost:11434",
    "model": "gpt-oss:20b",
    "num_ctx": 65536
  }
}
```
!!! tip "Dobór lokalnego modelu LLM"
    W pliku `MODELS.md` w repozytorium znajdziesz gotowe rekomendacje dla kart 16 GB VRAM (np. `gpt-oss:20b`, `qwen2.5:14b`, `WhiteRabbitNeo`, `Foundation-Sec`) oraz 24 GB+ VRAM / trybu **Dual-Model**. Aplikacja działa również w pełni deterministycznie bez GPU/LLM.

### Krok 3 — Uruchomienie konsoli TUI i diagnostyka narzędzi
```bash
./run.sh
```
W zakładce **6. Modele & Diagnostyka** sprawdź połączenie SSH z Kali oraz dostępność 27 narzędzi audytowych (diagnostyka podpowie gotową komendę `apt install` dla brakujących pakietów takich jak `naabu`, `httpx-toolkit`, `katana`, `nuclei`, `netexec`, `ssh-audit`, `tshark`).

### Krok 4 — Wybór trybu audytu
W konsoli TUI (lub przez CLI) możesz uruchomić:
1. **Discovery i Audyt Hosta (NIS2):** wykrycie urządzeń w podsieci, klasyfikacja ról (router, serwer WWW, Windows/AD, NAS, IoT, drukarka) i głęboka kaskada per-host.
2. **Audyt Enterprise (cała podsieć labowa):** równoległe skanowanie (`ThreadPool`), analiza SMB/SSH/RDP/VNC/TLS/DB, pasywny nasłuch `tshark` (detekcja podatności na Responder: LLMNR/NBT-NS/mDNS) i raport porównawczy **Diff**.
3. **Tryb „Skan WWW”:** dedykowana kaskada `naabu` → `httpx-toolkit` → `katana` → `nuclei` + detekcja paneli administracyjnych i CMS (`wpscan`).
4. **Scenariusze Red Teaming (`RT-01`..`RT-04`) i własne zadanie dla agenta LLM:** sterowana pętla agentowa z zatwierdzaniem kroków przez operatora.

Przykładowe wywołanie z linii poleceń (np. w potoku CI/CD — kod wyjścia `2` oznacza status `NIEZGODNY`):
```bash
python3 secops_agent_v2.py --target 192.168.122.83 --ci --json
```

---

## 4. Ścieżka B — Audyt 5 Filarów Izolacji Hiperwizora (Proxmox VE / VDI)

Dla środowisk wirtualizacji (Projekty 1, 6, 7) pakiet zachowuje wyspecjalizowany moduł weryfikacji 5 filarów bezpieczeństwa (`security_redteam_audit.py`):

| Filar | Co weryfikujemy? | Szybki test ręczny |
| :--- | :--- | :--- |
| **1. User Namespaces** | `unprivileged: 1`, mapowanie `subuid 100000`, brak surowych `/dev/sd*` w kontenerze | `grep -E 'pve\|oneadmin' /etc/subuid` |
| **2. Odporność na DoS** | Limit `cgroups v2` (`pids.max`), limity RAM/Swap, zapas puli LVM-Thin | `cat /sys/fs/cgroup/lxc/<CT_ID>/pids.max` |
| **3. Segmentacja sieci** | Blokada portów `8006`, `22`, `5405/UDP` z podsieci lab; flaga `isolated: 1` na mostku | `tcpdump -i eth0 -n not host <WŁASNE_IP>` |
| **4. Hardening API/VDI** | Ochrona WebSocket przed command injection, eliminacja shella roota, muteks VMID | Próba niedozwolonej komendy -> `HTTP 403` |
| **5. Higiena RODO** | `/tmp` w `tmpfs`, brak wycieku historii bash, czyszczenie dysków `--purge 1` | `qm destroy <VMID> --purge 1` |

Uruchomienie audytu 5 filarów:
```bash
python3 security_redteam_audit.py
```

---

## 5. Kryteria Zaliczenia i Prezentacja Wyników

Podczas odbioru projektu student prezentuje:
1. **Konfigurację zaworu bezpieczeństwa (`PolicyEngine`):** omówienie trybu laboratoryjnego RFC1918 oraz przykładowego pliku zlecenia `engagements/example.yaml` (zakres `include`/`exclude`, poziomy `allowed_tiers`, limity pakietów).
2. **Wygenerowany raport HTML oraz Markdown/JSON** z audytu własnego środowiska laboratoryjnego (np. VM z podatną aplikacją webową, kontenerem Docker lub węzłem Proxmox) wraz z macierzą zgodności (**NIS2 / OWASP Top 10 / CIS v8 / MITRE ATT&CK**).
3. **Analizę znalezisk i wdrożony plan naprawczy (*Remediation Plan*):** poprawienie wykrytych błędów (np. wyłączenie logowania hasłem w SSH, bindowanie usług na `127.0.0.1`, dodanie nagłówków bezpieczeństwa HTTP, ustawienie `pids.max` w LXC).
4. **Raport porównawczy (`Diff`)** po wdrożeniu poprawek — potwierdzający spadek liczby ryzyk P1/P2 i poprawę wskaźnika zgodności.

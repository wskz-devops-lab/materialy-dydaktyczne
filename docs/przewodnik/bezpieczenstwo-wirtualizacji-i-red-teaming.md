# Bezpieczeństwo Wirtualizacji, Red Teaming i SecOps AI Agent v2

**Koło Naukowe DevOps & Virtualization Lab (WSKZ)**  
*Poradnik praktyczny: Zabezpieczanie hiperwizorów (5 filarów ochrony), kontrolowane testy penetracyjne z zaworem bezpieczeństwa PolicyEngine, kaskada narzędzi Kali Linux i mapowanie zgodności (NIS2, OWASP, CIS v8).*

---

## 1. Wprowadzenie: Model Zagrożeń w Wirtualizacji i Sieciach Labowych

Gdy udostępniamy środowiska serwerowe, kontenery lub pulpity VDI studentom, pracownikom lub klientom zewnętrznym, infrastruktura staje się celem potencjalnych ataków:
* **Ucieczka z kontenera (Container Escape):** próba przełamania izolacji przestrzeni nazw Linuksa i przejęcia kontroli nad jądrem hosta.
* **Ataki DoS (Resource Starvation):** złośliwy lub błędny proces wewnątrz VM/kontenera (np. *Fork Bomb*) wyczerpujący tablicę procesów PID lub pamięć RAM serwera fizycznego.
* **Ruch lateralny (Lateral Movement):** podsłuch ruchu na wirtualnym mostku (brak `isolated: 1`), nasłuch protokołów rozgłoszeniowych (`LLMNR`, `NBT-NS`, `mDNS` — podatność na Responder) lub brak podpisu SMB (*SMB Signing*).
* **Błędy konfiguracji usług i aplikacji WWW:** otwarte panele administracyjne, bazy danych i API LLM bez uwierzytelniania, przestarzałe szyfry TLS/SSH, znane podatności CVE (szczególnie z listy **CISA KEV**).
* **Pozostałości danych (Data Leakage / RODO):** wrażliwe dane sesji, historia poleceń lub nieoczyszczone wolumeny dyskowe pozostawione po zakończeniu ćwiczeń.

W repozytorium [`wskz-devops-lab/pakiet-red-teaming`](https://github.com/wskz-devops-lab/pakiet-red-teaming) rozwijamy dwa uzupełniające się rozwiązania:
1. **5 Filarów Ochrony Hiperwizora** (`security_redteam_audit.py`) — dedykowany audyt izolacji Proxmox VE i portalu VDI.
2. **SecOps AI Agent v2** (`secops_agent_v2.py`) — pełna platforma TUI/CLI orkiestrująca narzędzia Kali Linux z zaworem bezpieczeństwa, mapowaniem standardów i lokalnym LLM.

---

## 2. Pięć Filarów Audytu Bezpieczeństwa Hiperwizora

```mermaid
flowchart TD
    AuditEngine["Moduł 5 Filarów (security_redteam_audit.py)"]
    P1["Filar 1: User Namespaces & Container Escape"]
    P2["Filar 2: Resource Starvation & DoS Immunity"]
    P3["Filar 3: Network Segmentation & Port Isolation"]
    P4["Filar 4: Web Gateway & API Hardening"]
    P5["Filar 5: Zero Residual Data & Higiena Danych"]

    AuditEngine --> P1
    AuditEngine --> P2
    AuditEngine --> P3
    AuditEngine --> P4
    AuditEngine --> P5
```

### Filar 1: User Namespaces i Ochrona przed Ucieczką z Kontenera
* **Kontenery uprzywilejowane (Privileged):** UID 0 wewnątrz kontenera to ten sam fizyczny `root` w jądrze hosta.
* **Kontenery bezuprawnieniowe (Unprivileged):** UID 0 wewnątrz kontenera jest mapowany na nieuprzywilejowany zakres na hoście (np. `subuid 100000`).

```bash
grep -E 'root|pve' /etc/subuid /etc/subgid
```

### Filar 2: Ochrona Zasobów i Odporność na DoS (`cgroups v2`)
* **`pids.max`:** twardy limit procesów (np. `512` lub `1024`) powstrzymuje *Fork Bombę* `:(){ :|:& };:` zanim sparaliżuje hosta.
* **Twarde limity RAM i Swap:** chronią przed OOM Killerem na węźle fizycznym.

```bash
cat /sys/fs/cgroup/lxc/101/pids.max
```

### Filar 3: Segmentacja Sieciowa i Ruch Lateralny
* **Izolacja portów mostka (`isolated: 1`):** blokuje bezpośrednią komunikację L2 między maszynami studenckimi.
* **Ukrywanie portów zarządzających:** porty `8006/TCP` (Proxmox), `2633/TCP` (OpenNebula), `5405/UDP` (Corosync) i `22/TCP` hosta muszą być odcięte od sieci laboratoryjnej.

### Filar 4: Zabezpieczenie Bramki Web i Terminala WebSocket
* Autoryzacja własności zasobu po stronie serwera oraz unikanie składania poleceń powłoki z tekstu (zamiast `sh -c ...` używamy bezpiecznych tablic argumentów `spawn`).

### Filar 5: Zero Residual Data (Czystość Danych i RODO)
* Niszczenie maszyn z flagą `--purge 1`, zerowanie pamięci RAM przez hiperwizor i montowanie `/tmp` jako `tmpfs`.

---

## 3. SecOps AI Agent v2 — Kontrolowane Testy Red Teaming i Audyt Enterprise

Nowa wersja pakietu (`secops_agent_v2.py`) przenosi audyt z pojedynczego węzła na poziom całych podsieci laboratoryjnych, serwerów Linux/Windows, urządzeń NAS/IoT i aplikacji WWW.

### 3.1. Zawór Bezpieczeństwa (`PolicyEngine`) — Najważniejsza Zasada Etycznego Pentestingu
Zanim jakakolwiek komenda trafi po SSH na maszynę Kali Linux, przechodzi przez **PolicyEngine** (`src/core/policy.py`) oraz **InputValidator** (`src/core/validator.py`):
* **Tryb laboratoryjny (domyślny):** brak pliku `engagements/active.yaml` ogranicza skanowanie wyłącznie do sieci prywatnych **RFC1918** i wyłącza aktywne testy haseł (tier 3+).
* **Tryb zlecenia (`engagements/active.yaml`):** jawnie definiuje `scope.include`, `scope.exclude` (np. wykluczenie routera brzegowego lub segmentu OT), okno czasowe, maksymalny tier (`0` pasywne → `4` exploitation) oraz limity (`max_rate_pps`, `host_timeout`).
* **Ochrona przed wstrzykiwaniem poleceń:** każda komenda proponowana przez model LLM jest walidowana pod kątem dozwolonych narzędzi (`ALLOWED_LLM_TOOLS`) i zgodności celów z zakresem.

### 3.2. Kaskada Skanowania (Od Ogółu do Szczegółu)
Zamiast uruchamiać „ciężkie” narzędzia na ślepo, agent dobiera je deterministycznie na podstawie otwartych portów i roli hosta:

| Typ celu / usługi | Uruchamiana kaskada narzędzi na Kali Linux |
| :--- | :--- |
| **Inwentaryzacja sieci** | `nmap -sn -PR -PE -PP` + tablica ARP (`ip neigh show`) + klasyfikacja ról |
| **Aplikacje WWW (tryb Skan WWW)** | `naabu` (pre-skan portów) → `httpx-toolkit` → `katana` (crawl) → `nuclei` (szablony podatności) + detekcja paneli admina, `wpscan` (WordPress), ZAP/dirbuster |
| **Windows / SMB / Active Directory** | `nbtscan`, `nxc`/`netexec smb` (SMB Signing, SMBv1, domena), pasywny nasłuch `tshark` (LLMNR/NBT-NS/mDNS) |
| **SSH / RDP / VNC / TLS / Bazy** | `ssh-audit -j`, Nmap NSE (`rdp-enum-encryption`, `vnc-info`, `ssl-enum-ciphers`, `ms-sql-info`, `mysql-info`, `redis-info`), `onesixtyone` (SNMP) |
| **Urządzenia sieciowe, NAS, IoT** | Rozpoznawanie QNAP/Synology, kamer IP, drukarek + korelacja **NVD CVE / EPSS / CISA KEV / `searchsploit`** |

### 3.3. Standardy Zgodności i Raportowanie
Każde znalezisko jest automatycznie mapowane na ramy prawne i techniczne (`src/core/standards.py`, `src/core/nis2_compliance.py`):
* **NIS2** (dyrektywa UE o cyberbezpieczeństwie — gotowy werdykt i wskaźnik zgodności),
* **OWASP Top 10**, **CIS Controls v8**, **ISO/IEC 27001**, **PCI-DSS**,
* **MITRE ATT&CK** + priorytetyzacja wg **EPSS** i katalogu aktywnie wykorzystywanych luk **CISA KEV**.

Wyniki zapisywane są jednocześnie jako interaktywny raport **HTML** (karty ryzyka P1–P4, wykres SVG donut, wskaźnik NIS2, wyszukiwarka), **Markdown**, **JSON** i **CSV**, a moduł `ProgressTracker` umożliwia porównywanie zmian między kolejnymi audytami (**Diff**).

### 3.4. Uruchomienie w laboratorium
```bash
git clone git@github.com:wskz-devops-lab/pakiet-red-teaming.git
cd pakiet-red-teaming
python3 -m venv venv && source venv/bin/activate
pip install -r requirements.txt
cp config.example.json config.json

# Konsola TUI (6 zakładek: Dashboard, Scenariusze, Live AI, NIS2, Raporty, Modele)
./run.sh
```

!!! warning "Zasada odpowiedzialności"
    Wszystkie narzędzia w pakiecie służą wyłącznie do testowania **własnej infrastruktury laboratoryjnej** lub środowisk objętych **pisemną zgodą właściciela**. Nigdy nie uruchamiaj skanów przeciwko obcym adresom w Internecie ani sieci uczelnianej bez wyraźnej autoryzacji.

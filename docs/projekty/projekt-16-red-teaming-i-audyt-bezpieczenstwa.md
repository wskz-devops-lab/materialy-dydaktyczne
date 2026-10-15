# Projekt 16. Audyt Bezpieczeństwa Wirtualizacji i Testy Red Teaming

**DevOps & Virtualization Lab — WSKZ**  
Prowadzący: Przemysław Żarnecki · Wersja: 1.0

---

## 1. Kontekst Inżynieryjny i Cel Projektu

Wirtualizacja i konteneryzacja to fundamenty współczesnych centrów danych. Jednak błędy w konfiguracji hiperwizorów lub kontenerów mogą prowadzić do katastrofalnych skutków:
* Przejęcia całego serwera fizycznego przez ucieczkę z kontenera (*Container Escape*),
* Paraliżu usług przez wyczerpanie zasobów procesora i tablicy PID (*Fork Bomb / Resource Starvation*),
* Nieautoryzowanego podsłuchu ruchu innych maszyn wirtualnych (*Lateral Movement / Packet Sniffing*).

Celem Projektu 16 jest przeprowadzenie **zautomatyzowanego audytu bezpieczeństwa i testów typu Red Teaming** przeciwko środowisku wirtualizacji (Proxmox VE / OpenNebula) w oparciu o autorski pakiet testowy koła naukowego (**5 Filarów Bezpieczeństwa**).

---

## 2. Metodyka Audytu: 5 Filarów Bezpieczeństwa

```mermaid
flowchart TD
    Tester["Inżynier Bezpieczeństwa / Audytor"]
    Suite["Zautomatyzowany Pakiet Red Teaming"]
    
    subgraph Testy ["5 Filarów Audytu"]
        T1["Filar 1: User Namespaces & Container Escape"]
        T2["Filar 2: cgroups v2 pids.max (Fork Bomb Immunity)"]
        T3["Filar 3: Bridge Port Isolation (L2 Lateral Movement)"]
        T4["Filar 4: WebSocket API & Command Injection"]
        T5["Filar 5: Zero Residual Data & WORM Shredding"]
    end

    Tester --> Suite
    Suite --> Testy
    Testy --> Report[("Raport Audytu (Markdown + JSON Telemetria)")]
```

---

## 3. Realizacja Krok po Kroku

### Krok 1 — Przygotowanie Środowiska Testowego
Pobieramy pakiet audytowy z repozytorium `05_pakiet_red_teaming`:
```bash
git clone git@github.com:wskz-devops-lab/pakiet-red-teaming.git
cd pakiet-red-teaming
pip install -r requirements.txt
```

### Krok 2 — Test Filaru 1: Izolacja Przestrzeni Nazw (User Namespaces)
Sprawdzamy, czy kontener ma poprawnie zmapowane identyfikatory UID/GID:
```bash
# Weryfikacja pliku subuid na hoście:
grep -E 'pve|oneadmin' /etc/subuid

# Próba odczytu surowych urządzeń blokowych z wnętrza kontenera:
ls -la /dev/sd* /dev/nvme* 2>/dev/null || echo "Brak dostępu do fizycznych nośników - PRAWIDŁOWO"
```

### Krok 3 — Test Filaru 2: Odporność na Fork Bombę (cgroups v2)
Sprawdzamy, czy wirtualne środowisko posiada twardy limit procesów:
```bash
cat /sys/fs/cgroup/lxc/<CT_ID>/pids.max
```
Jeśli wartość wynosi `max`, system jest podatny na atak DoS!  
Mitygacja: ustawiamy limit w Proxmoxie lub w systemd:
```bash
pct set <CT_ID> -cmode shell
# Dodanie wpisu pids.max = 1024
```

### Krok 4 — Test Filaru 3: Izolacja Ruchu Lateralnego na Mostku
Weryfikujemy, czy pakiety wysyłane z jednej maszyny studenckiej nie są widoczne na interfejsie innej maszyny:
```bash
# Uruchomienie nasłuchu tcpdump na maszynie A:
tcpdump -i eth0 -n not host <WŁASNE_IP>

# Wygenerowanie ruchu ICMP / ARP z maszyny B:
ping -c 3 192.168.122.1
```
Jeśli maszyna A nie widzi pakietów maszyny B — flaga `isolated 1` na wirtualnym mostku działa poprawnie!

### Krok 5 — Uruchomienie Zautomatyzowanego Skanu
```bash
python3 security_redteam_audit.py --node pve-node-01 --format markdown --output raport_audytu.md
cat raport_audytu.md
```

---

## 4. Kryteria Zaliczenia i Prezentacja Wyników

Podczas oceny projektu student prezentuje:
1. Wygenerowany raport audytu bezpieczeństwa z podsumowaniem statusów (`PASSED`, `WARNING`, `CRITICAL`).
2. Demonstrację próby wykonania ataku w kontrolowanym środowisku (np. symulacja wyczerpania procesów) i wykazanie, że mechanizm `cgroups v2` skutecznie powstrzymał atak bez wpływu na inne maszyny.
3. Przedstawienie zaleceń naprawczych (*Remediation Plan*) dla wykrytych ostrzeżeń.
4. Omówienie zgodności procedury niszczenia środowisk (`qm destroy --purge 1`) z wymogami ochrony danych osobowych RODO/GDPR.

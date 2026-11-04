# Bezpieczeństwo Wirtualizacji i Audyt Red Teaming (5 Filarów Ochrony)

**Koło Naukowe DevOps & Virtualization Lab (WSKZ)**  
*Poradnik praktyczny: Zabezpieczanie hiperwizorów, izolacja kontenerów (cgroups v2, User Namespaces), testy penetracyjne i automatyczny audyt bezpieczeństwa.*

---

## 1. Wprowadzenie: Model Zagrożeń w Wirtualizacji

Gdy udostępniamy środowiska serwerowe, kontenery lub pulpity VDI studentom, pracownikom lub klientom zewnętrznym, infrastruktura staje się celem potencjalnych ataków:
* **Ucieczka z kontenera (Container Escape):** Atakujący próbuje przełamać izolację przestrzeni nazw Linuksa i przejąć kontrolę nad jądrem serwera nadrzędnego (hosta).
* **Ataki DoS (Odmowa Usługi / Starvation):** Złośliwy lub błędny proces wewnątrz maszyny wirtualnej (np. *Fork Bomb*) próbuje wyczerpać całą tablicę procesów PID lub pamięć RAM serwera fizycznego, doprowadzając do paraliżu innych instancji.
* **Ruch lateralny (Lateral Movement):** Przejęcie jednej maszyny laboratoryjnej i próba podsłuchu pakietów sieciowych sąsiadów na wirtualnym mostku sieciowym.
* **Pozostałości danych (Data Leakage / GDPR):** Pozostawienie wrażliwych danych sesji (historii poleceń, tokenów API) na dysku maszyny po zakończeniu ćwiczenia.

W naszym kole naukowym opracowaliśmy zautomatyzowany pakiet audytu bezpieczeństwa (**Pakiet Red Teaming**), który weryfikuje odporność hiperwizorów Proxmox VE i OpenNebula w ramach **5 kluczowych filarów bezpieczeństwa**.

---

## 2. Pięć Filarów Audytu Bezpieczeństwa

```mermaid
flowchart TD
    AuditEngine["Silnik Audytu Bezpieczeństwa (Red Teaming Suite)"]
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

---

### Filar 1: User Namespaces i Ochrona przed Ucieczką z Kontenera
W kontenerach LXC i Podman kluczową rolę odgrywa mechanizm **User Namespaces**:
* **Kontenery uprzywilejowane (Privileged):** Konto `root` (UID 0) wewnątrz kontenera to ten sam fizyczny `root` w jądrze hosta! Jeśli proces przełamie izolację (np. przez podatność jądra), zyskuje pełną władzę nad całym serwerem.
* **Kontenery bezuprawnieniowe (Unprivileged):** UID 0 wewnątrz kontenera jest mapowany na bezpieczny identyfikator w hoście (np. UID 100000 w pliku `/etc/subuid`). Nawet jeśli atakujący ucieknie z kontenera, na hoście jest nikim (zwykłym nieuprzywilejowanym procesem).

#### Test weryfikacyjny:
```bash
# Weryfikacja mapowania UID na serwerze:
grep -E 'root|pve' /etc/subuid /etc/subgid
```

---

### Filar 2: Ochrona Zasobów i Odporność na DoS (cgroups v2)
Niekontrolowane zużycie zasobów może sparaliżować hiperwizor. Standard `cgroups v2` w nowoczesnym Linuksie pozwala na nałożenie twardych limitów:
1. **Ochrona przed Fork Bombą (`pids.max`):** Ograniczenie maksymalnej liczby równoległych procesów na maszynę (np. do 512 lub 1024). Próba uruchomienia złośliwej pętli `:(){ :|:& };:` uderza w limit i nie zagraża hostowi.
2. **Twarde limity RAM i Swap:** Zapobiegają wywołaniu procedury OOM Killer na hoście.

#### Test weryfikacyjny:
```bash
# Sprawdzenie limitu procesów dla kontenera 101 w cgroups v2:
cat /sys/fs/cgroup/lxc/101/pids.max
```

---

### Filar 3: Segmentacja Sieciowa i Ruch Lateralny
Na wirtualnym mostku sieciowym (`vmbr0` / `br0`) pakiety sieciowe maszyn wirtualnych mogą być podsłuchiwane, jeśli interfejs działa w trybie promiscuous / hub.
* **Izolacja portów mostka:** Flaga `isolated 1` na interfejsach wirtualnych blokuje bezpośrednią komunikację maszyna-maszyna na poziomie warstwy L2, zmuszając ruch do przejścia przez zaporę sieciową.
* **Ukrywanie portów zarządzających:** Porty administracyjne hypervisora (`8006/TCP` w Proxmox, `2633/TCP` w OpenNebula, port klastra `5405/UDP` Corosync) muszą być bezwzględnie zablokowane dla podsieci maszyn studenckich.

---

### Filar 4: Zabezpieczenie Bramki Web i Terminala WebSocket
W portalach VDI (Student VDI Portal) komunikacja z terminalem maszyny odbywa się przez WebSockety:
* **Sanityzacja parametrów:** Bramka Express/Node.js musi weryfikować, czy żądany identyfikator kontenera lub maszyny należy do zalogowanego użytkownika.
* **Eliminacja Command Injection:** Komendy powłoki nie mogą być składane przez konkatenację stringów (`sh -c "qm enter " + id`). Wymagane jest przekazywanie bezpiecznych tablic argumentów do `child_process.spawn`.

---

### Filar 5: Zero Residual Data (Czystość Danych i RODO)
Po zakończeniu zajęć laboratoryjnych infrastruktura musi gwarantować brak pozostałości:
1. **Bezpowrotne czyszczenie wolumenów:** Maszyny usuwane są z flagą `--purge 1`, co natychmiast niszczy tablicę alokacji bloków na dysku.
2. **Czyszczenie pamięci podręcznej i historii:** Pamięć RAM jest zerowana przez hypervisor przed ponownym przydziałem do innej maszyny.
3. **Brak danych w katalogach tymczasowych:** Katalogi `/tmp` w systemach gości montowane są jako `tmpfs` w pamięci RAM — restart niszczy 100% plików tymczasowych.

---

## 3. Zautomatyzowany Audyt za Pomocą Skryptu Red Teaming

W repozytorium `05_pakiet_red_teaming` znajduje się gotowe narzędzie weryfikacyjne:

```bash
cd repozytoria/05_pakiet_red_teaming
python3 security_redteam_audit.py --node pve-node-01 --format markdown
```

Narzędzie wykonuje kilkadziesiąt automatycznych testów i generuje ustandaryzowany raport weryfikacyjny:

```markdown
# Wyniki Audytu Bezpieczeństwa Hiperwizora
- Ocena: 15 PASSED, 2 WARNINGS, 0 CRITICAL
- Filar 1 (User Namespaces): PASS (Unprivileged: 1, SubUID: 100000)
- Filar 2 (cgroups v2 pids.max): PASS (Limit aktywny: 1024 pids)
- Filar 3 (Network Isolation): PASS (Port 8006 zablokowany z podsieci lab)
- Filar 4 (WebSocket Gateway): PASS (Brak uprawnień roota w powłoce)
- Filar 5 (Zero Residual): PASS (Storage LVM-Thin wyczyszczony)
```

Dzięki temu studenci uczą się nie tylko budować systemy, ale także **profesjonalnie testować ich bezpieczeństwo zgodnie ze standardami przemysłowymi**.

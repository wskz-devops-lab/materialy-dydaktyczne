# Architektura Klastrów, Pamięci Masowej i Sieci SDN

**Koło Naukowe DevOps & Virtualization Lab (WSKZ)**  
*Kompendium wiedzy inżynierskiej: Algorytmy kworum (Corosync vs Raft), systemy plików (ZFS vs Ceph), Software-Defined Networking oraz Disaster Recovery.*

---

## 1. Algorytmy Konsensusu Klastrowego: Corosync vs Raft

Stabilność każdego klastra wirtualizacji opiera się na **algorytmie konsensusu** — mechanizmie, który gwarantuje, że wszystkie węzły fizyczne mają identyczny obraz stanu maszyn i nie dojdzie do sytuacji, w której dwa węzły jednocześnie zapisują do tego samego dysku (*Split-Brain*).

W naszym kole badamy dwie skrajnie różne filozofie architektoniczne:

```
+-----------------------------------+-----------------------------------+
|     PROXMOX VE (Corosync Kronos)  |     OPENNEBULA (Raft Distributed) |
+-----------------------------------+-----------------------------------+
| Komunikacja: Peer-to-peer (Mesh)  | Komunikacja: Leader-Follower      |
| Złożoność: O(N^2) wiadomości      | Złożoność: O(N) wiadomości        |
| Skala węzłów: Mała/Średnia (<30)  | Skala węzłów: Ogromna (Tysiące)   |
| Model: Appliance all-in-one       | Model: Rozproszone IaaS           |
+-----------------------------------+-----------------------------------+
```

### 1.1. Proxmox VE i Silnik Corosync
* Węzły przesyłają pakiety heartbeat przez port UDP `5405`.
* Każdy węzeł rozmawia z każdym ($O(N^2)$), co gwarantuje natychmiastową detekcję awarii (poniżej sekundy), ale wprowadza twardy limit skalowalności — powyżej 25-30 węzłów ruch heartbeat obciąża sieć klastrową.
* **Kworum ($N/2 + 1$):** Aby klaster mógł podejmować decyzje, musi widzieć większość węzłów. W klastrach 2-węzłowych konieczne jest dodanie arbitra zewnętrznego (**QDevice**).

![Stan Klastra w Proxmox VE](../img/fig_proxmox_cluster.png)

### 1.2. OpenNebula i Model Raft
* Węzeł Front-end (lub klaster front-endów) zarządza stanem jako Leader, a węzły obliczeniowe (Nodes) asynchronicznie raportują stan przez XML-RPC.
* Dzięki temu OpenNebula może zarządzać infrastrukturą rozproszoną na setki serwerów w wielu kampusach uniwersyteckich bez degradacji wydajności.

![Topologia Zasobów Klastra OpenNebula](../img/fig_opennebula_topology.png)

---

## 2. Architektura Pamięci Masowej: ZFS, LVM-Thin i Ceph

Pamięć masowa w środowisku serwerowym to fundament wydajności I/O maszyn wirtualnych.

![Zarządzanie Magazynami Pamięci Masowej](../img/fig_proxmox_storage.png)

### 2.1. ZFS (Zettabyte File System) — Standard dla Stacji Roboczych i Węzłów Edge
* **Copy-on-Write (CoW):** Nigdy nie nadpisuje aktywnych sektorów. Nowy blok trafia w wolne miejsce, a metadane są aktualizowane atomowo.
* **ARC (Adaptive Replacement Cache):** Wykorzystuje wolną pamięć RAM serwera jako ultra-szybki bufor odczytu L1.
* **Integralność blokowa:** Każdy blok dyskowy posiada sumę kontrolną (fletcher4 lub sha256). Proces *ZFS Scrub* regularnie weryfikuje dane w tle i automatycznie naprawia uszkodzone sektory z lustra RAID.
* **Snapshoty i klony:** Migawki są niemutowalne i tworzone w milisekundach.

### 2.2. LVM-Thin — Standard dla Laboratoriów Dydaktycznych
* Tworzy tzw. cienką pulę dyskową (Thin Pool).
* Umożliwia **overprovisioning**: możemy przydzielić 30 studentom wirtualne dyski po 20 GB na fizycznym nośniku 250 GB. Każdy student zużywa tylko tyle miejsca, ile rzeczywiście zapisał.

### 2.3. Ceph Storage — Rozproszona Pamięć Masowa Bez Pojedynczego Punktu Awarii (SPOF)
* Pamięć masowa w architekturze Hyper-Converged (HCI).
* Dyski twarde ze wszystkich węzłów są łączone w jedną globalną pulę rozproszoną (CRUSH Map).
* Dane są dzielone na obiekty i potrójnie replikowane. Awaria fizycznego serwera lub wybuch zasilacza nie powoduje utraty danych — ocalałe węzły automatycznie wznawiają pracę maszyn wirtualnych.

---

## 3. Sieci Zdefiniowane Programowo (Software-Defined Networking / SDN)

![Konfiguracja Sieciowa w Proxmox VE](../img/fig_proxmox_network.png)

### 3.1. Klasyczny Mostek Linuksa (Linux Bridge `vmbr0`)
Działa jak fizyczny niezarządzalny przełącznik warstwy 2 (L2) wewnątrz jądra Linuksa. Przekazuje ramki Ethernet pomiędzy fizyczną kartą sieciową a wirtualnymi kartami maszyn gości (`tap` / `veth`).

### 3.2. Wirtualne Sieci VLAN (802.1Q)
Pozwalają na logiczny podział jednego fizycznego kabla sieciowego na 4094 niezależne sieci:
* VLAN 10: Sieć zarządzająca (Proxmox Web GUI, SSH, API).
* VLAN 20: Sieć klastrowa Corosync (izolowany ruch heartbeat).
* VLAN 100: Sieć maszyn studentów (odizolowana od sieci uczelnianej).

### 3.3. Sieci Nakładkowe VXLAN i EVPN
Standard stosowany w nowoczesnych centrach danych:
* Pakiety L2 są pakowane w ramki UDP (port 4789) i przesyłane przez dowolną infrastrukturę routowaną L3.
* Pozwala na migrację maszyny wirtualnej między budynkami uczelni bez zmiany jej adresu IP i bez przerywania aktywnych połączeń TCP!

---

## 4. Disaster Recovery: PBS vs Restic

Kopia zapasowa bez przetestowanego odtworzenia to iluzja bezpieczeństwa. W naszych wdrożeniach stosujemy zasadę **3-2-1-1-0**:

```mermaid
flowchart LR
    VMs["Maszyny Wirtualne\n(Track A i Track B)"]
    PBS["Proxmox Backup Server\n(Deduplikacja blokowa 4 MB)"]
    Restic["Restic Backup Engine\n(Szyfrowane repozytorium)"]
    MinIO["Prywatny Tier S3 / WORM\n(Niemutowalna pamięć Write-Once)"]

    VMs -->|Przyrostowy backup blokowy| PBS
    VMs -->|Kopie profili i konfiguracji| Restic
    Restic -->|Replikacja WORM| MinIO
```

1. **Deduplikacja po stronie klienta:** Dyski dzielone są na 4 MB bloki (`chunks`). Do serwera backupu przesyłane są wyłącznie te bloki, których suma SHA-256 nie istnieje jeszcze w repozytorium. Skraca to czas nocnej kopii z 2 godzin do 45 sekund!
2. **Warstwa WORM (Write Once, Read Many):** Kopie zapasowe synchronizowane są do odizolowanego zasobu S3 z blokadą usuwania, co zapewnia 100% odporności na ataki typu ransomware (nawet jeśli atakujący zdobędzie hasło roota, nie może skasować kopii zapasowych).

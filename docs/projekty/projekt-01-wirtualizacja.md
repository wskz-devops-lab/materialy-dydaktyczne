# Projekt 1. Wirtualizacja firmowego środowiska roboczego

**DevOps & Virtualization Lab — WSKZ**  
Prowadzący: Przemysław Żarnecki · Wersja: 1.0 · Czerwiec 2026

---

> Dokument łączy trzy warstwy: **kontekst biznesowy** (po co to w firmach), **scenariusze wdrożeń** (jak konkretnie się to stosuje) oraz **tutoriale krok po kroku** (trzy różne technologie, trzy różne podejścia). Czyta się go z terminalem obok.

---

## Spis treści

1. [Czym jest wirtualizacja i dlaczego firmy jej potrzebują](#1-czym-jest-wirtualizacja-i-dlaczego-firmy-jej-potrzebują)
2. [Mapa technologii — co kiedy stosować](#2-mapa-technologii--co-kiedy-stosować)
3. [Scenariusze biznesowe](#3-scenariusze-biznesowe)
4. [Tutorial A — KVM/QEMU na AlmaLinux: konsolidacja usług firmowych](#4-tutorial-a--kvmqemu-na-almalinux-konsolidacja-usług-firmowych)
5. [Tutorial B — Cockpit + cockpit-machines: zarządzanie środowiskiem przez przeglądarkę](#5-tutorial-b--cockpit--cockpit-machines-zarządzanie-środowiskiem-przez-przeglądarkę)
6. [Tutorial C — CachyOS jako stacja dewelopera z virt-manager i sieciami wirtualnymi](#6-tutorial-c--cachyos-jako-stacja-dewelopera-z-virt-manager-i-sieciami-wirtualnymi)
7. [VirtualBox — kiedy i jak pomocniczo](#7-virtualbox--kiedy-i-jak-pomocniczo)
8. [Dobre praktyki i bezpieczeństwo środowiska](#8-dobre-praktyki-i-bezpieczeństwo-środowiska)
9. [Co pokazać na prezentacji](#9-co-pokazać-na-prezentacji)
10. [Materiały i dokumentacja](#10-materiały-i-dokumentacja)

---

## 1. Czym jest wirtualizacja i dlaczego firmy jej potrzebują

### Definicja operacyjna

Wirtualizacja to technologia pozwalająca uruchamiać wiele izolowanych systemów operacyjnych na jednym fizycznym serwerze. Każdy z tych systemów — zwany maszyną wirtualną (VM) — widzi własne zasoby (CPU, RAM, dysk, sieć) i zachowuje się jak osobny komputer. Dla uruchomionego na nim oprogramowania nie ma żadnej różnicy między VM a maszyną fizyczną.

Hiperwizor to warstwa oprogramowania realizująca tę izolację:

- **Typ 1 (bare-metal):** działa bezpośrednio na sprzęcie — Proxmox VE, VMware ESXi, Microsoft Hyper-V. Najwyższa wydajność, przeznaczony do produkcji.
- **Typ 2 (hosted):** działa na istniejącym systemie operacyjnym — VirtualBox, VMware Workstation. Wygodny do nauki i testów na desktopie.
- **KVM:** technicznie hiperwizor typu 1 zintegrowany z jądrem Linuksa — wydajność porównywalna z bare-metal, dostępny na każdej dystrybucji. To właśnie KVM napędza większość chmur publicznych (w tym AWS EC2 i GCP).

### Dlaczego firmy to stosują — siedem realnych powodów

**1. Konsolidacja sprzętu.**
Zamiast 20 fizycznych serwerów, z których każdy jest obciążony w 10–30%, firmy uruchamiają 20 VM na 3–4 mocnych maszynach. Oszczędność: mniej sprzętu, mniej prądu, mniej miejsca w rack'u, mniejsze koszty licencji sprzętowych.

**2. Izolacja środowisk.**
Serwer baz danych, serwer aplikacji, serwer pocztowy — każdy w osobnej VM. Awaria jednej usługi nie dotyka pozostałych. Kompromitacja jednej VM nie daje automatycznego dostępu do reszty sieci.

**3. Snapshoty i błyskawiczny powrót do stanu sprzed awarii.**
Przed każdą dużą aktualizacją robi się snapshot. Jeśli coś pójdzie nie tak — revert do snapshotów w ciągu minut, nie godzin. W środowisku fizycznym taki powrót to często przywracanie z backupu przez wiele godzin.

**4. Szybkie provisioning nowych środowisk.**
Klient potrzebuje środowiska testowego? Zamiast zamawiać sprzęt (tygodnie) — klonowalny, parametryzowany template VM gotowy w kilka minut.

**5. Środowiska dev/test/staging identyczne z produkcją.**
Deweloper pracuje na VM z taką samą konfiguracją jak produkcja. Znika klasyczny problem „u mnie działa".

**6. Disaster recovery.**
Migacja VM między hostami (live migration w Proxmox/vSphere) — przeniesienie uruchomionej maszyny bez przestoju. Backup całej VM jako pliku — prostsze i pewniejsze niż backup aplikacyjny.

**7. Testowanie bezpieczeństwa w izolacji.**
Honeypoty, laboratoria pentest, środowiska do testowania złośliwego oprogramowania — wszystko w bezpiecznej bańce, bez ryzyka dla produkcji.

---

## 2. Mapa technologii — co kiedy stosować

| Technologia | Typ | Najlepiej na | Kiedy wybieramy |
|------------|-----|-------------|-----------------|
| **KVM/QEMU** | Hiperwizor Typ 1 (w jądrze Linux) | Linux (Arch, AlmaLinux, Debian) | Produkcja, serwer, najlepsza wydajność, fundament Proxmox |
| **virt-manager** | GUI do KVM/libvirt | Linux desktop | Graficzne tworzenie i zarządzanie VM bez CLI |
| **virsh** | CLI do KVM/libvirt | Terminal, skryptowanie | Automatyzacja, Ansible, praca zdalna |
| **Cockpit + cockpit-machines** | Web UI (przeglądarka) | Każdy system z przeglądarką | Zarządzanie serwerem zdalnym bez SSH, onboarding |
| **Proxmox VE** | Bare-metal hypervisor (na KVM) | Dedykowany serwer | Produkcja, klaster HA, zaawansowane zarządzanie |
| **UTM** | GUI QEMU dla macOS | macOS Apple Silicon | Jedyna sensowna bezpłatna opcja na M1/M2/M3 |
| **VirtualBox** | Hiperwizor Typ 2 | Windows, macOS Intel, Linux | Nauka, szybki test, kiedy nie chcemy konfigurować KVM |
| **WSL2** | Lekki Linuks w Windows | Windows | Narzędzia deweloperskie, nie pełna VM — ale wystarcza do wielu projektów |

### Rekomendacja dla koła (system hosta)

```
Student na Arch/CachyOS       → KVM/QEMU + virt-manager + virsh           [Tor główny]
Student na AlmaLinux/Fedora   → KVM/QEMU + Cockpit + virsh                [Tor serwerowy]
Student na macOS Apple Silicon → UTM + SSH → praca wewnątrz VM             [Tor macOS]
Student na Windows            → WSL2 + VirtualBox lub Hyper-V              [Tor Windows]
```

---

## 3. Scenariusze biznesowe

Poniższe scenariusze to realne przypadki użycia wirtualizacji w organizacjach różnej wielkości. Każdy z nich można odwzorować w laboratorium koła na jednym laptopie studenta z 16 GB RAM.

---

### Scenariusz 1 — Konsolidacja usług małej firmy

**Kontekst biznesowy:**
Firma zatrudnia 15 osób i potrzebuje: serwera plików (Samba), serwera pocztowego (Postfix/Dovecot lub Stalwart), bazy danych (PostgreSQL) i wewnętrznego wiki (Gitea lub Bookstack). Wcześniej każda z usług działała na osobnym, słabym fizycznym komputerze. Awaria jednej maszyny = problem z konkretną usługą, ale pozostałe działają. Utrzymanie 4 fizycznych maszyn jest jednak kosztowne.

**Rozwiązanie z wirtualizacją:**
Jeden mocny serwer (np. HP ProLiant z 64 GB RAM) + KVM/libvirt. Cztery usługi = cztery VM. Każda VM jest izolowana, snapshoty codzienne, możliwość szybkiego przeniesienia w razie awarii hosta.

**Architektura:**
```
Host fizyczny: AlmaLinux 9 + KVM/libvirt
├── VM: fileserver    (2 vCPU, 4 GB RAM, 200 GB)  → Samba
├── VM: mailserver    (2 vCPU, 4 GB RAM, 50 GB)   → Stalwart Mail
├── VM: database      (4 vCPU, 8 GB RAM, 100 GB)  → PostgreSQL
└── VM: wiki          (2 vCPU, 2 GB RAM, 20 GB)   → Bookstack
```

**Co zyskujemy:**
- Izolacja: awaria wiki nie dotyczy bazy danych
- Snapshoty przed aktualizacjami każdej usługi osobno
- Możliwość przeniesienia jednej VM na zapasowy host w kilka minut
- Monitoring zasobów per-VM (ile RAM naprawdę potrzebuje każda usługa)

**Odwzorowanie w labie:** 1 laptop + KVM → 2–3 VM zamiast 4 (ze względu na RAM) → pełna demonstracja zasady.

---

### Scenariusz 2 — Środowisko deweloperskie dla zespołu

**Kontekst biznesowy:**
Zespół 8 deweloperów pracuje nad aplikacją webową. Każdy potrzebuje własnego środowiska z bazą danych, API i frontendem — identycznego z produkcją. Problem klasyczny: „u mnie działa, na serwerze nie działa". Każdy deweloper ma inną wersję bibliotek, różne systemy operacyjne, różne konfiguracje.

**Rozwiązanie z wirtualizacją:**
Centralny serwer KVM z szablonami VM. Każdy deweloper dostaje klon szablonu — identyczny system jak produkcja. Zmiany w konfiguracji trafiają do szablonu i są propagowane przez nowe klony.

**Architektura:**
```
Serwer KVM (host)
├── Template: dev-template  (AlmaLinux 9 + Python 3.12 + PostgreSQL 16 + Nginx)
├── VM: dev-jan    (klon szablonu)  → deweloper Jan
├── VM: dev-maria  (klon szablonu)  → deweloper Maria
├── VM: dev-piotr  (klon szablonu)  → deweloper Piotr
└── VM: staging    (klon szablonu)  → środowisko staging
```

**Kluczowe mechanizmy:**
- Klonowanie thin-provisioned (dysk wirtualny współdzieli bloki z templatem — oszczędność miejsca)
- Snapshot przed każdym eksperymentem
- Taka sama wersja Python, PostgreSQL, Nginx jak na produkcji
- Deweloper może zniszczyć swoją VM i postawić świeżą w 3 minuty

**Odwzorowanie w labie:** Template VM + 2 klony, pokazanie thin-provisioning, snapshot i revert.

---

### Scenariusz 3 — Środowisko testów bezpieczeństwa (Security Lab)

**Kontekst biznesowy:**
Dział IT przed wdrożeniem aktualizacji bezpieczeństwa chce sprawdzić, czy łatka nie psuje czegoś w systemie. Dodatkowo pentesterzy potrzebują izolowanej sieci do testów bez ryzyka wycieku ruchu do produkcji.

**Rozwiązanie z wirtualizacją:**
Izolowana sieć wirtualna (internal network w libvirt) bez dostępu do internetu. Maszyny docelowe i atakujące w tej samej sieci, host ma pełen wgląd przez narzędzia do analizy ruchu.

**Architektura:**
```
Sieć: isolated-lab (192.168.200.0/24, brak rutingu na zewnątrz)
├── VM: target-debian   (niezałatany system do testów)
├── VM: target-rhel     (niezałatany system do testów)
└── VM: kali-attacker   (lub Fedora Security Lab)
```

**Co zyskujemy:**
- Ataki i eksploity tylko w sieci wirtualnej
- Możliwość przywrócenia celu do stanu sprzed exploitu (snapshot revert)
- Host może nasłuchiwać ruch przez `tcpdump` na interfejsie wirtualnym
- Zero ryzyka dla sieci firmowej

---

### Scenariusz 4 — Disaster Recovery i Plan Ciągłości Działania

**Kontekst biznesowy:**
Firma musi zagwarantować, że w razie awarii serwera usługi wrócą do działania w ciągu 1 godziny (RTO = Recovery Time Objective). Backup fizycznych serwerów był skomplikowany i nieodtestowany.

**Rozwiązanie z wirtualizacją:**
VM jako plik na dysku. Regularny export VM do zewnętrznej lokalizacji (NAS, inny host). Test odtworzenia jako regularny element procedur IT.

```bash
# Export VM jako plik (virsh + qemu-img)
virsh snapshot-create-as production-db "before-export"
qemu-img convert -O qcow2 /var/lib/libvirt/images/production-db.qcow2 \
  /backup/production-db-$(date +%Y%m%d).qcow2

# Import na zapasowym hoście
qemu-img convert -O qcow2 /backup/production-db-20260623.qcow2 \
  /var/lib/libvirt/images/production-db-restored.qcow2

virsh define production-db-restored.xml
virsh start production-db-restored
```

**Kluczowy wniosek dla projektu:** Backup VM bez przetestowanego odtworzenia nie jest backupem. Demonstracja odtworzenia to obowiązkowy element prezentacji.

---

### Scenariusz 5 — Staging i Blue/Green Deployment

**Kontekst biznesowy:**
Firma wdraża nową wersję aplikacji. Klasyczne podejście: stop → wdrożenie → start → modlitwa. Jeśli coś się psuje — długi rollback. Z wirtualizacją: nowa wersja startuje obok starej (blue/green), po weryfikacji ruch przełączany, stara VM zostaje jako fallback.

**Architektura:**
```
Load balancer (Nginx/Caddy na hoście)
├── VM: app-blue  (aktualna produkcja v1.2)   → 100% ruchu
└── VM: app-green (nowa wersja v1.3)          → 0% ruchu (testowanie)

Po weryfikacji:
├── VM: app-blue  → 0% (zatrzymana, snapshot jako rollback)
└── VM: app-green → 100% ruchu
```

---

## 4. Tutorial A — KVM/QEMU na AlmaLinux: konsolidacja usług firmowych

**System hosta:** AlmaLinux 9 (lub Rocky Linux 9)  
**Cel:** Postawienie hosta KVM z libvirt, stworzenie dwóch VM, konfiguracja sieci NAT i izolowanej, demonstracja snapshotu i odtworzenia.  
**Wymagania:** 8 GB RAM minimum (16 GB komfortowo), 60 GB wolnego miejsca na dysku SSD.

---

### Krok 1 — Przygotowanie systemu hosta

```bash
# Aktualizacja systemu
sudo dnf update -y

# Sprawdzenie, czy CPU obsługuje wirtualizację sprzętową
grep -E --color 'vmx|svm' /proc/cpuinfo | head -1
# Jeśli nic nie widać — wróć do BIOS i włącz VT-x / AMD-V

# Szczegółowa diagnostyka
sudo virt-host-validate
# Wszystkie linie powinny pokazywać PASS lub WARN (nie FAIL)
```

### Krok 2 — Instalacja stosu wirtualizacji

```bash
# Instalacja pełnego stosu KVM + narzędzia zarządzające
sudo dnf install -y \
  @virtualization \
  virt-manager \
  virt-install \
  virt-viewer \
  libguestfs-tools \
  python3-libvirt

# Uruchomienie i włączenie usługi libvirt
sudo systemctl enable --now libvirtd

# Weryfikacja
systemctl is-active libvirtd
virsh version
```

```bash
# Dodanie użytkownika do grup (krytyczne — bez tego brak dostępu do VM)
sudo usermod -aG libvirt $USER
sudo usermod -aG kvm $USER

# Nowa sesja grupy (lub wyloguj się i zaloguj ponownie)
newgrp libvirt
```

```bash
# Weryfikacja uprawnień
virsh list --all
# Powinno pokazać pustą listę bez błędów uprawnień
```

### Krok 3 — Konfiguracja sieci wirtualnej

Tworzymy dwie sieci: NAT (dostęp do internetu) i izolowaną (sieć wewnętrzna bez wyjścia).

```bash
# Sprawdzenie domyślnej sieci NAT
virsh net-list --all
# "default" powinna być aktywna (state: active)

# Jeśli nie jest aktywna:
virsh net-start default
virsh net-autostart default
```

Tworzymy izolowaną sieć firmową:

```bash
cat > /tmp/firma-siec.xml << 'EOF'
<network>
  <name>firma-internal</name>
  <forward mode="none"/>
  <bridge name="virbr100" stp="on" delay="0"/>
  <ip address="10.10.0.1" netmask="255.255.255.0">
    <dhcp>
      <range start="10.10.0.10" end="10.10.0.50"/>
    </dhcp>
  </ip>
</network>
EOF

virsh net-define /tmp/firma-siec.xml
virsh net-start firma-internal
virsh net-autostart firma-internal

# Weryfikacja
virsh net-list --all
# Powinny być widoczne obie sieci: default i firma-internal
```

### Krok 4 — Pobranie obrazów ISO

```bash
# Katalog na obrazy ISO
sudo mkdir -p /var/lib/libvirt/boot
sudo chown -R $USER:libvirt /var/lib/libvirt/boot

# AlmaLinux 9 (minimalny, ~1 GB)
cd /var/lib/libvirt/boot
curl -LO https://repo.almalinux.org/almalinux/9/isos/x86_64/AlmaLinux-9-latest-x86_64-minimal.iso

# Lub Debian 12 (netinst, ~650 MB)
curl -LO https://cdimage.debian.org/debian-cd/current/amd64/iso-cd/debian-12.5.0-amd64-netinst.iso

# Weryfikacja sumy kontrolnej (zawsze!)
sha256sum AlmaLinux-9-latest-x86_64-minimal.iso
# Porównaj z wartością ze strony: https://repo.almalinux.org/almalinux/9/isos/x86_64/CHECKSUM
```

### Krok 5 — Tworzenie pierwszej VM (serwer bazy danych)

Używamy `virt-install` — narzędzie CLI do tworzenia VM z pełnymi parametrami:

```bash
sudo virt-install \
  --name        firma-database \
  --description "Serwer PostgreSQL — środowisko firmowe" \
  --os-variant  almalinux9 \
  --ram         2048 \
  --vcpus       2 \
  --cpu         host-passthrough \
  --disk        path=/var/lib/libvirt/images/firma-database.qcow2,size=20,format=qcow2,bus=virtio \
  --network     network=default,model=virtio \
  --network     network=firma-internal,model=virtio \
  --cdrom       /var/lib/libvirt/boot/AlmaLinux-9-latest-x86_64-minimal.iso \
  --graphics    vnc,listen=127.0.0.1 \
  --video       qxl \
  --boot        cdrom,hd \
  --noautoconsole

# Sprawdzenie statusu
virsh list --all
virsh dominfo firma-database
```

> **Uwaga do parametrów:**
> - `--cpu host-passthrough` — przekazuje dokładne możliwości procesora hosta do VM. Wydajność zbliżona do natywnej, ale VM nie można przenieść na inny CPU.
> - `--disk bus=virtio` — wirtualny dysk używa sterownika VirtIO. Znacznie wyższa wydajność niż emulowany SATA/IDE.
> - `--network model=virtio` — to samo dla karty sieciowej.

```bash
# Połączenie z konsolą VM (instalacja systemu)
virsh console firma-database
# Ctrl + ] aby wyjść z konsoli

# Lub przez virt-viewer (graficzne)
virt-viewer firma-database &
```

Przejdź przez instalację AlmaLinux w trybie minimalnym. Po instalacji:

```bash
# Wewnątrz VM — pierwsza konfiguracja
hostnamectl set-hostname firma-database
timedatectl set-timezone Europe/Warsaw

# Aktualizacja po instalacji
dnf update -y

# Instalacja narzędzi sieciowych
dnf install -y net-tools curl wget htop

# Sprawdzenie interfejsów sieciowych
ip addr show
# Powinny być widoczne: lo, eth0 (NAT — 192.168.122.x), eth1 (internal — 10.10.0.x)
```

### Krok 6 — Tworzenie drugiej VM (serwer webowy) przez klonowanie

Zamiast instalować od nowa, klonujemy pierwszą VM i dostosowujemy:

```bash
# Zatrzymanie źródłowej VM
virsh shutdown firma-database
virsh domstate firma-database  # poczekaj na "shut off"

# Klonowanie
virt-clone \
  --original    firma-database \
  --name        firma-webserver \
  --file        /var/lib/libvirt/images/firma-webserver.qcow2

# Uruchomienie obu
virsh start firma-database
virsh start firma-webserver

# Weryfikacja
virsh list --all
```

```bash
# Wewnątrz firma-webserver — zmiana hostname (różnicowanie klonu)
hostnamectl set-hostname firma-webserver

# Instalacja Nginx jako przykład usługi webowej
dnf install -y nginx
systemctl enable --now nginx
firewall-cmd --add-service=http --permanent
firewall-cmd --reload

# Test z hosta
# Najpierw sprawdź IP VM
virsh domifaddr firma-webserver
# Np. IP: 192.168.122.50
curl http://192.168.122.50
```

### Krok 7 — Snapshoty: filozofia i praktyka

Snapshot to nie backup — ale w codziennej pracy jest bezcenny. Robimy go przed każdą ryzykowną operacją.

```bash
# Sprawdzenie, czy dysk jest w formacie qcow2 (wymagane dla snapshotów)
qemu-img info /var/lib/libvirt/images/firma-database.qcow2 | grep "file format"

# Snapshot działającej VM (wymaga libvirt + qcow2)
virsh snapshot-create-as firma-database \
  --name        "przed-instalacja-postgresql" \
  --description "Czysty AlmaLinux przed instalacją PostgreSQL" \
  --atomic
# --atomic = operacja jest atomowa (albo całość, albo nic)

# Lista snapshotów
virsh snapshot-list firma-database

# Szczegóły snapshotu
virsh snapshot-info firma-database "przed-instalacja-postgresql"
```

Teraz instalujemy PostgreSQL — jeśli coś pójdzie nie tak, wrócimy:

```bash
# Wewnątrz firma-database
dnf install -y postgresql-server postgresql-contrib

# Inicjalizacja bazy
postgresql-setup --initdb

# Włączenie usługi
systemctl enable --now postgresql

# Konfiguracja podstawowa
sudo -u postgres psql << 'SQL'
CREATE USER firma_user WITH PASSWORD 'BezpieczneHaslo2026!';
CREATE DATABASE firma_db OWNER firma_user;
GRANT ALL PRIVILEGES ON DATABASE firma_db TO firma_user;
\q
SQL

# Test
sudo -u postgres psql -c "\l"
```

```bash
# Na hoście — zweryfikuj, że snapshot jest potrzebny (symulacja "katastrofy")
# Usuń konfigurację PostgreSQL (celowo)
# virsh console firma-database
# sudo rm -rf /var/lib/pgsql/data/*  ← nie rób tego naprawdę ;)

# Przywrócenie snapshotu (VM może być uruchomiona lub zatrzymana)
virsh snapshot-revert firma-database "przed-instalacja-postgresql"
# VM wraca do stanu sprzed instalacji PostgreSQL

# Weryfikacja — PostgreSQL nie powinien być zainstalowany
virsh console firma-database
# dnf list installed postgresql-server  ← pusty wynik
```

### Krok 8 — Zarządzanie zasobami i monitoring

```bash
# Informacje o wszystkich VM
virsh list --all

# Szczegółowe statystyki zasobów
virsh domstats firma-database --all

# Aktualne zużycie CPU (jak top dla VM)
virt-top

# Informacje o pamięci VM
virsh dommemstat firma-database

# Zmiana RAM bez restartowania VM (balooning — wymaga sterownika virtio-balloon)
virsh setmem firma-database 3145728  # 3 GB w KB

# Dodanie vCPU na gorąco (hot-plug CPU)
virsh setvcpus firma-database 3 --live --config
```

```bash
# Przykład skryptu monitorującego wszystkie VM
virsh list --all | grep running | awk '{print $2}' | while read vm; do
  echo "=== $vm ==="
  virsh dominfo "$vm" | grep -E 'CPU|Memory|State'
  echo ""
done
```

### Krok 9 — Automatyczne uruchamianie po restarcie hosta

```bash
# Włącz autostart dla VM produkcyjnych
virsh autostart firma-database
virsh autostart firma-webserver

# Sprawdzenie
virsh dominfo firma-database | grep "Autostart"

# Wyłącz autostart
virsh autostart firma-database --disable
```

---

## 5. Tutorial B — Cockpit + cockpit-machines: zarządzanie środowiskiem przez przeglądarkę

**System hosta:** AlmaLinux 9 lub Fedora Server  
**Cel:** Instalacja i konfiguracja Cockpit z modułami, demonstracja zarządzania VM przez interfejs webowy, monitoring systemu, zarządzanie użytkownikami i storage.  
**Kontekst:** W tym scenariuszu jesteśmy administratorem, który musi zarządzać hostem KVM zdalnie — bez konieczności połączenia SSH i pamiętania komend. Cockpit to narzędzie, które stosuje się w małych i średnich firmach jako lekki, bezpieczny panel zarządzania serwerem.

---

### Krok 1 — Instalacja i uruchomienie Cockpit

```bash
# AlmaLinux / Rocky / Fedora — Cockpit jest wbudowany w repozytoria
sudo dnf install -y \
  cockpit \
  cockpit-machines \
  cockpit-podman \
  cockpit-packagekit \
  cockpit-storaged \
  cockpit-networkmanager

# Włączenie i start
sudo systemctl enable --now cockpit.socket

# Otwarcie portu w firewalld
sudo firewall-cmd --add-service=cockpit --permanent
sudo firewall-cmd --reload

# Weryfikacja
sudo systemctl status cockpit.socket
sudo ss -tlnp | grep 9090
```

Dla Ubuntu/Debian:

```bash
sudo apt update
sudo apt install -y \
  cockpit \
  cockpit-machines \
  cockpit-podman

sudo systemctl enable --now cockpit.socket
# Na Ubuntu ufw zamiast firewalld:
sudo ufw allow 9090/tcp
```

### Krok 2 — Pierwsze logowanie i zabezpieczenie

Otwórz przeglądarkę i wejdź na:
```
https://adres-ip-serwera:9090
```

Jeśli logujesz się lokalnie: `https://localhost:9090`

> **Certyfikat self-signed:** przeglądarka pokaże ostrzeżenie. Kliknij „Zaawansowane" → „Przejdź mimo to". Na potrzeby laboratorium to akceptowalne. W produkcji integrujemy z Let's Encrypt lub wewnętrznym CA.

**Zaloguj się danymi systemowego użytkownika.** Cockpit używa PAM — te same dane co SSH.

```bash
# Jeśli chcesz administrować bez podawania sudo przy każdej operacji:
# Dodaj użytkownika do grupy wheel (AlmaLinux) lub sudo (Debian)
sudo usermod -aG wheel $USER   # AlmaLinux/Fedora
# lub
sudo usermod -aG sudo $USER    # Debian/Ubuntu

# Po zalogowaniu w Cockpit kliknij "Turn on administrative access"
# i podaj hasło — uzyskujesz pełne uprawnienia na czas sesji
```

### Krok 3 — Przegląd interfejsu Cockpit

**Overview (Przegląd):**
- Wykresy CPU, pamięci, dysku i sieci w czasie rzeczywistym
- Hostname, wersja systemu, czas pracy, wersja jądra
- Szybki dostęp do aktualizacji i alertów

**Services (Usługi):**
- Lista wszystkich usług systemd
- Start/stop/restart bez wchodzenia do SSH
- Kliknij usługę → widać status, logi, ścieżkę do pliku unit
- Praktyczne: możesz tutaj zrestartować `postgresql`, `nginx`, `sshd` jednym kliknięciem

**Terminal:**
- Pełnoprawny terminal w przeglądarce
- Działa identycznie jak SSH — możesz tu wpisywać dowolne komendy
- Przydatne gdy nie masz klienta SSH lub jesteś na innym urządzeniu

**Logs (Logi):**
- Interfejs do `journald` bez potrzeby pamiętania składni `journalctl`
- Filtrowanie po: usłudze, priorytecie (Error/Warning/Info), czasie
- Wyszukiwanie pełnotekstowe
- Kliknij wpis → pełny kontekst zdarzenia

**Storage:**
- Przegląd dysków, partycji, wolumenów LVM
- Tworzenie wolumenów logicznych z GUI
- LUKS — szyfrowanie dysków (sekcja 14 projektu)
- RAID — konfiguracja macierzy programowych

**Networking:**
- Zarządzanie interfejsami przez NetworkManager
- Bonding, bridging, VLAN
- Firewall — graficzne zarządzanie regułami firewalld

### Krok 4 — Virtual Machines (cockpit-machines): zarządzanie VM przez przeglądarkę

Po zainstalowaniu `cockpit-machines` w menu pojawia się sekcja **Virtual Machines**.

**Tworzenie VM przez Cockpit:**

1. Kliknij **Create VM**
2. Wypełnij formularz:
   - Name: `firma-appserver`
   - Connection: QEMU/KVM (system)
   - Installation type: Local install media (ISO)
   - Wskaż plik ISO przez przeglądarkę plików
   - Memory: 2 GB
   - Storage: 20 GB (utwórz nowy wolumin)
   - Network: NAT (default)
3. Kliknij **Create** — maszyna startuje w oknie podglądu wewnątrz Cockpit

**Zarządzanie istniejącą VM:**

Z listy VM możesz:
- **Start / Shut down / Force off** — zarządzanie cyklem życia
- **Console** — konsolę VNC wewnątrz przeglądarki (bez virt-viewer)
- **Snapshots** — tworzenie i przywracanie snapshotów z GUI
- **Disks** — dodawanie i odłączanie dysków
- **Networks** — zmiana kart sieciowych
- **Memory / CPUs** — zmiana zasobów (na zatrzymanej VM)

### Krok 5 — Tworzenie i przywracanie snapshotu przez Cockpit

1. Wejdź w Virtual Machines → wybierz VM
2. Zakładka **Snapshots** → **Create snapshot**
3. Nazwij snapshot: `przed-aktualizacja-nginx`
4. Kliknij **Create** — snapshot gotowy w kilka sekund

Symulacja „katastrofy" i przywrócenie:

1. Wejdź do konsoli VM
2. Usuń konfigurację Nginx: `sudo rm /etc/nginx/nginx.conf`
3. Zrestartuj Nginx — błąd (brak konfiguracji)
4. W Cockpit → Snapshots → kliknij `...` przy snapshotu → **Revert**
5. VM wraca do stanu przed usunięciem konfiguracji

### Krok 6 — Monitoring i alerty

Cockpit nie ma wbudowanego systemu alertów, ale integruje się z dostępnymi mechanizmami systemu:

```bash
# Instalacja monitoringu zasobów
sudo dnf install -y sysstat

# Cockpit pokazuje metryki na żywo — ale dla historycznych danych
# integrujemy z Prometheus (projekt 9 koła)

# Prosty alert przez systemd-nspawn + mail (przykład)
cat > /etc/systemd/system/check-ram.service << 'EOF'
[Unit]
Description=Sprawdzenie RAM

[Service]
Type=oneshot
ExecStart=/bin/bash -c 'free | awk "/^Mem/{if($3/$2>0.9) exit 1}"'
EOF

cat > /etc/systemd/system/check-ram.timer << 'EOF'
[Unit]
Description=Sprawdzenie RAM co 5 minut

[Timer]
OnBootSec=5min
OnUnitActiveSec=5min

[Install]
WantedBy=timers.target
EOF

sudo systemctl enable --now check-ram.timer
```

### Krok 7 — Zarządzanie wieloma hostami z jednego Cockpit

Cockpit umożliwia dodanie wielu serwerów do jednego panelu:

1. W Cockpit → kliknij nazwę hosta w lewym górnym rogu
2. **Add new host**
3. Podaj adres IP drugiego serwera
4. Cockpit połączy się przez SSH (używa Twoich kluczy lub hasła)
5. Możesz przełączać się między hostami bez otwierania nowych zakładek

**Wymaganie:** na zdalnym hoście też musi być uruchomiony Cockpit i musi być dostępny port 9090.

```bash
# Na zdalnym hoście (AlmaLinux)
sudo systemctl enable --now cockpit.socket
sudo firewall-cmd --add-service=cockpit --permanent
sudo firewall-cmd --reload
```

---

## 6. Tutorial C — CachyOS jako stacja dewelopera z virt-manager i sieciami wirtualnymi

**System hosta:** CachyOS (lub Arch Linux)  
**Cel:** Konfiguracja stacji deweloperskiej na rolling release dystrybucji z pełnym stosem KVM, zarządzanie VM przez virt-manager, konfiguracja sieci wirtualnych dla różnych scenariuszy projektowych.  
**Kontekst:** Student pracuje na CachyOS jako głównym systemie — rolling release zapewnia zawsze aktualne narzędzia DevOps. Tworzymy tu środowisko, w którym można uruchamiać wiele projektów koła w izolowanych VM.

---

### Dlaczego CachyOS/Arch jako stacja dewelopera?

CachyOS to Arch Linux z kilkoma kluczowymi ulepszeniami dla desktopowych zastosowań:

| Cecha | Standardowy Arch | CachyOS |
|-------|-----------------|---------|
| Kernel | linux / linux-lts | linux-cachyos (BORE scheduler, THP, MGLRU, -O3) |
| Kompilator | standardowe flagi | `-O3`, `-march=native`, PGO tam gdzie możliwe |
| AUR helper | musisz wybrać i zainstalować | paru wbudowany |
| Instalator | archinstall (CLI) | GUI installer |
| Repo | Arch + AUR | Arch + AUR + własne repo CachyOS |
| Najlepiej do | serwery, zaawansowani użytkownicy | desktop, deweloperzy |

**BORE scheduler** (Burst-Oriented Response Enhancer) — zamiennik domyślnego CFS. Na desktopie oznacza niższe opóźnienia przy responsywności — terminal otwiera się od razu nawet pod dużym obciążeniem VM.

### Krok 1 — Instalacja stosu wirtualizacji na Arch/CachyOS

```bash
# Aktualizacja systemu (rolling release — rób to regularnie)
sudo pacman -Syu

# Instalacja KVM i narzędzi zarządzających
sudo pacman -S --noconfirm \
  qemu-full \
  libvirt \
  virt-manager \
  virt-viewer \
  dnsmasq \
  bridge-utils \
  iptables-nft \
  dmidecode \
  swtpm \
  edk2-ovmf

# swtpm — emulowany TPM (potrzebny do Windows 11 VM i UEFI Secure Boot)
# edk2-ovmf — firmware UEFI dla VM

# Uruchomienie libvirt
sudo systemctl enable --now libvirtd
sudo systemctl enable --now virtlogd

# Uprawnienia
sudo usermod -aG libvirt $USER
sudo usermod -aG kvm $USER
newgrp libvirt
```

```bash
# Weryfikacja instalacji
sudo virt-host-validate
virsh version --daemon
virsh list --all
```

### Krok 2 — Konfiguracja libvirt: qemu:///session vs qemu:///system

Na Arch/CachyOS ważne rozróżnienie, które często sprawia problemy:

```bash
# qemu:///system (jako root/libvirt)
# - VM widoczne dla wszystkich użytkowników
# - Pełny dostęp do sieci (NAT, bridge)
# - Używamy dla VM "serwerowych"
virsh --connect qemu:///system list --all

# qemu:///session (jako zwykły użytkownik)
# - VM prywatne dla użytkownika
# - Ograniczony networking (tylko SLIRP/user-mode)
# - Używamy dla szybkich testów
virsh --connect qemu:///session list --all

# Ustaw domyślne połączenie na system (dla adminów VM)
export LIBVIRT_DEFAULT_URI="qemu:///system"
# Lub w ~/.bashrc dla trwałego ustawienia
echo 'export LIBVIRT_DEFAULT_URI="qemu:///system"' >> ~/.bashrc
```

```bash
# W virt-manager: File → Add Connection
# URI: qemu:///system
# Zaznacz "Autoconnect"
```

### Krok 3 — Tworzenie sieci wirtualnych dla różnych scenariuszy projektowych

Na CachyOS jako stacji roboczej tworzymy kilka sieci dla różnych projektów koła:

```bash
# Sieć dla projektu 1 (wirtualizacja) — NAT z dostępem do internetu
# "default" już istnieje — to jest ta sieć

# Sieć izolowana dla projektów bezpieczeństwa (projekt 13, 16)
cat > /tmp/sec-lab.xml << 'EOF'
<network>
  <name>sec-lab</name>
  <forward mode="none"/>
  <bridge name="virbr200" stp="on" delay="0"/>
  <ip address="10.20.0.1" netmask="255.255.255.0">
    <dhcp>
      <range start="10.20.0.10" end="10.20.0.30"/>
    </dhcp>
  </ip>
</network>
EOF

sudo virsh net-define /tmp/sec-lab.xml
sudo virsh net-start sec-lab
sudo virsh net-autostart sec-lab
```

```bash
# Sieć dla projektu monitoring (projekt 9) — oddzielna, żeby nie mieszać ruchu
cat > /tmp/monitoring-net.xml << 'EOF'
<network>
  <name>monitoring</name>
  <forward mode="nat"/>
  <bridge name="virbr300" stp="on" delay="0"/>
  <ip address="10.30.0.1" netmask="255.255.255.0">
    <dhcp>
      <range start="10.30.0.10" end="10.30.0.50"/>
    </dhcp>
  </ip>
</network>
EOF

sudo virsh net-define /tmp/monitoring-net.xml
sudo virsh net-start monitoring
sudo virsh net-autostart monitoring

# Przegląd wszystkich sieci
sudo virsh net-list --all
```

### Krok 4 — Tworzenie szablonu VM (template) dla szybkiego klonowania

Celem jest stworzenie „złotego obrazu" — minimalnie skonfigurowanej VM, z której klonujemy nowe maszyny w kilka sekund.

```bash
# Tworzenie obrazu dysku dla szablonu
sudo qemu-img create -f qcow2 \
  /var/lib/libvirt/images/template-almalinux9.qcow2 \
  20G

# Instalacja przez virt-install
sudo virt-install \
  --name        template-almalinux9 \
  --memory      1024 \
  --vcpus       1 \
  --disk        /var/lib/libvirt/images/template-almalinux9.qcow2,bus=virtio \
  --os-variant  almalinux9 \
  --network     network=default,model=virtio \
  --graphics    spice,listen=127.0.0.1 \
  --video       qxl \
  --channel     spicevmc \
  --cdrom       /var/lib/libvirt/boot/AlmaLinux-9-latest-x86_64-minimal.iso \
  --noautoconsole

# Połącz się przez virt-manager i zainstaluj system minimalnie
virt-manager &
# Wybierz template-almalinux9 → Open Console
```

Po instalacji — przygotowanie szablonu:

```bash
# Wewnątrz szablonu (przez virt-manager Console)
# Minimalna konfiguracja dla wszystkich klonów

# Aktualizacja
dnf update -y

# Podstawowe narzędzia
dnf install -y \
  curl wget git vim htop net-tools \
  python3 python3-pip \
  openssh-server

# Włącz SSH
systemctl enable --now sshd

# Konfiguracja SSH — wymuś klucze, wyłącz hasło root
cat >> /etc/ssh/sshd_config << 'EOF'
PasswordAuthentication no
PermitRootLogin prohibit-password
EOF

# Dodaj klucz publiczny (zastąp własnym)
mkdir -p ~/.ssh && chmod 700 ~/.ssh
# cat twoj-klucz-publiczny >> ~/.ssh/authorized_keys
# chmod 600 ~/.ssh/authorized_keys

# Wyczyść historię i unikalne ID przed zamknięciem
# (ważne przy klonowaniu — każdy klon powinien mieć unikalne ID maszyny)
dnf clean all
rm -rf /var/log/* /tmp/* /var/tmp/*
truncate -s 0 /etc/machine-id
# NIE usuwaj /etc/machine-id — zostaw pusty plik (libvirt wypełni przy klonowaniu)

shutdown now
```

```bash
# Na hoście — snapshot szablonu (punkt startu dla klonów)
sudo virsh snapshot-create-as template-almalinux9 \
  --name "golden-image" \
  --description "Minimalny AlmaLinux 9, gotowy do klonowania"
```

### Krok 5 — Klonowanie szablonu (provisioning nowej VM w 2 minuty)

```bash
# Klonowanie szablonu do nowej VM projektu
sudo virt-clone \
  --original     template-almalinux9 \
  --name         projekt-01-vm1 \
  --file         /var/lib/libvirt/images/projekt-01-vm1.qcow2 \
  --mac          RANDOM

# Opcja z większą ilością zasobów dla konkretnego projektu
sudo virt-clone \
  --original     template-almalinux9 \
  --name         projekt-09-prometheus \
  --file         /var/lib/libvirt/images/projekt-09-prometheus.qcow2 \
  --mac          RANDOM

# Uruchomienie klonu
sudo virsh start projekt-01-vm1

# Sprawdź adres IP (chwila na DHCP)
sleep 10
sudo virsh domifaddr projekt-01-vm1

# Połączenie SSH do klonu
ssh uzytkownik@$(sudo virsh domifaddr projekt-01-vm1 | grep -oE '192\.168\.[0-9.]+')
```

### Krok 6 — virt-manager: zaawansowana konfiguracja VM

W virt-manager możesz konfigurować rzeczy, które przez CLI wymagają edycji XML:

**Dodanie drugiej karty sieciowej do VM:**
1. Otwórz VM w virt-manager → kliknij ikonę „i" (Show virtual hardware details)
2. „Add Hardware" → Network → wybierz `sec-lab`
3. Apply

**Konfiguracja shared clipboard i drag-and-drop (SPICE):**
1. Upewnij się, że VM używa SPICE jako grafiki
2. Wewnątrz VM: `dnf install -y spice-vdagent && systemctl enable --now spice-vdagentd`
3. Kopiowanie tekstu między hostem a VM będzie działać

**Podłączenie dysku USB do VM:**
1. Podłącz USB do hosta
2. virt-manager → VM → Add Hardware → USB Host Device
3. Wybierz urządzenie z listy

### Krok 7 — Skryptowanie zarządzania: przykład operacyjny

Przykład skryptu zarządzającego środowiskiem laboratoryjnym:

```bash
#!/bin/bash
# lab-manager.sh — zarządzanie VM projektu w koło
# Użycie: ./lab-manager.sh [start|stop|snapshot|status]

PROJEKT="projekt-01"
VMS=("$PROJEKT-vm1" "$PROJEKT-vm2")

case "$1" in
  start)
    echo "[*] Uruchamianie środowiska $PROJEKT..."
    for vm in "${VMS[@]}"; do
      virsh start "$vm" 2>/dev/null && echo "  ✓ $vm" || echo "  - $vm (już działa lub błąd)"
    done
    echo "[*] Oczekiwanie na adresy IP..."
    sleep 15
    for vm in "${VMS[@]}"; do
      ip=$(virsh domifaddr "$vm" 2>/dev/null | grep -oE '192\.168\.[0-9.]+' | head -1)
      echo "  $vm → $ip"
    done
    ;;

  stop)
    echo "[*] Zatrzymywanie środowiska $PROJEKT..."
    for vm in "${VMS[@]}"; do
      virsh shutdown "$vm" 2>/dev/null && echo "  ✓ $vm" || echo "  - $vm (już zatrzymana)"
    done
    ;;

  snapshot)
    SNAP_NAME="snap-$(date +%Y%m%d-%H%M)"
    echo "[*] Tworzenie snapshotów: $SNAP_NAME"
    for vm in "${VMS[@]}"; do
      virsh snapshot-create-as "$vm" "$SNAP_NAME" --atomic && \
        echo "  ✓ $vm → $SNAP_NAME" || echo "  ✗ $vm (błąd)"
    done
    ;;

  status)
    echo "[*] Status środowiska $PROJEKT:"
    for vm in "${VMS[@]}"; do
      state=$(virsh domstate "$vm" 2>/dev/null)
      echo "  $vm: $state"
    done
    ;;

  *)
    echo "Użycie: $0 [start|stop|snapshot|status]"
    exit 1
    ;;
esac
```

```bash
chmod +x lab-manager.sh
./lab-manager.sh start
./lab-manager.sh snapshot
./lab-manager.sh status
```

---

## 7. VirtualBox — kiedy i jak pomocniczo

VirtualBox jest najłatwiejszy na start, ale ma ograniczenia w kontekście profesjonalnego użycia:

**Stosuj VirtualBox gdy:**
- Jesteś na Windows lub macOS Intel i nie chcesz konfigurować Hyper-V/KVM
- Potrzebujesz szybko uruchomić VM bez konfigurowania libvirt
- Testujesz coś jednorazowo i nie zależy Ci na wydajności
- Uczysz kogoś wirtualizacji od zera — GUI jest intuicyjne

**Nie stosuj VirtualBox gdy:**
- Planujesz projekty serwerowe z wieloma VM (KVM jest znacznie wydajniejszy)
- Potrzebujesz zaawansowanego networkingu (libvirt daje więcej możliwości)
- Pracujesz na macOS Apple Silicon (nie działa poprawnie)
- Planujesz migrację do Proxmox (KVM jest bezpośrednio kompatybilny)

```bash
# Szybkie tworzenie VM przez VBoxManage (CLI) — Windows/Linux
VBoxManage createvm --name "test-vm" --ostype "Ubuntu_64" --register
VBoxManage modifyvm "test-vm" --memory 2048 --vram 16 --cpus 2
VBoxManage createhd --filename ~/VMs/test-vm.vdi --size 20480 --format VDI
VBoxManage storagectl "test-vm" --name "SATA" --add sata
VBoxManage storageattach "test-vm" --storagectl "SATA" \
  --port 0 --device 0 --type hdd --medium ~/VMs/test-vm.vdi
VBoxManage storageattach "test-vm" --storagectl "SATA" \
  --port 1 --device 0 --type dvddrive --medium /sciezka/do/ubuntu.iso
VBoxManage startvm "test-vm" --type headless
```

---

## 8. Dobre praktyki i bezpieczeństwo środowiska

### Konwencja nazewnictwa VM

Ustal spójną konwencję i trzymaj się jej przez cały projekt:

```
[projekt]-[rola]-[numer]
projekt-01-database-01
projekt-01-webserver-01
projekt-09-prometheus-01
projekt-09-grafana-01
```

### Polityka snapshotów

```
Snapshot "golden" → po przygotowaniu szablonu VM (nigdy nie dotykamy)
Snapshot "przed-[operacja]" → przed każdą ryzykowną zmianą
Snapshot "po-instalacji-[pakiet]" → punkt kontrolny po instalacji
Czyszczenie: usuwaj snapshoty starsze niż 30 dni, zachowuj "golden"
```

### Zarządzanie zasobami — nigdy nie przydzielaj więcej niż masz

```bash
# Sprawdź dostępne zasoby hosta przed tworzeniem VM
free -h        # dostępna pamięć RAM
nproc          # liczba rdzeni CPU
df -h /var/lib/libvirt/images  # wolne miejsce na dysk VM

# Zasada: suma przydzielona RAM do VM < 80% RAM hosta
# (20% zostawiamy dla systemu hosta i jego usług)
```

### Sieć — zasada minimalnego dostępu

```
VM produkcyjna   → NAT (dostęp do internetu, brak dostępu z zewnątrz)
VM bezpieczeństwo → Sieć izolowana (brak internetu, brak rutingu)
VM deweloperska  → NAT + Host-only (dostęp do internetu + SSH z hosta)
```

### Backup VM — minimum operacyjne

```bash
# Export VM do przenośnego pliku (zatrzymaj VM przed exportem)
virsh shutdown nazwa-vm
qemu-img convert -O qcow2 \
  /var/lib/libvirt/images/nazwa-vm.qcow2 \
  /backup/nazwa-vm-$(date +%Y%m%d).qcow2

# Export definicji XML (konfiguracja VM)
virsh dumpxml nazwa-vm > /backup/nazwa-vm-$(date +%Y%m%d).xml

# Import na innym hoście
virsh define /backup/nazwa-vm.xml
virsh start nazwa-vm
```

---

## 9. Co pokazać na prezentacji

Prezentacja projektu powinna trwać 5–10 minut. Dobry scenariusz:

**1. Kontekst (1 min):**
Powiedz, który scenariusz biznesowy odwzorowałeś (konsolidacja, dev/test, security lab).

**2. Architektura (1–2 min):**
Pokaż schemat — ile VM, jakie sieci, jaka rola każdej maszyny.
Możesz narysować w LibreOffice Draw, Mermaid.js lub `asciiflow.com`.

**3. Demo na żywo (5–7 min):**
- Pokaż listę VM: `virsh list --all` lub Cockpit → Virtual Machines
- Uruchom VM i zaloguj się przez SSH
- Pokaż usługę działającą wewnątrz VM (np. Nginx, PostgreSQL)
- Zrób snapshot w Cockpit lub przez virsh
- Usuń coś (np. `rm /etc/nginx/nginx.conf`) i przywróć snapshot
- Pokaż różnicę czasu między stanem przed i po — to jest sedno demonstracji

**4. Wnioski (1 min):**
Co było trudne, co zadziałało inaczej niż oczekiwałeś, co byś zrobił inaczej.

---

## 10. Materiały i dokumentacja

### Oficjalna dokumentacja

| Technologia | Link | Co tam znajdziesz |
|------------|------|-------------------|
| KVM Linux | https://www.linux-kvm.org/page/Documents | Dokumentacja jądra |
| libvirt | https://libvirt.org/docs.html | API, virsh man pages |
| virt-manager | https://virt-manager.org/ | GUI do KVM |
| Cockpit | https://cockpit-project.org/documentation.html | Oficjalna dokumentacja |
| cockpit-machines | https://github.com/cockpit-project/cockpit-machines | Moduł VM |
| QEMU | https://www.qemu.org/documentation/ | Emulacja i parametry |
| CachyOS Wiki | https://wiki.cachyos.org/ | Specyfika CachyOS |
| Arch Wiki — KVM | https://wiki.archlinux.org/title/KVM | Najlepszy praktyczny przewodnik |
| Arch Wiki — libvirt | https://wiki.archlinux.org/title/Libvirt | Konfiguracja libvirt na Arch |
| AlmaLinux Docs | https://wiki.almalinux.org/ | Dokumentacja dystrybucji |

### Materiały do nauki

| Zasób | Link | Format |
|-------|------|--------|
| Red Hat Virtualization Guide | https://access.redhat.com/documentation/en-us/red_hat_enterprise_linux/9/html/configuring_and_managing_virtualization/ | Dokumentacja |
| KillerCoda — Linux Virtualization | https://killercoda.com/ | Interaktywne ćwiczenia |
| Cockpit Blog — tutoriale | https://cockpit-project.org/blog/ | Artykuły |
| virt-install man page | `man virt-install` | Lokalny manual |
| QEMU/KVM blog (Stefan Hajnoczi) | https://stefanha.wordpress.com/ | Blog developera QEMU |

### Przydatne komendy — ściągawka

```bash
# virsh — najczęstsze operacje
virsh list --all                          # lista wszystkich VM
virsh start NAZWA                         # uruchomienie
virsh shutdown NAZWA                      # graceful shutdown
virsh destroy NAZWA                       # force off (jak wyciągnięcie kabla)
virsh reboot NAZWA                        # restart
virsh console NAZWA                       # konsola (Ctrl+] = wyjście)
virsh dominfo NAZWA                       # szczegóły VM
virsh domifaddr NAZWA                     # adresy IP VM
virsh dumpxml NAZWA                       # pełna definicja XML
virsh edit NAZWA                          # edycja konfiguracji VM
virsh snapshot-create-as NAZWA "snap1"    # snapshot
virsh snapshot-list NAZWA                 # lista snapshotów
virsh snapshot-revert NAZWA "snap1"       # revert do snapshotu
virsh snapshot-delete NAZWA "snap1"       # usunięcie snapshotu
virsh net-list --all                      # lista sieci
virsh net-start SIEĆ                      # uruchomienie sieci
virsh autostart NAZWA                     # autostart VM po restarcie hosta
virsh undefine NAZWA --remove-all-storage # usunięcie VM razem z dyskiem
```

---

*Projekt 1. Wirtualizacja firmowego środowiska roboczego — materiały koła DevOps & Virtualization Lab, WSKZ*  
*Pytania: [nauczanie@pm.me](mailto:nauczanie@pm.me) | Konsultacje: https://chmura.zarnecki.org/apps/calendar/appointment/Pk86wK62KEGr*

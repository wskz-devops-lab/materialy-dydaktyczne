# Projekt 6. Suwerenna Chmura IaaS — OpenNebula na AlmaLinux 9

**DevOps & Virtualization Lab — WSKZ**  
Prowadzący: Przemysław Żarnecki · Wersja: 1.0

---

## 1. Cel i Założenia Projektu

Współczesne organizacje i uczelnie coraz częściej stawiają na **suwerenność cyfrową**, niezależność od drogich chmur komercyjnych oraz pełną kontrolę nad własnymi danymi i środowiskiem wirtualnym.

Celem Projektu 6 jest zbudowanie **własnej chmury typu IaaS (Infrastructure as a Service)** w oparciu o europejski system **OpenNebula 6.8/6.10** oraz stabilny system **AlmaLinux 9** (100% zgodny binarnie z RHEL).

W ramach projektu uczestnik uczy się:
1. Instalować i konfigurować komponenty chmury: Front-end (`oned`, panel Sunstone Web GUI) oraz węzły obliczeniowe KVM.
2. Tworzyć mostkowane sieci wirtualne (**Virtual Networks / VNet**).
3. Przygotować wzorzec bazowy systemu (Golden Image) z pakietem kontekstualizacji **`one-context`**.
4. Wdrożyć mechanizm błyskawicznego tworzenia maszyn w oparciu o technologię **Copy-on-Write (CoW)**.
5. Zautomatyzować alokację maszyn laboratoryjnych za pomocą **OpenTofu / Terraform** oraz natywnego CLI `onetemplate instantiate --multiple`.
6. Korzystać ze skryptów zarządzania na żądanie (`zarzadzaj_labem_opennebula.sh`), automatycznej sprawdzarki zadań oraz odzyskiwania bazy w razie awarii.

---

## 2. Architektura Środowiska (Track B)

```mermaid
flowchart TD
    subgraph FrontendNode ["Węzeł Zarządzający (Front-end)"]
        OnedCore["Daemon oned (API XML-RPC :2633)"]
        SunstoneGUI["Sunstone Web GUI (:9869)"]
        DB[(Baza SQLite / MariaDB)]
    end

    subgraph ComputeNodes ["Węzły Obliczeniowe (AlmaLinux 9 + KVM)"]
        Libvirtd["Demon libvirtd"]
        Bridge["Mostek sieciowy br0"]
        VMMachine1["VM Student 01 (Linked Clone CoW)"]
        VMMachineN["VM Student N (Linked Clone CoW)"]
    end

    subgraph Storage ["Magazyny Danych (Datastores)"]
        DS_Images[("Datastore 1: default\n(Niemutowalne obrazy wzorcowe)")]
        DS_System[("Datastore 0: system\n(Różnicowe dyski instancji CoW)")]
    end

    SunstoneGUI --> OnedCore
    OnedCore --> DB
    OnedCore -->|SSH / XML-RPC| Libvirtd
    DS_Images -->|Klonowanie dowiązane| DS_System
    DS_System --> VMMachine1
    DS_System --> VMMachineN
    Bridge --> VMMachine1
    Bridge --> VMMachineN
```

---

## 3. Realizacja Krok po Kroku

### Krok 1 — Przygotowanie Hosta AlmaLinux 9
```bash
# 1. Sprawdzenie akceleracji CPU
grep -E --color 'vmx|svm' /proc/cpuinfo | head -n 1

# 2. Instalacja EPEL i narzędzi sieciowych
sudo dnf install -y epel-release
sudo dnf install -y bridge-utils qemu-img libvirt-client firewalld

# 3. Utworzenie mostka br0
sudo nmcli con add type bridge ifname br0 con-name br0
sudo nmcli con up br0
```

### Krok 2 — Instalacja OpenNebula Front-end
```bash
# Dodanie oficjalnego repozytorium OpenNebula CE
sudo tee /etc/yum.repos.d/opennebula.repo <<EOF
[opennebula]
name=OpenNebula Community Edition
baseurl=https://downloads.opennebula.io/repo/6.8/AlmaLinux/9/\$basearch
enabled=1
gpgkey=https://downloads.opennebula.io/repo/repo.key
gpgcheck=1
EOF

# Instalacja pakietów zarządczych
sudo dnf install -y opennebula opennebula-sunstone opennebula-tools opennebula-fireedge

# Uruchomienie usług
sudo systemctl enable --now opennebula opennebula-sunstone
```

Dostęp do Sunstone Web GUI: `http://<IP_SERWERA>:9869` (użytkownik: `oneadmin`).

### Krok 3 — Rejestracja Węzła Obliczeniowego KVM
Na węźle instalujemy pakiet:
```bash
sudo dnf install -y opennebula-node-kvm libvirt
sudo systemctl enable --now libvirtd
```
Na węźle Front-end dodajemy host do klastra:
```bash
su - oneadmin
onehost create node01.lab -i kvm -v kvm
onehost list
```

### Krok 4 — Budowa Samokopiującego się Szablonu VDI
Rejestrujemy oficjalny obraz chmurowy AlmaLinux 9 z atrybutem **`Persistent = NO`** (wymusza klonowanie różnicowe Copy-on-Write):

```bash
oneimage create --name "almalinux-9-golden" \
  --path "https://repo.almalinux.org/almalinux/9/cloud/x86_64/images/AlmaLinux-9-GenericCloud-latest.x86_64.qcow2" \
  --type OS --persistent NO --driver qcow2 --prefix vd --datastore default
```

Tworzymy definicję szablonu maszyn studenckich `template_vdi.one`:
```text
NAME   = "almalinux-9-vdi-template"
CPU    = "1.0"
VCPU   = "2"
MEMORY = "4096"
HYPERVISOR = "kvm"

DISK = [
  IMAGE = "almalinux-9-golden",
  DRIVER = "qcow2"
]

NIC = [
  NETWORK = "vnet-lab"
]

CONTEXT = [
  NETWORK = "YES",
  SSH_PUBLIC_KEY = "$USER[SSH_PUBLIC_KEY]",
  USERNAME = "student",
  PASSWORD = "StudentLab2026!"
]
```
Rejestrujemy szablon:
```bash
onetemplate create template_vdi.one
```

### Krok 5 — Uruchamianie na Żądanie i Oszczędzanie Zasobów
Aby maszyny laboratoryjne nie startowały automatycznie z systemem i nie obciążały laptopa, korzystamy ze skryptu sterującego:
```bash
# Sprawdzenie stanu węzłów i autostartu
./zarzadzaj_labem_opennebula.sh status

# Wyłączenie autostartu po restarcie komputera
./zarzadzaj_labem_opennebula.sh disable-autostart

# Uruchomienie węzłów przed ćwiczeniem
./zarzadzaj_labem_opennebula.sh start

# Utworzenie migawki (snapshotu) przed ryzykownymi eksperymentami
./zarzadzaj_labem_opennebula.sh snapshot przed-konfiguracja
```

### Krok 6 — Automatyczna Sprawdzarka Zadań i Odzyskiwanie Bazy
W repozytorium przygotowaliśmy dedykowane playbooki Ansible:
1. **Automatyczna ocena zadań (`08_automatyczna_ocena_zadan.yml`):**
   Sprawdza uruchomione serwisy, otwarte porty i poprawność odpowiedzi HTTP, generując podpisany skrótem SHA256 plik potwierdzenia zaliczenia.
2. **Dynamiczne zwalnianie karty GPU (`07_dynamiczne_przelaczanie_gpu.yml`):**
   Przełącza akcelerator graficzny między serwerem modeli AI a pulpitami laboratoryjnymi studentów.
3. **Przywracanie bazy onedb po awarii (`09_odzyskiwanie_bazy_onedb.yml`):**
   Odtwarza bazę z kopii zapasowej i przeprowadza automatyczną naprawę narzędziem `onedb fsck`.

---

## 4. Demonstracja i Zaliczenie Projektu

Na zaliczenie projektu student demonstruje:
1. Działający panel Sunstone GUI z zarejestrowanym i aktywnym węzłem KVM (`onehost list`).
2. Powołanie **10 instancji laboratoryjnych jednym poleceniem**:
   ```bash
   onetemplate instantiate "almalinux-9-vdi-template" --multiple 10 --name "student-"
   ```
3. Wykazanie, że wszystkie maszyny uruchomiły się w czasie poniżej 5 sekund i pobrały unikalne adresy IP z sieci VNet.
4. Zalogowanie się przez SSH lub przeglądarkę (noVNC na porcie 6080) na konto `student` na wybranej maszynie.
5. Uruchomienie automatycznej sprawdzarki zadań Ansible i wygenerowanie potwierdzenia testu.
6. Bezpowrotne zniszczenie maszyn po zakończeniu testu (`onevm terminate --hard`).

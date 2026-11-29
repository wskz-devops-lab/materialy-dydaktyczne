# Praktyczny Poradnik Technologii

## DevOps & Virtualization Lab — WSKZ

**Wersja:** 1.0 · **Data:** czerwiec 2026  
**Prowadzący:** Przemysław Żarnecki

---

> Dokument ma charakter hands-on guide — znajdziesz tu konkretne komendy, wyjaśnienia po co co robimy, i linki do dalszej nauki. Czytaj go razem z robieniem — terminal otwarty obok to minimum.

---

## Spis treści

 1. [Środowisko i wymagania wstępne](#1-%C5%9Brodowisko-i-wymagania-wst%C4%99pne)
 2. [VirtualBox — wirtualizacja dla każdego systemu](#2-virtualbox--wirtualizacja-dla-ka%C5%BCdego-systemu)
 3. [KVM/QEMU — wirtualizacja na Linuksie](#3-kvmqemu--wirtualizacja-na-linuksie)
 4. [UTM — wirtualizacja na macOS Apple Silicon](#4-utm--wirtualizacja-na-macos-apple-silicon)
 5. [Cockpit — zarządzanie serwerem przez przeglądarkę](#5-cockpit--zarz%C4%85dzanie-serwerem-przez-przegl%C4%85dark%C4%99)
 6. [Docker i Podman — instalacja i pierwsze kroki](#6-docker-i-podman--instalacja-i-pierwsze-kroki)
 7. [Podstawowe komendy kontenerowe](#7-podstawowe-komendy-kontenerowe)
 8. [Networking — sieci w kontenerach](#8-networking--sieci-w-kontenerach)
 9. [Docker vs Podman — praktyczne różnice](#9-docker-vs-podman--praktyczne-r%C3%B3%C5%BCnice)
10. [Docker Compose — aplikacje wielokontenerowe](#10-docker-compose--aplikacje-wielokontenerowe)
11. [GUI — Portainer, Podman Desktop, Cockpit+kontenery](#11-gui--portainer-podman-desktop-cockpitkontenery)
12. [Wprowadzenie do Kubernetes](#12-wprowadzenie-do-kubernetes)
13. [Zadania praktyczne](#13-zadania-praktyczne)
14. [Materiały do dalszej nauki](#14-materia%C5%82y-do-dalszej-nauki)

---

## 1. Środowisko i wymagania wstępne

### Minimalne wymagania sprzętowe

| Co                   | Minimum                         | Komfortowo                |
|----------------------|---------------------------------|---------------------------|
| RAM                  | 8 GB                            | 16 GB                     |
| Dysk (wolne miejsce) | 40 GB (SSD)                     | 80–100 GB (SSD)           |
| Procesor             | Dual-core z VT-x / AMD-V        | Quad-core                 |
| System operacyjny    | Windows 10/11, macOS 12+, Linux | Linux natywny = najlepiej |

### Krok 0: Włącz wirtualizację sprzętową w BIOS/UEFI

**Dlaczego to jest ważne?** Bez włączonej wirtualizacji sprzętowej każde narzędzie opisane w tym poradniku będzie działać wolno albo wcale — VirtualBox, QEMU, WSL2, a nawet kontenery Docker korzystają z rozszerzeń procesora.

**Jak wejść do BIOS/UEFI?**  
Podczas startu komputera wciśnij `Del`, `F2`, `F10` lub `F12` (zależy od producenta — sprawdź w dokumentacji laptopa lub płyty głównej).

**Co szukać w BIOS?**

- **Intel:** Intel VT-x, Intel Virtualization Technology, lub Virtualization Extensions
- **AMD:** AMD-V, SVM Mode, AMD Secure Virtual Machine

Zmień na **Enabled**, zapisz (`F10`) i uruchom ponownie.

**Weryfikacja po uruchomieniu systemu:**

```bash
# Linux — sprawdzenie flagy vmx (Intel) lub svm (AMD)
grep -E 'vmx|svm' /proc/cpuinfo | head -1

# Jeśli coś wyświetliło — wirtualizacja jest aktywna
# Jeśli nic — wróć do BIOS
```

Na Windows: otwórz Menedżer zadań → zakładka Wydajność → CPU → sprawdź „Wirtualizacja: Włączona".

---

## 2. VirtualBox — wirtualizacja dla każdego systemu

### Czym jest VirtualBox?

VirtualBox to darmowy (licencja GPL dla wersji bazowej) hiperwizor typu 2, czyli program działający na Twoim normalnym systemie operacyjnym, który uruchamia wewnątrz osobny system — maszynę wirtualną (VM). Dla gościa (VM) wygląda jakby miał własny komputer, a Ty możesz na nim eksperymentować bez ryzyka dla głównego systemu.

**Kiedy używać VirtualBox?**

- Windows i macOS (Intel) — do uruchamiania Linuksa
- Linux jako alternatywa dla QEMU, gdy chcesz graficzne GUI konfiguracji
- Na początku nauki — prosty interfejs, dużo poradników online

**Oficjalna strona:** https://www.virtualbox.org  
**Dokumentacja:** https://www.virtualbox.org/manual/

### Instalacja

**Windows:**

1. Pobierz instalator `.exe` z https://www.virtualbox.org/wiki/Downloads
2. Uruchom i kliknij Next → Next → Install
3. Windows może poprosić o restart — zgódź się
4. Po instalacji zainstaluj też **VirtualBox Extension Pack** (ta sama strona pobierania) — dodaje wsparcie USB 2.0/3.0 i wiele innych

**macOS (tylko Intel — na Apple Silicon użyj UTM, patrz sekcja 4):**

**Osoby używające Maców - radzę zapoznać się z systemem repozytoriów - porządkują. Jak się ma Intela - virtual box ok. Na SIlicon (M) niby jest - ale jakoś…**

```bash
# Przez Homebrew
brew install --cask virtualbox
brew install --cask virtualbox-extension-pack
```

Lub pobierz `.dmg` ręcznie ze strony.

**Linux (Ubuntu/Debian):**

```bash
# Dodaj oficjalne repozytorium Oracle
echo "deb [arch=amd64 signed-by=/usr/share/keyrings/oracle-virtualbox-2016.gpg] \
https://download.virtualbox.org/virtualbox/debian $(lsb_release -cs) contrib" \
| sudo tee /etc/apt/sources.list.d/virtualbox.list

# Dodaj klucz GPG
wget -O- https://www.virtualbox.org/download/oracle_vbox_2016.asc \
| sudo gpg --yes --output /usr/share/keyrings/oracle-virtualbox-2016.gpg --dearmor

sudo apt update
sudo apt install -y virtualbox-7.0

# Dodaj siebie do grupy vboxusers
sudo usermod -aG vboxusers $USER
# Wyloguj się i zaloguj ponownie
```

**Linux (Fedora/AlmaLinux):**

```bash
# Dodaj repozytorium
sudo dnf config-manager --add-repo \
https://download.virtualbox.org/virtualbox/rpm/fedora/virtualbox.repo

sudo dnf install -y VirtualBox-7.0

sudo usermod -aG vboxusers $USER
# Wyloguj się i zaloguj ponownie
```

### Tworzenie pierwszej maszyny wirtualnej (krok po kroku)

Przed startem — pobierz ISO wybranej dystrybucji, np.:

- Ubuntu Server 24.04 LTS: https://ubuntu.com/download/server
- AlmaLinux 9: https://almalinux.org/get-almalinux/
- Fedora Server: https://fedoraproject.org/server/

**W interfejsie graficznym VirtualBox:**

1. Kliknij **Nowa**
2. Wypełnij nazwę (np. `ubuntu-server-01`), wybierz typ `Linux`, wersję `Ubuntu (64-bit)`
3. RAM: minimum **2048 MB** (2 GB), zalecane 4 GB
4. Dysk wirtualny: **Utwórz nowy** → VDI → Dynamicznie przydzielany → **20 GB** (minimum)
5. Przed pierwszym uruchomieniem: Ustawienia → Pamięć → Napęd optyczny → wskaż plik `.iso`
6. Uruchom maszynę → przejdź przez instalator

**Przez wiersz poleceń (VBoxManage):**

```bash
# Utwórz VM
VBoxManage createvm --name "ubuntu-lab" --ostype Ubuntu_64 --register

# Ustaw RAM
VBoxManage modifyvm "ubuntu-lab" --memory 2048 --vram 16

# Utwórz dysk wirtualny 20 GB
VBoxManage createhd --filename ~/VirtualBox\ VMs/ubuntu-lab/ubuntu-lab.vdi \
  --size 20480

# Podłącz dysk
VBoxManage storagectl "ubuntu-lab" --name "SATA" --add sata
VBoxManage storageattach "ubuntu-lab" --storagectl "SATA" \
  --port 0 --device 0 --type hdd \
  --medium ~/VirtualBox\ VMs/ubuntu-lab/ubuntu-lab.vdi

# Podłącz ISO
VBoxManage storageattach "ubuntu-lab" --storagectl "SATA" \
  --port 1 --device 0 --type dvddrive \
  --medium /sciezka/do/ubuntu.iso

# Uruchom
VBoxManage startvm "ubuntu-lab"
```

### Sieci w VirtualBox

VirtualBox oferuje kilka trybów sieciowych — dobór trybu ma duże znaczenie praktyczne:

| Tryb           | Co to znaczy                                                           | Kiedy użyć                                         |
|----------------|------------------------------------------------------------------------|----------------------------------------------------|
| NAT (domyślny) | VM ma dostęp do internetu przez host, ale nie jest widoczna z zewnątrz | Gdy potrzebujesz tylko internetu z VM              |
| Bridged        | VM dostaje własny adres IP z routera, jakby był osobnym komputerem     | Gdy chcesz, żeby VM była widoczna w sieci lokalnej |
| Host-only      | VM widoczna tylko dla hosta, bez dostępu do internetu                  | Sieci testowe między VM a hostem                   |
| Internal       | VM-y widzą tylko siebie, nic poza tym                                  | Odizolowane laboratoria                            |

**Najczęstszy setup dla labów:** 2 karty sieciowe — jedna NAT (do internetu), druga Host-only (do komunikacji między VM a hostem).

```bash
# Ustawienie dwóch kart przez VBoxManage
VBoxManage modifyvm "ubuntu-lab" --nic1 nat --nic2 hostonly --hostonlyadapter2 vboxnet0
```

### Snapshoty — cofanie czasu

Snapshot to zapis stanu maszyny w danym momencie. Możesz do niego wrócić w razie „katastrofy". Rób snapshoty przed każdym ryzykownym eksperymentem.

```bash
# Zrób snapshot (GUI: Maszyna → Zrób snapshot)
VBoxManage snapshot "ubuntu-lab" take "przed-eksperymentem" --description "Czysty stan"

# Lista snapshotów
VBoxManage snapshot "ubuntu-lab" list

# Przywróć snapshot
VBoxManage snapshot "ubuntu-lab" restore "przed-eksperymentem"
```

### VirtualBox Guest Additions

Guest Additions to sterowniki instalowane wewnątrz VM — dają wspólny schowek, skalowanie okna, współdzielone foldery i lepszą wydajność grafiki.

```bash
# Wewnątrz VM (Ubuntu/Debian)
sudo apt update && sudo apt install -y build-essential dkms linux-headers-$(uname -r)

# Zamontuj ISO Guest Additions z menu VirtualBox: Urządzenia → Wstaw obraz...
# Następnie w VM:
sudo mount /dev/cdrom /mnt
sudo /mnt/VBoxLinuxAdditions.run
sudo reboot
```

**Materiały:**

- Oficjalny podręcznik VirtualBox: https://www.virtualbox.org/manual/
- Forum VirtualBox: https://forums.virtualbox.org/

---

## 3. KVM/QEMU — wirtualizacja na Linuksie

### Czym jest KVM/QEMU?

**KVM** (Kernel-based Virtual Machine) to moduł jądra Linuksa, który przekształca go w hiperwizor typu 1 — korzysta bezpośrednio z rozszerzeń wirtualizacji procesora (VT-x / AMD-V). Wynik: wydajność maszyn wirtualnych jest bardzo bliska native, często nieodczuwalna.

**QEMU** (Quick EMUlator) to emulator sprzętu, który może pracować z KVM jako akceleratorem. Samodzielnie QEMU może emulować różne architektury (np. ARM na x86), ale z KVM działa tylko natywna architektura — za to bardzo szybko.

**virt-manager** to graficzny interfejs dla KVM/QEMU — odpowiednik graficznego GUI VirtualBox.  
**libvirt** to API i daemon zarządzający maszynami wirtualnymi, na którym opiera się virt-manager.

**Kiedy używać KVM/QEMU zamiast VirtualBox?**

- Masz Linuksa jako główny system
- Zależy Ci na maksymalnej wydajności VM
- Chcesz w przyszłości pracować z Proxmox VE (używa KVM)
- Planujesz projekty serwerowe — Cockpit, Ansible, itp.

**Oficjalna strona:** https://www.linux-kvm.org  
**Dokumentacja libvirt:** https://libvirt.org/docs.html

### Instalacja

**Ubuntu / Debian:**

```bash
# Sprawdź, czy CPU obsługuje KVM
egrep -c '(vmx|svm)' /proc/cpuinfo
# Liczba > 0 = OK

# Instalacja pakietów
sudo apt update
sudo apt install -y \
  qemu-kvm \
  libvirt-daemon-system \
  libvirt-clients \
  bridge-utils \
  virt-manager \
  virtinst

# Dodaj użytkownika do grup
sudo usermod -aG libvirt $USER
sudo usermod -aG kvm $USER

# Uruchom i włącz usługę
sudo systemctl enable --now libvirtd

# Wyloguj się i zaloguj — lub:
newgrp libvirt
```

**Fedora / AlmaLinux / Rocky:**

```bash
sudo dnf update -y
sudo dnf install -y \
  @virtualization \
  virt-manager \
  libvirt \
  libvirt-python \
  qemu-kvm

# Włącz i uruchom libvirt
sudo systemctl enable --now libvirtd

# Dodaj do grup
sudo usermod -aG libvirt $USER
sudo usermod -aG kvm $USER
```

**Weryfikacja:**

```bash
# Sprawdź, czy KVM jest aktywne
sudo kvm-ok        # Ubuntu
# lub
sudo virt-host-validate  # wszystkie dystrybucje

# Sprawdź status libvirt
sudo systemctl status libvirtd

# Lista domen (VM)
virsh list --all
```

### Tworzenie VM przez virt-manager (GUI)

1. Otwórz `virt-manager` z terminala lub menu
2. Kliknij ikonę nowej VM (lub Plik → Nowa maszyna wirtualna)
3. Wybierz **Lokalne medium instalacyjne (ISO)**
4. Wskaż plik ISO
5. Ustaw RAM i CPU
6. Utwórz dysk (lub wskaż istniejący)
7. Sprawdź ustawienia sieci (domyślnie NAT — wystarczy na start)
8. Kliknij Zakończ — instalacja startuje

### Tworzenie VM przez wiersz poleceń (virt-install)

```bash
# Tworzenie VM z Ubuntu Server
sudo virt-install \
  --name ubuntu-lab \
  --ram 2048 \
  --vcpus 2 \
  --disk path=/var/lib/libvirt/images/ubuntu-lab.qcow2,size=20 \
  --os-variant ubuntu22.04 \
  --network network=default \
  --graphics none \
  --console pty,target_type=serial \
  --location /sciezka/do/ubuntu-server.iso \
  --extra-args 'console=ttyS0,115200n8 serial'

# Tworzenie VM z AlmaLinux
sudo virt-install \
  --name alma-lab \
  --ram 2048 \
  --vcpus 2 \
  --disk path=/var/lib/libvirt/images/alma-lab.qcow2,size=20 \
  --os-variant almalinux9 \
  --network network=default \
  --graphics vnc \
  --cdrom /sciezka/do/AlmaLinux-9.iso
```

### Zarządzanie VM przez virsh

`virsh` to narzędzie CLI do zarządzania maszynami wirtualnymi przez libvirt:

```bash
# Lista wszystkich VM
virsh list --all

# Uruchom VM
virsh start ubuntu-lab

# Zatrzymaj (graceful shutdown)
virsh shutdown ubuntu-lab

# Wymuś wyłączenie (jak wyciągnięcie kabla)
virsh destroy ubuntu-lab

# Wznów z pauzy
virsh resume ubuntu-lab

# Informacje o VM
virsh dominfo ubuntu-lab

# Konsola (Ctrl+] aby wyjść)
virsh console ubuntu-lab

# Usuń VM (bez usuwania dysku)
virsh undefine ubuntu-lab

# Usuń VM razem z dyskiem
virsh undefine ubuntu-lab --remove-all-storage
```

### Snapshoty w KVM

```bash
# Utwórz snapshot
virsh snapshot-create-as ubuntu-lab \
  --name "czysty-stan" \
  --description "Przed instalacją Docker"

# Lista snapshotów
virsh snapshot-list ubuntu-lab

# Przywróć snapshot
virsh snapshot-revert ubuntu-lab --snapshotname "czysty-stan"

# Usuń snapshot
virsh snapshot-delete ubuntu-lab --snapshotname "czysty-stan"
```

### Sieci w KVM/libvirt

```bash
# Lista sieci
virsh net-list --all

# Szczegóły sieci default (NAT)
virsh net-dumpxml default

# Utwórz odizolowaną sieć testową
cat > /tmp/lab-network.xml << 'EOF'
<network>
  <name>lab-isolated</name>
  <bridge name="virbr1"/>
  <ip address="192.168.100.1" netmask="255.255.255.0">
    <dhcp>
      <range start="192.168.100.10" end="192.168.100.50"/>
    </dhcp>
  </ip>
</network>
EOF

virsh net-define /tmp/lab-network.xml
virsh net-start lab-isolated
virsh net-autostart lab-isolated
```

### Emulacja innych architektur z QEMU

QEMU bez KVM może emulować inne architektury — przydatne do testowania obrazów ARM:

```bash
# Instalacja QEMU z obsługą ARM
sudo apt install -y qemu-system-arm qemu-efi-aarch64

# Emulacja Raspberry Pi (ARM64) — przykład
qemu-system-aarch64 \
  -machine virt \
  -cpu cortex-a57 \
  -m 1024 \
  -bios /usr/share/qemu-efi-aarch64/QEMU_EFI.fd \
  -drive if=none,file=arm-image.img,id=hd0 \
  -device virtio-blk-device,drive=hd0 \
  -nographic
```

**Materiały:**

- KVM dokumentacja: https://www.linux-kvm.org/page/Documents
- libvirt wiki: https://wiki.libvirt.org/
- Arch Wiki KVM (świetny zasób, działa dla wszystkich): https://wiki.archlinux.org/title/KVM
- virt-manager.org: https://virt-manager.org/

---

## 4. UTM — wirtualizacja na macOS Apple Silicon

### Czym jest UTM?

UTM to darmowa (open-source) aplikacja dla macOS zbudowana na QEMU. Na Macach z procesorami Apple Silicon (M1/M2/M3/M4) UTM jest **jedynym sensownym bezpłatnym rozwiązaniem** — VirtualBox na tych maszynach nie działa (lub działa źle). UTM obsługuje zarówno wirtualizację natywną ARM (szybką) jak i emulację x86 (wolniejszą, ale możliwą).

> **Uwaga dla właścicieli Maców Intel:** VirtualBox działa dobrze. UTM też możesz zainstalować, ale nie daje dużej przewagi.

**Oficjalna strona:** https://getutm.app  
**Repozytorium:** https://github.com/utmapp/UTM  
**Dokumentacja:** https://docs.getutm.app/

### Instalacja UTM

**Metoda 1 — bezpośrednio ze strony (zalecana, bezpłatna):**

1. Wejdź na https://github.com/utmapp/UTM/releases/latest
2. Pobierz plik `UTM.dmg`
3. Otwórz, przeciągnij UTM do Applications

**Metoda 2 — przez Homebrew:**

```bash
brew install --cask utm
```

**Metoda 3 — App Store (płatna, ale automatyczne aktualizacje):**  
Wersja w App Store kosztuje kilka dolarów — wspiera rozwój projektu.

### Tworzenie VM z Linux ARM64 (Apple Silicon)

Na Apple Silicon uruchamiaj dystrybucje ARM64 — działają natywnie, z pełną prędkością.

**Zalecane obrazy ARM64:**

- Ubuntu Server 24.04 LTS (ARM): https://ubuntu.com/download/server/arm
- Debian ARM64: https://www.debian.org/devel/debian-ports/
- Fedora Server ARM: https://fedoraproject.org/server/download/

**Krok po kroku w UTM:**

 1. Otwórz UTM → kliknij **+** (nowa maszyna)
 2. Wybierz **Wirtualizuj** (nie Emuluj — to dla ARM64 na ARM64 = szybko)
 3. Wybierz **Linux**
 4. W polu „Boot ISO Image" wskaż pobrany plik `.iso`
 5. RAM: minimum 2048 MB, zalecane 4096 MB
 6. CPU Cores: 2–4
 7. Dysk: 20 GB minimum
 8. Pomiń konfigurację shared directory (możesz dodać później)
 9. Nadaj nazwę maszynie → **Zapisz**
10. Uruchom → zainstaluj system jak normalnie

### Emulacja x86 na Apple Silicon

Czasem potrzebujesz uruchomić x86 (np. obraz AlmaLinux x86_64). UTM przez emulację QEMU to umożliwia, ale będzie wyraźnie wolniejsze:

1. Nowa maszyna → **Emuluj** (nie Wirtualizuj)
2. Wybierz architekturę `x86_64`
3. Reszta podobnie, ale daj więcej RAM (emulacja jest zasobożerna)

### Zarządzanie VM w UTM

UTM ma wygodny interfejs graficzny:

- **Podgląd:** kliknij maszynę → otwiera się okno konsoli/ekranu
- **Snapshot:** Maszyna → Zapisz snapshot (dostępne gdy VM jest zatrzymana)
- **Udostępnianie folderów:** Ustawienia VM → Sharing → Shared Directory
- **Import/Eksport:** obsługuje format `.utm` — możesz przenosić maszyny między Makami

### Networking w UTM

UTM oferuje podobne opcje jak inne rozwiązania:

| Tryb                 | Opis                                    |
|----------------------|-----------------------------------------|
| Shared Network (NAT) | VM ma internet przez hosta, domyślny    |
| Bridged              | VM w sieci lokalnej jak osobny komputer |
| Host Only            | Tylko komunikacja VM ↔ host             |
| None                 | Brak sieci                              |

**Dostęp SSH do VM z hosta:**

```bash
# W ustawieniach VM dodaj przekierowanie portów:
# Host: 2222 → Guest: 22
# Potem z terminala Mac:
ssh -p 2222 uzytkownik@localhost
```

### Tipsy dla użytkowników UTM

```bash
# Po instalacji Ubuntu/Debian ARM — aktualizacja
sudo apt update && sudo apt upgrade -y

# Zainstaluj narzędzia sieciowe (często brakuje)
sudo apt install -y net-tools curl wget htop

# Sprawdź architekturę (powinno być aarch64)
uname -m

# Sprawdź, że to wirtualizacja, nie emulacja
cat /sys/hypervisor/type 2>/dev/null || echo "sprawdz UTM settings"
```

**Materiały:**

- UTM Docs: https://docs.getutm.app/
- UTM wiki: https://github.com/utmapp/UTM/wiki
- Poradnik UTM + Ubuntu (oficjalny): https://docs.getutm.app/guides/ubuntu/

---

## 5. Cockpit — zarządzanie serwerem przez przeglądarkę

### Czym jest Cockpit?

Cockpit to webowy panel administracyjny do zarządzania serwerem Linux. Zamiast zapamiętywać dziesiątki komend, otwierasz przeglądarkę i zarządzasz systemem przez interfejs graficzny: widzisz zużycie zasobów w czasie rzeczywistym, restartujesz usługi, zarządzasz użytkownikami, przeglądasz logi systemowe.

**Cockpit to nie zamiennik terminala — to uzupełnienie.** Gdy nauczysz się co robi dana komenda, Cockpit pozwala to zrobić szybciej. Ale terminal i tak musisz znać.

**Cockpit jest preinstalowany lub dostępny domyślnie w:**

- RHEL / AlmaLinux / Rocky Linux / Fedora
- CentOS Stream

**Dodatkowa instalacja wymagana w:**

- Ubuntu / Debian

**Oficjalna strona:** https://cockpit-project.org  
**Dokumentacja:** https://cockpit-project.org/documentation.html

### Instalacja

**Ubuntu / Debian:**

```bash
# Instalacja
sudo apt update
sudo apt install -y cockpit

# Uruchom i włącz
sudo systemctl enable --now cockpit.socket

# Sprawdź status
sudo systemctl status cockpit.socket
```

**Fedora:**

```bash
sudo dnf install -y cockpit
sudo systemctl enable --now cockpit.socket
sudo firewall-cmd --add-service=cockpit --permanent
sudo firewall-cmd --reload
```

**AlmaLinux / Rocky Linux:**

```bash
# Cockpit jest wbudowany — wystarczy włączyć
sudo systemctl enable --now cockpit.socket
sudo firewall-cmd --add-service=cockpit --permanent
sudo firewall-cmd --reload
```

### Dostęp do Cockpit

Po uruchomieniu usługi otwórz przeglądarkę:

```
https://adres-ip-serwera:9090
```

Jeśli logujesz się lokalnie (z tej samej maszyny):

```
https://localhost:9090
```

Zaloguj się danymi systemowego użytkownika (tego samego co używasz w terminalu).

> **Uwaga:** Cockpit domyślnie używa certyfikatu self-signed — przeglądarka pokaże ostrzeżenie. Na potrzeby laba kliknij „Zaawansowane" → „Przejdź mimo to". W produkcji dajemy prawdziwy certyfikat TLS.

### Co możesz robić z Cockpit?

#### Monitoring systemu

- Wykresy CPU, RAM, dysku i sieci w czasie rzeczywistym
- Informacje o systemie: wersja jądra, hostname, dystrybucja

#### Zarządzanie usługami

```
Cockpit → Services
```

Możesz tu startować, stopować, restartować i włączać/wyłączać systemd units — bez `systemctl`.

#### Zarządzanie storage

```
Cockpit → Storage
```

- Przegląd dysków i partycji
- Tworzenie wolumenów LVM
- Szyfrowanie LUKS (bez konieczności znajomości komend)
- Zarządzanie macierzami RAID

#### Zarządzanie użytkownikami

```
Cockpit → Accounts
```

- Dodawanie i usuwanie użytkowników
- Zmiana haseł
- Dodawanie kluczy SSH

#### Terminal w przeglądarce

```
Cockpit → Terminal
```

Masz pełnoprawny terminal w przeglądarce — przydatne, gdy nie masz klienta SSH pod ręką.

#### Logi systemowe

```
Cockpit → Logs
```

Przeglądasz journald bez `journalctl -xe`. Możesz filtrować po jednostce, priorytecie, czasie.

### Rozszerzenia Cockpit

Cockpit ma modułową architekturę — możesz doinstalować dodatki:

**Zarządzanie maszynami wirtualnymi (KVM):**

```bash
# Ubuntu/Debian
sudo apt install -y cockpit-machines

# Fedora/AlmaLinux
sudo dnf install -y cockpit-machines
```

Po instalacji w Cockpit pojawi się sekcja „Virtual Machines" — możesz tworzyć i zarządzać VM przez przeglądarkę!

**Zarządzanie kontenerami Podman:**

```bash
# Ubuntu/Debian
sudo apt install -y cockpit-podman

# Fedora/AlmaLinux
sudo dnf install -y cockpit-podman
```

Umożliwia uruchamianie i zarządzanie kontenerami Podman z poziomu Cockpit.

**Zarządzanie pakietami (PackageKit):**

```bash
# Ubuntu/Debian
sudo apt install -y cockpit-packagekit

# Fedora/AlmaLinux  
sudo dnf install -y cockpit-packagekit
```

### Cockpit + maszyny wirtualne — praktyczny przykład

```bash
# 1. Zainstaluj Cockpit i moduł maszyn wirtualnych
sudo apt install -y cockpit cockpit-machines

# 2. Upewnij się, że libvirt działa
sudo systemctl enable --now libvirtd

# 3. Włącz Cockpit
sudo systemctl enable --now cockpit.socket

# 4. Otwórz przeglądarkę: https://localhost:9090
# Zaloguj się → Virtual Machines → Create VM
```

### Zabezpieczenie Cockpit

Jeśli wystawiasz Cockpit na sieć lokalną — kilka dobrych praktyk:

```bash
# Zmień port (opcjonalnie) — edytuj /etc/systemd/system/cockpit.socket
# Lub użyj override:
sudo systemctl edit cockpit.socket
# Dodaj:
# [Socket]
# ListenStream=
# ListenStream=9443

# Wymuś uwierzytelnianie dwuetapowe (z PAM — zaawansowane)
# lub odblokuj tylko po sieci VPN

# Sprawdź, kto jest zalogowany
sudo journalctl -u cockpit -n 50
```

**Materiały:**

- Oficjalna dokumentacja: https://cockpit-project.org/documentation.html
- Cockpit blog (tutoriale): https://cockpit-project.org/blog/
- Moduły Cockpit: https://cockpit-project.org/applications

---

## 6. Docker i Podman — instalacja i pierwsze kroki

### Różnica jednym zdaniem

**Docker** = najpopularniejszy runtime kontenerowy, wymaga demona działającego w tle (na Linuksie), firma Docker Inc.  
**Podman** = alternatywa od Red Hat, działa bez demona, domyślnie rootless (nie potrzebujesz sudo), komendy niemal identyczne z Dockerem.

W praktyce: na Fedora/AlmaLinux/RHEL naturalny wybór to Podman. Na Ubuntu/Debian można używać obu. Komendy `podman run` i `docker run` działają tak samo — to ważne.

### Instalacja — Ubuntu / Debian (rodzina APT)

**Docker Engine:**

```bash
# Aktualizacja pakietów
sudo apt update && sudo apt upgrade -y

# Instalacja zależności
sudo apt install -y apt-transport-https ca-certificates curl software-properties-common

# Dodanie klucza Docker
curl -fsSL https://download.docker.com/linux/ubuntu/gpg \
  | sudo gpg --dearmor -o /usr/share/keyrings/docker-archive-keyring.gpg

# Dodanie repozytorium
echo "deb [arch=amd64 signed-by=/usr/share/keyrings/docker-archive-keyring.gpg] \
https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable" \
  | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null

# Instalacja Docker
sudo apt update
sudo apt install -y docker-ce docker-ce-cli containerd.io docker-compose-plugin

# Dodaj użytkownika do grupy docker
sudo usermod -aG docker $USER
# WAŻNE: wyloguj się i zaloguj ponownie!
```

**Podman (Ubuntu/Debian):**

```bash
sudo apt update
sudo apt install -y podman podman-compose

# Sprawdzenie
podman --version
podman ps  # nie wymaga sudo
```

### Instalacja — Fedora / AlmaLinux (rodzina DNF)

**Docker (możliwy, ale niezalecany na tej rodzinie):**

```bash
sudo dnf install -y docker docker-compose
sudo systemctl start docker && sudo systemctl enable docker
sudo usermod -aG docker $USER
```

**Podman (zalecany dla RHEL/Fedora):**

```bash
sudo dnf update -y
sudo dnf install -y podman podman-compose podman-docker

# podman-docker tworzy alias: komenda "docker" wywołuje podman
podman --version
podman ps  # rootless, bez sudo
```

### Weryfikacja instalacji

```bash
# Test Docker
docker --version
docker run hello-world

# Test Podman
podman --version
podman run hello-world

# Oba powinny wyświetlić wiadomość powitalną
```

---

## 7. Podstawowe komendy kontenerowe

Komendy Docker i Podman są praktycznie identyczne — przykłady poniżej działają z oboma (zamień `podman` na `docker` jeśli używasz Dockera).

### Uruchamianie kontenerów

```bash
# Uruchom Nginx w tle
podman run -d --name moj-nginx -p 8080:80 nginx

# -d = daemon (w tle)
# --name = nazwa kontenera
# -p 8080:80 = port hosta:port kontenera

# Sprawdź działające kontenery
podman ps

# Sprawdź wszystkie (też zatrzymane)
podman ps -a

# Logi kontenera
podman logs moj-nginx

# Wejdź do kontenera (interaktywna powłoka)
podman exec -it moj-nginx bash

# Zatrzymaj
podman stop moj-nginx

# Uruchom ponownie
podman start moj-nginx

# Usuń (musi być zatrzymany)
podman rm moj-nginx

# Zatrzymaj i usuń w jednym
podman rm -f moj-nginx
```

### Zarządzanie obrazami

```bash
# Pobierz obraz
podman pull ubuntu:22.04

# Lista lokalnych obrazów
podman images

# Usuń obraz
podman rmi ubuntu:22.04

# Szukaj obrazu w Docker Hub
podman search nginx

# Szczegóły obrazu
podman inspect nginx
```

### Budowanie własnych obrazów

Utwórz plik `Dockerfile`:

```dockerfile
# Przykład: prosta aplikacja Python
FROM ubuntu:22.04

# Instalacja zależności
RUN apt update && apt install -y python3 python3-pip && rm -rf /var/lib/apt/lists/*

# Katalog roboczy
WORKDIR /app

# Kopiuj pliki
COPY . .

# Instalacja pakietów Python
RUN pip3 install -r requirements.txt 2>/dev/null || echo "Brak requirements.txt"

# Port aplikacji
EXPOSE 5000

# Komenda startowa
CMD ["python3", "-m", "http.server", "5000"]
```

```bash
# Zbuduj obraz
podman build -t moja-app:1.0 .

# Sprawdź
podman images | grep moja-app

# Uruchom
podman run -d --name app-instancja -p 9000:5000 moja-app:1.0

# Test
curl http://localhost:9000
```

### Wolumeny — trwałe przechowywanie danych

Dane w kontenerze znikają po jego usunięciu. Wolumeny rozwiązują ten problem:

```bash
# Utwórz named volume
podman volume create moje-dane

# Uruchom kontener z wolumenem
podman run -d \
  --name db \
  -v moje-dane:/var/lib/postgresql/data \
  -e POSTGRES_PASSWORD=tajnehaslo \
  postgres:15

# Lista wolumenów
podman volume ls

# Szczegóły wolumenu (gdzie są pliki na hoście)
podman volume inspect moje-dane

# Bind mount — montowanie katalogu z hosta
podman run -d \
  --name nginx-z-configiem \
  -v /sciezka/na/hoscie:/usr/share/nginx/html:ro \
  -p 8080:80 \
  nginx
# :ro = read-only (zalecane gdy kontener nie musi pisać)
```

---

## 8. Networking — sieci w kontenerach

### Problem: kontener dostępny tylko na localhost

Domyślnie kontenery są dostępne tylko z `localhost`. Poniżej trzy sposoby na dostęp z sieci.

**Rozwiązanie 1: Bindowanie na 0.0.0.0**

```bash
# Dostępny ze wszystkich interfejsów
podman run -d --name nginx-siec -p 0.0.0.0:8080:80 nginx

# Sprawdź swoje IP
ip addr show   # Linux
# Szukaj "inet 192.168.x.x" przy eth0 lub wlan0

curl http://192.168.1.X:8080  # z innego komputera w sieci
```

**Rozwiązanie 2: Custom bridge network**

```bash
# Utwórz sieć
podman network create moja-siec

# Uruchom kontenery w tej sieci
podman run -d --name app --network moja-siec -p 8080:80 nginx
podman run -d --name db  --network moja-siec -e POSTGRES_PASSWORD=pass postgres:15

# Kontenery w tej samej sieci widzą się po nazwie!
podman exec app curl http://db:5432  # komunikacja przez nazwę "db"

# Przegląd sieci
podman network ls
podman network inspect moja-siec
```

**Rozwiązanie 3: Host network (uwaga — brak izolacji!)**

```bash
podman run -d --name nginx-host --network host nginx
# Teraz port 80 na hoście = port 80 kontenera
# Używaj tylko gdy naprawdę musisz — brak izolacji sieciowej!
```

### Praktyczne ćwiczenie: dwa kontenery, jedna sieć

```bash
# Sieć
podman network create lab-siec

# Serwer webowy
podman run -d --name www --network lab-siec -p 8080:80 nginx

# Mały Linux do testów
podman run -d --name tester --network lab-siec alpine:latest sleep 3600

# Test połączenia między kontenerami
podman exec tester ping -c 3 www
podman exec tester wget -O - http://www:80 2>/dev/null | head -5

# Sprzątanie
podman rm -f www tester
podman network rm lab-siec
```

---

## 9. Docker vs Podman — praktyczne różnice

| Aspekt             | Docker                     | Podman                                    |
|--------------------|----------------------------|-------------------------------------------|
| Komendy            | `docker run`, `docker ps`  | `podman run`, `podman ps` (identyczne)    |
| Demon              | Demon zawsze działa w tle  | Brak demona — kontenery to procesy        |
| Uprawnienia        | Wymaga grupy `docker`      | Rootless — bez sudo, bez ryzyka           |
| Compose            | `docker compose ...`       | `podman-compose ...` lub `podman compose` |
| Systemd integracja | Zewnętrzne narzędzia       | Wbudowane `podman generate systemd`       |
| Domyślny na RHEL   | Nie                        | Tak                                       |
| Socket             | `/var/run/docker.sock`     | `/run/podman/podman.sock`                 |
| Bezpieczeństwo     | Grupa docker = dostęp root | Rootless — znacznie bezpieczniejsze       |

### Test — czy naprawdę to samo?

```bash
# Docker
docker run -d --name d-nginx -p 8000:80 nginx

# Podman
podman run -d --name p-nginx -p 8001:80 nginx

# Oba działają jednocześnie
curl http://localhost:8000  # Docker
curl http://localhost:8001  # Podman

# Każdy zarządza swoimi kontenerami niezależnie
docker ps
podman ps
```

### Podman bez demona — systemd jako supervisor

Podman może generować pliki systemd, żeby kontenery startowały automatycznie:

```bash
# Uruchom kontener
podman run -d --name moj-nginx -p 8080:80 nginx

# Wygeneruj plik systemd
podman generate systemd --name moj-nginx --files --new

# Zainstaluj jako usługę (user service)
mkdir -p ~/.config/systemd/user/
cp container-moj-nginx.service ~/.config/systemd/user/
systemctl --user daemon-reload
systemctl --user enable --now container-moj-nginx.service

# Sprawdzenie
systemctl --user status container-moj-nginx.service
```

---

## 10. Docker Compose — aplikacje wielokontenerowe

### Czym jest Docker Compose?

Plik `docker-compose.yml` (lub `compose.yml`) opisuje całą architekturę aplikacji: jakie kontenery, jak połączone, co przechowują, jak restartowane. Zamiast uruchamiać wiele komend — piszesz jeden plik i wydajesz jedną komendę.

### Przykład 1: WordPress + MySQL

Utwórz katalog projektu i plik `docker-compose.yml`:

```yaml
version: '3.8'

services:
  mysql:
    image: mysql:8.0
    container_name: wp-mysql
    environment:
      MYSQL_ROOT_PASSWORD: root123
      MYSQL_DATABASE: wordpress
      MYSQL_USER: wpuser
      MYSQL_PASSWORD: wppass
    volumes:
      - db-data:/var/lib/mysql
    networks:
      - wp-network
    restart: unless-stopped

  wordpress:
    image: wordpress:latest
    container_name: wp-app
    depends_on:
      - mysql
    environment:
      WORDPRESS_DB_HOST: mysql:3306
      WORDPRESS_DB_NAME: wordpress
      WORDPRESS_DB_USER: wpuser
      WORDPRESS_DB_PASSWORD: wppass
    volumes:
      - wp-data:/var/www/html
    networks:
      - wp-network
    ports:
      - "8000:80"
    restart: unless-stopped

volumes:
  db-data:
  wp-data:

networks:
  wp-network:
    driver: bridge
```

```bash
# Uruchom
podman-compose up -d
# lub
docker compose up -d

# Status
podman-compose ps

# Logi
podman-compose logs -f

# Logi konkretnego serwisu
podman-compose logs mysql

# Wejście do kontenera
podman-compose exec mysql mysql -uroot -proot123 wordpress

# Zatrzymanie
podman-compose down

# Zatrzymanie + usunięcie danych
podman-compose down -v
```

### Przykład 2: Monitoring z Prometheus + Grafana

```yaml
version: '3.8'

services:
  prometheus:
    image: prom/prometheus:latest
    container_name: prometheus
    ports:
      - "9090:9090"
    volumes:
      - ./prometheus.yml:/etc/prometheus/prometheus.yml:ro
      - prometheus-data:/prometheus
    command:
      - '--config.file=/etc/prometheus/prometheus.yml'
    restart: unless-stopped

  grafana:
    image: grafana/grafana:latest
    container_name: grafana
    ports:
      - "3000:3000"
    environment:
      GF_SECURITY_ADMIN_PASSWORD: admin123
    volumes:
      - grafana-data:/var/lib/grafana
    depends_on:
      - prometheus
    restart: unless-stopped

  node-exporter:
    image: prom/node-exporter:latest
    container_name: node-exporter
    ports:
      - "9100:9100"
    volumes:
      - /proc:/host/proc:ro
      - /sys:/host/sys:ro
      - /:/rootfs:ro
    command:
      - '--path.procfs=/host/proc'
      - '--path.sysfs=/host/sys'
    restart: unless-stopped

volumes:
  prometheus-data:
  grafana-data:
```

Utwórz `prometheus.yml`:

```yaml
global:
  scrape_interval: 15s

scrape_configs:
  - job_name: 'prometheus'
    static_configs:
      - targets: ['localhost:9090']

  - job_name: 'node'
    static_configs:
      - targets: ['node-exporter:9100']
```

```bash
podman-compose up -d
# Prometheus: http://localhost:9090
# Grafana: http://localhost:3000 (admin/admin123)
```

### Kluczowe pojęcia docker-compose.yml

| Klucz          | Co robi                                          |
|----------------|--------------------------------------------------|
| `image:`       | Jaki obraz Docker użyć                           |
| `build:`       | Zbuduj obraz z Dockerfile w tym katalogu         |
| `environment:` | Zmienne środowiskowe (konfiguracja, hasła)       |
| `volumes:`     | Mapowanie danych (dysk hosta ↔ kontener)         |
| `networks:`    | Do jakiej sieci należy kontener                  |
| `ports:`       | Mapowanie portów (host:kontener)                 |
| `depends_on:`  | Kolejność startu (nie gwarantuje gotowości!)     |
| `restart:`     | Polityka restartu (no / always / unless-stopped) |
| `healthcheck:` | Sprawdzenie, czy kontener jest zdrowy            |

---

## 11. GUI — Portainer, Podman Desktop, Cockpit+kontenery

### Portainer — zarządzanie przez przeglądarkę

Portainer to webowy interfejs do zarządzania Dockerem lub Podmanem. Działa w kontenerze.

**Instalacja dla Podman:**

```bash
podman run -d \
  --name portainer \
  --security-opt label=disable \
  -p 8000:8000 \
  -p 9000:9000 \
  -v /run/podman/podman.sock:/var/run/docker.sock \
  portainer/portainer-ce:latest

# Otwórz: http://localhost:9000
# Ustaw hasło przy pierwszym uruchomieniu
```

**Instalacja dla Docker:**

```bash
docker run -d \
  --name portainer \
  -p 8000:8000 \
  -p 9000:9000 \
  -v /var/run/docker.sock:/var/run/docker.sock \
  portainer/portainer-ce:latest
```

**Portainer umożliwia:**

- Przeglądanie i zarządzanie kontenerami
- Pobieranie i przeglądanie obrazów
- Zarządzanie wolumenami i sieciami
- Uruchamianie stosu Compose z GUI
- Podgląd logów i statystyk

### Podman Desktop

Graficzna aplikacja desktopowa dla Podmana (Windows, macOS, Linux).

**Instalacja:**

- Windows: `winget install RedHat.Podman-Desktop`
- macOS: `brew install --cask podman-desktop`
- Linux: Flatpak z Flathub: https://podman-desktop.io

**Strona:** https://podman-desktop.io

### Cockpit + Podman + VM — all-in-one

Połączenie Cockpit z modułami to najpotężniejsze GUI dla serwera Linux:

```bash
# Pełny zestaw modułów
sudo apt install -y cockpit cockpit-machines cockpit-podman cockpit-packagekit

# lub Fedora/AlmaLinux:
sudo dnf install -y cockpit cockpit-machines cockpit-podman

sudo systemctl enable --now cockpit.socket
sudo systemctl enable --now libvirtd

# http://localhost:9090
# → System (monitoring, terminal)
# → Services (systemd)
# → Virtual Machines (KVM/QEMU)
# → Podman Containers
# → Storage (dyski, LVM, LUKS)
# → Logs (journald)
```

---

## 12. Wprowadzenie do Kubernetes

### Czym jest Kubernetes?

Kubernetes (K8s) to orkiestrator kontenerów. Jeśli Docker/Podman zarządza jednym kontenerem na jednej maszynie, Kubernetes zarządza setkami kontenerów rozłożonych na dziesiątkach maszyn — automatycznie skaluje, restartuje, rozkłada obciążenie.

**Na poziomie koła** — nie wdrażamy produkcyjnego K8s. Uczymy się lokalnie z narzędziami symulującymi klaster.

### Opcja A: Kind — Kubernetes in Docker

Kind uruchamia klaster K8s wewnątrz kontenerów Docker/Podman. Świetne do nauki.

```bash
# Instalacja Kind (Linux amd64)
curl -Lo ./kind https://kind.sigs.k8s.io/dl/v0.22.0/kind-linux-amd64
chmod +x kind && sudo mv kind /usr/local/bin/

# Instalacja kubectl
curl -LO "https://dl.k8s.io/release/$(curl -L -s \
  https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl"
chmod +x kubectl && sudo mv kubectl /usr/local/bin/

# Utwórz klaster
kind create cluster --name moj-klaster

# Sprawdź
kubectl get nodes
kubectl get pods --all-namespaces
```

### Opcja B: minikube

```bash
# Instalacja minikube (Linux)
curl -LO https://storage.googleapis.com/minikube/releases/latest/minikube-linux-amd64
sudo install minikube-linux-amd64 /usr/local/bin/minikube

# Start (z Dockerem)
minikube start --driver=docker

# Lub z KVM2
minikube start --driver=kvm2

# Dashboard
minikube dashboard
```

### Opcja C: k3s — lekki K8s na maszynie wirtualnej

k3s to odchudzona dystrybucja Kubernetes — idealna do uruchomienia na VM z 2 GB RAM.

```bash
# Na maszynie wirtualnej (Ubuntu/Debian)
curl -sfL https://get.k3s.io | sh -

# Sprawdź
sudo k3s kubectl get nodes
sudo k3s kubectl get pods -A

# Pobierz kubeconfig
sudo cat /etc/rancher/k3s/k3s.yaml > ~/.kube/config
kubectl get nodes
```

### Podstawowy deployment

Utwórz `nginx-deployment.yml`:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx-deployment
spec:
  replicas: 3
  selector:
    matchLabels:
      app: nginx
  template:
    metadata:
      labels:
        app: nginx
    spec:
      containers:
      - name: nginx
        image: nginx:latest
        ports:
        - containerPort: 80
---
apiVersion: v1
kind: Service
metadata:
  name: nginx-service
spec:
  type: NodePort
  selector:
    app: nginx
  ports:
  - port: 80
    targetPort: 80
    nodePort: 30080
```

```bash
# Wdrożenie
kubectl apply -f nginx-deployment.yml

# Sprawdź
kubectl get deployments
kubectl get pods
kubectl get services

# Logi poda
kubectl logs <nazwa-poda>

# Skalowanie
kubectl scale deployment nginx-deployment --replicas=5

# Rollback
kubectl rollout undo deployment/nginx-deployment

# Usuń wszystko
kubectl delete -f nginx-deployment.yml
```

**Materiały do K8s:**

- Oficjalny tutorial (interaktywny): https://kubernetes.io/docs/tutorials/
- Play with Kubernetes (online, bez instalacji): https://labs.play-with-k8s.com/
- k3s dokumentacja: https://docs.k3s.io/

---

## 13. Zadania praktyczne

### Zadanie 1: Pierwsza maszyna wirtualna

**Cel:** uruchomić VM z Linuksem i zalogować się przez SSH.

```
1. Zainstaluj VirtualBox (Windows/macOS Intel) lub virt-manager (Linux)
   lub UTM (macOS Apple Silicon)
2. Pobierz ISO: Ubuntu Server 24.04 LTS
3. Utwórz VM: 2 GB RAM, 20 GB dysk, karta sieciowa NAT
4. Zainstaluj system
5. W czasie instalacji: utwórz użytkownika, zainstaluj OpenSSH Server
6. Po instalacji: sprawdź IP maszyny (ip addr) i zaloguj się przez SSH
   ssh uzytkownik@192.168.X.X
7. Zrób snapshot: "czysty-stan"
```

**Sprawdzenie:**

```bash
# Wewnątrz VM
hostname
ip addr show
cat /etc/os-release
```

---

### Zadanie 2: Zainstaluj i skonfiguruj Cockpit

```
1. Na swojej VM zainstaluj Cockpit
2. Włącz usługę i otwórz https://adres-vm:9090
3. Sprawdź monitoring systemu
4. Zrestartuj usługę SSH z poziomu Cockpit (Services → ssh)
5. Przejrzyj logi systemowe
6. Dodaj moduł cockpit-machines i sprawdź, czy widać VM w K8s (jeśli masz)
```

---

### Zadanie 3: Trzy serwery webowe w sieci kontenerowej

```bash
# 1. Utwórz sieć
podman network create zadanie3

# 2. Uruchom 3 nginx na różnych portach
podman run -d --name web1 --network zadanie3 -p 8001:80 nginx
podman run -d --name web2 --network zadanie3 -p 8002:80 nginx
podman run -d --name web3 --network zadanie3 -p 8003:80 nginx

# 3. Sprawdź dostępność
curl http://localhost:8001
curl http://localhost:8002
curl http://localhost:8003

# 4. Sprawdź komunikację między kontenerami
podman run --rm --network zadanie3 alpine ping -c 3 web1
podman run --rm --network zadanie3 alpine wget -O - http://web2

# 5. Sprzątanie
podman rm -f web1 web2 web3
podman network rm zadanie3
```

---

### Zadanie 4: Własna aplikacja w kontenerze

```bash
mkdir ~/flask-app && cd ~/flask-app
```

Utwórz `app.py`:

```python
from flask import Flask
app = Flask(__name__)

@app.route('/')
def hello():
    return f"<h1>Hello z kontenera! Autor: [Twoje imię]</h1>"

if __name__ == '__main__':
    app.run(host='0.0.0.0', port=5000)
```

Utwórz `requirements.txt`:

```
flask
```

Utwórz `Dockerfile`:

```dockerfile
FROM python:3.11-slim
WORKDIR /app
COPY requirements.txt .
RUN pip install -r requirements.txt
COPY . .
EXPOSE 5000
CMD ["python", "app.py"]
```

```bash
# Zbuduj i uruchom
podman build -t flask-hello:1.0 .
podman run -d --name flask-app -p 5000:5000 flask-hello:1.0

# Test
curl http://localhost:5000

# Sprawdź logi
podman logs flask-app
```

---

### Zadanie 5: Docker Compose — licznik odwiedzin

```bash
mkdir ~/counter-app && cd ~/counter-app
```

Utwórz `app.py`:

```python
from flask import Flask
import redis

app = Flask(__name__)
r = redis.Redis(host='redis', port=6379)

@app.route('/')
def counter():
    visits = r.incr('visits')
    return f"<h1>Liczba odwiedzin: {visits}</h1>"

if __name__ == '__main__':
    app.run(host='0.0.0.0', port=5000)
```

Utwórz `requirements.txt`:

```
flask
redis
```

Utwórz `Dockerfile`:

```dockerfile
FROM python:3.11-slim
WORKDIR /app
COPY requirements.txt .
RUN pip install -r requirements.txt
COPY . .
CMD ["python", "app.py"]
```

Utwórz `docker-compose.yml`:

```yaml
version: '3.8'
services:
  app:
    build: .
    ports:
      - "5000:5000"
    depends_on:
      - redis
    networks:
      - app-net

  redis:
    image: redis:alpine
    networks:
      - app-net

networks:
  app-net:
```

```bash
podman-compose up -d
# Otwórz przeglądarkę: http://localhost:5000
# Odśwież kilka razy — licznik rośnie
# Zatrzymaj i uruchom ponownie — licznik pamiętany w Redis

podman-compose down   # usuwa kontenery ale zachowuje dane
podman-compose down -v # usuwa też dane Redis
```

---

### Zadanie 6: Portainer — zarządzanie GUI

```bash
podman run -d \
  --name portainer \
  --security-opt label=disable \
  -p 9000:9000 \
  -v /run/podman/podman.sock:/var/run/docker.sock \
  portainer/portainer-ce:latest

# http://localhost:9000
# Zadania:
# 1. Ustaw hasło administratora
# 2. Znajdź i zatrzymaj kontener flask-app
# 3. Przejrzyj logi Portainera
# 4. Sprawdź statystyki CPU/RAM kontenerów
```

---

### Zadanie 7: Kubernetes — lokalny klaster

```bash
# 1. Zainstaluj Kind i kubectl
curl -Lo ./kind https://kind.sigs.k8s.io/dl/v0.22.0/kind-linux-amd64
chmod +x kind && sudo mv kind /usr/local/bin/
# (kubectl instalacja jak w sekcji 12)

# 2. Utwórz klaster
kind create cluster --name lab

# 3. Sprawdź węzły
kubectl get nodes

# 4. Wdróż Nginx
kubectl create deployment nginx --image=nginx:latest
kubectl expose deployment nginx --port=80 --type=NodePort

# 5. Sprawdź
kubectl get pods
kubectl get services

# 6. Skaluj do 3 replik
kubectl scale deployment nginx --replicas=3
kubectl get pods

# 7. Sprawdź logi jednego poda
kubectl logs $(kubectl get pods -l app=nginx -o name | head -1)

# 8. Usuń klaster po skończeniu
kind delete cluster --name lab
```

---

## 14. Materiały do dalszej nauki

### Wirtualizacja

| Zasób             | Link                                     | Co tam znajdziesz          |
|-------------------|------------------------------------------|----------------------------|
| VirtualBox Manual | https://www.virtualbox.org/manual/       | Kompletna dokumentacja     |
| KVM Docs          | https://www.linux-kvm.org/page/Documents | Oficjalna dokumentacja KVM |
| Arch Wiki — KVM   | https://wiki.archlinux.org/title/KVM     | Praktyczny przewodnik      |
| UTM Docs          | https://docs.getutm.app/                 | Dla użytkowników macOS     |
| libvirt wiki      | https://wiki.libvirt.org/                | Zarządzanie VM na Linuksie |

### Kontenery i Docker

| Zasób                  | Link                               | Co tam znajdziesz              |
|------------------------|------------------------------------|--------------------------------|
| Docker Docs            | https://docs.docker.com/           | Oficjalna, świetnie napisana   |
| Play with Docker       | https://labs.play-with-docker.com/ | Darmowe laboratorium online    |
| Podman Docs            | https://docs.podman.io/            | Oficjalna dokumentacja Podmana |
| Docker Curriculum      | https://docker-curriculum.com/     | Kurs od zera                   |
| Dive — analiza obrazów | https://github.com/wagoodman/dive  | Narzędzie do analizy warstw    |

### Kubernetes

| Zasób                | Link                                  | Co tam znajdziesz           |
|----------------------|---------------------------------------|-----------------------------|
| Kubernetes Docs      | https://kubernetes.io/docs/           | Oficjalna dokumentacja      |
| Interactive Tutorial | https://kubernetes.io/docs/tutorials/ | Ćwiczenia krok po kroku     |
| Play with K8s        | https://labs.play-with-k8s.com/       | Online lab                  |
| k3s Docs             | https://docs.k3s.io/                  | Lekki K8s do nauki          |
| Helm Docs            | https://helm.sh/docs/                 | Zarządzanie aplikacjami K8s |

### Cockpit i zarządzanie serwerem

| Zasób                    | Link                                                                    | Co tam znajdziesz      |
|--------------------------|-------------------------------------------------------------------------|------------------------|
| Cockpit Docs             | https://cockpit-project.org/documentation.html                          | Oficjalna dokumentacja |
| Cockpit Blog             | https://cockpit-project.org/blog/                                       | Tutoriale i nowości    |
| Red Hat RHEL Admin Guide | https://access.redhat.com/documentation/en-us/red_hat_enterprise_linux/ | Zarządzanie systemem   |

### Linux ogólnie

| Zasób                            | Link                              | Co tam znajdziesz              |
|----------------------------------|-----------------------------------|--------------------------------|
| Linux Journey                    | https://linuxjourney.com/         | Nauka Linuksa od zera          |
| The Linux Command Line (książka) | https://linuxcommand.org/tlcl.php | Bezpłatna, świetna książka     |
| tldr-pages                       | https://tldr.sh/                  | Skrócone manuały z przykładami |
| ExplainShell                     | https://explainshell.com/         | Wyjaśnienie każdej komendy     |
| Arch Wiki                        | https://wiki.archlinux.org/       | Najlepsza wiki o Linuksie      |

### Ćwiczenia interaktywne

| Platforma                  | Link                                     | Opis                                |
|----------------------------|------------------------------------------|-------------------------------------|
| KillerCoda                 | https://killercoda.com/                  | Interaktywne scenariusze Linux, K8s |
| Katacoda                   | https://katacoda.com/                    | Laboratoria kontenerowe             |
| OverTheWire: Bandit        | https://overthewire.org/wargames/bandit/ | Nauka Linuksa przez CTF             |
| Ivan Velichko — containers | https://iximiuz.com/en/                  | Blog o kontenerach i K8s            |

---

## Szybkie ściągawki

### VirtualBox CLI

```bash
VBoxManage list vms                          # lista VM
VBoxManage startvm "nazwa" --type headless   # start bez GUI
VBoxManage controlvm "nazwa" poweroff        # wyłącz
VBoxManage snapshot "nazwa" take "snap1"     # snapshot
```

### virsh (KVM)

```bash
virsh list --all          # lista VM
virsh start nazwa         # uruchom
virsh shutdown nazwa      # zatrzymaj
virsh console nazwa       # konsola (Ctrl+] = wyjście)
virsh snapshot-create-as nazwa snap1  # snapshot
```

### Podman / Docker

```bash
podman ps -a              # wszystkie kontenery
podman images             # obrazy
podman logs -f nazwa      # logi live
podman exec -it nazwa sh  # shell w kontenerze
podman stats              # live stats CPU/RAM
podman system prune -a    # posprzątaj wszystko
```

### kubectl

```bash
kubectl get all           # wszystko w namespace default
kubectl describe pod X    # szczegóły poda
kubectl logs pod-X        # logi
kubectl exec -it pod-X -- sh  # shell w podzie
kubectl apply -f plik.yml # zastosuj manifest
kubectl delete -f plik.yml # usuń zasoby z manifestu
```

---

*Dokument jest żywy — będzie aktualizowany wraz z postępami koła.*  
*Pytania i uwagi: [nauczanie@pm.me](mailto:nauczanie@pm.me) lub na komunikatorze koła (Zulip).*
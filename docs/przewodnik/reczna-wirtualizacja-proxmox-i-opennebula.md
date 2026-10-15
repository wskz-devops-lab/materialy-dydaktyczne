# Podręcznik: Ręczna Administracja Proxmox VE oraz OpenNebula

**Koło Naukowe DevOps & Virtualization Lab (WSKZ)**  
*Przewodnik laboratoryjny krok po kroku: Kontenery, Maszyny KVM, Golden Image i Samokopiujące się Szablony (Linked Clones).*

---

## 1. Wprowadzenie: Po co uczyć się pracy ręcznej?

W branży DevOps i Cloud Engineering dążymy do 100% automatyzacji kodu (Everything-as-Code). Jednak **żaden inżynier nie napisze poprawnego playbooka Ansible ani manifestu Terraform, jeśli nie rozumie mechanizmów wirtualizacji na poziomie jądra i hiperwizora**.

Ten podręcznik prowadzi Cię przez manualną obsługę dwóch kluczowych europejskich platform wirtualizacyjnych badanych w naszym kole:
* **Ścieżka A (Track A):** Proxmox VE (oparty na Debianie) — popularny w laboratoriach katedralnych i małych centrach danych.
* **Ścieżka B (Track B):** OpenNebula (oparta na AlmaLinux 9) — suwerenna platforma IaaS klasy Enterprise, zaprojektowana do zarządzania tysiącami serwerów w skali całego kampusu.

---

## 2. Dostęp i Logowanie do Środowisk

### 2.1. Proxmox VE (Track A)
* **Adres panelu:** `https://<IP_HOSTA_PROXMOX>:8006`
* **Logowanie:** Użytkownik `root` (uwierzytelnianie `Linux PAM`) lub login uczelniany (`Proxmox VE authentication server`).
* **Uwaga na certyfikat:** Domyślny certyfikat SSL jest samopodpisany — w przeglądarce kliknij *Zaawansowane* -> *Przejdź do strony*.
* **Terminal CLI:** Dostępny bezpośrednio w przeglądarce pod przyciskiem **>_ Shell** lub przez SSH: `ssh root@<IP_PROXMOX>`.

![Interfejs Proxmox VE z widokiem klastra](../img/fig_proxmox_cluster.png)

### 2.2. OpenNebula Sunstone (Track B)
* **Adres panelu:** `http://<IP_FRONTEND_OPENNEBULA>:9869`
* **Logowanie:** Użytkownik `oneadmin` (hasło z pliku `/var/lib/one/.one/one_auth` lub podane przez prowadzącego: `OpenNebulaWSKZ2026!`).
* **Widoki interfejsu (Views):**
  * `admin`: pełne zarządzanie klastrem, dyskami i hypervisorami.
  * `cloud`: uproszczony katalog dla studentów i użytkowników końcowych.
* **Terminal CLI:** Zaloguj się przez SSH na węzeł Front-end i przełącz na użytkownika `oneadmin`: `sudo su - oneadmin`.

![Pulpit Główny OpenNebula Sunstone](../img/fig_opennebula_dashboard.png)

---

## 3. Ręczne Tworzenie Kontenerów (LXC i Podman)

Kontenery współdzielą jądro z systemem hosta, dzięki czemu uruchamiają się w ułamku sekundy i zużywają minimalną ilość pamięci RAM.

### 3.1. Kontener LXC w Proxmox VE
1. **Pobranie szablonu:**
   * Wybierz magazyn `local` -> zakładka **CT Templates** -> przycisk **Templates**.
   * Wybierz `debian-12-standard` lub `almalinux-9` i kliknij **Download**.
2. **Kreator Create CT:**
   * **General:** Wpisz ID (np. `101`), nazwę hosta `lxc-lab`, hasło roota, klucz SSH.
   * **Disks:** Wybierz storage `local-lvm`, rozmiar `8 GB`.
   * **CPU & RAM:** Przydziel 2 rdzenie i 1024 MB RAM.
   * **Network:** Interfejs `eth0`, mostek `vmbr0`, IPv4: `DHCP`.
3. **Kluczowa flaga dla środowisk DevOps (`nesting=1`):**
   * Aby w kontenerze LXC dało się uruchomić Dockera lub k3s, przejdź do: **CT 101 -> Options -> Features**.
   * Włącz opcję **`Nesting`** (`nesting=1`). Bez tego jądro zablokuje tworzenie przestrzeni nazw dla kontenerów wewnątrz kontenera!

![Włączenie Nesting w kontenerze LXC](../img/fig_proxmox_lxc_nesting.png)

W CLI tworzenie kontenera sprowadza się do polecenia:
```bash
pct create 101 local:vztmpl/debian-12-standard_12.7-1_amd64.tar.zst \
  --hostname lxc-lab --memory 1024 --cores 2 \
  --net0 name=eth0,bridge=vmbr0,ip=dhcp --features nesting=1 \
  --storage local-lvm
pct start 101
```

### 3.2. Kontenery i MicroVM w OpenNebula
W OpenNebula węzły KVM wspierają zarówno maszyny wirtualne, jak i lekkie kontenery aplikacyjne oparte na Podmanie i MicroVM:
* Narzędzia OCI instalowane są bezpośrednio na węzłach AlmaLinux 9 (`dnf install -y podman`).
* Kontenery mogą być uruchamiane jako zadania bezuprawnieniowe (Rootless Podman), co gwarantuje pełną izolację SELinux MCS.

---

## 4. Ręczne Tworzenie Maszyn Wirtualnych (KVM)

Gdy potrzebujemy pełnej wirtualizacji sprzętowej, odrębnego jądra i możliwości instalacji dowolnego systemu:

### 4.1. Tworzenie KVM w Proxmox VE
Kliknij **Create VM**:
1. **General:** ID `200`, nazwa `vm-lab-01`.
2. **OS:** Wybierz obraz ISO lub płytę chmurową.
3. **System:** Wybierz kontroler **VirtIO SCSI Single** oraz zaznacz **Qemu Agent** (niezbędny do odczytu IP przez API).
4. **Disks:** Dysk SCSI, magazyn `local-lvm`, rozmiar `20 GB`. Zaznacz **Discard** i **SSD emulation**.
5. **CPU:** Typ procesora ustaw na **`host`** — dzięki temu system gościa ma dostęp do instrukcji AVX2, AES i wirtualizacji zagnieżdżonej.
6. **Network:** Model **VirtIO (paravirtualized)**, mostek `vmbr0`.

W CLI:
```bash
qm create 200 --name vm-lab-01 --memory 4096 --cores 2 --cpu host \
  --net0 virtio,bridge=vmbr0 --scsihw virtio-scsi-single \
  --scsi0 local-lvm:20,discard=on,ssd=1
```

### 4.2. Tworzenie KVM w OpenNebula Sunstone
1. Przejdź do: **Storage -> Images** i zarejestruj obraz chmurowy AlmaLinux 9 lub Fedora z oficjalnego repozytorium.
2. Przejdź do: **Templates -> VMs -> Create**:
   * General: Pamięć 4096 MB, CPU: 1.0, VCPU: 2.
   * Storage: Podepnij zarejestrowany obraz dysku (Target: `vda`, Driver: `qcow2`).
   * Network: Wybierz wirtualną sieć `vnet-lab` (podpiętą pod mostek fizyczny `br0`).
   * Context: Włącz obsługę sieci i wklej klucz SSH.

![Zarządzanie Topologią Maszyn i Szablonów](../img/fig_opennebula_topology.png)

---

## 5. Jak Zrobić Szablony (Templates), Które Samodzielnie Się Kopiują?

To najważniejsza wiedza inżynierska w wirtualizacji laboratoriów!

### 5.1. Problem Tradycyjny: Klonowanie Pełne (Full Clone) i Boot Storm
Gdybyśmy dla każdego z 30 studentów kopiowali pełny dysk maszyny (25 GB):
* Kopiowanie trwałoby 5–10 minut na maszynę.
* 30 maszyn zajęłoby **750 GB** dysku SSD.
* Jednoczesny rozruch wywołałby zjawisko **Boot Storm / I/O Blender Effect** — macierz dyskowa uległaby przeciążeniu, a systemy startowałyby kwadrans.

### 5.2. Rozwiązanie: Wzorzec Bazowy (Golden Image) + Klonowanie Dowiązane (Linked Clone / CoW)
Zasada działania opiera się na **Copy-on-Write (CoW)**:
1. Przygotowujemy jeden wzorzec bazowy systemu (instalujemy narzędzia, XFCE, serwer noVNC na porcie 6080 i XRDP na 3389).
2. Czyścimy identyfikatory unikalne maszyny:
   ```bash
   sudo truncate -s 0 /etc/machine-id
   sudo rm -f /etc/ssh/ssh_host_*
   sudo cloud-init clean
   sudo poweroff
   ```
3. **Zamrażamy maszynę jako Template (Szablon w trybie tylko do odczytu).**
4. Każda nowo powoływana maszyna to **Linked Clone**:
   * Współdzieli 100% niezmienionych sektorów z szablonem nadrzędnym.
   * Zapisuje do własnej cienkiej warstwy różnicowej wyłącznie nowe pliki wygenerowane przez studenta.
   * **Czas tworzenia maszyny:** **1.8 sekundy**!
   * **Zużycie dysku na starcie:** **0 MB**!

---

### 5.3. Ręczna Konwersja na Template i Klonowanie w Proxmox VE
1. **W Web GUI:** Kliknij prawym przyciskiem myszy na wyłączoną maszynę 200 -> wybierz **Convert to template**.
   * Ikona komputera zamieni się w symbol szablonu (arkusz pergaminu).
2. **Klonowanie:** Kliknij prawym przyciskiem na szablon -> wybierz **Clone**.
   * **Bardzo ważne:** Zmień opcję *Mode* z *Full Clone* na **Linked Clone**!
   * Wpisz nowe ID (np. `201`) i nazwę `student-01`.
   * Kliknij **Clone** — maszyna pojawi się w 2 sekundy.
3. **W CLI (Jedno polecenie!):**
   ```bash
   # Konwersja na template:
   qm template 200

   # Utworzenie klona dowiązanego:
   qm clone 200 201 --name student-01 --snapname base --full 0

   # Wstrzyknięcie unikalnego IP dla studenta:
   qm set 201 --ipconfig0 ip=192.168.122.151/24,gw=192.168.122.1
   qm start 201
   ```

![Szablon Maszyny Wirtualnej w Proxmox](../img/fig_proxmox_template.png)

---

### 5.4. Samokopiujące się Szablony w OpenNebula (`--multiple`)
W OpenNebula kluczowym parametrem obrazu jest flaga **`Persistent = NO`**.
Gdy obraz ma ustawione `Persistent = NO`, OpenNebula automatycznie traktuje go jako wzorzec CoW!

Możesz sklonować i powołać 25 maszyn dla całej sali komputerowej **jednym poleceniem w CLI**:
```bash
onetemplate instantiate "almalinux-9-vdi-template" --multiple 25 --name "lab-wskz-"
```
OpenNebula natychmiast utworzy maszyny `lab-wskz-0` do `lab-wskz-24`, przydzieli im adresy IP z puli `vnet-lab` i uruchomi współbieżnie bez przeciążenia dysków.

![Katalog Szablonów w OpenNebula](../img/fig_opennebula_templates.png)

---

## 6. Dostęp do Pulpitu Studenta (HTML5 noVNC i XRDP)

Po uruchomieniu sklonowanej maszyny student łączy się ze swoim stanowiskiem bez konieczności instalowania czegokolwiek na swoim laptopie:

1. **W przeglądarce internetowej (noVNC):**
   ```
   http://<IP_MASZYNY_STUDENTA>:6080/vnc.html
   ```
2. **Przez klienta RDP (Remmina / Windows Remote Desktop):**
   ```
   <IP_MASZYNY_STUDENTA>:3389
   ```
   * Użytkownik: `student`
   * Hasło: `StudentLab2026!`

![Pulpit Studencki VDI Fedora / AlmaLinux w Przeglądarce](../img/vdi_fedora_gui_session.png)

---

## 7. Podsumowanie Procedury Ręcznej

| Czynność | Proxmox VE (Track A) | OpenNebula (Track B) |
| :--- | :--- | :--- |
| **Port GUI** | `8006/TCP` (HTTPS) | `9869/TCP` (HTTP/HTTPS) |
| **Główne CLI** | `qm`, `pct`, `pvesh` | `onevm`, `onetemplate`, `oneimage` |
| **Mechanizm CoW** | LVM-Thin / ZFS snapshot | qcow2 backing file / LVM snapshot |
| **Tworzenie szablonu**| Prawy przycisk -> Convert to Template (`qm template`) | Rejestracja obrazu z `Persistent=NO` |
| **Klonowanie masowe** | Pętla bash wokół `qm clone --full 0` | Natywne `onetemplate instantiate --multiple N` |
| **Dostęp VDI** | noVNC w przeglądarce (port 6080) | noVNC w przeglądarce (port 6080) |
| **Czyszczenie po labie**| `qm destroy <ID> --purge 1` | `onevm terminate --hard <ID>` |

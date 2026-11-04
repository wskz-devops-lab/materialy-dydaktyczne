# Projekt 7. Uniwersalna Architektura Klastra i Wirtualizacji — Proxmox VE

**DevOps & Virtualization Lab — WSKZ**  
Prowadzący: Przemysław Żarnecki · Wersja: 1.0

---

## 1. Cel i Założenia Projektu

Proxmox Virtual Environment (VE) to jeden z najchętniej wdrażanych systemów hiperwizorów w edukacji, serwerowniach uczelnianych oraz małych i średnich firmach.  
Łączy w sobie dwa kluczowe podejścia do wirtualizacji:
1. **Maszyny Wirtualne KVM:** Pełna izolacja sprzętowa dla systemów Windows, Linux i BSD.
2. **Kontenery Systemowe LXC:** Niezwykle lekka wirtualizacja systemowa zużywająca minimalne zasoby pamięci RAM, idealna pod bazy danych, proxy i mikroserwisy.

Celem Projektu 7 jest zaprojektowanie i wdrożenie **praktycznej architektury serwerowej na Proxmox VE (Track A)**, która łączy wirtualizację maszyn KVM, konteneryzację LXC z zagnieżdżonym środowiskiem kontenerowym (**`nesting=1` pod Dockera/k3s**), bezpieczne sieci mostkowane, bezprzerwowe aktualizacje węzłów (Rolling Upgrade) oraz pełną automatyzację za pomocą **Ansible i Terraform**.

---

## 2. Architektura Rozwiązania (Track A)

```mermaid
flowchart TD
    subgraph Host ["Węzeł Fizyczny Proxmox VE (Debian)"]
        Kernel["Jądro KVM + LXC"]
        ZFS["Pula Pamięci Masowej ZFS / LVM-Thin"]
        SDN["Mostek Sieciowy vmbr0"]
    end

    subgraph Workloads ["Instancje Dydaktyczne i Usługowe"]
        CT_Docker["Kontener LXC 101: Docker/k3s Host\n(features: nesting=1)"]
        VM_Server["Maszyna KVM 201: Serwer Usługowy\n(VirtIO SCSI Single, agent QEMU)"]
        VM_VDI["Maszyna VDI 202: Stacja Robocza\n(Linked Clone z Golden Image)"]
    end

    subgraph Automation ["Zarządzanie IaC"]
        Ansible["Ansible Playbooks\n(Przygotowanie hosta i obrazu)"]
        Terraform["Terraform / OpenTofu\n(Alokacja maszyn i kontenerów)"]
    end

    Kernel --> Workloads
    ZFS --> Workloads
    SDN --> Workloads
    Automation -->|REST API :8006| Host
```

---

## 3. Realizacja Krok po Kroku

### Krok 1 — Przygotowanie Hosta Proxmox VE (Ansible)
Konfigurujemy repozytorium `pve-no-subscription` oraz narzędzia systemowe:
```yaml
# playbook_host.yml
- hosts: proxmox_nodes
  become: true
  tasks:
    - name: Konfiguracja repozytorium no-subscription
      copy:
        dest: /etc/apt/sources.list.d/pve-no-subscription.list
        content: "deb http://download.proxmox.com/debian/pve bookworm pve-no-subscription\n"
    - name: Usuniecie repozytorium enterprise
      file:
        path: /etc/apt/sources.list.d/pve-enterprise.list
        state: absent
    - name: Aktualizacja pakietow
      apt:
        update_cache: true
        upgrade: dist
```

### Krok 2 — Uruchomienie Kontenera LXC z Nestingiem pod Dockera
Tworzymy lekki kontener LXC na bazie Debiana 12 i włączamy flagę `nesting=1`:
```bash
# Pobranie szablonu
pveam download local debian-12-standard_12.7-1_amd64.tar.zst

# Utworzenie kontenera z obsługa zagnieżdżania
pct create 101 local:vztmpl/debian-12-standard_12.7-1_amd64.tar.zst \
  --hostname lxc-docker-runtime \
  --memory 2048 --cores 2 \
  --net0 name=eth0,bridge=vmbr0,ip=dhcp \
  --features nesting=1,keyctl=1 \
  --storage local-lvm

pct start 101
```
Po zalogowaniu do kontenera (`pct enter 101`) możemy natychmiast zainstalować Dockera i uruchamiać kontenery aplikacyjne bez żadnych konfliktów uprawnień jądra!

### Krok 3 — Budowa Szablonu Golden Image i Klonowanie Dowiązane (CoW)
W terminalu Proxmoxa tworzymy bazową maszynę KVM z obrazu chmurowego `AlmaLinux-9-GenericCloud`:
```bash
qm create 200 --name "almalinux-template" --memory 4096 --cores 2 --cpu host --net0 virtio,bridge=vmbr0
qm importdisk 200 /tmp/alma9.qcow2 local-lvm
qm set 200 --scsi0 local-lvm:vm-200-disk-0,discard=on,ssd=1 --boot order=scsi0
qm set 200 --ide2 local-lvm:cloudinit --ciuser student --cipassword "StudentLab2026!" --ipconfig0 ip=dhcp

# Zamiana maszyny w niemutowalny szablon:
qm template 200
```

Powołanie maszyny dla studenta w **1.8 sekundy** jako klon dowiązany:
```bash
qm clone 200 201 --name "student-kowalski" --snapname base --full 0
qm start 201
```

### Krok 4 — Deklaracja Środowiska w Terraform
Wszystkie powyższe kroki powołania maszyn i kontenerów deklarujemy w pliku `main.tf` za pomocą providera `bpg/proxmox`:
```bash
tofu init
tofu apply -auto-approve
```

### Krok 5 — Zarządzanie na Żądanie (Wygoda dla Laptopa Studenta)
Węzły Proxmox uruchamiane lokalnie na stacji roboczej nie muszą działać w tle non-stop:
```bash
# Sprawdzenie stanu i wyłączenie autostartu
./zarzadzaj_labem_proxmox.sh status
./zarzadzaj_labem_proxmox.sh disable-autostart

# Uruchomienie klastra przed zajęciami
./zarzadzaj_labem_proxmox.sh start

# Wykonanie migawki (snapshotu) przed eksperymentami
./zarzadzaj_labem_proxmox.sh snapshot przed-warsztatami
```

### Krok 6 — Bezprzerwowe Aktualizacje Klastra (Rolling Upgrade)
W produkcyjnym klastrze węzły aktualizujemy bez wyłączania maszyn studentów:
1. Playbook `05_zabezpieczenie_i_hardening_hosta.yml` konfiguruje synchronizację czasu Chrony NTP oraz optymalizuje parametry jądra (`sysctl`).
2. Playbook `06_aktualizacja_klastra_w_locie.yml` migruje aktywne maszyny na drugi węzeł (`live migration`), aktualizuje pakiety Debiana/PVE, restartuje węzeł i czeka na ustabilizowanie kworum klastra Corosync.

---

## 4. Kryteria Zaliczenia i Prezentacja

Podczas demonstracji student prezentuje:
1. Działający panel Web UI Proxmox VE (`:8006`) z poprawnym stanem klastra i magazynów danych.
2. Działający kontener LXC z aktywnym daemonem Dockera w środku (demonstracja `docker run -d -p 80:80 nginx`).
3. Szablon VM 200 oraz błyskawiczne powołanie klona dowiązanego poleceniem CLI lub przez Terraform.
4. Wykazanie zerowego początkowego zużycia dysku przez klon dowiązany (LVM-Thin / ZFS).
5. Pokaz migracji maszyny lub bezpiecznego sterowania węzłami skryptem `zarzadzaj_labem_proxmox.sh`.
6. Bezpowrotne wyczyszczenie zasobów testowych (`tofu destroy` lub `qm destroy --purge 1`).

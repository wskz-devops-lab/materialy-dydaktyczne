# Architektura Automatyzacji: Ansible i Terraform w Praktyce DevOps

**Koło Naukowe DevOps & Virtualization Lab (WSKZ)**  
*Kompendium wiedzy inżynierskiej: Dlaczego łączymy Ansible z Terraformem, jak eliminujemy błędy ludzkie i jak budować zautomatyzowane sprawdzarki zadań studenckich.*

---

## 1. Założenia: Po co nam Ansible i Terraform?

Podstawowe pytanie początkującego inżyniera brzmi:  
> *"Dlaczego branża IT odeszła od manualnego wyklikiwania serwerów w panelach webowych i przeszła na kod w Git?"*

Odpowiedź sprowadza się do trzech kluczowych filarów:

### 1.1. Powtarzalność i Idempotentność (Zwalczanie Dryfu Konfiguracyjnego)
Gdy systemy konfiguruje się ręcznie, każdy serwer z czasem zaczyna się różnić. Jeden administrator zainstalował pakiet w wersji $1.2$, drugi zmienił port w pliku konfiguracyjnym, a trzeci zapomniał zrestartować usługę. Taki stan nazywamy **dryfem konfiguracyjnym (Configuration Drift)**.  
**Ansible** działa w oparciu o zasadę **idempotentności**: niezależnie od tego, ile razy uruchomisz playbook, serwer zawsze zostanie doprowadzony do dokładnie zdefiniowanego stanu docelowego. Jeśli plik już ma właściwą zawartość — Ansible go nie dotknie. Jeśli usługa została wyłączona — uruchomi ją.

### 1.2. Zarządzanie Stanem i Cyklem Życia (State Management)
W laboratorium uczelnianym lub chmurze komercyjnej alokacja 30 maszyn o godzinie 8:00 i ich usunięcie o 10:00 nie może opierać się na pamięci człowieka.  
**Terraform / OpenTofu** przechowuje plik stanu (`terraform.tfstate`), który jest cyfrową mapą utworzonych zasobów:
* `tofu apply` — tworzy dokładnie zadeklarowaną topologię.
* `tofu destroy` — bezbłędnie usuwa wyłącznie zasoby laboratoryjne, nie naruszając krytycznych serwerów produkcyjnych.

### 1.3. Podział Ról: Configuration as Code (CaC) vs Infrastructure as Code (IaC)

| Cecha | Ansible | Terraform / OpenTofu |
| :--- | :--- | :--- |
| **Główna domena** | Konfiguracja wewnątrz systemu operacyjnego | Alokacja obiektów chmurowych (VM, sieci, storage) |
| **Komunikacja** | Bezagentowe SSH / WinRM | API hiperwizora (REST w Proxmox, XML-RPC w OpenNebula) |
| **Zarządzanie stanem** | Bezstanowy (odpytuje system w locie) | Stanowy (plik `.tfstate` śledzący rzeczywistość) |
| **Kiedy stosować?** | Instalacja pakietów, hardening, konfiguracja usług | Powoływanie instancji, usuwanie środowisk, sizing |

Te narzędzia nie rywalizują — **tworzą zgrany duet (Two-Stage Pipeline)**.

---

## 2. Czterowarstwowy Model Infrastruktury (The 4-Layer Model)

W naszym laboratorium dzielimy automatyzację na 4 odrębne warstwy:

```mermaid
flowchart TD
    subgraph L0 ["Warstwa L0: Sprzęt i Bare-Metal"]
        L0_Desc["Instalacja OS na fizycznym serwerze (AlmaLinux 9 / Debian)\nNarzędzia: PXE Kickstart, Preseed, IPMI"]
    end

    subgraph L1 ["Warstwa L1: Hiperwizor i Control Plane"]
        L1_Desc["Instalacja Proxmox VE / OpenNebula, konfiguracja mostków br0/vmbr0, IOMMU i SELinux\nNarzędzie: ANSIBLE (Playbooki hosta)"]
    end

    subgraph L2 ["Warstwa L2: Wirtualne Zasoby i Granice"]
        L2_Desc["Deklaracja sieci laboratoryjnych, alokacja 25 instancji jako Linked Clones\nNarzędzie: TERRAFORM / OPENTOFU"]
    end

    subgraph L3 ["Warstwa L3: Środowisko Gościa i Golden Image"]
        L3_Desc["Wypiekanie wzorca bazowego (XFCE, noVNC :6080, XRDP, Docker, Python)\nNarzędzia: PACKER + ANSIBLE + CLOUD-INIT"]
    end

    L0 --> L1 --> L2 --> L3
```

### Dlaczego nie powoływać maszyn od zera z czystego ISO?
Gdyby Terraform pobierał płytę ISO i instalował pakiety na 30 maszynach naraz podczas zajęć:
* Łącze internetowe uczelni zostałoby zapchane pobieraniem gigabajtów pakietów `dnf` / `apt`.
* Zjawisko **Boot Storm** doprowadziłoby do 100% wykorzystania procesora i przeciążenia dysków.

![Pik obciążenia procesora podczas niekontrolowanego Boot Storm](../img/boot_storm_phase2_peak_100cpu.png)

Dlatego w Warstwie L3 stosujemy **Złoty Obraz (Golden Image)**: pakiety instalujemy **raz** za pomocą Ansible, a studenci otrzymują klony dowiązane Copy-on-Write w 1.8 sekundy!

![Stabilizacja parametrów po zastosowaniu technologii CoW](../img/boot_storm_phase3_stabilized.png)

---

## 3. Automatyczna Ocena Wiedzy Studentów (Automated Didactic Grading)

Jednym z najbardziej innowacyjnych elementów wdrożenia IaC w naszym kole naukowym jest **przekształcenie infrastruktury chmurowej w automatyczną sprawdzarkę zadań laboratoryjnych**:

```mermaid
sequenceDiagram
    autonumber
    actor Student
    participant Git as GitHub / Gitea
    participant CI as Runner CI/CD
    participant Cloud as OpenNebula / Proxmox API
    participant Test as Testinfra Probes

    Student->>Git: git push (Rozwiązanie w Ansible / Terraform)
    Git->>CI: Trigger Webhook (Pipeline start)
    CI->>Cloud: Powołanie czystej maszyny testowej (Linked Clone)
    CI->>CI: Uruchomienie kodu studenta przeciwko maszynie
    CI->>Test: Wykonanie automatycznych testów akceptacyjnych
    Test-->>CI: Raport PASS/FAIL (porty, uprawnienia, usługi)
    CI->>Cloud: Zniszczenie maszyny testowej (Zero Trust)
    CI-->>Student: Zwrotna ocena i logi w Pull Requeście
```

### Przykład testu akceptacyjnego (Testinfra w Pythonie):
Prowadzący definiuje zestaw wymagań w pliku testowym:
```python
# test_kolokwium_studenta.py

def test_nginx_installed_and_running(host):
    nginx = host.package("nginx")
    assert nginx.is_installed, "Serwer Nginx nie został zainstalowany!"
    assert host.service("nginx").is_running, "Usługa Nginx nie została uruchomiona!"

def test_firewall_rules(host):
    # Port 80 musi być otwarty, port 22 ograniczony
    socket = host.socket("tcp://0.0.0.0:80")
    assert socket.is_listening, "Brak nasłuchiwania na porcie HTTP 80!"

def test_hardening_permissions(host):
    # Plik konfiguracyjny nie może być modyfikowalny dla innych
    conf = host.file("/etc/nginx/nginx.conf")
    assert conf.user == "root"
    assert conf.mode == 0o644
```

Student otrzymuje obiektywną ocenę w 60 sekund od wysłania kodu do repozytorium!

---

## 4. Przykłady Kodu: Od Deklaracji do Wdrożenia

### 4.1. Alokacja Maszyn w OpenNebula (Terraform)
```hcl
# iac_terraform/main.tf
resource "opennebula_virtual_machine" "student_vdi" {
  count       = 25
  name        = "wskz-student-${format("%02d", count.index + 1)}"
  template_id = var.template_id

  cpu    = "1.0"
  vcpu   = 2
  memory = 4096

  context = {
    HOSTNAME        = "wskz-student-${format("%02d", count.index + 1)}"
    STUDENT_ID      = "student-${format("%02d", count.index + 1)}"
    START_SCRIPT    = "systemctl restart novnc-desktop xrdp || true"
  }
}
```

### 4.2. Alokacja Maszyn w Proxmox VE (Terraform)
```hcl
# iac_terraform/main.tf
resource "proxmox_virtual_environment_vm" "lab_nodes" {
  count     = 25
  node_name = "pve-node-01"
  name      = "wskz-pve-student-${count.index + 1}"

  clone {
    vm_id = 200 # Golden Image Template
    full  = false # Klon dowiązany (Linked Clone)!
  }

  cpu { cores = 2, type = "host" }
  memory { dedicated = 4096 }

  initialization {
    ip_config {
      ipv4 { address = "192.168.122.${150 + count.index}/24", gateway = "192.168.122.1" }
    }
  }
}
```

---

## 5. Portal Dydaktyczny dla Studentów (Student VDI Portal)

Zarówno w środowisku Proxmox (Track A), jak i OpenNebula (Track B), studenci mają do dyspozycji dedykowany webowy portal laboratoryjny:
* Prezentuje katalog dostępnych środowisk (Sysadmin Sandbox, Podman Orchestration, Web-IDE Studio, AI Data Science).
* Pozwala na jedno-klikowe uruchomienie pulpitu noVNC lub terminala bez konieczności logowania do paneli administracyjnych hypervisora.

![Katalog Profili w Portalu Studenckim](../img/portal_catalog_view.png)

![Wbudowany Terminal w Przeglądarce](../img/portal_workspace_terminal.png)

---

## 6. Podsumowanie dla Studentów Koła

Opanowanie technologii **Ansible + Terraform + Klonowanie CoW**:
1. Eliminuje żmudną, powtarzalną pracę ręczną.
2. Daje natychmiastowe umiejętności poszukiwane na rynku pracy (SRE, Cloud Architect, DevOps).
3. Pozwala zrozumieć, jak działają wielkie chmury obliczeniowe (AWS, Google Cloud, Azure) na poziomie suwerennej infrastruktury on-premise.

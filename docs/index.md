# Baza Wiedzy DevOps & Virtualization Lab

**Wyższa Szkoła Kształcenia Zawodowego (WSKZ)**  
*Materiały inżynierskie, scenariusze wdrożeniowe i dokumentacja laboratoryjna.*

---

## Cel i Przeznaczenie Portalu

Niniejszy portal stanowi centralne repozytorium dokumentacji technicznej dla członków Koła Naukowego. Został przygotowany zgodnie z paradygmatem **Docs-as-Code** — treść jest wersjonowana w systemie kontroli wersji Git, sformatowana w składni Markdown i automatycznie kompilowana do postaci statycznej witryny internetowej.

!!! note "Zakres merytoryczny"
    Materiały obejmują zagadnienia od podstaw administracji systemami Linux i wirtualizacji po zaawansowane scenariusze klastrowe, orkiestrację usług oraz wdrażanie lokalnych modeli sztucznej inteligencji.

---

## Struktura Dokumentacji

```mermaid
graph LR
    A[Start] --> B[Wymagania i Środowisko Minimalne]
    B --> C[Ścieżka Praktyczna]
    C --> D[Projekty 1-5: Wirtualizacja, Konteneryzacja, CI/CD]
    C --> E[Projekty Zaawansowane: Orkiestracja, AI, Bezpieczeństwo]
    D --> F[Portfolio Inżynierskie]
    E --> F
```

1. **[Pakiet Startowy](./start/wymagania.md):** Wymagania sprzętowe, konfiguracja stacji roboczej oraz zestaw narzędzi podstawowych.
2. **[Katalog Projektów (1–16)](./projekty/katalog-projektow-1-16.md):** Wykaz zagadnień projektowych obejmujący wirtualizację KVM, sieci nakładkowe, orkiestrację oraz audyty bezpieczeństwa.
3. **Przewodniki Inżynierskie:**
   * **[Wirtualizacja Ręczna (Proxmox VE i OpenNebula)](./przewodnik/reczna-wirtualizacja-proxmox-i-opennebula.md):** Krok po kroku tworzenie kontenerów LXC/Podman, maszyn KVM, wzorców bazowych i samokopiujących się szablonów (**Linked Clones / Copy-on-Write**).
   * **[Architektura IaC (Ansible i Terraform)](./przewodnik/automatyzacja-ansible-i-terraform.md):** Założenia automatyzacji, zwalczanie dryfu konfiguracyjnego, model 4-warstwowy i automatyczna ocena prac studentów.
   * **[Klastry, Quorum i Storage Masowy](./przewodnik/architektura-klastrow-i-pamieci-masowej.md):** Corosync, Split-brain, Ceph HCI vs ZFS ARC, sieci SDN (VLAN/VXLAN).
   * **[Akceleracja AI i GPU Passthrough](./przewodnik/akceleracja-ai-i-gpu-passthrough.md):** VFIO, IOMMU groups, izolacja GPU dla maszyn wirtualnych z Ollama i vLLM.
   * **[Red Teaming i Bezpieczeństwo](./przewodnik/bezpieczenstwo-wirtualizacji-i-red-teaming.md):** Escape pod kontenerów, inspekcja socketów Docker/LXD, audyty CIS Benchmark.
   * **[Integracja Komunikatora (Zulip + GitHub)](./przewodnik/integracja-zulip-github.md):** Powiadomienia o commitach, pull requestach i nowych repozytoriach na wybranym kanale.
   * **[Kompendium Technologii](./przewodnik/poradnik-devops-lab.md):** Podręcznik inżynierski omawiający architekturę systemów operacyjnych i narzędzi DevOps.

---

## Metodyka Opracowania Projektów

Każdy projekt laboratoryjny w bazie wiedzy składa się z trzech spójnych modułów:
1. **Kontekst inżynieryjno-biznesowy:** Uzasadnienie stosowania danej technologii w środowiskach produkcyjnych.
2. **Procedura wdrożeniowa krok po kroku:** Zestaw zweryfikowanych poleceń wraz ze szczegółowym omówieniem flag i plików konfiguracyjnych.
3. **Kryteria walidacji i weryfikacji:** Metody testowania poprawnego działania, odporności na awarie i podstawowych metryk wydajnościowych.

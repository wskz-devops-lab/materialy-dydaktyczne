# Baza Wiedzy DevOps & Virtualization Lab

**Wyższa Szkoła Kształcenia Zawodowego (WSKZ)**  
*Materiały praktyczne, scenariusze wdrożeniowe i dokumentacja laboratoryjna.*

---

## Cel i Przeznaczenie Portalu

Niniejszy portal stanowi centralne repozytorium dokumentacji technicznej dla członków Koła Naukowego. Został przygotowany zgodnie z podejściem **Docs-as-Code** — treść jest wersjonowana w systemie kontroli wersji Git, sformatowana w składni Markdown i automatycznie publikowana jako przejrzysta strona WWW.

!!! note "Zakres merytoryczny"
    Materiały obejmują zagadnienia od podstaw administracji systemami Linux i wirtualizacji po scenariusze klastrowe, orkiestrację usług oraz wdrażanie lokalnych modeli sztucznej inteligencji.

---

## Struktura Dokumentacji

```mermaid
graph LR
    A[Start] --> B[Wymagania i Środowisko Minimalne]
    B --> C[Ścieżka Praktyczna]
    C --> D[Projekty 1-5: Wirtualizacja, Konteneryzacja, CI/CD]
    C --> E[Projekty Zaawansowane: Orkiestracja, AI, Bezpieczeństwo]
    D --> F[Portfolio Projektowe]
    E --> F
```

1. **[Pakiet Startowy](./start/wymagania.md):** Wymagania sprzętowe, konfiguracja stacji roboczej oraz zestaw narzędzi podstawowych.
2. **[Katalog Projektów (1–16)](./projekty/katalog-projektow-1-16.md):** Wykaz zagadnień projektowych obejmujący wirtualizację KVM, sieci nakładkowe, orkiestrację oraz testy bezpieczeństwa.
3. **Poradniki i Przewodniki Praktyczne:**
   * **[Wirtualizacja Ręczna (Proxmox VE i OpenNebula)](./przewodnik/reczna-wirtualizacja-proxmox-i-opennebula.md):** Krok po kroku tworzenie kontenerów LXC/Podman, maszyn KVM, wzorców bazowych i samokopiujących się szablonów (**Linked Clones / Copy-on-Write**).
   * **[Automatyzacja (Ansible i Terraform)](./przewodnik/automatyzacja-ansible-i-terraform.md):** Założenia automatyzacji, zwalczanie dryfu konfiguracyjnego, model warstwowy i automatyczna ocena prac studentów.
   * **[Klastry, Kworum i Pamięć Masowa](./przewodnik/architektura-klastrow-i-pamieci-masowej.md):** Corosync, ochrona przed split-brain, Ceph vs ZFS, sieci SDN (VLAN/VXLAN) oraz aktualizacje w locie (Rolling Upgrade).
   * **[Akceleracja AI i GPU Passthrough](./przewodnik/akceleracja-ai-i-gpu-passthrough.md):** VFIO, grupy IOMMU, izolacja GPU dla maszyn wirtualnych z Ollama/vLLM oraz dynamiczne zwalnianie karty.
   * **[Testy Bezpieczeństwa i Red Teaming](./przewodnik/bezpieczenstwo-wirtualizacji-i-red-teaming.md):** Izolacja kontenerów, inspekcja uprawnień, audyty CIS Benchmark.
   * **[Integracja Komunikatora (Zulip + GitHub)](./przewodnik/integracja-zulip-github.md):** Powiadomienia o commitach, pull requestach i nowych repozytoriach na wybranym kanale.
   * **[Poradnik Technologii DevOps](./przewodnik/poradnik-devops-lab.md):** Przewodnik omawiający architekturę systemów operacyjnych i narzędzi DevOps.

---

## Metodyka Opracowania Projektów

Każdy projekt laboratoryjny w bazie wiedzy składa się z trzech spójnych modułów:
1. **Kontekst praktyczny i biznesowy:** Uzasadnienie stosowania danej technologii w środowiskach produkcyjnych.
2. **Procedura wdrożeniowa krok po kroku:** Zestaw sprawdzonych poleceń wraz ze szczegółowym omówieniem parametrów i plików konfiguracyjnych.
3. **Kryteria weryfikacji:** Metody testowania poprawnego działania, odporności na awarie i podstawowych metryk wydajnościowych.

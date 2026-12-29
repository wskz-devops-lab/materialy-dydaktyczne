# Baza Wiedzy DevOps & Virtualization Lab

**Wyższa Szkoła Kształcenia Zawodowego (WSKZ)**  
*Praktyczny przewodnik dla członków koła, scenariusze wdrożeniowe i dokumentacja projektów laboratoryjnych.*

---

## Szybki Start dla Członka Koła (4 kroki od zapisu do projektu)

!!! tip "Jak zacząć pracę w kole bez błądzenia?"
    1. **Krok 1 — Zapisz się w formularzu rekrutacyjnym:** Wypełnij **[Formularz zgłoszeniowy Google Forms WSKZ](https://forms.gle/5nTFwo6vqtw9uBt88)**. Na podany adres e-mail otrzymasz imienne zaproszenie do komunikatora **Zulip** oraz do organizacji GitHub **[`wskz-devops-lab`](https://github.com/wskz-devops-lab)**.
    2. **Krok 2 — Przygotuj zestaw minimalny i klucz SSH:** Przejdź przez **[Instrukcję instalacji zestawu minimalnego](./start/zestaw-minimalny.md)** (WSL2/Linux, Git, klucz SSH `ed25519` podpięty do GitHuba, Docker/Podman, VirtualBox/KVM).
    3. **Krok 3 — Wybierz projekt i odbierz repozytorium z Inkubatora:** Wybierz temat z **[Katalogu Projektów](./projekty/katalog-projektow-1-16.md)** (lub własny pomysł) i wypełnij **[Formularz Inkubatora Projektów w GitHub Issues](https://github.com/wskz-devops-lab/.github/issues/new?template=01_zgloszenie_projektu.yml)**. Bot koła automatycznie utworzy dla Ciebie repozytorium `projekt-<temat>-<twoj_login>` i nada Ci uprawnienia `Admin`.
    4. **Krok 4 — Warsztaty i konsultacje:** Bieżące pytania zadawaj w wątkach na **Zulipie** (`https://zullip.zarnecki.org`). Spotkania online odbywają się w poniedziałki po 19:00 bezpośrednio w Zulipie (wątek `spotkania online`), a na indywidualne konsultacje w środy możesz zapisać się w **[Kalendarzu konsultacji](https://chmura.zarnecki.org/apps/calendar/appointment/Pk86wK62KEGr)**.

---

## Mapa Ekosystemu Organizacji `wskz-devops-lab`

Wszystkie materiały dydaktyczne w tej Bazie Wiedzy są bezpośrednio powiązane z repozytoriami referencyjnymi naszej organizacji na GitHubie:

| Repozytorium w organizacji | Rola w kole i powiązane projekty | Dostęp |
| :--- | :--- | :--- |
| **[`.github`](https://github.com/wskz-devops-lab/.github)** | Profil organizacji, przewodnik członka koła oraz **bot Inkubatora Projektów** (automatyczne zakładanie repozytoriów studenckich przez Issues). | Publiczne |
| **[`strona-kola`](https://github.com/wskz-devops-lab/strona-kola)** | Oficjalny portal WWW koła z interaktywnym terminalem i konfiguratorem ścieżki ([`wskz-devops-lab.github.io/strona-kola`](https://wskz-devops-lab.github.io/strona-kola/)). | Publiczne |
| **[`materialy-dydaktyczne`](https://github.com/wskz-devops-lab/materialy-dydaktyczne)** | Niniejsza Baza Wiedzy Docs-as-Code (MkDocs) — instrukcje startowe, opracowania projektów i przewodniki inżynierskie. | Publiczne |
| **[`demo-cicd-actions`](https://github.com/wskz-devops-lab/demo-cicd-actions)** | **Projekt 3 (CI/CD + DevSecOps):** od podstaw GitHub Actions, Forgejo Runnera i Cloudflare Workers po kompletny pakiet **testów bezpieczeństwa aplikacji** (SAST/DAST/SCA/SBOM) i potok wydawniczy **`dev → main` z obrazami Distroless i auto-rollbackiem**. | Publiczne |
| **[`architektura-proxmox`](https://github.com/wskz-devops-lab/architektura-proxmox)** | **Track A (Projekty 1, 7):** Klaster Proxmox VE, KVM, kontenery LXC (`nesting=1`), ZFS/Ceph, SDN, GPU Passthrough, serwer `PVEAuditor` MCP, Ansible/Terraform oraz portal VDI. | Dla członków koła |
| **[`architektura-vdi-opennebula`](https://github.com/wskz-devops-lab/architektura-vdi-opennebula)** | **Track B (Projekt 6):** Suwerenna chmura IaaS OpenNebula na AlmaLinux 9, klonowanie Copy-on-Write (< 2 s), sieci VXLAN, sprawdzarka zadań Ansible. | Dla członków koła |
| **[`klaster-gpu-ai`](https://github.com/wskz-devops-lab/klaster-gpu-ai)** | **Projekty 11, 12:** Lokalny serwer AI (Ollama, Open WebUI, RAG) oraz rozproszona brama Campus AI Gateway (LiteLLM, vLLM, klaster Exo). | Dla członków koła |
| **[`klaster-llm-rpc`](https://github.com/wskz-devops-lab/klaster-llm-rpc)** | **Klaster RPC dla lokalnych modeli językowych:** łączenie pamięci wielu kart GPU i komputerów przez `llama.cpp` RPC (modele 35B–122B, okno 256k, skrypty startowe, monitoring `/slots` i pomiary). | Dla członków koła |
| **[`pakiet-red-teaming`](https://github.com/wskz-devops-lab/pakiet-red-teaming)** | **Projekt 16:** Platforma **SecOps AI Agent v2** (konsola TUI, zawór PolicyEngine, kaskada Kali Web/Enterprise, mapowanie NIS2/OWASP/CIS/ISO/PCI-DSS, lokalny LLM) oraz audyt 5 filarów izolacji Proxmox/VDI. | Dla członków koła |

---

## Struktura Dokumentacji

```mermaid
graph LR
    A[1. Pakiet Startowy] --> B[GitHub SSH + Inkubator Issues]
    B --> C[2. Wybór Ścieżki]
    C --> D[Infrastruktura & DevOps: Projekty 1-10]
    C --> E[AI, Cybersec & DevSecOps: Projekty 11-16]
    D --> F[3. Własne Repozytorium i Portfolio]
    E --> F
```

1. **Pakiet Startowy:**
   * **[Wymagania sprzętowe i dobór narzędzi](./start/wymagania.md):** Co przygotować na swoim komputerze, jak wybrać między rodziną Debian/Ubuntu (`.deb`) a RHEL/AlmaLinux/Fedora (`.rpm`) oraz wymagania dla poszczególnych projektów.
   * **[Zestaw minimalny — instrukcja krok po kroku](./start/zestaw-minimalny.md):** Konfiguracja WSL2/terminala, Gita, kluczy SSH do GitHuba (`wskz-devops-lab`), Dockera/Podmana i komunikatora Zulip.
2. **Projekty Laboratoryjne:**
   * **[Katalog Projektów (1–16)](./projekty/katalog-projektow-1-16.md):** Przegląd wszystkich ścieżek projektowych wraz z opisem zadań, narzędzi i oczekiwanego efektu końcowego.
   * Szczegółowe opracowania wdrożeniowe: **Projekty 1–9, 11–12 oraz 16** (w menu bocznym po lewej stronie).
3. **Poradniki i Przewodniki Praktyczne:**
   * **[Najczęstsze Problemy Studentów (Troubleshooting)](./przewodnik/rozwiazywanie-problemow-studentow.md):** Rozwiązania realnych błędów z projektów studenckich — brak miejsca na `/var` w Dockerze (`data-root`), bezpieczne porty i `healthcheck` w `compose.yaml`, idempotentne Ansible (`docker_compose_v2`) oraz higiena pracy z GitHubem i Pull Requestami.
   * **[Tutorial Argo CD, Helm i GitOps na `k3d`](./przewodnik/gitops-argo-cd-k3d.md):** Praktyczny kurs od czystego laptopa (CachyOS / Fedora / Ubuntu / WSL2) do 3-węzłowego klastra `k3d`, Argo CD, aplikacji Helm/OCI (`gitea`, `ghost`, `voting-app`) i Traefik Ingressa.
   * **[Wirtualizacja Ręczna (Proxmox VE i OpenNebula)](./przewodnik/reczna-wirtualizacja-proxmox-i-opennebula.md):** Tworzenie kontenerów LXC/Podman, maszyn KVM, obrazów Golden Image i klonów dowiązanych (**Linked Clones / Copy-on-Write**).
   * **[Praktyczna Automatyzacja (Ansible i Terraform)](./przewodnik/automatyzacja-ansible-i-terraform.md):** Zwalczanie dryfu konfiguracyjnego, architektura 4-warstwowa IaC i automatyczna weryfikacja środowisk.
   * **[Klastry, Kworum i Pamięć Masowa](./przewodnik/architektura-klastrow-i-pamieci-masowej.md):** Corosync, ochrona przed split-brain, Ceph HCI vs ZFS ARC, sieci SDN (VLAN/VXLAN) oraz Rolling Upgrade.
   * **[Klaster RPC dla lokalnego modelu językowego (llama.cpp)](./przewodnik/klaster-dla-lokalnego-modelu-rpc.md):** Łączenie pamięci kart graficznych wielu komputerów (Thunderbolt / Ethernet, Linux + Linux / eGPU / macOS), strojenie od 9 do 86 tok/s, uruchomienie modelu 122B, analiza wąskich gardeł, monitoring `/slots` oraz **[tutorial w pliku PDF](./pliki/klaster-llm.pdf)**.
   * **[Akceleracja AI i GPU Passthrough](./przewodnik/akceleracja-ai-i-gpu-passthrough.md):** VFIO, grupy IOMMU, przekazywanie GPU do maszyn wirtualnych z Ollama/vLLM oraz dynamiczne współdzielenie GPU między AI a VDI.
   * **[Bezpieczeństwo Wirtualizacji, Red Teaming i SecOps AI v2](./przewodnik/bezpieczenstwo-wirtualizacji-i-red-teaming.md):** 5 filarów izolacji hiperwizora oraz platforma **SecOps AI Agent v2** (PolicyEngine, kaskada Kali Web/Enterprise, NIS2/OWASP/CIS/ISO/PCI-DSS, lokalny LLM).
   * **[Integracja Komunikatora (Zulip + GitHub)](./przewodnik/integracja-zulip-github.md):** Konfiguracja powiadomień o commitach, Pull Requestach i statusach potoków CI/CD w wątkach na Zulipie.
   * **[Poradnik Technologii DevOps](./przewodnik/poradnik-devops-lab.md):** Kompleksowe kompendium omawiające od podstaw architekturę Linuksa, sieci, kontenerów i narzędzi automatyzacji.
4. **Dodatkowo — Warsztat Inżyniera AI:**
   * **[Skille, Orkiestracja, Zoo Code, MCP i Pliki Sterujące](./przewodnik/ai-skille-orkiestracja-i-mcp.md):** Wariant chmurowy (Claude Code, Antigravity, skille jakościowe, naukowe arXiv/citation-checker, SEO/GEO, konektory Voice Studio / DaVinci / ElevenLabs / ComfyUI), wariant lokalny (**Zoo Code Orchestrator** w VS Code + Ollama/Semble/DCG) oraz wzorce `AGENTS.md` / `CLAUDE.md` / `SKILL.md` / `FastMCP`.

# Projekt 2. Konteneryzacja małej usługi biznesowej

**DevOps & Virtualization Lab — WSKZ**  
Prowadzący: Przemysław Żarnecki · Wersja: 1.0 · Czerwiec 2026

---

## Streszczenie

Niniejszy dokument stanowi kompletne opracowanie merytoryczne dla Projektu 2 realizowanego w ramach koła naukowego DevOps & Virtualization Lab. Celem projektu jest zrozumienie i praktyczne opanowanie technologii konteneryzacji jako metody izolowania, pakowania i powtarzalnego uruchamiania usług programistycznych. Dokument obejmuje podstawy teoretyczne, kontekst zastosowań biznesowych, szczegółowy opis stosu technologicznego z uzasadnieniem doboru narzędzi oraz trzy kompletne ścieżki realizacji projektu, uwzględniające zróżnicowane środowiska pracy uczestników (Linux, macOS, Windows).

---

## Spis treści

 1. [Podstawy teoretyczne konteneryzacji](#1-podstawy-teoretyczne-konteneryzacji)
 2. [Konteneryzacja w środowisku produkcyjnym — motywacja biznesowa](#2-konteneryzacja-w-%C5%9Brodowisku-produkcyjnym--motywacja-biznesowa)
 3. [Przegląd i porównanie narzędzi](#3-przegl%C4%85d-i-por%C3%B3wnanie-narz%C4%99dzi)
 4. [Przygotowanie środowiska pracy](#4-przygotowanie-%C5%9Brodowiska-pracy)
 5. [Tutorial I — Konteneryzacja usługi webowej: Flask, FastAPI, skrypt Python](#5-tutorial-i--konteneryzacja-us%C5%82ugi-webowej-flask-fastapi-skrypt-python)
 6. [Tutorial II — Aplikacja wielokontenerowa z Docker Compose](#6-tutorial-ii--aplikacja-wielokontenerowa-z-docker-compose)
 7. [Tutorial III — Podman w trybie rootless: konteneryzacja bezpieczna domyślnie](#7-tutorial-iii--podman-w-trybie-rootless-konteneryzacja-bezpieczna-domy%C5%9Blnie)
 8. [Tutorial IV — Kontener jako środowisko wykonawcze](#8-tutorial-iv--kontener-jako-%C5%9Brodowisko-wykonawcze)
 9. [Bezpieczeństwo kontenerów — zagadnienia podstawowe](#9-bezpiecze%C5%84stwo-kontener%C3%B3w--zagadnienia-podstawowe)
10. [Wymagania projektowe i kryteria oceny](#10-wymagania-projektowe-i-kryteria-oceny)
11. [Materiały źródłowe i dokumentacja](#11-materia%C5%82y-%C5%BAr%C3%B3d%C5%82owe-i-dokumentacja)

---

## 1. Podstawy teoretyczne konteneryzacji

### 1.1. Definicja i mechanizm działania

Kontener aplikacyjny jest izolowaną jednostką wykonawczą zawierającą aplikację wraz z kompletnym środowiskiem uruchomieniowym: bibliotekami, zależnościami, plikami konfiguracyjnymi i zmiennymi środowiskowymi. W odróżnieniu od maszyny wirtualnej kontener nie emuluje sprzętu ani nie uruchamia osobnego jądra systemu operacyjnego — współdzieli jądro systemu hosta, a izolację osiąga za pomocą mechanizmów wbudowanych w jądro Linux:

- **Namespaces** — izolacja przestrzeni nazw procesów, sieci, systemu plików, identyfikatorów użytkowników i innych zasobów. Każdy kontener widzi tylko swoje procesy i swój interfejs sieciowy, choć w rzeczywistości wszystko działa na tym samym jądrze.
- **Control Groups (cgroups)** — mechanizm ograniczania i rozliczania zużycia zasobów: pamięci RAM, czasu CPU, operacji wejścia/wyjścia na dysku. Kontener nie może przekroczyć przydzielonych mu limitów, co chroni hosta i inne kontenery przed nadmiernym zużyciem zasobów.
- **Union filesystems (OverlayFS)** — warstwowy system plików umożliwiający efektywne składanie obrazów kontenerowych. Każda warstwa obrazu jest niezmienna (immutable); zmiany zapisywane są w oddzielnej, zapisywalnej warstwie wierzchniej (container layer). Pozwala to na współdzielenie warstw bazowych między wieloma kontenerami bez duplikowania danych.
- **Seccomp / AppArmor / SELinux** — mechanizmy ograniczania wywołań systemowych i polityk dostępu, wzmacniające izolację kontenerów na poziomie bezpieczeństwa.

### 1.2. Kontener a maszyna wirtualna — kluczowe różnice

| Cecha                   | Maszyna wirtualna                   | Kontener                                           |
|-------------------------|-------------------------------------|----------------------------------------------------|
| Izolacja                | Pełna (osobne jądro)                | Częściowa (wspólne jądro hosta)                    |
| Czas uruchomienia       | Sekundy do minut                    | Milisekundy do sekund                              |
| Narzut zasobów          | Wysoki (pełny OS)                   | Niski (tylko aplikacja + zależności)               |
| Przenośność             | Ograniczona (zależy od hiperwizora) | Wysoka (obraz działa wszędzie, gdzie jest runtime) |
| Izolacja bezpieczeństwa | Silniejsza                          | Słabsza (współdzielone jądro)                      |
| Przypadek użycia        | Pełna izolacja systemu, różne OS    | Mikroserwisy, szybkie wdrożenia, CI/CD             |

Obydwie technologie są komplementarne, nie konkurencyjne. W typowej architekturze produkcyjnej kontenery działają wewnątrz maszyn wirtualnych — VM zapewnia izolację od hosta i sąsiednich VM, a kontenery zarządzają cyklem życia poszczególnych usług wewnątrz VM.

### 1.3. Model warstwowy obrazu kontenera

Obraz kontenera (container image) składa się z warstw czytanych od dołu ku górze. Każda instrukcja w pliku `Dockerfile` tworzy nową warstwę:

```
Warstwa 4: COPY . .                    (kod aplikacji, np. 1 MB)
Warstwa 3: RUN pip install flask       (zainstalowane biblioteki, np. 20 MB)
Warstwa 2: WORKDIR /app                (zmiana katalogu, 0 MB)
Warstwa 1: FROM python:3.12-slim       (obraz bazowy, np. 130 MB)
```

Warstwy są niemutowalne i cachowane. Gdy ponownie budujemy obraz po zmianie kodu aplikacji (warstwa 4), Docker/Podman nie odtwarza warstw 1–3 — pobiera je z cache. Dobra kolejność instrukcji w `Dockerfile` (rzadko zmieniające się warstwy na dole, często zmieniające na górze) drastycznie skraca czas budowania obrazów.

### 1.4. Rejestr obrazów

Obrazy przechowywane są w rejestrach (registries). Podstawowe:

- **Docker Hub** (`docker.io`) — największy publiczny rejestr; tu znajdują się oficjalne obrazy `python`, `nginx`, `postgres`, `redis` i tysiące innych.
- **Quay.io** — rejestr Red Hat; preferowany przez ekosystem Podmana i OpenShift.
- **GitHub Container Registry** (`ghcr.io`) — rejestr powiązany z repozytoriami GitHub.
- **Własny rejestr prywatny** — do przechowywania obrazów firmowych bez udostępniania ich publicznie (np. Registry, Harbor, Forgejo Container Registry).

---

## 2. Konteneryzacja w środowisku produkcyjnym — motywacja biznesowa

### 2.1. Problem środowiskowy — „u mnie działa"

Klasycznym problemem inżynierii oprogramowania jest rozbieżność między środowiskami: deweloperem pracuje na Windows z Pythonem 3.10, serwer produkcyjny ma Python 3.9 i inną wersję biblioteki. Aplikacja działa lokalnie i nie działa na serwerze. Diagnoza i rozwiązanie problemu zajmują godziny.

Konteneryzacja eliminuje tę rozbieżność przez zasadę **„build once, run anywhere"**: obraz zawiera kompletne, zamrożone środowisko uruchomieniowe. Ten sam obraz, który deweloper uruchamia lokalnie, trafia na serwer testowy, staging i produkcję. Jeśli aplikacja działa w kontenerze na laptopie dewelopera, będzie działać identycznie w każdym innym środowisku z runtime kontenerowym.

### 2.2. Scenariusze zastosowań w organizacjach

**Scenariusz A — Izolacja mikroserwisów w małej firmie programistycznej**

Firma tworzy kilka aplikacji: panel administracyjny, API REST, harmonogram zadań (job scheduler) i serwer mailowy. Zamiast uruchamiać wszystko na jednej maszynie wirtualnej i walczyć z konfliktami zależności (Python 3.9 dla jednej usługi, 3.12 dla drugiej, Django 3 i Django 5 równocześnie), każda usługa działa w osobnym kontenerze ze swoim środowiskiem:

```
Host VM / serwer fizyczny
├── Kontener: panel-admin   (Python 3.12 + Django 5 + Gunicorn)
├── Kontener: api-rest      (Python 3.9 + FastAPI + Uvicorn)
├── Kontener: job-scheduler (Python 3.12 + Celery + Redis)
├── Kontener: redis         (redis:7-alpine)
└── Kontener: postgres      (postgres:16)
```

Każda usługa aktualizowana niezależnie. Restart jednej nie przerywa pracy pozostałych.

**Scenariusz B — Standaryzacja środowisk deweloperskich**

Nowy pracownik dołącza do zespołu. Klasyczna ścieżka: konfiguracja środowiska zajmuje 1–3 dni (instalacja zależności, konfiguracja baz danych, zmienne środowiskowe, walka z wersjami bibliotek). Z konteneryzacją:

```bash
git clone https://github.com/wskz-devops-lab/nasza-aplikacja.git
cd nasza-aplikacja
docker compose up -d
# Środowisko gotowe do pracy w ~2 minuty
```

Cały zespół pracuje na identycznych środowiskach zdefiniowanych plikami `Dockerfile` i `compose.yml` w repozytorium.

**Scenariusz C — Izolacja środowisk testowych i staging**

Firma chce przetestować nową wersję bazy danych PostgreSQL (migracja z wersji 15 na 16) bez dotykania produkcji. Uruchamiają kontener z PostgreSQL 16, migrują dane, testują przez tydzień, a produkcja cały czas działa na PostgreSQL 15. Zamiana — zmiana jednej linii w `compose.yml` i restart kontenera.

**Scenariusz D — Uproszczone wdrożenia i rollback**

W modelu kontenerowym wdrożenie nowej wersji aplikacji sprowadza się do:

```bash
# Pobranie nowego obrazu
docker pull firma/nasza-app:v2.1

# Zatrzymanie starego kontenera i uruchomienie nowego
docker compose up -d --no-deps --build app
```

Rollback do poprzedniej wersji: zmiana tagu obrazu (`v2.1` → `v2.0`) i restart. Cała operacja zajmuje sekundy.

**Scenariusz E — Usługi jako katalog gotowych komponentów**

Uruchomienie własnej bazy danych, serwera cache, kolejki zadań, serwera pocztowego przestaje być procesem instalacyjnym i konfiguracyjnym — staje się deklaracją w pliku `compose.yml`. Oficjalne obrazy z Docker Hub są utrzymywane przez producentów, regularnie aktualizowane i szeroko przetestowane.

---

## 3. Przegląd i porównanie narzędzi

### 3.1. Docker — architektura i ekosystem

Docker jest zestawem narzędzi dostarczającym runtime kontenerowy, format obrazów (OCI — Open Container Initiative), narzędzie CLI (`docker`) oraz system zarządzania wielokontenerowymi aplikacjami (`docker compose`). Architektura Dockera opiera się na modelu klient–serwer: demon `dockerd` działający w tle jako serwis systemd, dostępny przez gniazdo Unix (`/var/run/docker.sock`), i klient CLI komunikujący się z demonem.

**Istotna konsekwencja bezpieczeństwa:** dostęp do gniazda Dockera jest równoważny z dostępem administracyjnym do systemu hosta. Użytkownik należący do grupy `docker` może zamontować dowolny katalog hosta do kontenera, eskalując uprawnienia do poziomu roota. Jest to świadoma decyzja projektowa Dockera — uproszczenie kosztem modelu bezpieczeństwa.

### 3.2. Podman — architektura bezagentowa

Podman (Pod Manager) jest narzędziem do zarządzania kontenerami bez centralnego demona — każdy kontener uruchamiany jest jako bezpośredni proces użytkownika. Kluczowe konsekwencje:

- **Tryb rootless domyślnie:** kontenery uruchamiane bez żadnych uprawnień administracyjnych; proces kontenera widziany przez system jako proces zwykłego użytkownika.
- **Brak demona:** brak pojedynczego punktu awarii; restartu demona nie wymagają kontenery do działania.
- **Zgodność z Docker CLI:** komendy `podman run`, `podman ps`, `podman build` są identyczne ze swoimi odpowiednikami w Dockerze.
- **Natywna integracja z systemd:** `podman generate systemd` generuje gotowe pliki unit dla automatycznego zarządzania kontenerami przez systemd.
- **Domyślny w ekosystemie RHEL:** AlmaLinux, Rocky Linux, Fedora — Podman jest preferowanym i domyślnie dostępnym narzędziem kontenerowym.

### 3.3. Tabela porównawcza

| Aspekt                  | Docker                                | Podman                                |
|-------------------------|---------------------------------------|---------------------------------------|
| Architektura            | Demon + klient                        | Bezagentowa (fork/exec)               |
| Domyślny tryb uprawnień | Wymaga grupy `docker` (de facto root) | Rootless (proces użytkownika)         |
| Kompatybilność komend   | Docker CLI                            | Identyczna z Docker CLI               |
| Compose                 | `docker compose` (wbudowany)          | `podman-compose` lub `podman compose` |
| Integracja systemd      | Zewnętrzna                            | Wbudowana (`generate systemd`)        |
| Domyślny na RHEL/Fedora | Nie                                   | Tak                                   |
| Domyślny registry       | docker.io                             | docker.io (konfigurowalne)            |
| Pody (Kubernetes-like)  | Nie natively                          | Tak (natywne pody)                    |
| GUI (desktop)           | Docker Desktop                        | Podman Desktop                        |
| Format obrazów          | OCI-compatible                        | OCI-compatible                        |

### 3.4. Rekomendacja dla koła

```
Linux (Arch/CachyOS)          → Docker Engine lub Podman (oba dostępne)
Linux (AlmaLinux/Fedora)      → Podman (domyślny i preferowany w ekosystemie RHEL)
macOS (Apple Silicon i Intel) → Podman Desktop lub Docker Desktop
Windows                       → Docker Desktop z WSL2 lub Podman w WSL2
```

---

## 4. Przygotowanie środowiska pracy

### 4.1. Linux — rodzina Arch (Arch Linux, CachyOS, Manjaro)

```bash
# Aktualizacja systemu
sudo pacman -Syu

# Instalacja Dockera
sudo pacman -S --noconfirm docker docker-compose

# Uruchomienie i włączenie demona
sudo systemctl enable --now docker

# Dodanie użytkownika do grupy docker
sudo usermod -aG docker $USER
newgrp docker   # Aktywacja bez wylogowania

# Weryfikacja
docker version
docker run --rm hello-world
```

```bash
# Instalacja Podmana jako alternatywy
sudo pacman -S --noconfirm podman podman-compose

# Podman nie wymaga żadnych usług systemd w trybie rootless
podman --version
podman run --rm hello-world
```

### 4.2. Linux — rodzina RHEL (AlmaLinux 9, Rocky Linux 9, Fedora)

**Podman (zalecany):**

```bash
# Aktualizacja systemu
sudo dnf update -y

# Instalacja Podmana i narzędzi pomocniczych
sudo dnf install -y \
  podman \
  podman-compose \
  podman-docker \
  buildah \
  skopeo

# podman-docker: alias umożliwiający użycie komendy "docker" jako wywołania podmana
# buildah: narzędzie do budowania obrazów OCI (alternatywa dla docker build)
# skopeo: narzędzie do inspekcji i kopiowania obrazów między rejestrami

# Weryfikacja — bez sudo, bez demona
podman --version
podman run --rm hello-world
```

**Docker Engine (jeśli wymagany do konkretnego projektu):**

```bash
# Dodanie repozytorium Docker dla RHEL/Fedora
sudo dnf config-manager --add-repo \
  https://download.docker.com/linux/fedora/docker-ce.repo   # dla Fedory
# lub
sudo dnf config-manager --add-repo \
  https://download.docker.com/linux/rhel/docker-ce.repo     # dla AlmaLinux

sudo dnf install -y docker-ce docker-ce-cli containerd.io docker-compose-plugin
sudo systemctl enable --now docker
sudo usermod -aG docker $USER
```

### 4.3. Linux — rodzina Debian (Ubuntu, Debian)

```bash
# Instalacja zależności repozytorium
sudo apt update
sudo apt install -y \
  ca-certificates \
  curl \
  gnupg \
  lsb-release

# Dodanie klucza GPG i repozytorium Docker
sudo install -m 0755 -d /etc/apt/keyrings
curl -fsSL https://download.docker.com/linux/ubuntu/gpg \
  | sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg
sudo chmod a+r /etc/apt/keyrings/docker.gpg

echo \
  "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.gpg] \
  https://download.docker.com/linux/ubuntu \
  $(lsb_release -cs) stable" \
  | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null

# Instalacja
sudo apt update
sudo apt install -y \
  docker-ce \
  docker-ce-cli \
  containerd.io \
  docker-buildx-plugin \
  docker-compose-plugin

# Konfiguracja uprawnień
sudo systemctl enable --now docker
sudo usermod -aG docker $USER
newgrp docker

# Weryfikacja
docker version
docker run --rm hello-world
```

```bash
# Podman na Ubuntu/Debian
sudo apt install -y podman podman-compose
podman --version
```

### 4.4. macOS — Apple Silicon (M1/M2/M3/M4) i Intel

Na macOS Docker i Podman nie mogą działać natywnie — wymagają maszyny wirtualnej z Linuksem, ponieważ kontenery zależą od jądra Linux. Zarówno Docker Desktop, jak i Podman Desktop uruchamiają w tle lekką VM (opartą na Apple Hypervisor Framework) i transparentnie przekierowują do niej komendy CLI.

**Opcja A — Podman Desktop (zalecana, bezpłatna, bez ograniczeń licencyjnych):**

```bash
# Przez Homebrew
brew install --cask podman-desktop

# Uruchomienie Podman Desktop z Applications
# Przy pierwszym uruchomieniu: kliknij "Initialize and start" → tworzy VM z Linuksem

# Weryfikacja przez terminal
podman machine list
podman --version
podman run --rm hello-world
```

**Opcja B — Docker Desktop (popularna, bezpłatna dla projektów niekomercyjnych):**

Pobierz z https://www.docker.com/products/docker-desktop/ i zainstaluj `.dmg`. Po uruchomieniu ikona Docker pojawi się w pasku menu.

```bash
# Weryfikacja przez terminal (po uruchomieniu Docker Desktop)
docker version
docker run --rm hello-world
```

**Opcja C — Rancher Desktop (open-source, wybór między Docker i Podman):**

```bash
brew install --cask rancher
# Podczas pierwszego uruchomienia wybierz container runtime: containerd/nerdctl lub dockerd
```

### 4.5. Windows — Docker Desktop z WSL2

**Wymagania wstępne:**

- Windows 10 w wersji 21H2 lub nowszej, Windows 11
- Włączona wirtualizacja w BIOS (Hyper-V wymaga VT-x / AMD-V)
- Włączony WSL2

```powershell
# PowerShell jako Administrator — instalacja WSL2 z Ubuntu
wsl --install

# Restart komputera, następnie ustaw nazwę użytkownika i hasło w Ubuntu
```

Pobierz Docker Desktop z https://www.docker.com/products/docker-desktop/ i zainstaluj. Podczas instalacji zaznacz „Use WSL2 instead of Hyper-V".

```powershell
# Weryfikacja w PowerShell lub Windows Terminal
docker version
docker run hello-world

# Lub przez terminal Ubuntu w WSL2 — identyczne komendy
```

**Opcja alternatywna — Podman w WSL2:**

```bash
# Wewnątrz Ubuntu w WSL2
sudo apt update && sudo apt install -y podman podman-compose
podman --version
podman run --rm hello-world
```

### 4.6. Weryfikacja środowiska (wszystkie systemy)

```bash
# Wersja narzędzia
docker version   # lub: podman version

# Test uruchomienia kontenera
docker run --rm hello-world

# Test serwera webowego — po uruchomieniu otwórz http://localhost:8080
docker run --rm -d -p 8080:80 --name test-nginx nginx
curl http://localhost:8080   # lub otwórz w przeglądarce
docker stop test-nginx

# Sprawdzenie wolnych portów
docker ps
```

---

## 5. Tutorial I — Konteneryzacja usługi webowej: Flask, FastAPI, skrypt Python

**Cel:** Zbudowanie własnego obrazu kontenera dla prostej aplikacji webowej, demonstracja warstw obrazu, portowania, zmiennych środowiskowych i wolumenów. Realizacja na każdym systemie operacyjnym przy użyciu Dockera lub Podmana.

**Kontekst biznesowy:** Kontenujemy wewnętrzny panel webowy firmy — przykładową aplikację Python/Flask. Ten sam obraz zostanie użyty przez wszystkich deweloperów i trafi na serwer staging.

---

### Krok 1 — Przygotowanie struktury projektu

```bash
# Utwórz katalog projektu
mkdir ~/projekty/projekt-02-kontener
cd ~/projekty/projekt-02-kontener

# Struktura katalogów
mkdir -p app templates static
```

### Krok 2 — Aplikacja Python/Flask

Utwórz plik `app/main.py`:

```python
"""
Panel wewnętrzny — przykładowa usługa webowa
Projekt 2. Konteneryzacja małej usługi biznesowej
DevOps & Virtualization Lab — WSKZ
"""

import os
import datetime
import platform
import socket
from flask import Flask, render_template, jsonify

app = Flask(__name__, template_folder="../templates", static_folder="../static")

# Konfiguracja przez zmienne środowiskowe
APP_NAME = os.getenv("APP_NAME", "Panel Wewnętrzny")
APP_ENV = os.getenv("APP_ENV", "development")
APP_VERSION = os.getenv("APP_VERSION", "1.0.0")

@app.route("/")
def index():
    info = {
        "app_name": APP_NAME,
        "version": APP_VERSION,
        "environment": APP_ENV,
        "hostname": socket.gethostname(),
        "python_version": platform.python_version(),
        "platform": platform.system(),
        "timestamp": datetime.datetime.now().strftime("%Y-%m-%d %H:%M:%S"),
    }
    return render_template("index.html", **info)

@app.route("/health")
def health():
    """Endpoint sprawdzenia stanu aplikacji — używany przez load balancery i orchestratory."""
    return jsonify({
        "status": "ok",
        "version": APP_VERSION,
        "environment": APP_ENV,
        "timestamp": datetime.datetime.utcnow().isoformat() + "Z"
    }), 200

@app.route("/api/info")
def api_info():
    """Punkt końcowy API zwracający informacje o środowisku uruchomieniowym."""
    return jsonify({
        "app_name": APP_NAME,
        "version": APP_VERSION,
        "environment": APP_ENV,
        "hostname": socket.gethostname(),
        "python": platform.python_version(),
    })

if __name__ == "__main__":
    port = int(os.getenv("PORT", 5000))
    debug = APP_ENV == "development"
    app.run(host="0.0.0.0", port=port, debug=debug)
```

Utwórz plik `templates/index.html`:

```html
<!DOCTYPE html>
<html lang="pl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>{{ app_name }}</title>
    <style>
        * { box-sizing: border-box; margin: 0; padding: 0; }
        body {
            font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", sans-serif;
            background: #0f172a;
            color: #e2e8f0;
            min-height: 100vh;
            display: flex;
            align-items: center;
            justify-content: center;
            padding: 2rem;
        }
        .card {
            background: #1e293b;
            border: 1px solid #334155;
            border-radius: 12px;
            padding: 2.5rem;
            max-width: 640px;
            width: 100%;
        }
        h1 { font-size: 1.5rem; color: #38bdf8; margin-bottom: 0.5rem; }
        .badge {
            display: inline-block;
            padding: 0.2rem 0.7rem;
            border-radius: 99px;
            font-size: 0.75rem;
            font-weight: 600;
            margin-bottom: 1.5rem;
        }
        .badge-dev { background: #854d0e; color: #fef08a; }
        .badge-prod { background: #14532d; color: #86efac; }
        table { width: 100%; border-collapse: collapse; }
        td { padding: 0.6rem 0; border-bottom: 1px solid #334155; }
        td:first-child { color: #94a3b8; width: 40%; }
        td:last-child { font-family: monospace; color: #f1f5f9; }
        .footer { margin-top: 1.5rem; font-size: 0.8rem; color: #64748b; text-align: center; }
    </style>
</head>
<body>
    <div class="card">
        <h1>{{ app_name }}</h1>
        <span class="badge {{ 'badge-prod' if environment == 'production' else 'badge-dev' }}">
            {{ environment }}
        </span>
        <table>
            <tr><td>Wersja</td><td>{{ version }}</td></tr>
            <tr><td>Hostname kontenera</td><td>{{ hostname }}</td></tr>
            <tr><td>Python</td><td>{{ python_version }}</td></tr>
            <tr><td>System (kontener)</td><td>{{ platform }}</td></tr>
            <tr><td>Czas serwera</td><td>{{ timestamp }}</td></tr>
        </table>
        <div class="footer">
            DevOps & Virtualization Lab — WSKZ |
            <a href="/health" style="color:#38bdf8">/health</a> ·
            <a href="/api/info" style="color:#38bdf8">/api/info</a>
        </div>
    </div>
</body>
</html>
```

Utwórz plik `requirements.txt`:

```
flask==3.1.0
gunicorn==22.0.0
```

### Krok 3 — Dockerfile: definicja obrazu

Utwórz plik `Dockerfile` w katalogu głównym projektu:

```dockerfile
# syntax=docker/dockerfile:1
# Projekt 2. Konteneryzacja małej usługi biznesowej

# ─── Etap 1: Obraz bazowy ────────────────────────────────────────────────────
# python:3.12-slim to oficjalny obraz Python oparty na Debianie Bookworm w wersji
# minimalnej. Znacznie mniejszy niż pełny obraz (python:3.12), nie zawiera
# zbędnych narzędzi deweloperskich, co zmniejsza powierzchnię ataku.
FROM python:3.12-slim AS base

# ─── Etap 2: Zmienne środowiskowe konfiguracyjne ─────────────────────────────
# PYTHONDONTWRITEBYTECODE: wyłącza generowanie plików .pyc (cache bajtkodu)
# PYTHONUNBUFFERED: wyłącza buforowanie stdout/stderr — logi widoczne natychmiast
# PIP_NO_CACHE_DIR: pip nie zachowuje pobieranych pakietów — mniejszy obraz
ENV PYTHONDONTWRITEBYTECODE=1 \
    PYTHONUNBUFFERED=1 \
    PIP_NO_CACHE_DIR=1 \
    PIP_DISABLE_PIP_VERSION_CHECK=1

# ─── Etap 3: Użytkownik bez uprawnień administracyjnych ──────────────────────
# Uruchamianie procesu aplikacji jako root wewnątrz kontenera jest złą praktyką.
# Tworzymy dedykowanego użytkownika systemowego.
RUN groupadd --gid 1001 appgroup && \
    useradd --uid 1001 --gid appgroup --shell /bin/bash --no-create-home appuser

# ─── Etap 4: Katalog roboczy ─────────────────────────────────────────────────
WORKDIR /app

# ─── Etap 5: Instalacja zależności Python ────────────────────────────────────
# Kopiowanie samego requirements.txt PRZED skopiowaniem kodu aplikacji.
# Dzięki temu ta kosztowna warstwa jest cachowana — przy kolejnych buildach,
# gdy zmieniamy tylko kod aplikacji (nie zależności), Docker/Podman użyje cache.
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

# ─── Etap 6: Kod aplikacji ───────────────────────────────────────────────────
COPY app/ ./app/
COPY templates/ ./templates/
COPY static/ ./static/

# ─── Etap 7: Uprawnienia i właściciel plików ─────────────────────────────────
RUN chown -R appuser:appgroup /app

# ─── Etap 8: Przełączenie na niepriwilegowanego użytkownika ──────────────────
USER appuser

# ─── Etap 9: Port i punkt wejścia ────────────────────────────────────────────
# EXPOSE jest deklaratywne — informuje o porcie, ale nie otwiera go automatycznie.
# Port rzeczywiście otwierany jest przez -p w docker run.
EXPOSE 5000

# Healthcheck: Docker/Podman co 30 sekund sprawdza, czy aplikacja odpowiada.
# Jeśli 3 próby z rzędu się nie powiodą — kontener oznaczany jako "unhealthy".
HEALTHCHECK --interval=30s --timeout=5s --start-period=10s --retries=3 \
    CMD python -c "import urllib.request; urllib.request.urlopen('http://localhost:5000/health')"

# Gunicorn jako serwer WSGI — lepszy od wbudowanego serwera deweloperskiego Flask.
# -w 2: dwa procesy robocze
# -b 0.0.0.0:5000: nasłuchiwanie na wszystkich interfejsach, port 5000
CMD ["gunicorn", "-w", "2", "-b", "0.0.0.0:5000", "app.main:app"]
```

Utwórz plik `.dockerignore`:

```
# .dockerignore — pliki wykluczone z kontekstu budowania
# (analogicznie do .gitignore)

.git
.gitignore
__pycache__
*.pyc
*.pyo
*.pyd
.Python
.env
.env.*
*.env
venv/
.venv/
env/
*.egg-info/
dist/
build/
.pytest_cache/
.mypy_cache/
.coverage
htmlcov/
*.log
README.md
docker-compose*.yml
```

### Krok 4 — Budowanie obrazu

```bash
# Budowanie obrazu z tagiem
docker build -t firma/panel-wewnetrzny:1.0 .

# Podman — identyczna komenda
podman build -t firma/panel-wewnetrzny:1.0 .

# Szczegółowy widok procesu budowania (BuildKit output)
docker build --progress=plain -t firma/panel-wewnetrzny:1.0 .
```

```bash
# Analiza zbudowanego obrazu
docker images firma/panel-wewnetrzny

# Szczegółowe informacje o warstwach
docker history firma/panel-wewnetrzny:1.0

# Inspekcja metadanych obrazu
docker inspect firma/panel-wewnetrzny:1.0 | head -80

# Analiza warstw i ich rozmiarów (narzędzie zewnętrzne dive — Arch: pacman -S dive)
# dive firma/panel-wewnetrzny:1.0
```

### Krok 5 — Uruchamianie i testowanie

```bash
# Uruchomienie w trybie interaktywnym (widać logi, Ctrl+C zatrzymuje)
docker run --rm \
  -p 5000:5000 \
  --name panel-test \
  firma/panel-wewnetrzny:1.0
```

```bash
# Uruchomienie w tle (daemon mode) ze zmiennymi środowiskowymi
docker run -d \
  -p 5000:5000 \
  --name panel-dev \
  -e APP_NAME="Panel Wewnętrzny — Dev" \
  -e APP_ENV="development" \
  -e APP_VERSION="1.0.0" \
  firma/panel-wewnetrzny:1.0

# Weryfikacja działania
docker ps
curl http://localhost:5000
curl http://localhost:5000/health
curl http://localhost:5000/api/info | python3 -m json.tool
```

```bash
# Monitorowanie działającego kontenera
docker logs panel-dev           # Logi (stdout/stderr aplikacji)
docker logs -f panel-dev        # Logi w trybie follow (na żywo)
docker stats panel-dev          # Zużycie CPU i RAM w czasie rzeczywistym
docker top panel-dev            # Lista procesów wewnątrz kontenera
docker inspect panel-dev        # Pełne metadane uruchomionego kontenera
```

```bash
# Wejście do uruchomionego kontenera (diagnostyka)
docker exec -it panel-dev bash
docker exec
# Wewnątrz kontenera
whoami                  # powinno zwrócić: appuser (nie root!)
ls -la /app
ps aux                  # lista procesów (tylko gunicorn)
cat /etc/os-release     # wersja systemu w kontenerze
exit
```

### Krok 6 — Wolumeny: trwałe przechowywanie danych

Kontener jest niemutowalny — wszelkie zmiany wewnątrz znikają po jego usunięciu. Wolumeny rozwiązują ten problem dla danych, które muszą przeżyć cykl życia kontenera (bazy danych, pliki użytkownika, logi).

```bash
# Named volume — zarządzany przez Docker/Podman
docker volume create panel-dane

# Uruchomienie kontenera z podłączonym wolumenem
docker run -d \
  -p 5000:5000 \
  --name panel-prod \
  -v panel-dane:/app/data \
  -e APP_ENV="production" \
  firma/panel-wewnetrzny:1.0

# Informacje o wolumenie (lokalizacja na dysku hosta)
docker volume inspect panel-dane

# Lista wolumenów
docker volume ls

# Bind mount — montowanie katalogu hosta (przydatne przy deweloperowaniu)
docker run -d \
  -p 5001:5000 \
  --name panel-bindmount \
  -v $(pwd)/app:/app/app:ro \
  firma/panel-wewnetrzny:1.0
# :ro = read-only; kontener nie może modyfikować plików hosta
```

### Krok 7 — Demonstracja warstw i cachowania

```bash
# Pierwsza budowa — wszystkie warstwy od podstaw
time docker build -t firma/panel-wewnetrzny:1.0 .

# Zmiana wyłącznie kodu aplikacji (np. zmień treść w app/main.py)
# — nie dotykamy requirements.txt
echo "# Komentarz" >> app/main.py

# Ponowna budowa — warstwy 1–5 z cache, tylko 6+ przebudowane
time docker build -t firma/panel-wewnetrzny:1.1 .

# Porównanie czasów — różnica wynika z cachowania warstw zależności
```

---

### Wariant B — FastAPI: asynchroniczny serwer API

**Kiedy FastAPI zamiast Flask?**
Flask jest synchroniczny — jeden request blokuje wątek serwera do momentu zwrócenia odpowiedzi. FastAPI opiera się na ASGI i `asyncio`, obsługując wiele żądań współbieżnie w jednym wątku. W praktyce oznacza to wyższą przepustowość przy operacjach I/O-bound (zapytania do bazy, zewnętrzne API). FastAPI generuje też automatyczną dokumentację OpenAPI (Swagger UI) — bez dodatkowego kodu.

**Kiedy FastAPI pasuje do projektu:**

- API REST z wieloma równoczesnymi klientami
- Mikroserwis komunikujący się z bazą danych lub innymi serwisami
- Projekt, który ma być dokumentowany i testowany przez Swagger UI

Utwórz plik `app/api.py`:

```python
"""
Mikroserwis REST API — FastAPI
Projekt 2. Konteneryzacja małej usługi biznesowej
DevOps & Virtualization Lab — WSKZ
"""

import os
import datetime
import socket
from contextlib import asynccontextmanager
from typing import Optional

from fastapi import FastAPI, HTTPException, Query
from fastapi.responses import JSONResponse
from pydantic import BaseModel


# ─── Konfiguracja ────────────────────────────────────────────────────────────
APP_NAME    = os.getenv("APP_NAME", "Mikroserwis API")
APP_VERSION = os.getenv("APP_VERSION", "1.0.0")
APP_ENV     = os.getenv("APP_ENV", "development")

# Prosta baza danych w pamięci (demonstracja — w produkcji: PostgreSQL)
_tasks_db: dict[int, dict] = {}
_next_id: int = 1


# ─── Modele danych (Pydantic — automatyczna walidacja i dokumentacja) ─────────
class TaskCreate(BaseModel):
    title: str
    description: Optional[str] = None
    priority: int = 1

class Task(BaseModel):
    id: int
    title: str
    description: Optional[str]
    priority: int
    created_at: str
    done: bool = False


# ─── Cykl życia aplikacji (lifespan) ─────────────────────────────────────────
@asynccontextmanager
async def lifespan(app: FastAPI):
    # Kod wykonywany przy starcie aplikacji
    print(f"[start] {APP_NAME} v{APP_VERSION} @ {APP_ENV}")
    yield
    # Kod wykonywany przy zatrzymaniu
    print("[stop] Zamykanie aplikacji")


# ─── Inicjalizacja FastAPI ────────────────────────────────────────────────────
app = FastAPI(
    title=APP_NAME,
    version=APP_VERSION,
    description="Przykładowy mikroserwis REST API w kontenerze — DevOps Lab WSKZ",
    lifespan=lifespan,
    docs_url="/docs",       # Swagger UI dostępny pod /docs
    redoc_url="/redoc",     # ReDoc pod /redoc
)


# ─── Endpointy ────────────────────────────────────────────────────────────────
@app.get("/health", tags=["System"])
async def health():
    """Sprawdzenie stanu aplikacji — używane przez load balancery i orchestratory."""
    return {
        "status": "ok",
        "version": APP_VERSION,
        "environment": APP_ENV,
        "hostname": socket.gethostname(),
        "timestamp": datetime.datetime.utcnow().isoformat() + "Z",
    }

@app.get("/tasks", response_model=list[Task], tags=["Tasks"])
async def list_tasks(done: Optional[bool] = Query(None, description="Filtruj po statusie")):
    """Zwraca listę zadań, opcjonalnie filtrowaną po statusie wykonania."""
    tasks = list(_tasks_db.values())
    if done is not None:
        tasks = [t for t in tasks if t["done"] == done]
    return tasks

@app.post("/tasks", response_model=Task, status_code=201, tags=["Tasks"])
async def create_task(task: TaskCreate):
    """Tworzy nowe zadanie."""
    global _next_id
    new_task = {
        "id": _next_id,
        "title": task.title,
        "description": task.description,
        "priority": task.priority,
        "created_at": datetime.datetime.utcnow().isoformat() + "Z",
        "done": False,
    }
    _tasks_db[_next_id] = new_task
    _next_id += 1
    return new_task

@app.patch("/tasks/{task_id}/done", response_model=Task, tags=["Tasks"])
async def mark_done(task_id: int):
    """Oznacza zadanie jako wykonane."""
    if task_id not in _tasks_db:
        raise HTTPException(status_code=404, detail=f"Zadanie {task_id} nie istnieje")
    _tasks_db[task_id]["done"] = True
    return _tasks_db[task_id]

@app.delete("/tasks/{task_id}", status_code=204, tags=["Tasks"])
async def delete_task(task_id: int):
    """Usuwa zadanie."""
    if task_id not in _tasks_db:
        raise HTTPException(status_code=404, detail=f"Zadanie {task_id} nie istnieje")
    del _tasks_db[task_id]
```

Zaktualizuj `requirements.txt` dla wariantu FastAPI:

```
fastapi==0.115.0
uvicorn[standard]==0.30.6
```

Utwórz `Dockerfile.fastapi`:

```dockerfile
# syntax=docker/dockerfile:1
FROM python:3.12-slim AS base

ENV PYTHONDONTWRITEBYTECODE=1 \
    PYTHONUNBUFFERED=1 \
    PIP_NO_CACHE_DIR=1

RUN groupadd --gid 1001 appgroup && \
    useradd --uid 1001 --gid appgroup --no-create-home appuser

WORKDIR /app

COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

COPY app/ ./app/

RUN chown -R appuser:appgroup /app
USER appuser

EXPOSE 8000

HEALTHCHECK --interval=30s --timeout=5s --start-period=10s --retries=3 \
    CMD python -c "import urllib.request; urllib.request.urlopen('http://localhost:8000/health')"

# uvicorn: serwer ASGI dla FastAPI
# --workers 2: dwa procesy robocze
# --host 0.0.0.0: nasłuchiwanie na wszystkich interfejsach
CMD ["uvicorn", "app.api:app", "--host", "0.0.0.0", "--port", "8000", "--workers", "2"]
```

```bash
# Budowanie i uruchomienie wariantu FastAPI
docker build -f Dockerfile.fastapi -t firma/mikroserwis-api:1.0 .
docker run -d \
  -p 8000:8000 \
  --name api-dev \
  -e APP_NAME="Mikroserwis Zadań" \
  -e APP_ENV="development" \
  firma/mikroserwis-api:1.0

# Weryfikacja
curl http://localhost:8000/health | python3 -m json.tool

# Swagger UI — dokumentacja API wygenerowana automatycznie
# Otwórz w przeglądarce: http://localhost:8000/docs

# Test tworzenia zadania
curl -s -X POST http://localhost:8000/tasks \
  -H "Content-Type: application/json" \
  -d '{"title": "Skonfigurować monitoring", "priority": 2}' \
  | python3 -m json.tool

# Lista zadań
curl -s http://localhost:8000/tasks | python3 -m json.tool

# Oznaczenie jako wykonane
curl -s -X PATCH http://localhost:8000/tasks/1/done | python3 -m json.tool
```

---

### Wariant C — Skrypt wsadowy Python bez frameworka webowego

Nie każda konteneryzowana aplikacja to serwer HTTP. Równie częstym przypadkiem użycia są skrypty wsadowe (batch jobs): przetwarzanie plików, generowanie raportów, migracje danych, synchronizacja z zewnętrznym API. Kontener zapewnia powtarzalność środowiska uruchomieniowego i izolację zależności bez potrzeby instalowania czegokolwiek na hoście.

Utwórz plik `app/job.py`:

```python
"""
Skrypt wsadowy — generowanie raportu CSV
Projekt 2. Konteneryzacja małej usługi biznesowej
DevOps & Virtualization Lab — WSKZ
"""

import os
import sys
import csv
import datetime
import random
import pathlib
import logging

logging.basicConfig(
    level=logging.INFO,
    format="%(asctime)s [%(levelname)s] %(message)s",
    datefmt="%Y-%m-%d %H:%M:%S",
)
log = logging.getLogger(__name__)


def generate_report(output_dir: str, num_records: int = 100) -> pathlib.Path:
    """
    Generuje przykładowy raport sprzedaży w formacie CSV.
    W realnym projekcie: zapytanie do bazy danych, API zewnętrznego systemu itp.
    """
    output_path = pathlib.Path(output_dir)
    output_path.mkdir(parents=True, exist_ok=True)

    filename = output_path / f"raport_{datetime.date.today()}.csv"
    produkty = ["Laptop", "Monitor", "Klawiatura", "Mysz", "Słuchawki", "Kamera"]

    log.info("Generowanie raportu: %s (%d rekordów)", filename, num_records)

    with open(filename, "w", newline="", encoding="utf-8") as f:
        writer = csv.DictWriter(f, fieldnames=["data", "produkt", "ilosc", "cena", "wartosc"])
        writer.writeheader()

        total = 0.0
        for i in range(num_records):
            produkt = random.choice(produkty)
            ilosc   = random.randint(1, 20)
            cena    = round(random.uniform(50, 3000), 2)
            wartosc = round(ilosc * cena, 2)
            total  += wartosc
            writer.writerow({
                "data":    (datetime.date.today() - datetime.timedelta(days=random.randint(0, 30))).isoformat(),
                "produkt": produkt,
                "ilosc":   ilosc,
                "cena":    cena,
                "wartosc": wartosc,
            })

    log.info("Raport gotowy. Łączna wartość: %.2f PLN", total)
    return filename


if __name__ == "__main__":
    output_dir  = os.getenv("OUTPUT_DIR", "/app/output")
    num_records = int(os.getenv("NUM_RECORDS", "100"))

    log.info("=== Start zadania wsadowego ===")
    report_file = generate_report(output_dir, num_records)
    log.info("=== Koniec zadania. Plik: %s ===", report_file)
    sys.exit(0)
```

Utwórz `Dockerfile.job`:

```dockerfile
# syntax=docker/dockerfile:1
# Obraz dla zadań wsadowych — startuje, wykonuje zadanie, kończy działanie
FROM python:3.12-slim

ENV PYTHONDONTWRITEBYTECODE=1 \
    PYTHONUNBUFFERED=1 \
    PIP_NO_CACHE_DIR=1 \
    OUTPUT_DIR=/app/output \
    NUM_RECORDS=100

RUN useradd --uid 1001 --no-create-home appuser
WORKDIR /app

COPY requirements-job.txt .
RUN pip install --no-cache-dir -r requirements-job.txt

COPY app/job.py ./app/job.py
RUN mkdir -p /app/output && chown -R appuser /app

USER appuser

# Kontener nie nasłuchuje — uruchamia się, wykonuje zadanie i kończy
CMD ["python", "-m", "app.job"]
```

Plik `requirements-job.txt`:

```
# Dla tego przykładu brak zewnętrznych zależności
# W realnym projekcie: pandas, requests, psycopg2-binary, openpyxl itp.
```

```bash
# Budowanie obrazu zadania wsadowego
docker build -f Dockerfile.job -t firma/raport-job:1.0 .

# Uruchomienie jednorazowe — kontener startuje, wykonuje zadanie i kończy
# Wyniki zapisywane do wolumenu na hoście
docker run --rm \
  -v $(pwd)/output:/app/output \
  -e NUM_RECORDS=250 \
  firma/raport-job:1.0

# Sprawdzenie wygenerowanego pliku
ls -lh output/
head -5 output/raport_*.csv

# Uruchamianie cykliczne przez cron hosta
# Dodaj do crontab: crontab -e
# 0 6 * * 1-5  docker run --rm -v /data/raporty:/app/output firma/raport-job:1.0
```

---

## 6. Tutorial II — Aplikacja wielokontenerowa z Docker Compose

**Cel:** Zdefiniowanie architektury wielousługowej w pliku `compose.yml`, demonstracja komunikacji między kontenerami przez wewnętrzną sieć oraz zarządzania danymi przez named volumes.

**Kontekst biznesowy:** Rozszerzamy panel wewnętrzny o bazę danych PostgreSQL do przechowywania logów i cache Redis do sesji. To typowa architektura trójwarstwowa: warstwa prezentacji (Flask), dane (PostgreSQL) i cache (Redis).

---

### Krok 1 — Rozszerzenie aplikacji o bazę danych i cache

Zaktualizuj `requirements.txt`:

```
flask==3.1.0
gunicorn==22.0.0
psycopg2-binary==2.9.9
redis==5.0.4
```

Utwórz plik `app/db.py`:

```python
"""
Warstwa dostępu do danych — przykład połączenia z PostgreSQL i Redis
"""

import os
import datetime
import psycopg2
import redis as redis_lib

# Parametry połączeń pobierane ze zmiennych środowiskowych
DB_CONFIG = {
    "host":     os.getenv("DB_HOST", "localhost"),
    "port":     int(os.getenv("DB_PORT", "5432")),
    "dbname":   os.getenv("DB_NAME", "panel"),
    "user":     os.getenv("DB_USER", "panel"),
    "password": os.getenv("DB_PASSWORD", ""),
}

REDIS_CONFIG = {
    "host": os.getenv("REDIS_HOST", "localhost"),
    "port": int(os.getenv("REDIS_PORT", "6379")),
    "db":   int(os.getenv("REDIS_DB", "0")),
}


def get_db_connection():
    """Nawiązuje połączenie z bazą danych PostgreSQL."""
    return psycopg2.connect(**DB_CONFIG)


def get_redis_connection():
    """Nawiązuje połączenie z Redis."""
    return redis_lib.Redis(**REDIS_CONFIG, decode_responses=True)


def init_db():
    """Inicjalizacja schematu bazy danych."""
    conn = get_db_connection()
    cur = conn.cursor()
    cur.execute("""
        CREATE TABLE IF NOT EXISTS access_log (
            id        SERIAL PRIMARY KEY,
            timestamp TIMESTAMPTZ DEFAULT NOW(),
            endpoint  VARCHAR(255),
            method    VARCHAR(10),
            status    INTEGER
        )
    """)
    conn.commit()
    cur.close()
    conn.close()


def log_access(endpoint: str, method: str, status: int):
    """Zapisuje wpis do logu dostępu."""
    try:
        conn = get_db_connection()
        cur = conn.cursor()
        cur.execute(
            "INSERT INTO access_log (endpoint, method, status) VALUES (%s, %s, %s)",
            (endpoint, method, status)
        )
        conn.commit()
        cur.close()
        conn.close()
    except Exception:
        pass   # W środowisku bez bazy danych: nie przerywamy działania aplikacji


def get_visit_count() -> int:
    """Pobiera i inkrementuje licznik odwiedzin z Redis."""
    try:
        r = get_redis_connection()
        return r.incr("panel:visit_count")
    except Exception:
        return -1  # Redis niedostępny
```

### Krok 2 — Definicja aplikacji wielokontenerowej (compose.yml)

Utwórz plik `compose.yml` w katalogu głównym projektu:

```yaml
# compose.yml
# Projekt 2. Konteneryzacja małej usługi biznesowej
# Architektura: aplikacja Flask + baza danych PostgreSQL + cache Redis

name: panel-biznesowy

services:

  # ─── Usługa: aplikacja webowa ───────────────────────────────────────────────
  app:
    build:
      context: .
      dockerfile: Dockerfile
    image: firma/panel-wewnetrzny:1.0
    container_name: panel-app
    restart: unless-stopped

    # Zmienne środowiskowe — konfiguracja aplikacji i połączeń z usługami
    environment:
      APP_NAME: "Panel Wewnętrzny — Produkcja"
      APP_ENV: "production"
      APP_VERSION: "1.0.0"
      # Dane do bazy — nazwa hosta to nazwa usługi w sieci compose
      DB_HOST: postgres
      DB_PORT: "5432"
      DB_NAME: panel
      DB_USER: panel_user
      DB_PASSWORD: ${DB_PASSWORD}   # Pobierane z pliku .env — nie wpisujemy haseł w YAML
      # Redis
      REDIS_HOST: redis
      REDIS_PORT: "6379"

    ports:
      - "5000:5000"

    # Kolejność startu: aplikacja startuje po bazie i cache
    # UWAGA: depends_on kontroluje kolejność uruchomienia usług, nie gotowość
    # do przyjmowania połączeń. Do sprawdzenia gotowości służy healthcheck.
    depends_on:
      postgres:
        condition: service_healthy
      redis:
        condition: service_healthy

    networks:
      - frontend
      - backend

    # Healthcheck aplikacji
    healthcheck:
      test: ["CMD", "python", "-c",
             "import urllib.request; urllib.request.urlopen('http://localhost:5000/health')"]
      interval: 30s
      timeout: 5s
      start_period: 15s
      retries: 3

  # ─── Usługa: baza danych PostgreSQL ─────────────────────────────────────────
  postgres:
    image: postgres:16-alpine
    container_name: panel-postgres
    restart: unless-stopped

    environment:
      POSTGRES_DB: panel
      POSTGRES_USER: panel_user
      POSTGRES_PASSWORD: ${DB_PASSWORD}
      # Konfiguracja wydajności PostgreSQL dla małego serwera
      POSTGRES_INITDB_ARGS: "--encoding=UTF8 --locale=pl_PL.UTF-8"

    volumes:
      # Dane bazy na named volume — przeżyją restart i usunięcie kontenera
      - postgres-data:/var/lib/postgresql/data
      # Skrypt inicjalizacji bazy (uruchamiany przy pierwszym starcie)
      - ./scripts/init-db.sql:/docker-entrypoint-initdb.d/01-init.sql:ro

    # PostgreSQL nie jest dostępny z zewnątrz (brak sekcji ports: dla bezpieczeństwa)
    networks:
      - backend

    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U panel_user -d panel"]
      interval: 10s
      timeout: 5s
      start_period: 20s
      retries: 5

  # ─── Usługa: cache Redis ─────────────────────────────────────────────────────
  redis:
    image: redis:7-alpine
    container_name: panel-redis
    restart: unless-stopped

    # Konfiguracja Redis: persistence wyłączony (cache — dane mogą przepaść)
    command: redis-server --maxmemory 128mb --maxmemory-policy allkeys-lru --save ""

    volumes:
      - redis-data:/data

    # Redis nie jest dostępny z zewnątrz
    networks:
      - backend

    healthcheck:
      test: ["CMD", "redis-cli", "ping"]
      interval: 10s
      timeout: 3s
      start_period: 10s
      retries: 3

# ─── Wolumeny ────────────────────────────────────────────────────────────────
volumes:
  postgres-data:
    driver: local
  redis-data:
    driver: local

# ─── Sieci ───────────────────────────────────────────────────────────────────
networks:
  # Sieć frontendowa: aplikacja ↔ świat zewnętrzny
  frontend:
    driver: bridge

  # Sieć backendowa: aplikacja ↔ baza ↔ cache; bez dostępu z zewnątrz
  backend:
    driver: bridge
    internal: true   # Kontenery w tej sieci nie mają dostępu do internetu
```

### Krok 3 — Plik .env i zarządzanie sekretami

Nigdy nie wpisujemy haseł i kluczy bezpośrednio w plikach konfiguracyjnych śledzonych przez Git.

```bash
# Utwórz plik .env w katalogu projektu
cat > .env << 'EOF'
# Zmienne środowiskowe dla docker compose
# UWAGA: ten plik NIE MOŻE być commitowany do repozytorium!
DB_PASSWORD=BezpieczneHasloDoBaseyCzerwiec2026
EOF

# Upewnij się, że .env jest w .gitignore
echo ".env" >> .gitignore
echo "*.env" >> .gitignore
```

```bash
# Utwórz katalog skryptów inicjalizacyjnych
mkdir scripts

cat > scripts/init-db.sql << 'EOF'
-- Skrypt inicjalizacji bazy danych
-- Uruchamiany automatycznie przy pierwszym starcie kontenera PostgreSQL

CREATE EXTENSION IF NOT EXISTS "uuid-ossp";

-- Tabela logów dostępu
CREATE TABLE IF NOT EXISTS access_log (
    id        SERIAL PRIMARY KEY,
    timestamp TIMESTAMPTZ DEFAULT NOW(),
    endpoint  VARCHAR(255) NOT NULL,
    method    VARCHAR(10)  NOT NULL,
    status    INTEGER      NOT NULL
);

CREATE INDEX IF NOT EXISTS idx_access_log_timestamp ON access_log(timestamp);
CREATE INDEX IF NOT EXISTS idx_access_log_endpoint  ON access_log(endpoint);

COMMENT ON TABLE access_log IS 'Log dostępu do panelu administracyjnego';
EOF
```

### Krok 4 — Uruchamianie i zarządzanie

```bash
# Uruchomienie wszystkich usług
docker compose up -d

# Alternatywnie z wymuszeniem przebudowania obrazów
docker compose up -d --build

# Status usług
docker compose ps

# Logi wszystkich usług (ostatnie 50 wierszy)
docker compose logs --tail=50

# Logi konkretnej usługi w trybie follow
docker compose logs -f app

# Statystyki zasobów
docker stats panel-app panel-postgres panel-redis
```

```bash
# Weryfikacja działania
curl http://localhost:5000
curl http://localhost:5000/health | python3 -m json.tool

# Bezpośrednie połączenie z PostgreSQL przez kontener
docker compose exec postgres \
  psql -U panel_user -d panel -c "SELECT * FROM access_log LIMIT 10;"

# Bezpośrednie połączenie z Redis
docker compose exec redis redis-cli ping
docker compose exec redis redis-cli get "panel:visit_count"

# Wejście do kontenera aplikacji
docker compose exec app bash
```

```bash
# Zatrzymanie (zachowuje wolumeny i sieć)
docker compose stop

# Uruchomienie po zatrzymaniu
docker compose start

# Usunięcie kontenerów (zachowuje wolumeny)
docker compose down

# Usunięcie kontenerów i wolumenów (usuwa wszystkie dane!)
docker compose down --volumes

# Usunięcie wszystkiego, łącznie z obrazami
docker compose down --volumes --rmi all
```

### Krok 5 — Skalowanie i aktualizacja

```bash
# Skalowanie usługi app do 3 instancji (wymaga usunięcia container_name z compose.yml)
docker compose up -d --scale app=3
docker compose ps

# Aktualizacja aplikacji bez przestoju
docker compose pull app               # Pobierz nowy obraz
docker compose up -d --no-deps app    # Zrestartuj tylko usługę app

# Rollback — uruchomienie poprzedniej wersji
# Zmień obraz w compose.yml: firma/panel-wewnetrzny:1.0
docker compose up -d --no-deps app
```

---

## 7. Tutorial III — Podman w trybie rootless: konteneryzacja bezpieczna domyślnie

**Cel:** Demonstracja filozofii bezpieczeństwa Podmana, uruchomienie stosu wielousługowego bez uprawnień administracyjnych, integracja z systemd dla automatycznego zarządzania kontenerami.

**System:** AlmaLinux 9 (lub Fedora) — naturalny ekosystem Podmana.

---

### Krok 1 — Weryfikacja konfiguracji rootless

```bash
# Sprawdzenie mapowania UID — kluczowe dla trybu rootless
cat /etc/subuid | grep $USER
# Oczekiwany wynik: przemek:100000:65536
# To zakres UID, które użytkownik może mapować wewnątrz kontenera

cat /etc/subgid | grep $USER

# Jeśli brak wpisów — dodaj ręcznie
sudo usermod --add-subuids 100000-165535 --add-subgids 100000-165535 $USER
podman system migrate
```

```bash
# Weryfikacja, że Podman działa bez sudo
podman run --rm hello-world

# Sprawdzenie, jako kto działa proces kontenera z perspektywy hosta
podman run -d --name test-uprawnienia alpine sleep 60
ps aux | grep sleep   # proces widoczny jako Twój użytkownik, nie root
podman rm -f test-uprawnienia
```

### Krok 2 — Uruchomienie stosu z podman-compose

```bash
# Instalacja podman-compose (jeśli nie zainstalowany)
sudo dnf install -y podman-compose
# lub przez pip:
pip3 install --user podman-compose

# Uruchomienie — identyczne komendy jak Docker Compose
podman-compose up -d

# Status
podman-compose ps
podman ps

# Logi
podman-compose logs -f app
```

### Krok 3 — Generowanie usług systemd dla automatycznego startu

W odróżnieniu od Dockera, Podman integruje się natywnie z systemd — kontenery i pody mogą być zarządzane przez systemd użytkownika (bez uprawnień root).

```bash
# Uruchom kontener (przykład: Redis)
podman run -d \
  --name panel-redis \
  --restart unless-stopped \
  redis:7-alpine \
  redis-server --maxmemory 128mb

# Wygeneruj plik unit systemd dla tego kontenera
podman generate systemd \
  --name panel-redis \
  --files \
  --new
# --new: kontener będzie tworzony od podstaw przy każdym starcie usługi

# Zainstaluj jako usługę użytkownika (nie wymaga sudo)
mkdir -p ~/.config/systemd/user/
cp container-panel-redis.service ~/.config/systemd/user/

# Przeładuj konfigurację systemd i włącz usługę
systemctl --user daemon-reload
systemctl --user enable --now container-panel-redis.service

# Weryfikacja
systemctl --user status container-panel-redis.service
podman ps
```

```bash
# Automatyczny start po logowaniu użytkownika (nawet bez aktywnej sesji)
loginctl enable-linger $USER
# Bez tej komendy kontenery zatrzymują się przy wylogowaniu
```

### Krok 4 — Pody Podmana (architektura Kubernetes-like)

Podman obsługuje pody — grupy kontenerów współdzielące przestrzeń nazw sieci. Kontenery w jednym podzie komunikują się przez `localhost`.

```bash
# Utwórz pod dla stosu aplikacji
podman pod create \
  --name panel-pod \
  --publish 5000:5000

# Uruchom kontenery wewnątrz podu
podman run -d \
  --pod panel-pod \
  --name panel-redis-pod \
  redis:7-alpine

podman run -d \
  --pod panel-pod \
  --name panel-app-pod \
  -e REDIS_HOST=localhost \
  firma/panel-wewnetrzny:1.0

# Status
podman pod ps
podman ps

# Logi wszystkich kontenerów w podzie
podman pod logs panel-pod

# Zatrzymanie i usunięcie podu (i wszystkich jego kontenerów)
podman pod stop panel-pod
podman pod rm panel-pod
```

### Krok 5 — Generowanie manifestu Kubernetes z Podmana

Jedną z unikalnych możliwości Podmana jest eksport konfiguracji uruchomionego podu do formatu manifestu Kubernetes:

```bash
# Wygeneruj manifest Kubernetes YAML z uruchomionego podu
podman generate kube panel-pod > panel-pod-kube.yaml

# Podejrzyj wygenerowany manifest
cat panel-pod-kube.yaml

# Uruchom z manifestu Kubernetes (lokalnie, przez Podman)
podman play kube panel-pod-kube.yaml
```

Ta funkcjonalność umożliwia płynne przejście od lokalnego środowiska Podmana do środowiska Kubernetes (Projekt 8 koła) bez przepisywania konfiguracji.

---

## 8. Tutorial IV — Kontener jako środowisko wykonawcze

**Cel:** Zrozumienie i praktyczne zastosowanie kontenera nie jako długodziałającej usługi, lecz jako izolowanego, jednorazowego lub interaktywnego środowiska uruchomieniowego. Jest to jeden z niedocenianych, a bardzo użytecznych wzorców konteneryzacji.

**Kontekst:** Programista pracuje nad kilkoma projektami wymagającymi różnych wersji Pythona (3.9, 3.11, 3.12) i różnych zestawów bibliotek. Instalowanie wszystkiego globalnie na hoście prowadzi do konfliktów. Wirtualne środowiska (`venv`) rozwiązują problem zależności, ale nie wersji interpretera. Kontenery rozwiązują obydwa problemy jednocześnie — i nie wymagają żadnej instalacji na hoście poza runtimem kontenerowym.

---

### 8.1. Model: kontener efemeryczny vs. kontener trwały

Kontenery dzielimy na dwa fundamentalne wzorce użytkowania:

| Wzorzec                       | Czas życia             | Flaga  | Przykład użycia                       |
|-------------------------------|------------------------|--------|---------------------------------------|
| **Trwały (daemon)**           | Godziny, dni, tygodnie | `-d`   | Serwer webowy, baza danych, cache     |
| **Efemeryczny (jednorazowy)** | Sekundy do minut       | `--rm` | Skrypt, kompilacja, test, interpreter |

Flaga `--rm` powoduje automatyczne usunięcie kontenera (nie obrazu) po zakończeniu działania procesu. Jest to kluczowa flaga dla kontenerów efemerycznych — nie zostawiają po sobie śmieci.

```bash
# Kontener trwały — działa w tle, trzeba go ręcznie zatrzymać
docker run -d --name moj-serwer nginx
docker stop moj-serwer && docker rm moj-serwer

# Kontener efemeryczny — usuwa się sam po zakończeniu
docker run --rm python:3.12-slim python --version
# Obraz pozostaje, kontener znika automatycznie
```

---

### 8.2. Interpreter Python w kontenerze — interaktywna sesja

Bez instalowania Pythona na hoście, bez konfigurowania `venv` — dostęp do dowolnej wersji interpretera w izolowanym środowisku:

```bash
# Interaktywna sesja Python 3.12 (REPL)
docker run --rm -it python:3.12-slim python
# -i = interaktywny (stdin otwarty)
# -t = pseudo-TTY (terminal)
# Efekt: jesteś w >>> Python REPL wewnątrz kontenera

>>> import sys; print(sys.version)
>>> import platform; print(platform.python_implementation())
>>> exit()
```

```bash
# Porównanie wersji Python bez instalowania ich na hoście
docker run --rm python:3.9-slim  python --version
docker run --rm python:3.11-slim python --version
docker run --rm python:3.12-slim python --version
docker run --rm python:3.13-slim python --version

# Wszystkie powyższe komendy pobierają obrazy (jednorazowo),
# uruchamiają interpreter, wypisują wersję i usuwają kontener.
```

```bash
# Interaktywna powłoka bash w kontenerze Python
docker run --rm -it python:3.12-slim bash

# Wewnątrz kontenera:
python --version
pip install requests   # instalacja pakietu (tylko wewnątrz kontenera, nie na hoście)
python -c "import requests; print(requests.get('https://httpbin.org/get').status_code)"
exit
# Po exit: kontener usunięty, pip install znika bez śladu na hoście
```

**Kluczowa obserwacja:** po wyjściu z kontenera nie ma żadnego śladu po zainstalowanym pakiecie `requests` na systemie hosta. Instalacja istniała wyłącznie w zapisywalnej warstwie kontenera, która została usunięta razem z kontenerem przy fladze `--rm`.

---

### 8.3. Uruchamianie skryptów hosta w kontenerze — bind mount

Kontener może wykonać skrypt znajdujący się na dysku hosta — bez kopiowania go do obrazu, bez przebudowywania obrazu. Mechanizm to bind mount: katalog hosta montowany do systemu plików kontenera.

```bash
# Struktura na hoście:
mkdir ~/skrypty-python
cat > ~/skrypty-python/analiza.py << 'EOF'
import sys
import json
import datetime

def analiza(dane: list) -> dict:
    if not dane:
        return {"blad": "Brak danych"}
    return {
        "liczba_elementow": len(dane),
        "suma": sum(dane),
        "srednia": round(sum(dane) / len(dane), 4),
        "minimum": min(dane),
        "maksimum": max(dane),
        "czas_analizy": datetime.datetime.now().isoformat(),
    }

if __name__ == "__main__":
    dane = [float(x) for x in sys.argv[1:]]
    wynik = analiza(dane)
    print(json.dumps(wynik, ensure_ascii=False, indent=2))
EOF
```

```bash
# Uruchomienie skryptu hosta wewnątrz kontenera Python
# -v $(pwd)/skrypty-python:/skrypty = montowanie katalogu hosta
# -w /skrypty = katalog roboczy wewnątrz kontenera
docker run --rm \
  -v ~/skrypty-python:/skrypty:ro \
  -w /skrypty \
  python:3.12-slim \
  python analiza.py 10 20 30 40 50

# Wynik (JSON) wypisywany na stdout:
# {
#   "liczba_elementow": 5,
#   "suma": 150.0,
#   "srednia": 30.0,
#   ...
# }
```

```bash
# Instalacja bibliotek tylko na czas wykonania — bez trwałych skutków
docker run --rm \
  -v ~/skrypty-python:/skrypty:ro \
  -w /skrypty \
  python:3.12-slim \
  sh -c "pip install -q pandas && python skrypt-z-pandas.py"

# Po zakończeniu: pandas nie jest zainstalowany nigdzie na hoście
```

---

### 8.4. Izolacja środowisk per projekt — bez konfliktów zależności

Praktyczny scenariusz: dwa projekty wymagają konfliktujących bibliotek.

```bash
# Projekt A: Python 3.9 + Django 3.2 (stara wersja, utrzymywana)
docker run --rm -it \
  -v ~/projekt-a:/app \
  -w /app \
  python:3.9-slim \
  sh -c "pip install -q django==3.2 && python manage.py shell"

# Projekt B: Python 3.12 + Django 5.0 (nowa wersja, nowy projekt)
docker run --rm -it \
  -v ~/projekt-b:/app \
  -w /app \
  python:3.12-slim \
  sh -c "pip install -q django==5.0 && python manage.py shell"

# Oba działają na tym samym hoście, bez konfliktów, bez virtualenv
```

Aby nie pisać za każdym razem długiej komendy, tworzymy alias lub dedykowany obraz:

```bash
# Alias w ~/.bashrc lub ~/.zshrc
alias py39='docker run --rm -it -v $(pwd):/app -w /app python:3.9-slim python'
alias py312='docker run --rm -it -v $(pwd):/app -w /app python:3.12-slim python'

# Użycie
py39 --version
py312 moj_skrypt.py
```

---

### 8.5. Obraz z preinstalowanymi zależnościami projektu

Podejście z instalowaniem bibliotek przy każdym uruchomieniu ma wadę: `pip install` uruchamia się za każdym razem. Rozwiązanie: obraz z preinstalowanymi zależnościami projektu.

Utwórz `Dockerfile.dev`:

```dockerfile
# syntax=docker/dockerfile:1
# Obraz deweloperski — interpreter + preinstalowane zależności projektu
# Używany jako środowisko wykonawcze, nie jako usługa długodziałająca

FROM python:3.12-slim

ENV PYTHONDONTWRITEBYTECODE=1 \
    PYTHONUNBUFFERED=1

WORKDIR /app

COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

# Domyślna komenda: interpreter interaktywny
# Nadpisywana przy uruchomieniu przez argument CMD
CMD ["python"]
```

```bash
# Zbuduj obraz środowiska deweloperskiego
docker build -f Dockerfile.dev -t dev-env:python312 .

# Interaktywny interpreter z preinstalowanymi bibliotekami
docker run --rm -it \
  -v $(pwd):/app \
  dev-env:python312

# Uruchomienie konkretnego skryptu
docker run --rm \
  -v $(pwd):/app \
  dev-env:python312 \
  python skrypt.py

# Uruchomienie testów jednostkowych
docker run --rm \
  -v $(pwd):/app \
  dev-env:python312 \
  python -m pytest tests/ -v

# Lint kodu
docker run --rm \
  -v $(pwd):/app \
  dev-env:python312 \
  python -m ruff check .
```

---

### 8.6. Zastosowanie w CI/CD — efemeryczne środowisko budowania

Kontener jako środowisko wykonawcze jest fundamentem nowoczesnych potoków CI/CD. W systemach takich jak GitHub Actions, Forgejo Actions czy GitLab CI każdy krok pipeline'u uruchamiany jest w efemerycznym kontenerze:

```yaml
# Przykład: .forgejo/workflows/test.yml
# Automatyczne testowanie kodu po każdym push (Projekt 3 koła)

name: Testy jednostkowe

on: [push, pull_request]

jobs:
  test:
    runs-on: ubuntu-latest
    container:
      image: python:3.12-slim   # Każdy job działa w świeżym kontenerze
    steps:
      - uses: actions/checkout@v4

      - name: Instalacja zależności
        run: pip install -r requirements.txt

      - name: Testy
        run: python -m pytest tests/ -v --tb=short

      - name: Sprawdzenie jakości kodu
        run: |
          pip install ruff
          ruff check .
```

Każde uruchomienie pipeline'u tworzy świeży kontener z czystym środowiskiem — nie ma ryzyka, że poprzednie uruchomienie pozostawiło jakieś pliki lub stan wpływający na wyniki testów. Po zakończeniu joba kontener jest usuwany.

---

### 8.7. Debugowanie środowiska w kontenerze produkcyjnym

Czasem konieczne jest wejście do działającego kontenera produkcyjnego w celu diagnostyki:

```bash
# Wejście do działającego kontenera
docker exec -it panel-app bash

# Jeśli kontener nie ma bash (np. distroless lub alpine):
docker exec -it panel-app sh

# Diagnostyka bez modyfikowania kontenera produkcyjnego:
# Uruchom nowy kontener z tego samego obrazu i zamontuj dane produkcji
docker run --rm -it \
  --volumes-from panel-app \
  --network container:panel-app \
  python:3.12-slim \
  bash
# Widzisz wolumeny i sieć kontenera produkcyjnego, ale w świeżym kontenerze

# Kopiowanie pliku z/do kontenera
docker cp panel-app:/app/logs/app.log ./debug-app.log
docker cp ./poprawka.py panel-app:/app/app/main.py
```

---

### 8.8. Podsumowanie wzorca

| Przypadek użycia                   | Komenda                                                      | Kiedy stosować                    |
|------------------------------------|--------------------------------------------------------------|-----------------------------------|
| Jednorazowe sprawdzenie biblioteki | `docker run --rm python:3.x python -c "import X"`            | Szybka weryfikacja bez instalacji |
| Skrypt jednorazowy z plikami hosta | `docker run --rm -v $(pwd):/app python:3.x python skrypt.py` | Batch job, raportowanie           |
| Interaktywna sesja debugowania     | `docker run --rm -it python:3.x bash`                        | Eksperymenty, nauka               |
| Środowisko projektowe              | Obraz z `requirements.txt` + bind mount kodu                 | Codzienna praca nad projektem     |
| CI/CD job                          | Kontener w pipeline (Projekt 3 koła)                         | Automatyczne testy i buildy       |
| Różne wersje Python                | Osobny obraz per wersja                                      | Obsługa wielu projektów           |

---

## 9. Bezpieczeństwo kontenerów — zagadnienia podstawowe

### 8.1. Zasada minimalnych uprawnień

```dockerfile
# NIEPOPRAWNIE: uruchomienie jako root (domyślne, jeśli nie określono)
FROM python:3.12-slim
CMD ["python", "app.py"]

# POPRAWNIE: dedykowany użytkownik bez uprawnień
FROM python:3.12-slim
RUN useradd --uid 1001 --no-create-home appuser
USER appuser
CMD ["python", "app.py"]
```

### 8.2. Minimalizacja obrazu bazowego

```dockerfile
# Pełny obraz Debian (~900 MB po instalacji Pythona)
FROM python:3.12

# Slim — minimalne Debian (~150 MB)
FROM python:3.12-slim

# Alpine — minimalne Alpine (~50 MB, ale inny libc — musl zamiast glibc)
FROM python:3.12-alpine

# Distroless — tylko runtime, brak powłoki, brak menedżera pakietów (~30 MB)
# Produkowane przez Google, bardzo bezpieczne, ale trudniejsze w debugowaniu
FROM gcr.io/distroless/python3-debian12
```

### 8.3. Skanowanie obrazów pod kątem podatności

```bash
# Trivy — narzędzie do skanowania obrazów (Arch: pacman -S trivy, lub przez brew)
trivy image firma/panel-wewnetrzny:1.0

# Wynik zawiera listę znanych podatności (CVE) w obrazie bazowym i zainstalowanych pakietach
# Kategorie: CRITICAL, HIGH, MEDIUM, LOW, UNKNOWN

# Docker Scout (wymaga konta Docker Hub)
docker scout cves firma/panel-wewnetrzny:1.0
```

### 8.4. Sekrety — czego nie robić

```dockerfile
# NIGDY nie wpisuj sekretów do Dockerfile
# Nawet usunięta warstwa jest widoczna w historii obrazu!
RUN export DB_PASSWORD="tajne123"    # ŹLE — widoczne w docker history

# NIGDY nie kopiuj pliku .env do obrazu
COPY .env /app/.env                  # ŹLE — sekrety w obrazie

# POPRAWNIE: sekrety przez zmienne środowiskowe przy uruchomieniu
docker run -e DB_PASSWORD="tajne123" firma/panel-wewnetrzny:1.0

# POPRAWNIE: sekrety przez Docker Secrets (w środowisku Swarm)
docker secret create db_password - <<< "tajne123"
```

### 8.5. Ograniczanie zasobów

```bash
# Ograniczenie CPU i pamięci RAM
docker run -d \
  --cpus="1.0" \
  --memory="512m" \
  --memory-swap="512m" \
  --name panel-limited \
  firma/panel-wewnetrzny:1.0

# Weryfikacja limitów
docker inspect panel-limited | grep -A5 "HostConfig" | grep -E "Memory|Cpu"
docker stats panel-limited
```

---

## 10. Wymagania projektowe i kryteria oceny

### 10.1. Minimalne wymagania techniczne

Projekt spełniający wymagania podstawowe obejmuje:

1. **Działający** `Dockerfile` zgodny z dobrymi praktykami:
   - Niepriwilegowany użytkownik aplikacji
   - Poprawna kolejność warstw (zoptymalizowane cachowanie)
   - Plik `.dockerignore`
   - Komentarze wyjaśniające kluczowe decyzje
2. **Uruchomienie usługi** z co najmniej jedną z poniższych właściwości:
   - Konfiguracja przez zmienne środowiskowe (bez hardkodowania wartości)
   - Endpoint `/health` lub analogiczny punkt weryfikacji stanu
   - Wolumen dla danych wymagających trwałości
3. **Plik** `compose.yml` z co najmniej dwiema usługami i opisaną siecią wewnętrzną
4. **Repozytorium** w organizacji `wskz-devops-lab` na GitHubie z kompletną konfiguracją i plikiem `README.md`

### 9.2. Wymagania rozszerzone (poziom zaawansowany)

- Multi-stage build w `Dockerfile` (oddzielenie środowiska budowania od produkcyjnego)
- Skanowanie obrazu narzędziem Trivy z analizą wyników
- Integracja z systemd (Podman) lub automatyczne uruchamianie po restarcie systemu
- Demonstracja procesu aktualizacji bez przestoju usługi

### 9.3. Struktura repozytorium projektu

```
projekt-02/
├── app/
│   ├── main.py
│   └── db.py
├── templates/
│   └── index.html
├── static/
├── scripts/
│   └── init-db.sql
├── Dockerfile
├── .dockerignore
├── compose.yml
├── requirements.txt
├── .env.example         # Przykładowy plik .env BEZ wartości sekretów
├── .gitignore           # Zawiera .env i *.env
└── README.md
```

### 9.4. Scenariusz prezentacji (5–10 minut)

**Część 1 — Kontekst (1 min):**  
Przedstaw wybrany scenariusz biznesowy — co konteneryzujesz i dlaczego to ma sens w realiach firmowych.

**Część 2 — Architektura (2 min):**  
Omów strukturę `compose.yml`: ile usług, jak podzielone sieci, gdzie dane przechowywane w wolumenach. Pokaż, dlaczego baza danych nie jest dostępna z zewnątrz.

**Część 3 — Demo (5 min):**

```bash
# Sekwencja demonstracyjna
docker compose up -d
docker compose ps
curl http://localhost:5000/health
docker compose logs --tail=20
docker compose exec postgres psql -U panel_user -d panel -c "SELECT COUNT(*) FROM access_log;"
docker compose stats --no-stream
```

**Część 4 — Bezpieczeństwo (1 min):**  
Pokaż, że aplikacja działa jako niepriwilegowany użytkownik: `docker compose exec app whoami`

**Część 5 — Wnioski:**  
Co sprawiło największą trudność, co zrobiłbyś inaczej przy ponownej realizacji.

---

## 11. Materiały źródłowe i dokumentacja

### Dokumentacja oficjalna

| Zasób                 | Adres                                        | Zakres                           |
|-----------------------|----------------------------------------------|----------------------------------|
| Docker Documentation  | https://docs.docker.com/                     | Pełna dokumentacja Docker        |
| Compose Specification | https://compose-spec.io/                     | Specyfikacja formatu compose.yml |
| Podman Documentation  | https://docs.podman.io/                      | Pełna dokumentacja Podmana       |
| Buildah Documentation | https://buildah.io/                          | Budowanie obrazów bez demona     |
| OCI Image Spec        | https://github.com/opencontainers/image-spec | Standard formatu obrazu          |

### Dobre praktyki i przewodniki

| Zasób                    | Adres                                                                              | Zakres                             |
|--------------------------|------------------------------------------------------------------------------------|------------------------------------|
| Docker Best Practices    | https://docs.docker.com/develop/develop-images/dockerfile_best-practices/          | Oficjalne zalecenia dla Dockerfile |
| Snyk Container Security  | https://snyk.io/learn/docker-security/                                             | Bezpieczeństwo kontenerów          |
| OWASP Docker Cheat Sheet | https://cheatsheetseries.owasp.org/cheatsheets/Docker_Security_Cheat_Sheet.html    | Lista kontrolna bezpieczeństwa     |
| Podman rootless tutorial | https://github.com/containers/podman/blob/main/docs/tutorials/rootless_tutorial.md | Konfiguracja trybu rootless        |

### Środowiska ćwiczeniowe (bez instalacji lokalnej)

| Platforma           | Adres                              | Opis                                    |
|---------------------|------------------------------------|-----------------------------------------|
| Play with Docker    | https://labs.play-with-docker.com/ | 4 godziny bezpłatnego środowiska Docker |
| KillerCoda — Docker | https://killercoda.com/docker      | Interaktywne scenariusze                |
| KillerCoda — Podman | https://killercoda.com/podman      | Scenariusze Podmana                     |

### Narzędzia pomocnicze

| Narzędzie      | Opis                                                  | Instalacja                                         |
|----------------|-------------------------------------------------------|----------------------------------------------------|
| `dive`         | Analiza warstw obrazu i identyfikacja zbędnych plików | `pacman -S dive` / `brew install dive`             |
| `trivy`        | Skanowanie obrazów pod kątem podatności CVE           | `pacman -S trivy` / `brew install trivy`           |
| `ctop`         | Terminal UI do monitorowania kontenerów               | `pacman -S ctop`                                   |
| `lazydocker`   | Terminal UI dla Docker/Podman                         | `pacman -S lazydocker` / `brew install lazydocker` |
| Podman Desktop | GUI dla Podmana (Windows/macOS/Linux)                 | https://podman-desktop.io                          |

### Ściągawka komend

```bash
# Zarządzanie obrazami
docker images                          # lista lokalnych obrazów
docker pull IMAGE:TAG                  # pobranie obrazu z rejestru
docker push IMAGE:TAG                  # wysłanie obrazu do rejestru
docker build -t NAME:TAG .             # budowanie obrazu
docker rmi IMAGE                       # usunięcie obrazu
docker image prune -a                  # usunięcie wszystkich nieużywanych obrazów
docker history IMAGE                   # historia warstw obrazu

# Zarządzanie kontenerami
docker run -d -p HOST:CONT NAME IMAGE  # uruchomienie w tle
docker ps                              # lista działających kontenerów
docker ps -a                           # lista wszystkich kontenerów
docker stop CONTAINER                  # zatrzymanie (SIGTERM)
docker kill CONTAINER                  # zatrzymanie natychmiastowe (SIGKILL)
docker rm CONTAINER                    # usunięcie kontenera
docker logs -f CONTAINER               # logi w trybie follow
docker exec -it CONTAINER bash         # interaktywna powłoka
docker inspect CONTAINER               # szczegółowe metadane
docker stats                           # monitorowanie zasobów

# Docker Compose
docker compose up -d                   # uruchomienie wszystkich usług
docker compose up -d --build           # z przebudowaniem obrazów
docker compose down                    # zatrzymanie i usunięcie kontenerów
docker compose down -v                 # + usunięcie wolumenów
docker compose ps                      # status usług
docker compose logs -f SERVICE         # logi usługi
docker compose exec SERVICE CMD        # komenda w usłudze
docker compose pull                    # aktualizacja obrazów

# Wolumeny i sieci
docker volume ls                       # lista wolumenów
docker volume inspect VOL              # szczegóły wolumenu
docker volume rm VOL                   # usunięcie wolumenu
docker network ls                      # lista sieci
docker network inspect NET             # szczegóły sieci
```

---

*Projekt 2. Konteneryzacja małej usługi biznesowej — materiały koła DevOps & Virtualization Lab, WSKZ*  
*Kontakt: [nauczanie@pm.me](mailto:nauczanie@pm.me) · Konsultacje: https://chmura.zarnecki.org/apps/calendar/appointment/Pk86wK62KEGr*
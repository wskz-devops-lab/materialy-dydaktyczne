# Projekt 3. Automatyczny build po zmianach w repozytorium

**DevOps & Virtualization Lab — WSKZ**  
Prowadzący: Przemysław Żarnecki · Wersja: 1.0 · Czerwiec 2026

---

## Streszczenie

Niniejszy dokument stanowi kompletne opracowanie merytoryczne dla Projektu 3 realizowanego w ramach koła naukowego DevOps & Virtualization Lab. Celem projektu jest zbudowanie realnego, „produkcyjnego" scenariusza automatyzacji: serwer wykrywa zmianę w repozytorium, pobiera nową wersję kodu, wykonuje build, uruchamia testy, przygotowuje kopię zapasową poprzedniej wersji, wdraża nową i wysyła powiadomienie o wyniku całego procesu. W razie niepowodzenia potrafi wrócić do poprzedniego, sprawnego stanu (rollback).

Projekt świadomie wykracza poza demonstrację pojedynczego skryptu. Uczestnik buduje łańcuch, w którym każde ogniwo — wykrycie zmiany, pobranie kodu, testy, backup, wdrożenie, powiadomienie, rollback — jest osobno zrozumiałe i osobno testowalne. Dokument obejmuje podstawy teoretyczne CI/CD, kontekst zastosowań biznesowych, przegląd stosu narzędziowego z uzasadnieniem doboru oraz trzy kompletne ścieżki realizacji, uwzględniające różny poziom zaawansowania i różne środowiska pracy uczestników.

> **Gotowe repozytorium demonstracyjne koła ([`demo-cicd-actions`](https://github.com/wskz-devops-lab/demo-cicd-actions)):**  
> W jednym repozytorium organizacji `wskz-devops-lab` zebraliśmy oba poziomy realizacji Projektu 3:
> - **Poziom 1 (Start):** lekki przykład `rocket_telemetry.py` + `pytest` dla **GitHub Actions** (`.github/workflows/ci.yml`), własnego runnera **Forgejo** (`.forgejo/workflows/ci.yml`) oraz **Cloudflare Workers**.
> - **Poziom 2 (Pełny projekt DevSecOps & Release Flow `dev → main`):** katalog [`testy_bezpieczenstwa_aplikacji/`](https://github.com/wskz-devops-lab/demo-cicd-actions/tree/main/testy_bezpieczenstwa_aplikacji) — kompletna aplikacja FastAPI + JS z 6 narzędziami bezpieczeństwa (Pytest, Ruff, Bandit, Semgrep AST + Git baseline, Gitleaks, Trivy SCA/Config/Image/SBOM CycloneDX, DAST/OWASP ZAP), obrazami **Distroless / Chainguard** oraz produkcyjnym przepływem `dev → main` bez duplikacji testów, z auto-rollbackiem i powiadomieniami na **Zulipa**.

---

---

## 1. Podstawy teoretyczne CI/CD

### 1.1. Czym jest CI, czym jest CD

**Continuous Integration (CI, ciągła integracja)** to praktyka, w której zmiany w kodzie są często scalane do wspólnego repozytorium, a każde scalenie automatycznie wyzwala budowanie i testowanie. Zamiast integrować pracę wielu osób raz na tydzień w bólach, integruje się ją wielokrotnie dziennie, w małych porcjach — a maszyna natychmiast sprawdza, czy nic się nie zepsuło.

**Continuous Delivery / Continuous Deployment (CD)** to naturalne przedłużenie CI. *Delivery* oznacza, że po udanym buildzie i testach artefakt jest automatycznie przygotowany do wdrożenia (wystarczy jeden ręczny „klik"). *Deployment* idzie krok dalej — wdrożenie na środowisko docelowe następuje w pełni automatycznie, bez udziału człowieka.

W tym projekcie realizujemy głównie **CI + Continuous Deployment na środowisko laboratoryjne**, ponieważ chcemy zobaczyć cały łańcuch od commitu do działającej usługi.

### 1.2. Pipeline jako pojęcie centralne

Pipeline (potok) to zdefiniowana sekwencja etapów, przez które przechodzi każda zmiana kodu. Typowy potok:

```
commit → wykrycie zmiany → pobranie kodu → build → testy →
   → backup poprzedniej wersji → wdrożenie → weryfikacja → powiadomienie
                                     │
                                     └── (jeśli błąd) → rollback → powiadomienie
```

Kluczowa własność dobrego pipeline'u: **każdy etap może zawieść, a system musi wiedzieć, co wtedy zrobić.** Etap testów pada → nie wdrażamy. Wdrożenie pada → wracamy do backupu. To odróżnia pipeline od zwykłego skryptu „zrób wszystko po kolei".

### 1.3. Idempotencja i powtarzalność

Dobrze zaprojektowany pipeline jest **powtarzalny**: uruchomiony dwukrotnie na tym samym commicie daje ten sam wynik. Jest też w miarę **idempotentny** w warstwie wdrożeniowej — ponowne wdrożenie tej samej wersji nie psuje działającego środowiska. Te własności sprawiają, że wdrożeniom można ufać, a to jest cała stawka w tym projekcie.

### 1.4. Trigger — co wyzwala pipeline

Pipeline musi zostać czymś wyzwolony. Najczęstsze wyzwalacze:

- **Push do gałęzi** — najpopularniejszy; każdy `git push` na wskazaną gałąź (np. `main`) uruchamia potok.
- **Pull/Merge request** — build i testy przed scaleniem, żeby nie wpuścić zepsutego kodu.
- **Webhook** — repozytorium wysyła żądanie HTTP POST na wskazany adres w momencie zdarzenia. To mechanizm, który pozwala zewnętrznemu serwerowi „dowiedzieć się", że coś się zmieniło.
- **Harmonogram (cron)** — np. nocny build.
- **Ręczne wyzwolenie** — przycisk „uruchom" w interfejsie.

W tym projekcie poznamy dwa podejścia: **natywny runner CI** (**GitHub Actions** w organizacji `wskz-devops-lab` lub nasz laboratoryjny **Forgejo Actions**, wyzwalany push'em) oraz **własny odbiornik webhooków** (serwer, który sami stawiamy i który reaguje na POST z repozytorium).

---

## 2. Motywacja biznesowa — dlaczego firmy automatyzują wdrożenia

### 2.1. Koszt wdrożenia ręcznego

Wdrożenie ręczne wygląda niewinnie: zaloguj się na serwer, `git pull`, zrestartuj usługę. Problem w tym, że:

- **Człowiek się myli** — pominięty krok, zła gałąź, brak restartu usługi, wdrożenie w piątek o 17:00.
- **Nie ma śladu** — kto wdrożył, co, kiedy i czy testy przeszły? Zwykle nie wiadomo.
- **Brak powtarzalności** — dwie osoby wdrażają na dwa różne sposoby.
- **Brak backupu** — gdy nowa wersja nie działa, nie ma prostego powrotu.

Automatyzacja zamienia to w jeden przewidywalny proces, ten sam za każdym razem, z logiem i możliwością cofnięcia.

### 2.2. Realne scenariusze firmowe

**Scenariusz A — Agencja z kilkoma stronami klientów.**  
Kilkanaście stron opartych na wspólnym silniku. Zmiana w silniku musi trafić na wszystkie. Ręcznie to godziny pracy i pewność, że gdzieś coś się rozjedzie. Pipeline: push do repozytorium silnika → build → wdrożenie na wszystkie instancje → powiadomienie na kanał zespołu.

**Scenariusz B — Wewnętrzne narzędzie firmowe.**  
Panel administracyjny używany przez 40 osób. Każda aktualizacja musi być bezpieczna: backup bazy i poprzedniej wersji przed wdrożeniem, testy przed puszczeniem na produkcję, automatyczny rollback jeśli endpoint zdrowia nie odpowiada.

**Scenariusz C — Zespół deweloperski z gałęzią** `main` **jako źródłem prawdy.**  
Zasada: to, co jest w `main`, jest wdrożone na staging. Każdy merge do `main` automatycznie aktualizuje środowisko staging, na którym testerzy sprawdzają zmiany. Ludzie nie dotykają serwera — dotyka go pipeline.

### 2.3. Czego uczy ten projekt w kategoriach zawodowych

Umiejętność zbudowania i utrzymania pipeline'u to jedna z najczęściej wymienianych kompetencji w ogłoszeniach o pracę DevOps. Nie chodzi o znajomość jednego konkretnego narzędzia, lecz o **zrozumienie łańcucha**: wyzwalacz → build → test → artefakt → wdrożenie → obserwacja → reakcja na błąd. Kto rozumie ten łańcuch, przeniesie go między GitLab CI, GitHub Actions, Forgejo Actions, Jenkinsem czy własnym skryptem.

---

## 3. Przegląd i porównanie narzędzi

### 3.1. Dwie drogi realizacji

W tym projekcie stają obok siebie dwa podejścia, które w praktyce firmowej się uzupełniają:

- **Gotowy system CI (runner + workflow w YAML).** Repozytorium samo uruchamia zadania na podstawie pliku konfiguracyjnego. Na GitHubie jest to **GitHub Actions** (a na własnym serwerze koła **Forgejo Actions** o niemal identycznej składni). Mniej kodu do napisania, standard branżowy, łatwo przenieść wiedzę.
- **Własny odbiornik webhooków.** Sami stawiamy mały serwer HTTP, który nasłuchuje zdarzeń z repozytorium i uruchamia nasz skrypt. Więcej pracy, ale pełne zrozumienie, co dzieje się „pod maską" każdego systemu CI.

Warto poznać oba: pierwsze pokazuje, jak wygląda praca w realnym zespole, drugie odsłania mechanikę, którą tamto ukrywa.

### 3.2. Tabela porównawcza

| Narzędzie / podejście          | Rola w projekcie                                  | Zalety                                                              | Ograniczenia                                                                       |
|--------------------------------|---------------------------------------------------|---------------------------------------------------------------------|------------------------------------------------------------------------------------|
| **GitHub / Forgejo Actions**   | Natywne CI/CD w repozytorium                      | Standard branżowy, YAML, brak własnej infrastruktury na GitHubie    | Do wdrożeń na własny serwer potrzebny klucz SSH (kodowany w Base64)                |
| **Własny webhook receiver**    | Odbiór zdarzeń + uruchomienie pipeline'u          | Pełna kontrola i zrozumienie, dowolna logika                        | Trzeba samemu zadbać o bezpieczeństwo i niezawodność                               |
| **Shell scripting**            | Spoiwo pipeline'u (build, backup, deploy)         | Wszędzie dostępny, prosty, przejrzysty                              | Trudniejszy w utrzymaniu przy rozroście                                            |
| **Docker**                     | Powtarzalny build i uruchomienie usługi           | Izolacja, „u mnie działa" znika                                     | Wymaga zainstalowanego runtime na targecie                                         |
| **Ansible**                    | Wdrożenie, backup, rollback w sposób deklaratywny | Idempotencja, czytelność, skalowanie na wiele maszyn                | Krzywa wejścia, składnia YAML/Jinja                                                |
| **Zulip Bot API**              | Powiadomienia o statusie                          | Natychmiastowa informacja w dedykowanym wątku (`dev i testy` / `produkcja`) | Wymaga klucza bota (`ZULIP_BOT_API_KEY`)                                   |
| **E-mail (SMTP)**              | Powiadomienia awaryjne                            | Uniwersalny, nie wymaga dodatkowej platformy                        | Konfiguracja SMTP, ryzyko trafienia do spamu                                       |

### 3.3. Rekomendacja ścieżki dla uczestnika

```
Początkujący w CI/CD        → Tutorial I (GitHub / Forgejo Actions)    [wejście łagodne]
Chcę zrozumieć mechanikę    → Tutorial II (własny webhook + shell)     [wejście średnie]
Interesuje mnie deployment  → Tutorial III (Ansible + backup + rollback) [rozszerzenie]
Chcę pełny DevSecOps        → demo-cicd-actions/testy_bezpieczenstwa_aplikacji [dev -> main]
```

Ambitny uczestnik realizuje wszystkie trzy i łączy je: GitHub Actions wykrywa zmianę, uruchamia testy bezpieczeństwa na gałęzi `dev`, a po scaleniu do `main` buduje obrazy Distroless i wdraża je przez Ansible / SSH z auto-rollbackiem.

---

## 4. Anatomia pipeline'u — siedem ogniw łańcucha

Zanim przejdziemy do tutoriali, rozłóżmy pipeline na ogniwa. Każde z nich zrealizujemy osobno w kolejnych ścieżkach.

**Ogniwo 1 — Wykrycie zmiany.**  
Repozytorium sygnalizuje zdarzenie (push). Realizacja: trigger workflow (Tutorial I) lub webhook POST (Tutorial II).

**Ogniwo 2 — Pobranie kodu.**  
Środowisko wykonawcze pobiera aktualną wersję (`git clone` / `git pull` / `actions/checkout`).

**Ogniwo 3 — Build.**  
Zbudowanie artefaktu: obraz Docker, spakowana aplikacja, skompilowany plik. Powtarzalny, oparty na zapisanej definicji.

**Ogniwo 4 — Testy.**  
Uruchomienie testów. Wynik decyduje, czy idziemy dalej. Test pada → pipeline zatrzymuje się przed wdrożeniem.

**Ogniwo 5 — Backup poprzedniej wersji.**  
Przed nadpisaniem działającej wersji zapisujemy jej stan (obraz, katalog, dump bazy). To warunek możliwości rollbacku.

**Ogniwo 6 — Wdrożenie.**  
Podmiana wersji: uruchomienie nowego kontenera, przełączenie symlinku, restart usługi.

**Ogniwo 7 — Weryfikacja i reakcja.**  
Sprawdzenie, czy nowa wersja żyje (np. endpoint `/health`). Jeśli tak → powiadomienie o sukcesie. Jeśli nie → rollback z backupu (ogniwo 5) i powiadomienie o błędzie.

Cały projekt polega na złożeniu tych siedmiu ogniw w jeden pewny łańcuch.

---

## 5. Przygotowanie środowiska pracy

### 5.1. Wymagania wstępne

Do realizacji projektu potrzebujesz:

- Konta na **GitHubie** w organizacji **`wskz-devops-lab`** z dodanym kluczem SSH — patrz [instrukcja instalacji zestawu minimalnego](../start/zestaw-minimalny.md).
- Zainstalowanego **Git** ze skonfigurowanym `user.name` i `user.email`.
- Zainstalowanego **Docker** lub **Podman** (build i uruchomienie usługi).
- Maszyny docelowej („serwera") — w labie wystarczy **maszyna wirtualna** z Linuksem albo lokalny host. W Tutorialu III użyjemy VM jako celu wdrożenia.
- Do Tutorialu III dodatkowo **Ansible** (na maszynie sterującej) i dostęp SSH z kluczem do celu.

### 5.2. Aplikacja demonstracyjna

We wszystkich ścieżkach używamy tej samej, celowo prostej aplikacji — małego serwisu webowego z endpointem zdrowia. Dzięki temu skupiamy się na pipeline, a nie na aplikacji.

```bash
mkdir projekt-03 && cd projekt-03

# Aplikacja: prosty serwis z endpointem zdrowia
cat > app.py << 'EOF'
from flask import Flask, jsonify

app = Flask(__name__)
VERSION = "1.0.0"

@app.route("/")
def index():
    return jsonify(message="Serwis koła DevOps", version=VERSION)

@app.route("/health")
def health():
    return jsonify(status="ok", version=VERSION), 200

if __name__ == "__main__":
    app.run(host="0.0.0.0", port=5000)
EOF

cat > requirements.txt << 'EOF'
Flask==3.0.0
EOF

# Test jednostkowy — sprawdza endpoint zdrowia
cat > test_app.py << 'EOF'
import unittest
from app import app

class TestApp(unittest.TestCase):
    def setUp(self):
        self.client = app.test_client()

    def test_health(self):
        r = self.client.get("/health")
        self.assertEqual(r.status_code, 200)
        self.assertEqual(r.get_json()["status"], "ok")

    def test_index(self):
        r = self.client.get("/")
        self.assertEqual(r.status_code, 200)
        self.assertIn("version", r.get_json())

if __name__ == "__main__":
    unittest.main()
EOF

# Obraz kontenera
cat > Dockerfile << 'EOF'
FROM python:3.12-slim
WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY . .
EXPOSE 5000
# Nieuprzywilejowany użytkownik
RUN useradd -m appuser
USER appuser
CMD ["python", "app.py"]
EOF

cat > .dockerignore << 'EOF'
__pycache__/
*.pyc
.git/
.env
EOF

cat > .gitignore << 'EOF'
__pycache__/
*.pyc
.env
*.env
backups/
EOF
```

### 5.3. Inicjalizacja repozytorium

```bash
git init
git add .
git commit -m "Projekt 3: aplikacja demonstracyjna z endpointem zdrowia"

# Utwórz repozytorium przez Inkubator Projektów w Issues (lub ręcznie w organizacji wskz-devops-lab), potem:
git remote add origin git@github.com:wskz-devops-lab/projekt-03-TWOJ_LOGIN.git
git branch -M main
git push -u origin main
```

---

## 6. Tutorial I — GitHub Actions (oraz Forgejo Actions): natywne CI/CD

### 6.1. Kontekst

**GitHub Actions** to wbudowany system CI/CD w każdym repozytorium organizacji `wskz-devops-lab` (własny serwer koła Forgejo używa niemal identycznej składni). W tej ścieżce repozytorium samo, po każdym push'u, pobierze kod, zbuduje obraz i uruchomi testy.

> Gotowe przykłady w `demo-cicd-actions`: w repozytorium [`wskz-devops-lab/demo-cicd-actions`](https://github.com/wskz-devops-lab/demo-cicd-actions) znajdziesz zarówno prosty workflow `.github/workflows/ci.yml`, jak i pełny przepływ **`dev → main`** (`.github/workflows/04_ci_dev_bramki_jakosci.yml` + `05_cd_main_distroless_release.yml`).

### 6.2. Włączenie Actions w repozytorium

W interfejsie GitHuba: zakładka **Actions** (jeśli robisz Forka, kliknij *I understand my workflows, go ahead and enable them*).

### 6.3. Definicja workflow

```bash
mkdir -p .github/workflows

cat > .github/workflows/ci.yml << 'EOF'
name: CI - build i testy

on:
  push:
    branches: [ main ]
  pull_request:
    branches: [ main ]

jobs:
  build-and-test:
    runs-on: ubuntu-latest
    steps:
      - name: Pobranie kodu
        uses: actions/checkout@v4

      - name: Konfiguracja Pythona
        uses: actions/setup-python@v5
        with:
          python-version: "3.12"

      - name: Instalacja zależności
        run: pip install -r requirements.txt

      - name: Uruchomienie testów
        run: python -m unittest test_app -v

      - name: Budowanie obrazu kontenera
        run: docker build -t projekt-03:${{ github.sha }} .
EOF

git add .github/workflows/ci.yml
git commit -m "CI: workflow build i testy (GitHub Actions)"
git push
```

### 6.4. Obserwacja przebiegu

Po push'u wejdź do repozytorium na GitHubie → zakładka **Actions**. Zobaczysz uruchomiony przebieg z kolejnymi krokami. Kliknięcie w krok pokazuje log. Zielony znaczek = sukces; czerwony = któryś krok zawiódł (najczęściej test).

### 6.5. Test scenariusza „czerwonego"

Sprawdź, że pipeline naprawdę broni jakości — celowo zepsuj test i obserwuj, że przebieg pada:

```bash
# Wprowadź błąd: zmień oczekiwany status w teście
sed -i 's/status_code, 200/status_code, 201/' test_app.py
git add test_app.py
git commit -m "Celowy błąd testu (demonstracja)"
git push
# → przebieg Actions zakończy się na czerwono na kroku testów

# Napraw
git revert --no-edit HEAD
git push
# → przebieg znów zielony
```

To jest sedno CI: zepsuta zmiana zostaje wykryta, zanim trafi dalej.

### 6.6. Dodanie kroku wdrożeniowego (opcjonalnie)

W realnym zespole ostatni job łączy się po SSH z serwerem i uruchamia wdrożenie. Sekret z kluczem SSH przechowuje się w **Settings → Actions → Secrets** (nigdy w repozytorium). Szkielet:

```yaml
  deploy:
    needs: build-and-test
    runs-on: docker
    if: github.ref == 'refs/heads/main'
    steps:
      - name: Wdrożenie po SSH
        run: |
          echo "$DEPLOY_KEY" > key && chmod 600 key
          ssh -i key -o StrictHostKeyChecking=no user@serwer \
            "cd /opt/projekt-03 && ./deploy.sh"
        env:
          DEPLOY_KEY: ${{ secrets.DEPLOY_SSH_KEY }}
```

Logikę samego wdrożenia (`deploy.sh` z backupem i rollbackiem) budujemy w Tutorialu II i III.

---

## 7. Tutorial II — Własny odbiornik webhooków i pipeline w shellu

### 7.1. Kontekst

Tu odsłaniamy mechanikę: stawiamy własny serwer, który nasłuchuje zdarzeń z GitHuba (lub Forgejo) i uruchamia nasz skrypt pipeline'u. Poznajesz dokładnie to, co systemy CI ukrywają. Realizujemy wszystkie siedem ogniw łańcucha: wykrycie → pobranie → build → test → backup → wdrożenie → weryfikacja + rollback.

### 7.2. Odbiornik webhooków

Serwer przyjmuje POST od GitHuba/Forgejo i uruchamia pipeline. Weryfikuje przy tym **sekret**, żeby nie dało się go wyzwolić przypadkowym żądaniem.

```bash
mkdir -p ~/ci-runner && cd ~/ci-runner
python3 -m venv venv && source venv/bin/activate
pip install flask

cat > webhook_receiver.py << 'EOF'
import hashlib
import hmac
import os
import subprocess
from datetime import datetime
from flask import Flask, request, abort

app = Flask(__name__)

# Sekret współdzielony z GitHubem / Forgejo (ustaw w zmiennej środowiskowej)
WEBHOOK_SECRET = os.environ.get("WEBHOOK_SECRET", "").encode()
PIPELINE = os.path.expanduser("~/ci-runner/pipeline.sh")
LOG = os.path.expanduser("~/ci-runner/ci.log")

def log(msg):
    line = f"[{datetime.now().isoformat()}] {msg}"
    with open(LOG, "a") as f:
        f.write(line + "\n")
    print(line, flush=True)

def verify(req):
    # Forgejo/Gitea podpisuje treść nagłówkiem X-Gitea-Signature (HMAC-SHA256)
    sig = req.headers.get("X-Gitea-Signature", "")
    if not WEBHOOK_SECRET or not sig:
        return False
    mac = hmac.new(WEBHOOK_SECRET, req.get_data(), hashlib.sha256).hexdigest()
    return hmac.compare_digest(mac, sig)

@app.route("/webhook", methods=["POST"])
def webhook():
    if not verify(request):
        log("Odrzucono żądanie: nieprawidłowy podpis")
        abort(401)
    payload = request.get_json(silent=True) or {}
    ref = payload.get("ref", "?")
    log(f"Przyjęto push: {ref}")
    if ref != "refs/heads/main":
        log("Pomijam — to nie gałąź main")
        return {"status": "ignored"}, 200
    # Uruchom pipeline w tle, żeby szybko odpowiedzieć webhookowi
    subprocess.Popen(["/bin/bash", PIPELINE])
    return {"status": "accepted"}, 202

@app.route("/logs")
def logs():
    try:
        with open(LOG) as f:
            return f.read(), 200, {"Content-Type": "text/plain; charset=utf-8"}
    except FileNotFoundError:
        return "brak logów", 200

if __name__ == "__main__":
    log("Odbiornik webhooków wystartował na :8000")
    app.run(host="0.0.0.0", port=8000)
EOF
```

### 7.3. Skrypt pipeline'u — wszystkie ogniwa

To serce projektu. Skrypt realizuje build, testy, backup, wdrożenie, weryfikację i rollback, a na końcu wysyła powiadomienie (funkcja `notify`, uzupełniana w sekcji 9).

```bash
cat > ~/ci-runner/pipeline.sh << 'EOF'
#!/usr/bin/env bash
set -euo pipefail

REPO_URL="git@github.com:wskz-devops-lab/projekt-03-TWOJ_LOGIN.git"
WORKDIR="$HOME/ci-runner/workspace"
BACKUP_DIR="$HOME/ci-runner/backups"
APP_NAME="projekt-03"
PORT=5000
HEALTH="http://localhost:${PORT}/health"

mkdir -p "$BACKUP_DIR"

log() { echo "[$(date +%FT%T)] $*"; }

notify() {   # $1=status $2=wiadomość — pełna implementacja w sekcji 9
  local status="$1"; local msg="$2"
  log "POWIADOMIENIE [$status]: $msg"
  # tu wpięcie Zulipa / e-mail (sekcja 9)
}

fail() { notify "BŁĄD" "$1"; exit 1; }

# --- Ogniwo 2: pobranie kodu ---
if [ -d "$WORKDIR/.git" ]; then
  log "Aktualizacja repozytorium"
  git -C "$WORKDIR" fetch --all -q
  git -C "$WORKDIR" reset --hard origin/main -q
else
  log "Klonowanie repozytorium"
  git clone -q "$REPO_URL" "$WORKDIR"
fi
cd "$WORKDIR"
SHA="$(git rev-parse --short HEAD)"
log "Wersja: $SHA"

# --- Ogniwo 3: build ---
log "Budowanie obrazu"
docker build -q -t "${APP_NAME}:${SHA}" . || fail "Build obrazu nie powiódł się"

# --- Ogniwo 4: testy ---
log "Uruchamianie testów"
docker run --rm "${APP_NAME}:${SHA}" python -m unittest test_app \
  || fail "Testy nie przeszły — wstrzymuję wdrożenie"

# --- Ogniwo 5: backup poprzedniej wersji ---
if docker ps -a --format '{{.Names}}' | grep -qx "$APP_NAME"; then
  PREV_IMAGE="$(docker inspect --format '{{.Config.Image}}' "$APP_NAME" 2>/dev/null || true)"
  if [ -n "${PREV_IMAGE:-}" ]; then
    echo "$PREV_IMAGE" > "$BACKUP_DIR/previous_image.txt"
    log "Zapisano poprzedni obraz do rollbacku: $PREV_IMAGE"
  fi
fi

# --- Ogniwo 6: wdrożenie ---
log "Wdrażanie nowej wersji"
docker rm -f "$APP_NAME" >/dev/null 2>&1 || true
docker run -d --name "$APP_NAME" -p "${PORT}:5000" "${APP_NAME}:${SHA}" >/dev/null

# --- Ogniwo 7: weryfikacja + rollback ---
log "Weryfikacja stanu usługi"
ok=0
for i in $(seq 1 10); do
  if curl -fsS "$HEALTH" >/dev/null 2>&1; then ok=1; break; fi
  sleep 1
done

if [ "$ok" -eq 1 ]; then
  notify "SUKCES" "Wdrożono wersję ${SHA}. Usługa odpowiada na /health."
else
  log "Nowa wersja nie odpowiada — rollback"
  if [ -f "$BACKUP_DIR/previous_image.txt" ]; then
    PREV="$(cat "$BACKUP_DIR/previous_image.txt")"
    docker rm -f "$APP_NAME" >/dev/null 2>&1 || true
    docker run -d --name "$APP_NAME" -p "${PORT}:5000" "$PREV" >/dev/null
    fail "Wdrożenie ${SHA} nieudane. Przywrócono poprzednią wersję ($PREV)."
  else
    fail "Wdrożenie ${SHA} nieudane i brak backupu do rollbacku."
  fi
fi
EOF

chmod +x ~/ci-runner/pipeline.sh
```

### 7.4. Uruchomienie odbiornika jako usługi

```bash
# Wariant prosty — na czas testów, w terminalu
cd ~/ci-runner && source venv/bin/activate
export WEBHOOK_SECRET="dlugi-losowy-sekret-zmien-mnie"
python webhook_receiver.py

# Wariant trwały — usługa systemd (użytkownika)
mkdir -p ~/.config/systemd/user
cat > ~/.config/systemd/user/ci-runner.service << 'EOF'
[Unit]
Description=CI webhook receiver
After=network.target

[Service]
Environment=WEBHOOK_SECRET=dlugi-losowy-sekret-zmien-mnie
WorkingDirectory=%h/ci-runner
ExecStart=%h/ci-runner/venv/bin/python %h/ci-runner/webhook_receiver.py
Restart=on-failure

[Install]
WantedBy=default.target
EOF

systemctl --user daemon-reload
systemctl --user enable --now ci-runner.service
systemctl --user status ci-runner.service
```

### 7.5. Konfiguracja webhooka na GitHubie (lub Forgejo)

W repozytorium na GitHubie: **Settings → Webhooks → Add webhook** (na Forgejo: *Settings → Webhooks → Forgejo/Gitea*).

- **Target URL:** `http://TWOJE_IP:8000/webhook`
- **HTTP Method:** POST
- **Content Type:** `application/json`
- **Secret:** ten sam, co `WEBHOOK_SECRET`
- **Trigger:** Push events
- Zapisz, a następnie użyj przycisku **Test Delivery**.

### 7.6. Test całości

```bash
# Wprowadź drobną zmianę i wypchnij
cd ~/projekt-03
sed -i 's/1.0.0/1.0.1/' app.py
git commit -am "Bump wersji do 1.0.1"
git push

# Obserwuj log pipeline'u
tail -f ~/ci-runner/ci.log
# oraz stan usługi
curl -s http://localhost:5000/ | python3 -m json.tool
```

Aby zobaczyć rollback w akcji, wypchnij wersję, która nie wstaje (np. celowo błędny `CMD` w Dockerfile) — pipeline wykryje brak odpowiedzi na `/health`, przywróci poprzedni obraz i wyśle powiadomienie o błędzie.

---

## 8. Tutorial III — Wdrożenie przez Ansible z backupem i rollbackiem

### 8.1. Kontekst

Shell z Tutorialu II jest przejrzysty, ale przy wielu maszynach docelowych i bardziej złożonym wdrożeniu lepiej sprawdza się narzędzie deklaratywne. **Ansible** opisuje stan docelowy i dba o idempotencję. W tej ścieżce ostatni etap pipeline'u (wywoływany z webhooka albo z Forgejo Actions) uruchamia **playbook**, który: robi backup, wdraża nową wersję i weryfikuje stan, a w razie niepowodzenia cofa zmianę.

Zakładamy jeden host docelowy `web1` (maszyna wirtualna) — szczegóły przygotowania inventory i połączenia SSH omawia Projekt 7. Tu skupiamy się na logice wdrożenia.

### 8.2. Struktura

```bash
mkdir -p ~/projekt-03-deploy/{inventory,playbooks}
cd ~/projekt-03-deploy

cat > inventory/hosts.ini << 'EOF'
[web]
web1 ansible_host=192.168.122.50 ansible_user=deploy
EOF

cat > ansible.cfg << 'EOF'
[defaults]
inventory = inventory/hosts.ini
host_key_checking = False
EOF
```

### 8.3. Playbook wdrożeniowy z backupem i rollbackiem

```bash
cat > playbooks/deploy.yml << 'EOF'
---
- name: Wdrożenie projekt-03 z backupem i rollbackiem
  hosts: web
  become: true
  vars:
    app_name: projekt-03
    image: "projekt-03:{{ version | default('latest') }}"
    port: 5000
    health_url: "http://localhost:5000/health"

  tasks:
    - name: Sprawdź, czy usługa już działa (do backupu)
      community.docker.docker_container_info:
        name: "{{ app_name }}"
      register: current
      failed_when: false

    - name: Zapamiętaj obraz poprzedniej wersji (backup do rollbacku)
      set_fact:
        previous_image: "{{ current.container.Config.Image }}"
      when: current.exists

    - name: Wdróż nową wersję kontenera
      community.docker.docker_container:
        name: "{{ app_name }}"
        image: "{{ image }}"
        state: started
        recreate: true
        published_ports:
          - "{{ port }}:5000"

    - name: Weryfikacja endpointu zdrowia
      ansible.builtin.uri:
        url: "{{ health_url }}"
        status_code: 200
      register: health
      retries: 10
      delay: 2
      until: health.status == 200
      failed_when: false

    - name: Rollback do poprzedniej wersji, jeśli health nie odpowiada
      community.docker.docker_container:
        name: "{{ app_name }}"
        image: "{{ previous_image }}"
        state: started
        recreate: true
        published_ports:
          - "{{ port }}:5000"
      when:
        - health.status != 200
        - previous_image is defined

    - name: Zgłoś błąd wdrożenia po rollbacku
      ansible.builtin.fail:
        msg: "Wdrożenie {{ image }} nieudane — przywrócono {{ previous_image | default('brak backupu') }}"
      when: health.status != 200
EOF
```

### 8.4. Uruchomienie i wpięcie w pipeline

```bash
# Instalacja kolekcji Docker dla Ansible (jednorazowo)
ansible-galaxy collection install community.docker

# Ręczne wdrożenie wskazanej wersji
ansible-playbook playbooks/deploy.yml -e version=1.0.1

# Wpięcie w pipeline z Tutorialu II — ostatni krok zamiast docker run:
#   ansible-playbook ~/projekt-03-deploy/playbooks/deploy.yml -e version="$SHA"
```

Dzięki temu pipeline z Tutorialu II zyskuje deklaratywne, powtarzalne wdrożenie, które samo obsługuje backup i rollback — a tę samą logikę można rozłożyć na wiele hostów przez rozszerzenie inventory.

---

## 9. Powiadomienia — Zulip Bot API i e-mail

Powiadomienie zamyka pętlę: człowiek dowiaduje się o wyniku bez zaglądania w logi. Uzupełniamy funkcję `notify` z Tutorialu II.

### 9.1. Zulip — wiadomość do wybranego strumienia i wątku

W Zulipie (`https://zullip.zarnecki.org`): **Ustawienia osobiste → Boty → Dodaj nowego bota** (typ *Incoming webhook* lub *Generic bot*) — skopiuj jego `email` oraz `API key`.

```bash
cat >> ~/ci-runner/pipeline.sh.notify << 'EOF'
notify() {
  local status="$1"; local msg="$2"
  local icon="✅"; [ "$status" = "BŁĄD" ] && icon="❌"
  log "POWIADOMIENIE [$status]: $msg"
  if [ -n "${ZULIP_BOT_EMAIL:-}" ] && [ -n "${ZULIP_BOT_API_KEY:-}" ]; then
    curl -fsS -u "${ZULIP_BOT_EMAIL}:${ZULIP_BOT_API_KEY}" \
      -X POST "https://zullip.zarnecki.org/api/v1/messages" \
      -d "type=stream" \
      -d "to=projekty-cicd" \
      -d "topic=dev i testy" \
      --data-urlencode "content=${icon} **CI ${status}** — ${msg}" \
      >/dev/null || log "Nie udało się wysłać powiadomienia na Zulipa"
  fi
}
EOF
echo "# Zastąp funkcję notify w pipeline.sh powyższą wersją i ustaw ZULIP_BOT_EMAIL + ZULIP_BOT_API_KEY"
```

Ustaw dane bota jako zmienne środowiskowe usługi (w pliku systemd z sekcji 7.4):

```ini
Environment=ZULIP_BOT_EMAIL=ci-bot@zullip.zarnecki.org
Environment=ZULIP_BOT_API_KEY=xxxxxxxxxxxxxxxxxxxxxxxx
```

### 9.2. E-mail — wariant awaryjny (SMTP)

Gdy Zulip jest niedostępny, warto mieć kanał zapasowy. Najprościej narzędziem `msmtp` lub `mail`:

```bash
# Instalacja (Debian/Ubuntu)
sudo apt install -y msmtp msmtp-mta

cat > ~/.msmtprc << 'EOF'
account default
host smtp.example.com
port 587
auth on
user ci@example.com
# hasło trzymaj w menedżerze haseł / passwordeval, nie na stałe w pliku
from ci@example.com
tls on
tls_starttls on
EOF
chmod 600 ~/.msmtprc

# Wysyłka z pipeline (dla statusu BŁĄD)
send_email() {
  printf "Subject: [CI] %s\n\n%s\n" "$1" "$2" \
    | msmtp koordynator@example.com
}
```

W funkcji `notify` wystarczy dla statusu `BŁĄD` dodatkowo wywołać `send_email "$status" "$msg"`.

### 9.3. Zasada projektowa

Powiadomienie **sukcesu** może iść do wątku `dev i testy` (lub `produkcja`) na Zulipie. Powiadomienie **błędu** warto dublować (Zulip + e-mail), bo to ono wymaga reakcji człowieka.

---

## 10. Bezpieczeństwo pipeline'u — sekrety, tokeny, uprawnienia

Pipeline ma dostęp do serwera i do kodu — jest więc łakomym celem. Podstawowe zasady:

### 10.1. Sekrety nigdy w repozytorium

```
NIE: klucz SSH, token, hasło SMTP zapisane w pliku w repo
TAK: sekrety w Settings → Actions → Secrets (Forgejo) lub w zmiennych
     środowiskowych usługi / menedżerze sekretów
```

Plik `.gitignore` musi zawierać `.env` i `*.env`. Sekret webhooka i klucz wdrożeniowy trzymaj poza repozytorium.

### 10.2. Weryfikacja podpisu webhooka

Odbiornik z Tutorialu II sprawdza HMAC-SHA256 — bez tego każdy, kto zna adres, mógłby wyzwolić wdrożenie. To nieopcjonalne.

### 10.3. Zasada minimalnych uprawnień

- Konto wdrożeniowe na serwerze (`deploy`) ma tylko to, co konieczne — nie jest to root do wszystkiego.
- Klucz SSH używany przez pipeline jest **dedykowany** (osobny od Twojego prywatnego) i w razie kompromitacji odwoływalny.
- Runner/odbiornik działa jako usługa użytkownika, nie jako root.

### 10.4. Odtwarzalność ponad „magię"

Wdrożenie ma być zapisane w kodzie (skrypt/playbook w repozytorium), a nie w głowie jednej osoby ani w ręcznie klikanej konfiguracji. To także element bezpieczeństwa — pozwala odtworzyć i zaudytować proces.

---

## 11. Wymagania projektowe i kryteria oceny

### 11.1. Minimalne wymagania techniczne

Projekt spełniający wymagania podstawowe obejmuje:

1. **Repozytorium na GitHubie** (w organizacji `wskz-devops-lab`) z aplikacją demonstracyjną, `Dockerfile`, testem i plikiem `README.md`.
2. **Działający wyzwalacz** — GitHub Actions / Forgejo Actions (Tutorial I) **albo** własny odbiornik webhooków (Tutorial II).
3. **Pipeline realizujący co najmniej: pobranie kodu → build → testy → wdrożenie.**
4. **Zatrzymanie wdrożenia przy niepowodzeniu testów** (udokumentowany scenariusz „czerwony").

### 11.2. Wymagania rozszerzone (poziom zaawansowany / DevSecOps `dev → main`)

- **Backup poprzedniej wersji** przed wdrożeniem oraz **działający rollback** (demonstrowany na wersji, która nie wstaje).
- **Weryfikacja stanu** nowej wersji przez endpoint `/health`.
- **Powiadomienie o statusie** (Zulip i/lub e-mail), różnicujące sukces i błąd.
- **Wdrożenie przez Ansible** (Tutorial III) lub **przepływ `dev → main` z obrazami Distroless, skanowaniem Semgrep/Gitleaks/Trivy i SSH Base64** (zobacz gotowy przykład w [`demo-cicd-actions/testy_bezpieczenstwa_aplikacji/`](https://github.com/wskz-devops-lab/demo-cicd-actions/tree/main/testy_bezpieczenstwa_aplikacji)).

### 11.3. Struktura repozytorium projektu

```
projekt-03/
├── app.py
├── test_app.py
├── requirements.txt
├── Dockerfile
├── .dockerignore
├── .gitignore
├── .forgejo/
│   └── workflows/
│       └── ci.yml            # Tutorial I
├── ci/
│   ├── webhook_receiver.py   # Tutorial II
│   └── pipeline.sh           # Tutorial II
├── deploy/
│   ├── ansible.cfg           # Tutorial III
│   ├── inventory/hosts.ini
│   └── playbooks/deploy.yml
└── README.md                 # opis architektury pipeline'u + instrukcja
```

### 11.4. Scenariusz prezentacji (5–10 minut)

**Część 1 — Kontekst (1 min):**  
Który scenariusz biznesowy odwzorowujesz i jaki problem rozwiązuje automatyzacja.

**Część 2 — Architektura (2 min):**  
Schemat siedmiu ogniw łańcucha: co wyzwala pipeline, gdzie jest build, gdzie testy, gdzie backup, jak działa rollback.

**Część 3 — Demo (5 min):**

```bash
# Ścieżka szczęśliwa
git commit -am "Zmiana widoczna w /"; git push
tail -f ci.log            # obserwacja pipeline'u
curl -s http://localhost:5000/    # nowa wersja odpowiada

# Ścieżka błędu (rollback)
git commit -am "Wersja, która nie wstaje"; git push
tail -f ci.log            # wykrycie braku /health → rollback
curl -s http://localhost:5000/health   # nadal działa poprzednia wersja
```

**Część 4 — Bezpieczeństwo (1 min):**  
Pokaż, że sekrety nie są w repozytorium i że webhook weryfikuje podpis.

**Część 5 — Wnioski:**  
Co było najtrudniejsze (najczęściej: rollback i obsługa błędów), co zrobiłbyś inaczej.

---

## 12. Materiały źródłowe i dokumentacja

### Dokumentacja oficjalna

| Zasób                      | Adres                                                                 | Zakres                             |
|----------------------------|-----------------------------------------------------------------------|------------------------------------|
| GitHub Actions             | https://docs.github.com/actions                                       | Natywne CI/CD w organizacji koła   |
| Forgejo Actions            | https://forgejo.org/docs/latest/user/actions/                         | Własny runner laboratoryjny        |
| GitHub / Forgejo Webhooks  | https://docs.github.com/webhooks                                      | Format zdarzeń i podpisy           |
| Git Documentation          | https://git-scm.com/doc                                               | Podstawy Git                       |
| Docker Documentation       | https://docs.docker.com/                                              | Build i uruchomienie kontenerów    |
| Ansible Documentation      | https://docs.ansible.com/                                             | Playbooki, moduły, idempotencja    |
| community.docker (Ansible) | https://docs.ansible.com/ansible/latest/collections/community/docker/ | Moduły Docker dla Ansible          |
| Zulip REST API (Messages)  | https://zulip.com/api/send-message                                    | Powiadomienia CI/CD na wątki koła  |

### Dobre praktyki i przewodniki

| Zasób                                | Adres                                                      | Zakres                            |
|--------------------------------------|------------------------------------------------------------|-----------------------------------|
| GitHub Actions (odniesienie składni) | https://docs.github.com/actions                            | Zgodna składnia workflow          |
| Twelve-Factor App                    | https://12factor.net/                                      | Konfiguracja, sekrety, procesy    |
| OWASP CI/CD Security                 | https://owasp.org/www-project-top-10-ci-cd-security-risks/ | Ryzyka bezpieczeństwa pipeline'ów |
| msmtp                                | https://marlam.de/msmtp/                                   | Wysyłka e-mail z pipeline'u       |

### Środowiska ćwiczeniowe (bez instalacji lokalnej)

| Platforma        | Adres                              | Opis                                    |
|------------------|------------------------------------|-----------------------------------------|
| Killercoda       | https://killercoda.com/            | Interaktywne scenariusze Docker/Ansible |
| Play with Docker | https://labs.play-with-docker.com/ | Bezpłatne środowisko Docker             |

### Ściągawka komend

```bash
# Git — praca z pipeline
git rev-parse --short HEAD        # krótki hash bieżącego commita
git fetch --all                   # pobranie zmian bez scalania
git reset --hard origin/main      # twarde ustawienie na zdalną gałąź
git revert --no-edit HEAD         # cofnięcie ostatniego commita nowym commitem

# Docker — build i wdrożenie
docker build -t app:$(git rev-parse --short HEAD) .
docker run -d --name app -p 5000:5000 app:TAG
docker rm -f app                  # usunięcie kontenera (przed podmianą)
docker inspect --format '{{.Config.Image}}' app   # obraz działającego kontenera

# Weryfikacja stanu
curl -fsS http://localhost:5000/health

# systemd (usługa użytkownika)
systemctl --user enable --now ci-runner.service
systemctl --user status ci-runner.service
journalctl --user -u ci-runner.service -f

# Ansible — wdrożenie
ansible-galaxy collection install community.docker
ansible-playbook playbooks/deploy.yml -e version=1.0.1
```

---

*Projekt 3. Automatyczny build po zmianach w repozytorium — materiały koła DevOps & Virtualization Lab, WSKZ*  
*Kontakt: [nauczanie@pm.me](mailto:nauczanie@pm.me) · Konsultacje: https://chmura.zarnecki.org/apps/calendar/appointment/Pk86wK62KEGr*
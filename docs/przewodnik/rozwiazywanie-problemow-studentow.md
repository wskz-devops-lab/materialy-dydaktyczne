# Najczęstsze Problemy Studentów i Dobre Praktyki (Troubleshooting)

**Koło Naukowe DevOps & Virtualization Lab (WSKZ)**  
*Zbiór realnych problemów napotkanych przez uczestników koła podczas pierwszych wdrożeń i code review — wraz z gotowymi, sprawdzonymi rozwiązaniami.*

---

## 1. Brak miejsca na partycji `/var` (Docker zapełnia dysk)

**Objaw:** Na Debianie/Ubuntu partycja `/var` ma często tylko 10–15 GB. Po pobraniu obrazów takich jak `open-webui`, `ollama` czy `nextcloud` Docker zgłasza błąd `no space left on device`, a ciągłe `docker system prune -af` pomaga tylko na chwilę.

**Rozwiązanie (trwałe):** Przenieś katalog danych Dockera (`data-root`) na większą partycję (np. `/home/docker-data` lub osobny dysk):

```bash
# 1. Zatrzymaj usługę Docker
sudo systemctl stop docker docker.socket

# 2. Utwórz docelowy katalog na większej partycji i przenieś istniejące dane
sudo mkdir -p /home/docker-data
sudo rsync -aP /var/lib/docker/ /home/docker-data/

# 3. Ustaw data-root w /etc/docker/daemon.json
sudo tee /etc/docker/daemon.json > /dev/null <<'EOF'
{
  "data-root": "/home/docker-data"
}
EOF

# 4. Uruchom ponownie Docker i zweryfikuj lokalizację
sudo systemctl start docker
docker info | grep "Docker Root Dir"
```

Po potwierdzeniu, że kontenery działają poprawnie, możesz bezpiecznie wyczyścić stary katalog `/var/lib/docker`. Wagi modeli AI (np. katalogi `volumes/` Ollamy) również trzymaj na większej partycji i **zawsze dopisz je do `.gitignore`**.

---

## 2. Bezpieczeństwo i powtarzalność `compose.yaml` (Ollama, bazy danych, tagi)

### 2.1. Nie wystawiaj usług bez logowania na całą sieć (`0.0.0.0`)
Zapis `"11434:11434"` w `compose.yaml` powoduje, że port API (np. **Ollama**, **Redis**, **PostgreSQL**) nasłuchuje na **wszystkich interfejsach sieciowych** bez żadnego uwierzytelniania. Skoro inne kontenery (np. Open WebUI) łączą się po wewnętrznej sieci Dockera (`http://ollama:11434`), na hoście wystaw port wyłącznie lokalnie:

```yaml
services:
  ollama:
    image: ollama/ollama:0.5.7          # Przypięta wersja zamiast :latest!
    ports:
      - "127.0.0.1:11434:11434"         # Tylko localhost, nie cała sieć LAN
    healthcheck:
      test: ["CMD", "ollama", "list"]
      interval: 15s
      timeout: 5s
      retries: 5
    restart: unless-stopped

  open-webui:
    image: ghcr.io/open-webui/open-webui:v0.5.10
    depends_on:
      ollama:
        condition: service_healthy      # Startuje dopiero, gdy Ollama jest gotowa
    environment:
      - OLLAMA_BASE_URL=http://ollama:11434
    ports:
      - "127.0.0.1:3000:8080"
    restart: unless-stopped
```

### 2.2. Przypinaj wersje obrazów
Zamiast `:latest` lub `:main` (które jutro mogą pobrać niekompatybilną zmianę), podawaj konkretny tag wydania (np. `0.5.7`, `v0.5.10`, `16-alpine`). Dzięki temu projekt uruchomi się tak samo za miesiąc i na komputerze opiekuna podczas odbioru.

---

## 3. Idempotentne playbooki Ansible (zamiast `command: docker compose`)

**Problem:** Użycie surowego `command: docker compose up -d` w playbooku powoduje, że Ansible za każdym razem raportuje stan `changed` i nie wykrywa realnych różnic w definicji stosu.

**Rozwiązanie:** Zainstaluj kolekcję `community.docker` i użyj dedykowanego modułu `community.docker.docker_compose_v2`:

```bash
ansible-galaxy collection install community.docker
```

```yaml
- name: Uruchomienie stosu usług przez Docker Compose v2
  community.docker.docker_compose_v2:
    project_src: "{{ compose_dir }}"
    files:
      - "{{ compose_file }}"
    state: present
```
Przy drugim uruchomieniu bez zmian w plikach Ansible poprawnie zwróci `ok` zamiast `changed`.

---

## 4. Higiena pracy z Gitem i GitHubem w `wskz-devops-lab`

### 4.1. Nie odpowiadaj na powiadomienia GitHuba przez e-mail!
!!! danger "Wyciek tokenów w publicznym Issue"
    Jeśli odpowiesz na mailowe powiadomienie z GitHuba w publicznym repozytorium (np. w wątku Inkubatora w `.github/issues`), Twój klient poczty potrafi dokleić cytat stopki zawierający prywatne linki `email_token` i `unsubscribe-auth`. **Zawsze odpowiadaj bezpośrednio przez stronę GitHuba w przeglądarce.**

### 4.2. Pułapki kopiowania `cat <<'EOF'` (heredoc) i sprawdzanie `git diff`
Wklejanie kilku komend naraz do terminala często skleja linie (np. `EOFcat <<'EOF' > .gitignore`) lub dubluje całe sekcje w `README.md`. Zanim zrobisz `git commit`, wyrob sobie 5-sekundowy nawyk:

```bash
git status
git diff
```
Jeśli zobaczysz zduplikowany tekst albo wklejony kawałek komendy powłoki — popraw plik przed zatwierdzeniem.

### 4.3. Nie zostawiaj nieuzupełnionych szablonów GitHuba
Pliki takie jak domyślny `SECURITY.md` (z fikcyjną tabelą wersji `5.1.x` / `4.0.x`) sugerują brak kontroli nad zawartością repozytorium. Albo dopasuj taki plik do swojego projektu (kogo i jak informować o problemach), albo go usuń.

### 4.4. Pracuj przez branch i Pull Request zamiast pushować prosto na `main`
```bash
git checkout -b feat/docker-compose-start
# ... Twoja praca ...
git add .
git commit -m "feat: dodanie compose.yaml z healthcheck i przypiętymi wersjami"
git push -u origin feat/docker-compose-start
```
Otwarcie **Pull Requesta** na GitHubie pozwala opiekunowi i innym członkom koła zostawiać komentarze dokładnie przy konkretnych linijkach kodu.

---

## 5. „Puste repozytorium — od czego zacząć w pierwsze 15 minut?”

Jeśli bot Inkubatora założył już dla Ciebie repozytorium `projekt-...`, a w środku jest tylko pusty `README.md`, nie planuj od razu pełnego systemu produkcyjnego. Zastosuj zasadę **małego działającego rdzenia (MVP)**:

1. **Sklonuj repozytorium** i utwórz 3 podstawowe pliki:
   - `.gitignore` (ignorujący `.env`, klucze `*.key`/`*.pem`, katalogi `volumes/`, `data/`, `venv/`),
   - `compose.yaml` z jedną prostą usługą (np. aplikacja webowa + baza danych lub sama Ollama + Open WebUI),
   - `README.md` z 3 sekcjami: *Cel projektu*, *Jak uruchomić (`docker compose up -d`)*, *Co zrobione / co dalej*.
2. **Wypchnij pierwszy mały krok na branch + PR** i daj znać w swoim wątku Issue.
3. **Dopiero po domknięciu rdzenia** dokładaj rozszerzenia (np. monitoring, automatyzację Ansible, integrację z Home Assistantem lub urządzeniami domowymi — np. dla telewizorów bez Android TV/ADB lepiej sprawdzi się kontener Home Assistant niż ręczne próby połączeń po porcie `5555`).

# Projekt 4. Prywatna chmura i własny office

**DevOps & Virtualization Lab — WSKZ**  
Prowadzący: Przemysław Żarnecki · Wersja: 1.0 · Czerwiec 2026

---

## Streszczenie

Niniejszy dokument stanowi kompletne opracowanie merytoryczne dla Projektu 4 realizowanego w ramach koła naukowego DevOps & Virtualization Lab. Celem projektu jest zbudowanie własnego środowiska typu prywatna chmura, pozwalającego przechowywać i współdzielić pliki, edytować dokumenty w przeglądarce i pracować zdalnie w sposób zbliżony do rozwiązań firmowych — ale w pełni pod własną kontrolą. To projekt, który pokazuje, że usługa nie musi być „czysto informatyczna", żeby była wartościowa: prywatna chmura rozwiązuje realny, codzienny problem organizacyjny.

Dokument obejmuje podstawy teoretyczne (czym jest self-hosting i jakie niesie konsekwencje), kontekst zastosowań biznesowych, przegląd stosu technologicznego (Nextcloud, silnik dokumentów, reverse proxy, TLS) oraz trzy kompletne ścieżki realizacji o rosnącej złożoności — od pojedynczego kontenera po środowisko z bezpiecznym dostępem przez domenę i certyfikatem TLS.

---

## Spis treści

1. [Podstawy teoretyczne — self-hosting i prywatna chmura](#1-podstawy-teoretyczne--self-hosting-i-prywatna-chmura)
2. [Motywacja biznesowa — komu i po co](#2-motywacja-biznesowa--komu-i-po-co)
3. [Architektura rozwiązania — warstwy i komponenty](#3-architektura-rozwiązania--warstwy-i-komponenty)
4. [Przegląd i porównanie narzędzi](#4-przegląd-i-porównanie-narzędzi)
5. [Przygotowanie środowiska pracy](#5-przygotowanie-środowiska-pracy)
6. [Tutorial I — Nextcloud + baza danych w Docker Compose](#6-tutorial-i--nextcloud--baza-danych-w-docker-compose)
7. [Tutorial II — Edycja dokumentów: Collabora / OnlyOffice](#7-tutorial-ii--edycja-dokumentów-collabora--onlyoffice)
8. [Tutorial III — Reverse proxy, TLS i bezpieczne wystawienie](#8-tutorial-iii--reverse-proxy-tls-i-bezpieczne-wystawienie)
9. [Synchronizacja, kopie zapasowe i utrzymanie](#9-synchronizacja-kopie-zapasowe-i-utrzymanie)
10. [Bezpieczeństwo prywatnej chmury](#10-bezpieczeństwo-prywatnej-chmury)
11. [Wymagania projektowe i kryteria oceny](#11-wymagania-projektowe-i-kryteria-oceny)
12. [Materiały źródłowe i dokumentacja](#12-materiały-źródłowe-i-dokumentacja)

---

## 1. Podstawy teoretyczne — self-hosting i prywatna chmura

### 1.1. Czym jest prywatna chmura

Prywatna chmura to zestaw usług (przechowywanie plików, współdzielenie, edycja dokumentów, kalendarz, kontakty) uruchomiony na infrastrukturze, którą kontrolujesz — własnym serwerze, maszynie wirtualnej lub małym urządzeniu w domu — zamiast na infrastrukturze zewnętrznego dostawcy (Google Drive, Dropbox, Microsoft 365).

Kluczowa różnica nie jest techniczna, lecz dotyczy **władzy nad danymi**: w prywatnej chmurze to Ty decydujesz, gdzie fizycznie leżą pliki, kto ma do nich dostęp, jak są szyfrowane i jak długo przechowywane. Nikt nie analizuje ich treści, nie zmienia regulaminu i nie kasuje konta.

### 1.2. Self-hosting — co bierzesz na siebie

Self-hosting (samodzielne hostowanie usług) daje kontrolę, ale przenosi na Ciebie obowiązki, które w usłudze komercyjnej wykonuje dostawca:

- **Dostępność** — jak usługa jest niedostępna, nie ma infolinii; naprawiasz sam.
- **Kopie zapasowe** — nikt nie zrobi ich za Ciebie; backup bez przetestowanego odtworzenia to złudzenie bezpieczeństwa (patrz Projekt 5).
- **Aktualizacje i bezpieczeństwo** — łatanie podatności to Twoja odpowiedzialność.
- **Wystawienie na świat** — usługa dostępna z internetu to usługa atakowana; musi mieć TLS, uwierzytelnianie i ograniczenia.

Ten projekt uczy nie tylko „jak postawić Nextcloud", ale też **jak myśleć o konsekwencjach** samodzielnego prowadzenia usługi.

### 1.3. Nextcloud jako przykład referencyjny

**Nextcloud** to najpopularniejsza otwartoźródłowa platforma prywatnej chmury. Rdzeń zapewnia przechowywanie i współdzielenie plików oraz synchronizację między urządzeniami; rozbudowany ekosystem aplikacji dokłada kalendarz, kontakty, zadania, notatki i — po integracji z silnikiem dokumentów — pełną edycję plików biurowych w przeglądarce.

Architektonicznie Nextcloud to aplikacja PHP, która potrzebuje: **bazy danych** (MariaDB/PostgreSQL), **serwera aplikacji** (PHP-FPM + Apache/Nginx, dostarczane w oficjalnym obrazie) oraz opcjonalnie **reverse proxy** i **silnika dokumentów**. Właśnie te warstwy poznajemy w kolejnych tutorialach.

---

## 2. Motywacja biznesowa — komu i po co

### 2.1. Realne scenariusze

**Scenariusz A — Mała firma / kancelaria z danymi wrażliwymi.**  
Kancelaria prawna nie chce trzymać akt klientów na dyskach zewnętrznego dostawcy w innej jurysdykcji. Prywatna chmura na własnym serwerze, z szyfrowaniem i kontrolą dostępu, daje zgodność z wymogami poufności i konkretną odpowiedź na pytanie „gdzie są nasze dane".

**Scenariusz B — Zespół projektowy współdzielący dokumenty.**  
Kilkanaście osób pracuje nad wspólnymi dokumentami. Zamiast krążących mailem wersji `raport_final_v3_poprawki_ostateczne.docx`, mają jeden współdzielony folder z wersjonowaniem i edycją w przeglądarce.

**Scenariusz C — Koło naukowe / organizacja studencka.**  
Materiały, nagrania, dokumentacja projektów w jednym miejscu, dostępne dla członków, niezależne od polityk komercyjnych platform. (To dokładnie model, z którego korzysta nasze koło.)

### 2.2. Rachunek kosztów i kompromisów

| Aspekt | Chmura komercyjna | Prywatna chmura (self-hosted) |
|--------|-------------------|-------------------------------|
| Prywatność danych | Ograniczona regulaminem dostawcy | Pełna kontrola |
| Koszt bieżący | Abonament per użytkownik | Prąd + sprzęt + Twój czas |
| Utrzymanie | Po stronie dostawcy | Po Twojej stronie |
| Dostępność | Wysoka (SLA) | Zależna od Twojej infrastruktury |
| Elastyczność | Ograniczona funkcjami produktu | Dowolna (open source) |
| Wejście w temat | Zerowe | Wymaga nauki (i o to chodzi) |

Wniosek dydaktyczny: prywatna chmura to nie „darmowy Dropbox", lecz świadomy wybór — więcej kontroli w zamian za więcej odpowiedzialności.

### 2.3. Czego uczy ten projekt zawodowo

Umiejętność złożenia aplikacji webowej z bazą danych, reverse proxy i TLS to fundament pracy z niemal każdą usługą samohostowaną. Ten sam wzorzec (aplikacja + baza + proxy + certyfikat) powtórzy się przy dziesiątkach innych narzędzi. Nextcloud jest tu wygodnym, użytecznym pretekstem do opanowania tego wzorca.

---

## 3. Architektura rozwiązania — warstwy i komponenty

### 3.1. Warstwy

```
                 ┌───────────────────────────┐
  Internet  ───► │  Reverse proxy + TLS       │  (Caddy / Traefik / Nginx)
                 │  - terminacja HTTPS        │
                 │  - kierowanie ruchu        │
                 └────────────┬──────────────┘
                              │
                 ┌────────────▼──────────────┐
                 │  Nextcloud (PHP-FPM+HTTP)  │  (oficjalny obraz)
                 │  - logika, interfejs, API  │
                 └───────┬───────────┬────────┘
                         │           │
              ┌──────────▼──┐   ┌────▼─────────────┐
              │ Baza danych │   │ Silnik dokumentów │  (Collabora / OnlyOffice)
              │ MariaDB     │   │ edycja w WWW      │
              └─────────────┘   └───────────────────┘
                         │
              ┌──────────▼──┐
              │  Wolumeny    │  (pliki użytkowników + baza — dane trwałe)
              └──────────────┘
```

### 3.2. Rola każdego komponentu

- **Reverse proxy** — jeden punkt wejścia; kończy szyfrowanie TLS, kieruje ruch do właściwej usługi, może ograniczać żądania. Bez niego wystawialibyśmy Nextcloud wprost, co jest gorsze pod względem bezpieczeństwa i elastyczności.
- **Nextcloud** — rdzeń: konta, pliki, współdzielenie, aplikacje.
- **Baza danych** — metadane plików, konta, konfiguracja. Pliki użytkowników leżą na dysku (wolumen), ale ich struktura i uprawnienia — w bazie.
- **Silnik dokumentów** — Collabora Online lub OnlyOffice; renderuje i pozwala edytować pliki biurowe w przeglądarce.
- **Wolumeny** — miejsce trwałego przechowywania. Ich utrata = utrata danych; stąd nacisk na backup.

---

## 4. Przegląd i porównanie narzędzi

### 4.1. Baza danych: MariaDB vs PostgreSQL

| Cecha | MariaDB | PostgreSQL |
|-------|---------|------------|
| Rekomendacja Nextcloud | Wspierana, szeroko używana | Wspierana, ceniona za rygor |
| Próg wejścia | Niski | Nieco wyższy |
| Wydajność przy dużej instancji | Dobra | Bardzo dobra |
| Wybór dla projektu | **Domyślny w tutorialu** | Alternatywa dla zaawansowanych |

Dla projektu używamy MariaDB (prostsza na start); PostgreSQL to sensowna alternatywa dla osób, które chcą ją poznać.

### 4.2. Silnik dokumentów: Collabora vs OnlyOffice

| Cecha | Collabora Online | OnlyOffice Docs |
|-------|------------------|-----------------|
| Podstawa | LibreOffice | Własny silnik |
| Wierność formatów MS Office | Dobra | Bardzo dobra |
| Zasoby (RAM) | Umiarkowane | Wyższe (~kilka GB komfortowo) |
| Integracja z Nextcloud | Natywna (aplikacja) | Natywna (aplikacja) |
| Wybór dla projektu | Lżejszy start | Gdy priorytet to zgodność z .docx/.xlsx |

### 4.3. Reverse proxy: Caddy vs Traefik vs Nginx

| Cecha | Caddy | Traefik | Nginx |
|-------|-------|---------|-------|
| Automatyczne TLS (Let's Encrypt) | Wbudowane, domyślne | Wbudowane | Ręcznie / certbot |
| Konfiguracja | Najprostsza | Etykiety / dynamiczna | Klasyczna, rozbudowana |
| Próg wejścia | Najniższy | Średni | Średni |
| Wybór dla projektu | **Domyślny (najłagodniejszy)** | Dla lubiących dynamikę | Gdy znasz go z innych zastosowań |

Dla Tutorialu III używamy **Caddy** — automatyczny HTTPS znacząco upraszcza wejście w temat certyfikatów.

### 4.4. Rekomendacja ścieżki

```
Chcę najszybciej działającą chmurę   → Tutorial I               [podstawowy]
Chcę edytować dokumenty w przeglądarce → Tutorial I + II          [średni]
Chcę bezpieczny dostęp przez domenę   → Tutorial I + II + III     [pełny]
```

---

## 5. Przygotowanie środowiska pracy

### 5.1. Wymagania

- **Docker** lub **Podman** z Compose (`docker compose` lub `podman-compose`).
- **Zasoby:** komfortowo 8–16 GB RAM, zwłaszcza jeśli dokładasz silnik dokumentów (OnlyOffice lubi ~4 GB). Kilkanaście GB miejsca na dysku.
- **Do Tutorialu III:** domena lub DDNS (dla certyfikatu Let's Encrypt) albo gotowość do pracy na certyfikacie lokalnym w testach.

### 5.2. Struktura katalogu projektu

```bash
mkdir -p projekt-04/{data,db,proxy}
cd projekt-04
```

Wszystkie dane trwałe (pliki użytkowników, baza) będą montowane z podkatalogów, żeby przetrwały restart i przebudowę kontenerów.

---

## 6. Tutorial I — Nextcloud + baza danych w Docker Compose

### 6.1. Kontekst

Najkrótsza droga do działającej prywatnej chmury: Nextcloud + MariaDB w dwóch kontenerach spiętych wspólną siecią. Baza nie jest wystawiona na zewnątrz — rozmawia z Nextcloud wyłącznie po sieci wewnętrznej.

### 6.2. Plik compose

```bash
cat > compose.yml << 'EOF'
services:
  db:
    image: mariadb:11
    container_name: nc-db
    command: --transaction-isolation=READ-COMMITTED --log-bin=binlog --binlog-format=ROW
    environment:
      MARIADB_ROOT_PASSWORD: ${DB_ROOT_PASSWORD}
      MARIADB_DATABASE: nextcloud
      MARIADB_USER: nextcloud
      MARIADB_PASSWORD: ${DB_PASSWORD}
    volumes:
      - ./db:/var/lib/mysql
    networks:
      - nc-internal
    restart: unless-stopped

  app:
    image: nextcloud:latest
    container_name: nc-app
    depends_on:
      - db
    environment:
      MYSQL_HOST: db
      MYSQL_DATABASE: nextcloud
      MYSQL_USER: nextcloud
      MYSQL_PASSWORD: ${DB_PASSWORD}
      NEXTCLOUD_ADMIN_USER: ${ADMIN_USER}
      NEXTCLOUD_ADMIN_PASSWORD: ${ADMIN_PASSWORD}
      NEXTCLOUD_TRUSTED_DOMAINS: localhost
    volumes:
      - ./data:/var/www/html
    ports:
      - "8080:80"
    networks:
      - nc-internal
    restart: unless-stopped

networks:
  nc-internal:
    driver: bridge
EOF
```

### 6.3. Sekrety w pliku `.env`

Wartości haseł trzymamy poza plikiem compose — w `.env`, który jest w `.gitignore`.

```bash
cat > .env << 'EOF'
DB_ROOT_PASSWORD=zmien-mnie-dlugie-haslo-root
DB_PASSWORD=zmien-mnie-dlugie-haslo-nextcloud
ADMIN_USER=admin
ADMIN_PASSWORD=zmien-mnie-Silne-Haslo-Admina!
EOF
chmod 600 .env

cat > .gitignore << 'EOF'
.env
data/
db/
EOF

# Przykład bez sekretów — do repozytorium
cat > .env.example << 'EOF'
DB_ROOT_PASSWORD=
DB_PASSWORD=
ADMIN_USER=admin
ADMIN_PASSWORD=
EOF
```

### 6.4. Uruchomienie i pierwsze logowanie

```bash
docker compose up -d          # lub: podman-compose up -d

# Inicjalizacja bazy i Nextcloud trwa chwilę — obserwuj logi
docker compose logs -f app
# poczekaj na komunikat o zakończeniu instalacji

# Otwórz http://localhost:8080 i zaloguj się jako admin
```

### 6.5. Weryfikacja i podstawowe operacje

Po zalogowaniu sprawdź, że działa cały cykl życia pliku:

- Prześlij plik (przycisk **+** → Upload).
- Utwórz folder i przenieś do niego plik.
- Utwórz drugiego użytkownika: ikona konta → **Users** → **New user**.
- Udostępnij folder drugiemu użytkownikowi (prawy klik → **Share**) i zaloguj się jako on, by potwierdzić dostęp.

### 6.6. Trwałość danych — test

Sprawdź, że dane przeżywają restart kontenerów (to sens wolumenów):

```bash
docker compose down           # zatrzymanie i usunięcie kontenerów
docker compose up -d          # ponowne uruchomienie
# Zaloguj się — pliki i konta są na miejscu, bo leżą w ./data i ./db
```

---

## 7. Tutorial II — Edycja dokumentów: Collabora / OnlyOffice

### 7.1. Kontekst

Prywatna chmura staje się „własnym office", gdy można w niej edytować dokumenty w przeglądarce — bez pobierania i odsyłania plików. Dokładamy silnik dokumentów i integrujemy go z Nextcloud. Poniżej wariant z **Collabora Online** (lżejszy start); wariant OnlyOffice różni się obrazem i nazwą aplikacji w Nextcloud.

### 7.2. Dodanie Collabora do compose

```bash
# Dopisz usługę do compose.yml (w sekcji services:)
cat >> compose.yml << 'EOF'

  collabora:
    image: collabora/code:latest
    container_name: nc-collabora
    environment:
      # domena Nextcloud, z której akceptujemy połączenia (escapowane kropki)
      aliasgroup1: "http://localhost:8080"
      DONT_GEN_SSL_CERT: "true"
      extra_params: "--o:ssl.enable=false --o:ssl.termination=true"
    cap_add:
      - MKNOD
    ports:
      - "9980:9980"
    networks:
      - nc-internal
    restart: unless-stopped
EOF

docker compose up -d collabora
docker compose logs -f collabora   # poczekaj na gotowość
```

### 7.3. Integracja w interfejsie Nextcloud

1. Zaloguj się jako admin.
2. **Apps** → wyszukaj **Nextcloud Office** → **Install** (to aplikacja integrująca Collabora).
3. **Settings → Administration → Nextcloud Office**.
4. Wskaż adres serwera Collabora: `http://localhost:9980` (w labie) i zapisz.
5. Utwórz nowy dokument: **+** → **New Document** — otworzy się edytor w przeglądarce.

### 7.4. Wariant OnlyOffice (alternatywa)

Jeśli priorytetem jest maksymalna zgodność z formatami MS Office:

```bash
# Zamiast collabora użyj obrazu onlyoffice/documentserver:latest,
# wystaw port 9000, a w Nextcloud zainstaluj aplikację "ONLYOFFICE"
# i w jej ustawieniach podaj adres serwera dokumentów.
```

Pamiętaj o zasobach — OnlyOffice komfortowo działa dopiero przy kilku GB RAM przydzielonych całości.

### 7.5. Test

Utwórz dokument tekstowy i arkusz, wpisz treść, zamknij i otwórz ponownie — sprawdź, że zmiany się zapisały i że plik jest widoczny (oraz współdzielony) tak samo jak każdy inny w chmurze.

---

## 8. Tutorial III — Reverse proxy, TLS i bezpieczne wystawienie

### 8.1. Kontekst

Chmura dostępna tylko na `localhost` jest bezpieczna, ale mało użyteczna. Aby korzystać z niej zdalnie, trzeba ją wystawić — i zrobić to poprawnie: przez **reverse proxy** kończące **TLS (HTTPS)**, nigdy „na goło" po HTTP. Użyjemy **Caddy**, który sam pozyskuje i odnawia certyfikat Let's Encrypt.

> Warunek: publiczna nazwa domenowa (lub DDNS) kierująca na Twój host oraz otwarte porty 80/443. W czysto lokalnym labie można pozostać na certyfikacie wewnętrznym Caddy (self-signed) i testować przez nazwę hosta.

### 8.2. Konfiguracja Caddy

```bash
cat > proxy/Caddyfile << 'EOF'
chmura.twojadomena.pl {
    reverse_proxy app:80

    # Nagłówki zalecane przez Nextcloud
    header {
        Strict-Transport-Security "max-age=15552000; includeSubDomains"
    }

    # Przekierowania wymagane przez klienty Nextcloud (DAV)
    redir /.well-known/carddav /remote.php/dav 301
    redir /.well-known/caldav /remote.php/dav 301

    encode gzip
}
EOF
```

### 8.3. Dodanie Caddy do compose i dostrojenie Nextcloud

```bash
cat >> compose.yml << 'EOF'

  caddy:
    image: caddy:latest
    container_name: nc-caddy
    depends_on:
      - app
    ports:
      - "80:80"
      - "443:443"
    volumes:
      - ./proxy/Caddyfile:/etc/caddy/Caddyfile:ro
      - ./proxy/data:/data
      - ./proxy/config:/config
    networks:
      - nc-internal
    restart: unless-stopped
EOF
```

Nextcloud musi wiedzieć, że działa za proxy i pod nową domeną — dopisz do środowiska usługi `app` (i przeładuj):

```yaml
      NEXTCLOUD_TRUSTED_DOMAINS: "localhost chmura.twojadomena.pl"
      OVERWRITEPROTOCOL: "https"
      OVERWRITECLIURL: "https://chmura.twojadomena.pl"
      TRUSTED_PROXIES: "caddy"
```

```bash
# Zdejmij bezpośrednie wystawienie portu 8080 z usługi app (ma chodzić tylko przez proxy)
# i przeładuj środowisko:
docker compose up -d
docker compose logs -f caddy   # obserwuj pozyskiwanie certyfikatu
```

### 8.4. Weryfikacja

```bash
curl -I https://chmura.twojadomena.pl/status.php
# Oczekiwane: odpowiedź po HTTPS, ważny certyfikat, nagłówki bezpieczeństwa
```

Otwórz adres w przeglądarce — połączenie powinno być szyfrowane (kłódka), a Nextcloud dostępny pod domeną zamiast `localhost:8080`.

### 8.5. Zasada: nie wystawiaj bez ochrony

Zgodnie z notatką bezpieczeństwa koła: usług testowych **nie wystawiamy wprost na publiczny adres bez zabezpieczenia**. Jeśli nie masz domeny/proxy, do dostępu zdalnego użyj VPN lub sieci nakładkowej (Projekt 6) — to bezpieczniejsze niż otwieranie portów na świat.

---

## 9. Synchronizacja, kopie zapasowe i utrzymanie

### 9.1. Klient synchronizujący

Nextcloud ma klienty desktopowe (Windows/macOS/Linux) i mobilne, które utrzymują lokalny folder w zgodzie z chmurą.

```bash
# Linux (Debian/Ubuntu)
sudo apt install -y nextcloud-desktop
# Fedora
sudo dnf install -y nextcloud-client

# Uruchom, podaj adres (https://chmura.twojadomena.pl lub http://localhost:8080),
# zaloguj się i wskaż lokalny folder synchronizacji.
```

Test: utwórz plik w chmurze → pojawia się lokalnie; zmień plik lokalnie → aktualizuje się w chmurze.

### 9.2. Kopia zapasowa — minimum operacyjne

Prywatna chmura bez backupu to ryzyko utraty wszystkiego przy jednej awarii dysku. Backup obejmuje **bazę** i **pliki**.

```bash
# Backup bazy danych (dump)
docker compose exec -T db \
  mariadb-dump -u nextcloud -p"$DB_PASSWORD" nextcloud > backup-db-$(date +%F).sql

# Backup plików użytkowników i konfiguracji
tar -czf backup-data-$(date +%F).tar.gz ./data

# Odtworzenie bazy
docker compose exec -T db \
  mariadb -u nextcloud -p"$DB_PASSWORD" nextcloud < backup-db-YYYY-MM-DD.sql
```

Pełną, przyrostową i przetestowaną strategię backupu buduje **Projekt 5** — tu robimy minimum, ale z zasadą: *backup liczy się dopiero po udanym teście odtworzenia.*

### 9.3. Tryb konserwacji przy aktualizacji

```bash
# Włącz tryb konserwacji przed dużą zmianą
docker compose exec -u www-data app php occ maintenance:mode --on
# ... aktualizacja / backup ...
docker compose exec -u www-data app php occ maintenance:mode --off

# Narzędzie occ — administracja z linii poleceń
docker compose exec -u www-data app php occ status
docker compose exec -u www-data app php occ user:list
```

---

## 10. Bezpieczeństwo prywatnej chmury

### 10.1. Podstawy, których nie pomijamy

- **HTTPS zawsze** przy dostępie spoza `localhost` (Tutorial III). Bez TLS hasła lecą otwartym tekstem.
- **Silne hasło administratora** i osobne konta dla użytkowników — nie współdzielimy admina.
- **Sekrety poza repozytorium** — `.env` w `.gitignore`, nigdy haseł w `compose.yml` wysłanym do repo.
- **Baza niewystawiona** — port bazy nie jest publikowany; rozmawia tylko z Nextcloud po sieci wewnętrznej.
- **Aktualizacje** — regularne łatanie Nextcloud i obrazów bazowych.

### 10.2. Wzmocnienia (dla zaawansowanych)

- **Uwierzytelnianie dwuskładnikowe (2FA)** — aplikacja „Two-Factor TOTP" w Nextcloud.
- **Szyfrowanie po stronie serwera** — dla danych wrażliwych (świadomie, bo utrudnia niektóre operacje).
- **Ograniczanie ruchu / fail2ban** na reverse proxy — obrona przed próbami zgadywania haseł (rozwijane w Projekcie 12).
- **Nagłówki bezpieczeństwa** — HSTS i pokrewne (częściowo w Caddyfile).

### 10.3. Model zagrożeń w jednym zdaniu

Wystawiając prywatną chmurę, wystawiasz drzwi do wszystkich swoich plików — dlatego warstwa proxy+TLS+uwierzytelnianie nie jest ozdobą, lecz warunkiem sensownego działania usługi.

---

## 11. Wymagania projektowe i kryteria oceny

### 11.1. Minimalne wymagania techniczne

Projekt spełniający wymagania podstawowe obejmuje:

1. **Działający Nextcloud + baza danych** uruchomione przez Compose, z danymi na wolumenach (Tutorial I).
2. **Demonstrację cyklu życia pliku:** upload, folder, drugi użytkownik, współdzielenie.
3. **Trwałość danych** po `down`/`up` kontenerów (dowód, że wolumeny działają).
4. **Repozytorium** z `compose.yml`, `.env.example`, `.gitignore` i `README.md` (sekrety poza repo).

### 11.2. Wymagania rozszerzone (poziom zaawansowany)

- **Edycja dokumentów w przeglądarce** przez Collabora lub OnlyOffice (Tutorial II).
- **Reverse proxy z TLS** (Tutorial III) — dostęp po HTTPS, ważny certyfikat, nagłówki bezpieczeństwa.
- **Kopia zapasowa** bazy i plików z **przetestowanym odtworzeniem**.
- **Synchronizacja** przez klienta desktopowego lub mobilnego.

### 11.3. Struktura repozytorium projektu

```
projekt-04/
├── compose.yml
├── .env.example          # BEZ wartości sekretów
├── .gitignore            # zawiera .env, data/, db/
├── proxy/
│   └── Caddyfile         # Tutorial III
├── scripts/
│   └── backup.sh         # dump bazy + tar plików
├── docs/
│   └── architektura.md   # schemat warstw
└── README.md             # instrukcja uruchomienia i architektura
```

### 11.4. Scenariusz prezentacji (5–10 minut)

**Część 1 — Kontekst (1 min):**  
Który scenariusz (kancelaria / zespół / koło) odwzorowujesz i dlaczego prywatna chmura ma tu sens.

**Część 2 — Architektura (2 min):**  
Schemat warstw: proxy+TLS → Nextcloud → baza + silnik dokumentów → wolumeny. Pokaż, że baza nie jest wystawiona.

**Część 3 — Demo (5 min):**

```bash
docker compose ps
# logowanie, upload pliku, współdzielenie z drugim kontem
# otwarcie i edycja dokumentu w przeglądarce (jeśli Tutorial II)
curl -I https://chmura.twojadomena.pl/status.php   # dowód HTTPS (jeśli Tutorial III)
```

**Część 4 — Bezpieczeństwo (1 min):**  
Pokaż `.gitignore` (brak sekretów w repo), HTTPS i niewystawioną bazę.

**Część 5 — Wnioski:**  
Co było najtrudniejsze (często: TLS/domena albo zasoby przy silniku dokumentów), co zrobiłbyś inaczej.

---

## 12. Materiały źródłowe i dokumentacja

### Dokumentacja oficjalna

| Zasób | Adres | Zakres |
|-------|-------|--------|
| Nextcloud Documentation | https://docs.nextcloud.com/ | Pełna dokumentacja |
| Nextcloud (obraz Docker) | https://hub.docker.com/_/nextcloud | Oficjalny obraz i warianty |
| Nextcloud Admin Manual | https://docs.nextcloud.com/server/latest/admin_manual/ | Administracja, occ, konfiguracja |
| Collabora Online (CODE) | https://sdk.collaboraonline.com/docs/ | Integracja silnika dokumentów |
| OnlyOffice Docs | https://helpcenter.onlyoffice.com/ | Silnik dokumentów, integracja |
| Caddy Documentation | https://caddyserver.com/docs/ | Reverse proxy, automatyczne TLS |
| MariaDB (obraz Docker) | https://hub.docker.com/_/mariadb | Baza danych |
| Let's Encrypt | https://letsencrypt.org/docs/ | Certyfikaty TLS |

### Dobre praktyki i przewodniki

| Zasób | Adres | Zakres |
|-------|-------|--------|
| Nextcloud Security & Hardening | https://docs.nextcloud.com/server/latest/admin_manual/installation/harden_server.html | Wzmacnianie instancji |
| Compose Specification | https://compose-spec.io/ | Format compose.yml |
| Twelve-Factor App | https://12factor.net/ | Konfiguracja i sekrety |

### Środowiska ćwiczeniowe

| Platforma | Adres | Opis |
|-----------|-------|------|
| Play with Docker | https://labs.play-with-docker.com/ | Bezpłatne środowisko Docker |
| Nextcloud Demo | https://try.nextcloud.com/ | Podgląd interfejsu bez instalacji |

### Ściągawka komend

```bash
# Compose
docker compose up -d                 # uruchomienie
docker compose down                  # zatrzymanie (dane w wolumenach zostają)
docker compose logs -f app           # logi Nextcloud
docker compose ps                    # status usług

# Administracja Nextcloud (occ)
docker compose exec -u www-data app php occ status
docker compose exec -u www-data app php occ user:list
docker compose exec -u www-data app php occ maintenance:mode --on
docker compose exec -u www-data app php occ config:list system

# Backup
docker compose exec -T db mariadb-dump -u nextcloud -p"$DB_PASSWORD" nextcloud > db.sql
tar -czf data.tar.gz ./data

# Reverse proxy / TLS
docker compose logs -f caddy         # obserwacja pozyskania certyfikatu
curl -I https://TWOJA_DOMENA/status.php
```

---

*Projekt 4. Prywatna chmura i własny office — materiały koła DevOps & Virtualization Lab, WSKZ*  
*Kontakt: [nauczanie@pm.me](mailto:nauczanie@pm.me) · Konsultacje: https://chmura.zarnecki.org/apps/calendar/appointment/Pk86wK62KEGr*

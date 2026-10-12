# Projekt 5. System backupu przyrostowego i odtwarzania

**DevOps & Virtualization Lab — WSKZ**  
Prowadzący: Przemysław Żarnecki · Wersja: 1.0 · Czerwiec 2026

---

## Streszczenie

Niniejszy dokument stanowi kompletne opracowanie merytoryczne dla Projektu 5 realizowanego w ramach koła naukowego DevOps & Virtualization Lab. Celem projektu jest stworzenie realnego systemu kopii zapasowych, który nie tylko wykonuje backup, ale przede wszystkim umożliwia **odtworzenie** danych po awarii, błędzie użytkownika lub nieudanej aktualizacji. Myśl przewodnia całego projektu: *backup bez przetestowanego odtworzenia nie jest backupem — jest złudzeniem bezpieczeństwa.*

Dokument obejmuje podstawy teoretyczne (rodzaje kopii, retencja, szyfrowanie, deduplikacja), kontekst zastosowań, przegląd narzędzi (Restic, BorgBackup, rsync) z uzasadnieniem doboru oraz trzy kompletne ścieżki realizacji: od pierwszego działającego backupu z testem odtworzenia, przez harmonogram z polityką retencji i szyfrowaniem, po backup usług i baz danych z symulacją awarii.

---

## Spis treści

1. [Podstawy teoretyczne kopii zapasowych](#1-podstawy-teoretyczne-kopii-zapasowych)
2. [Motywacja biznesowa — koszt utraty danych](#2-motywacja-biznesowa--koszt-utraty-danych)
3. [Reguła 3-2-1 i strategia backupu](#3-reguła-3-2-1-i-strategia-backupu)
4. [Przegląd i porównanie narzędzi](#4-przegląd-i-porównanie-narzędzi)
5. [Przygotowanie środowiska pracy](#5-przygotowanie-środowiska-pracy)
6. [Tutorial I — Restic: pierwszy backup i test odtworzenia](#6-tutorial-i--restic-pierwszy-backup-i-test-odtworzenia)
7. [Tutorial II — Harmonogram, retencja i szyfrowanie](#7-tutorial-ii--harmonogram-retencja-i-szyfrowanie)
8. [Tutorial III — Backup usług i baz danych z symulacją awarii](#8-tutorial-iii--backup-usług-i-baz-danych-z-symulacją-awarii)
9. [Odtwarzanie — scenariusze i procedury](#9-odtwarzanie--scenariusze-i-procedury)
10. [Bezpieczeństwo kopii zapasowych](#10-bezpieczeństwo-kopii-zapasowych)
11. [Wymagania projektowe i kryteria oceny](#11-wymagania-projektowe-i-kryteria-oceny)
12. [Materiały źródłowe i dokumentacja](#12-materiały-źródłowe-i-dokumentacja)

---

## 1. Podstawy teoretyczne kopii zapasowych

### 1.1. Rodzaje kopii

- **Kopia pełna (full).** Zawiera wszystkie dane źródłowe. Prosta w odtworzeniu (jeden zestaw), ale zajmuje najwięcej miejsca i czasu.
- **Kopia przyrostowa (incremental).** Zapisuje tylko zmiany względem *poprzedniej* kopii (pełnej lub przyrostowej). Oszczędna, ale odtworzenie wymaga łańcucha kopii.
- **Kopia różnicowa (differential).** Zapisuje zmiany względem *ostatniej pełnej* kopii. Kompromis między pełną a przyrostową.

Nowoczesne narzędzia (Restic, Borg) realizują model, w którym pierwsza kopia jest pełna, a każda kolejna zapisuje wyłącznie nowe bloki — dzięki **deduplikacji** (poniżej) zachowują oszczędność kopii przyrostowej przy wygodzie „każda migawka wygląda jak pełna".

### 1.2. Migawka (snapshot) w kontekście backupu

W narzędziach typu Restic/Borg **snapshot** to zapis stanu danych w danym momencie. Każdy snapshot jest samodzielnie odtwarzalny (odzyskujesz „stan z wtorku" bez ręcznego składania łańcucha), choć fizycznie współdzieli bloki z innymi snapshotami. To różni się od snapshotu maszyny wirtualnej (Projekt 1), choć idea „zamrożenia stanu" jest wspólna.

### 1.3. Deduplikacja

Deduplikacja to zapisywanie każdego unikalnego bloku danych **tylko raz**. Jeśli ten sam plik (lub jego fragment) występuje w wielu miejscach lub w wielu snapshotach, w repozytorium istnieje jedna kopia bloku, a snapshoty jedynie się do niej odwołują. Efekt: dziesiątki codziennych snapshotów zajmują ułamek tego, co zajęłyby pełne kopie.

### 1.4. Retencja

Polityka retencji określa, **jak długo** i **ile** kopii przechowujemy. Typowy schemat „dziadek-ojciec-syn": trzymaj np. ostatnie 7 dziennych, 4 tygodniowe i 6 miesięcznych snapshotów, starsze usuwaj. Retencja godzi dwie potrzeby: możliwość cofnięcia się w czasie i ograniczenie zużycia miejsca.

### 1.5. RPO i RTO — dwa parametry, które definiują backup

- **RPO (Recovery Point Objective)** — ile danych możemy stracić, wyrażone w czasie. Backup co godzinę → RPO = 1 h (w najgorszym razie tracimy godzinę pracy).
- **RTO (Recovery Time Objective)** — jak długo może trwać odtworzenie. To RTO decyduje, czy backup „daleko i tanio" wystarcza, czy potrzebna jest szybka kopia lokalna.

Projektując backup, zaczynamy od pytania: *ile danych i ile czasu wolno nam stracić?* — dopiero potem dobieramy narzędzia.

---

## 2. Motywacja biznesowa — koszt utraty danych

### 2.1. Co niszczy dane

- **Awaria sprzętu** — dysk pada bez ostrzeżenia.
- **Błąd człowieka** — `rm -rf` w złym katalogu, nadpisany plik, skasowana tabela.
- **Nieudana aktualizacja** — migracja bazy, która „prawie" zadziałała.
- **Złośliwe oprogramowanie** — ransomware szyfrujący pliki (dlatego kopie muszą być odporne na nadpisanie).
- **Kradzież / uszkodzenie fizyczne** — laptop, serwer, zalanie, pożar.

### 2.2. Realne scenariusze

**Scenariusz A — Mała firma i baza klientów.**  
Baza PostgreSQL z zamówieniami. Nocny backup + test odtworzenia na osobnej maszynie raz w tygodniu. Gdy dysk pada w środę, tracą maksymalnie dobę (RPO), a odtworzenie zajmuje godzinę (RTO) — działają dalej.

**Scenariusz B — Prywatna chmura koła (Projekt 4).**  
Nextcloud z materiałami i dokumentacją projektów. Backup plików i bazy, przechowywany także poza serwerem. Test odtworzenia potwierdza, że po awarii dysku odzyskamy zarówno pliki, jak i strukturę kont oraz udostępnień.

**Scenariusz C — Stacja robocza dewelopera.**  
Repozytoria, konfiguracje, notatki. Szyfrowany backup przyrostowy na drugi dysk i do zdalnej lokalizacji. Odtworzenie środowiska po reinstalacji systemu w kilkanaście minut zamiast dni.

### 2.3. Dlaczego „mamy backup" to za mało

Klasyczny dramat: firma „ma backupy" od lat, aż przychodzi awaria — i okazuje się, że kopie od miesięcy były puste, niekompletne albo niemożliwe do odtworzenia. **Backup, którego nigdy nie odtworzono w kontrolowanych warunkach, jest hipotezą, nie zabezpieczeniem.** Ten projekt czyni z testu odtworzenia obowiązkowy, równoprawny element — nie dodatek.

---

## 3. Reguła 3-2-1 i strategia backupu

### 3.1. Reguła 3-2-1

Fundament projektowania kopii:

```
3 kopie danych (oryginał + 2 backupy)
2 różne nośniki / lokalizacje techniczne
1 kopia poza lokalizacją główną (off-site)
```

Sens: pojedyncza awaria (dysk, kontroler, zalanie pomieszczenia) nie może zniszczyć jednocześnie wszystkich kopii. W labie odwzorujemy to w skali: oryginał + backup lokalny (drugi katalog/dysk) + backup „zdalny" (druga maszyna wirtualna lub katalog symulujący off-site).

### 3.2. Backup odporny na ransomware

Nowoczesny wymóg: kopia, której atakujący nie może po cichu nadpisać. Pomaga:

- **Repozytorium tylko do dopisywania (append-only)** — narzędzia jak Restic/Borg wspierają tryby ograniczające kasowanie.
- **Osobne poświadczenia** do repozytorium backupu niż do systemu produkcyjnego.
- **Off-site poza zasięgiem** skompromitowanego hosta.

### 3.3. Od czego zaczynamy projektowanie

```
1. Co backupujemy?         → wybór źródeł (pliki, bazy, konfiguracje)
2. Jakie RPO/RTO?          → jak często i jak szybko odtwarzamy
3. Dokąd?                  → lokalnie + off-site (3-2-1)
4. Jak długo trzymamy?     → polityka retencji
5. Jak chronimy kopię?     → szyfrowanie + append-only
6. Jak testujemy?          → harmonogram testów odtworzenia
```

Ten sześciopunktowy szkielet jest osią projektu.

---

## 4. Przegląd i porównanie narzędzi

### 4.1. Tabela porównawcza

| Cecha | Restic | BorgBackup | rsync |
|-------|--------|------------|-------|
| Model | Snapshoty + deduplikacja | Snapshoty + deduplikacja | Synchronizacja plików |
| Szyfrowanie | Wbudowane (domyślne) | Wbudowane | Brak (samo w sobie) |
| Deduplikacja | Tak (globalna) | Tak (bardzo dobra) | Nie |
| Repozytoria zdalne | Wiele (SFTP, S3, REST, itd.) | SSH/repozytorium Borg | SSH |
| Append-only | Tak | Tak | Nie natywnie |
| Próg wejścia | Niski | Średni | Niski |
| Najlepsze do | Uniwersalny backup ze snapshotami | Backup z naciskiem na deduplikację | Proste kopie/lustrowanie |

### 4.2. Dlaczego w projekcie prowadzimy Restic jako główny

Restic łączy niski próg wejścia z pełnym zestawem cech „poważnego" backupu: snapshoty, deduplikacja, szyfrowanie domyślne, wiele backendów zdalnych i tryb append-only. Pozwala zrealizować całą regułę 3-2-1 jednym narzędziem, a składnia jest przyjazna dla początkujących. BorgBackup pokazujemy jako mocną alternatywę (zwłaszcza dla deduplikacji), a rsync — jako proste narzędzie do kopii/lustrowania i element większych skryptów.

### 4.3. Rekomendacja ścieżki

```
Pierwszy backup w życiu       → Tutorial I (Restic + test odtworzenia)   [podstawowy]
Chcę automatyzacji i retencji → Tutorial II (harmonogram, retencja, szyfr.) [średni]
Backupuję usługi i bazy       → Tutorial III (usługi/DB + symulacja awarii) [rozszerzony]
```

---

## 5. Przygotowanie środowiska pracy

### 5.1. Instalacja narzędzi

```bash
# Debian/Ubuntu
sudo apt update && sudo apt install -y restic borgbackup rsync gnupg age

# Fedora/AlmaLinux
sudo dnf install -y restic borgbackup rsync gnupg2 age

# Weryfikacja
restic version
borg --version
```

### 5.2. Dane testowe

```bash
mkdir -p ~/projekt-05/zrodlo/{dokumenty,projekty,zdjecia}
echo "Umowa z klientem — wersja 1"  > ~/projekt-05/zrodlo/dokumenty/umowa.txt
echo "print('hello')"               > ~/projekt-05/zrodlo/projekty/app.py
head -c 500000 /dev/urandom         > ~/projekt-05/zrodlo/zdjecia/foto.bin

# Cele backupu: lokalny i "off-site" (symulacja drugiej lokalizacji)
mkdir -p ~/projekt-05/repo-lokalne ~/projekt-05/repo-offsite
```

### 5.3. Zasada o haśle repozytorium

Restic szyfruje repozytorium hasłem. **Utrata hasła = utrata dostępu do wszystkich kopii — nie ma „przypomnienia hasła".** Hasło trzymamy w menedżerze haseł (KeePassXC/Bitwarden), nigdy w repozytorium kodu ani w pliku obok backupu.

---

## 6. Tutorial I — Restic: pierwszy backup i test odtworzenia

### 6.1. Kontekst

Cel tej ścieżki: od zera do działającego backupu **z potwierdzonym odtworzeniem**. Nie kończymy na „zrobiłem kopię" — kończymy na „usunąłem dane i odzyskałem je z kopii".

### 6.2. Inicjalizacja repozytorium

```bash
export RESTIC_REPOSITORY="$HOME/projekt-05/repo-lokalne"
export RESTIC_PASSWORD="zmien-mnie-dlugie-haslo-repo"   # docelowo z menedżera haseł

restic init
# Repozytorium zostaje zaszyfrowane tym hasłem.
```

### 6.3. Pierwszy backup

```bash
restic backup ~/projekt-05/zrodlo

# Lista snapshotów
restic snapshots

# Podgląd zawartości snapshotu
restic ls latest
```

### 6.4. Backup przyrostowy i deduplikacja w praktyce

```bash
# Zmień jeden plik i dodaj nowy
echo "Umowa z klientem — wersja 2" > ~/projekt-05/zrodlo/dokumenty/umowa.txt
echo "nowa notatka"                > ~/projekt-05/zrodlo/dokumenty/notatka.txt

restic backup ~/projekt-05/zrodlo
# Drugi backup jest znacznie szybszy i mniejszy — zapisuje tylko nowe bloki

restic snapshots          # widać dwa snapshoty
restic stats              # rozmiar repozytorium vs suma danych (efekt deduplikacji)
```

### 6.5. TEST ODTWORZENIA (obowiązkowy)

To jest sedno projektu — bez tego kroku zadanie jest niekompletne.

```bash
# 1. Zasymuluj utratę danych
rm -rf ~/projekt-05/zrodlo/*
ls -la ~/projekt-05/zrodlo    # pusto

# 2. Odtwórz najnowszy snapshot do osobnego katalogu
restic restore latest --target ~/projekt-05/odtworzone

# 3. Zweryfikuj kompletność i poprawność
ls -R ~/projekt-05/odtworzone
cat ~/projekt-05/odtworzone/zrodlo/dokumenty/umowa.txt   # powinno być "wersja 2"

# 4. Sprawdź integralność repozytorium
restic check
```

Jeśli dane wróciły i `restic check` nie zgłasza błędów — masz **działający** backup, nie hipotezę.

### 6.6. Odtworzenie pojedynczego pliku i wersji z przeszłości

```bash
# Odzyskaj tylko jeden plik z konkretnego snapshotu
restic snapshots
restic restore <ID_snapshotu> --target ~/przywrocone --include /home/.../umowa.txt

# Podejrzyj poprzednią wersję pliku (np. "wersja 1")
restic dump <ID_starszego_snapshotu> /home/.../dokumenty/umowa.txt
```

---

## 7. Tutorial II — Harmonogram, retencja i szyfrowanie

### 7.1. Kontekst

Backup wykonywany ręcznie prędzej czy później zostanie zapomniany. Ta ścieżka automatyzuje kopie (timer systemd), wprowadza **politykę retencji** i domyka temat **szyfrowania** oraz kopii **off-site** (reguła 3-2-1).

### 7.2. Skrypt backupu

```bash
mkdir -p ~/projekt-05/bin
cat > ~/projekt-05/bin/backup.sh << 'EOF'
#!/usr/bin/env bash
set -euo pipefail

export RESTIC_REPOSITORY="$HOME/projekt-05/repo-lokalne"
# Hasło z pliku o restrykcyjnych uprawnieniach lub z menedżera (passwordeval)
export RESTIC_PASSWORD_FILE="$HOME/projekt-05/.restic-pass"

SRC="$HOME/projekt-05/zrodlo"
LOG="$HOME/projekt-05/backup.log"

log() { echo "[$(date +%FT%T)] $*" | tee -a "$LOG"; }

log "Start backupu"
restic backup "$SRC" --tag auto >>"$LOG" 2>&1
log "Backup zakończony"

# Retencja: 7 dziennych, 4 tygodniowe, 6 miesięcznych; usuń resztę i zwolnij miejsce
log "Stosowanie polityki retencji"
restic forget --keep-daily 7 --keep-weekly 4 --keep-monthly 6 --prune >>"$LOG" 2>&1
log "Retencja zastosowana"

# Kopia off-site (symulacja drugiej lokalizacji) — reguła 3-2-1
log "Kopiowanie repozytorium off-site"
rsync -a --delete "$RESTIC_REPOSITORY/" "$HOME/projekt-05/repo-offsite/" >>"$LOG" 2>&1
log "Off-site zsynchronizowany"
EOF

chmod +x ~/projekt-05/bin/backup.sh

# Plik z hasłem (uprawnienia tylko dla właściciela)
echo "zmien-mnie-dlugie-haslo-repo" > ~/projekt-05/.restic-pass
chmod 600 ~/projekt-05/.restic-pass
```

### 7.3. Harmonogram przez timer systemd (użytkownika)

```bash
mkdir -p ~/.config/systemd/user

cat > ~/.config/systemd/user/backup.service << 'EOF'
[Unit]
Description=Backup Restic projekt-05

[Service]
Type=oneshot
ExecStart=%h/projekt-05/bin/backup.sh
EOF

cat > ~/.config/systemd/user/backup.timer << 'EOF'
[Unit]
Description=Codzienny backup projekt-05

[Timer]
OnCalendar=*-*-* 02:00:00
Persistent=true

[Install]
WantedBy=timers.target
EOF

systemctl --user daemon-reload
systemctl --user enable --now backup.timer
systemctl --user list-timers | grep backup
# Ręczne uruchomienie testowe:
systemctl --user start backup.service
journalctl --user -u backup.service -n 30
```

> Alternatywa dla systemd: klasyczny cron (`crontab -e` → `0 2 * * * ~/projekt-05/bin/backup.sh`). Timer systemd daje jednak lepsze logowanie (`journalctl`) i opcję `Persistent` (nadrobienie po wyłączonym komputerze).

### 7.4. Szyfrowanie — co już mamy, a co dokładamy

Repozytorium Restic jest **szyfrowane z założenia** — dane w `repo-lokalne` i `repo-offsite` są nieczytelne bez hasła. Dla plików przekazywanych *poza* system backupu (np. pojedynczy eksport wysyłany dalej) używamy `age` lub GnuPG:

```bash
# Szyfrowanie pojedynczego pliku age (prostym kluczem)
age-keygen -o ~/projekt-05/age.key                 # generuje klucz
PUB=$(grep 'public key' ~/projekt-05/age.key | awk '{print $NF}')

age -r "$PUB" -o eksport.tar.age <(tar -cz ~/projekt-05/zrodlo)   # zaszyfruj
age -d -i ~/projekt-05/age.key eksport.tar.age | tar -tz          # odszyfruj+lista
```

### 7.5. Weryfikacja polityki

```bash
restic snapshots            # sprawdź, że stare snapshoty są usuwane zgodnie z retencją
restic stats                # rozmiar repo po prune
diff -r ~/projekt-05/repo-lokalne ~/projekt-05/repo-offsite >/dev/null && echo "off-site zgodny"
```

---

## 8. Tutorial III — Backup usług i baz danych z symulacją awarii

### 8.1. Kontekst

Pliki to nie wszystko. Usługi (jak Nextcloud z Projektu 4) trzymają stan w **bazie danych**, której nie wolno kopiować „na żywo" jak zwykłego pliku — trzeba zrobić spójny **dump**. Ta ścieżka backupuje bazę i pliki usługi, a następnie **symuluje awarię** i odtwarza całość.

### 8.2. Spójny backup bazy danych

```bash
# Przykład dla MariaDB w kontenerze (jak w Projekcie 4)
# Dump bazy do pliku, potem plik trafia do repozytorium Restic

DUMP_DIR="$HOME/projekt-05/db-dumps"
mkdir -p "$DUMP_DIR"

docker compose exec -T db \
  mariadb-dump -u nextcloud -p"$DB_PASSWORD" --single-transaction nextcloud \
  > "$DUMP_DIR/nextcloud-$(date +%F).sql"

# Backup dumpu + plików usługi jednym snapshotem
export RESTIC_REPOSITORY="$HOME/projekt-05/repo-lokalne"
export RESTIC_PASSWORD_FILE="$HOME/projekt-05/.restic-pass"
restic backup "$DUMP_DIR" ~/projekt-04/data --tag usluga
```

> `--single-transaction` zapewnia spójny obraz bazy bez blokowania zapisów na czas dumpu (dla silników transakcyjnych). To różnica między backupem, który da się odtworzyć, a plikiem, który „prawie" działa.

### 8.3. Symulacja awarii i pełne odtworzenie

```bash
# 1. Zasymuluj katastrofę: zatrzymaj usługę i skasuj dane
docker compose down
rm -rf ~/projekt-04/data/*        # utrata plików usługi
# (bazę „tracimy" logicznie — odtworzymy ją z dumpu)

# 2. Odtwórz pliki usługi z backupu
restic restore latest --target /tmp/odtwarzanie --include ~/projekt-04/data
cp -a /tmp/odtwarzanie/home/*/projekt-04/data/. ~/projekt-04/data/

# 3. Odtwórz dump bazy
restic restore latest --target /tmp/db-restore --include "$HOME/projekt-05/db-dumps"
docker compose up -d db
docker compose exec -T db \
  mariadb -u nextcloud -p"$DB_PASSWORD" nextcloud < /tmp/db-restore/.../nextcloud-YYYY-MM-DD.sql

# 4. Wystartuj usługę i zweryfikuj
docker compose up -d
curl -fsS http://localhost:8080/status.php
```

Jeśli usługa wstaje, konta i pliki są na miejscu — odtworzenie usługi z backupu zadziałało end-to-end.

### 8.4. Automatyczny test odtworzenia (weryfikacja backupu)

Dojrzały system nie tylko robi kopie — regularnie **sam sprawdza**, że da się je odtworzyć. Minimalny skrypt weryfikacyjny:

```bash
cat > ~/projekt-05/bin/verify-restore.sh << 'EOF'
#!/usr/bin/env bash
set -euo pipefail
export RESTIC_REPOSITORY="$HOME/projekt-05/repo-lokalne"
export RESTIC_PASSWORD_FILE="$HOME/projekt-05/.restic-pass"

TMP="$(mktemp -d)"
trap 'rm -rf "$TMP"' EXIT

restic check                                   # integralność repozytorium
restic restore latest --target "$TMP" >/dev/null
# Prosty asercja: czy odtworzony plik istnieje i nie jest pusty
test -s "$TMP"/**/umowa.txt 2>/dev/null || { echo "WERYFIKACJA NIEUDANA"; exit 1; }
echo "WERYFIKACJA OK — odtworzenie działa ($(date +%F))"
EOF
chmod +x ~/projekt-05/bin/verify-restore.sh
```

Taki skrypt można wpiąć w cotygodniowy timer — i dopiero wtedy mówimy o *systemie* backupu, a nie o pojedynczym backupie.

---

## 9. Odtwarzanie — scenariusze i procedury

### 9.1. Katalog scenariuszy

| Scenariusz | Co się stało | Procedura |
|------------|--------------|-----------|
| Skasowany pojedynczy plik | Błąd użytkownika | `restic restore <ID> --include ścieżka` |
| Nadpisany plik (zła wersja) | Błąd zapisu | `restic dump <starszy_ID> ścieżka > plik` |
| Utrata całego katalogu | Awaria dysku danych | `restic restore latest --target ...` |
| Uszkodzona baza usługi | Nieudana migracja | odtworzenie z dumpu (Tutorial III) |
| Utrata całego hosta | Pożar/kradzież | odtworzenie z kopii **off-site** |

### 9.2. Runbook odtworzenia (do README projektu)

Dobry projekt zawiera krótką, sprawdzoną procedurę „co robić, gdy trzeba odtworzyć", żeby w stresie nie wymyślać jej od nowa:

```
1. Ustal zakres: co dokładnie odtwarzamy i z którego momentu (snapshot).
2. Wybierz źródło: repo lokalne (szybciej) czy off-site (gdy host utracony).
3. Odtwórz do katalogu tymczasowego, nie prosto na produkcję.
4. Zweryfikuj integralność i kompletność.
5. Przenieś na miejsce docelowe, uruchom usługę, sprawdź /health lub /status.
6. Zapisz w logu: co, kiedy, z którego snapshotu, jak długo trwało (RTO).
```

---

## 10. Bezpieczeństwo kopii zapasowych

### 10.1. Zasady nienegocjowalne

- **Hasło/klucz repozytorium poza repozytorium kodu** i w menedżerze haseł. Utrata = utrata backupu.
- **Szyfrowanie** kopii (Restic domyślnie; dla eksportów `age`/GnuPG).
- **Off-site** poza zasięgiem awarii lokalnej (reguła 3-2-1).
- **Osobne poświadczenia** do backupu niż do systemu produkcyjnego — kompromitacja hosta nie ma dawać automatycznego prawa kasowania kopii.

### 10.2. Odporność na ransomware

```bash
# Repozytorium w trybie append-only (przykład dla zdalnego repo REST/serwera):
#  - konto zapisujące może dopisywać, ale nie kasować/prune
#  - kasowanie/prune wykonuje osobne, chronione konto administracyjne
# Dzięki temu przejęty host nie skasuje historii kopii.
```

### 10.3. Prywatność danych w backupie

Backup dziedziczy wrażliwość danych źródłowych. Kopia bazy klientów jest tak samo poufna jak sama baza — i tak samo musi być chroniona (szyfrowanie, dostęp, lokalizacja).

---

## 11. Wymagania projektowe i kryteria oceny

### 11.1. Minimalne wymagania techniczne

Projekt spełniający wymagania podstawowe obejmuje:

1. **Zainicjalizowane, szyfrowane repozytorium** i co najmniej **dwa snapshoty** (demonstracja przyrostowości/deduplikacji).
2. **Udokumentowany, wykonany test odtworzenia** — usunięcie danych i ich odzyskanie z kopii.
3. **`restic check` bez błędów** po odtworzeniu.
4. **Repozytorium projektu** ze skryptami i `README.md` zawierającym runbook odtworzenia (sekrety poza repo).

### 11.2. Wymagania rozszerzone (poziom zaawansowany)

- **Automatyzacja** (timer systemd lub cron) z **polityką retencji** (`forget --prune`).
- **Kopia off-site** (druga lokalizacja/maszyna) — realizacja reguły 3-2-1.
- **Backup usługi z bazą danych** i pełne odtworzenie po **symulacji awarii** (Tutorial III).
- **Automatyczny test odtworzenia** (skrypt weryfikacyjny wpięty w harmonogram).

### 11.3. Struktura repozytorium projektu

```
projekt-05/
├── bin/
│   ├── backup.sh            # backup + retencja + off-site
│   └── verify-restore.sh    # automatyczny test odtworzenia
├── systemd/
│   ├── backup.service
│   ├── backup.timer
│   └── verify-restore.timer
├── docs/
│   ├── strategia.md         # RPO/RTO, 3-2-1, retencja
│   └── runbook.md           # procedura odtworzenia
├── .gitignore               # .restic-pass, *.key, dumpy, repo/
└── README.md
```

### 11.4. Scenariusz prezentacji (5–10 minut)

**Część 1 — Kontekst (1 min):**  
Co backupujesz, jakie przyjąłeś RPO/RTO, jak realizujesz 3-2-1.

**Część 2 — Strategia (1–2 min):**  
Retencja, szyfrowanie, off-site, odporność na ransomware — na schemacie.

**Część 3 — Demo (5 min):**

```bash
restic snapshots                       # historia kopii
rm -rf ~/projekt-05/zrodlo/*           # symulacja utraty
restic restore latest --target /tmp/r  # odtworzenie
restic check                           # integralność
cat /tmp/r/.../umowa.txt               # dowód odzyskania właściwej wersji
```

**Część 4 — Bezpieczeństwo (1 min):**  
Pokaż, że repozytorium jest szyfrowane, hasło poza repo, istnieje kopia off-site.

**Część 5 — Wnioski:**  
Najczęstsza lekcja: „backup był łatwy, dopiero test odtworzenia pokazał, czego brakowało".

---

## 12. Materiały źródłowe i dokumentacja

### Dokumentacja oficjalna

| Zasób | Adres | Zakres |
|-------|-------|--------|
| Restic Documentation | https://restic.readthedocs.io/ | Pełna dokumentacja Restic |
| BorgBackup Documentation | https://borgbackup.readthedocs.io/ | Backup z deduplikacją |
| rsync manual | https://download.samba.org/pub/rsync/rsync.1 | Synchronizacja plików |
| age (szyfrowanie) | https://github.com/FiloSottile/age | Proste szyfrowanie plików |
| GnuPG | https://gnupg.org/documentation/ | Szyfrowanie i podpisy |
| systemd timers | https://www.freedesktop.org/software/systemd/man/systemd.timer.html | Harmonogramowanie |

### Dobre praktyki i przewodniki

| Zasób | Adres | Zakres |
|-------|-------|--------|
| Reguła 3-2-1 (US-CERT) | https://www.cisa.gov/ | Zasady kopii zapasowych |
| Restic — backend types | https://restic.readthedocs.io/en/stable/030_preparing_a_new_repo.html | Repozytoria lokalne i zdalne |
| Ransomware-resilient backups | https://restic.readthedocs.io/en/stable/060_forget.html | Retencja i append-only |

### Środowiska ćwiczeniowe

| Platforma | Adres | Opis |
|-----------|-------|------|
| Killercoda | https://killercoda.com/ | Interaktywne scenariusze Linux |
| Maszyna wirtualna z Projektu 1 | — | Bezpieczne środowisko do symulacji awarii |

### Ściągawka komend

```bash
# Restic — podstawy
export RESTIC_REPOSITORY=/ścieżka/repo
export RESTIC_PASSWORD_FILE=~/.restic-pass
restic init                          # utworzenie repozytorium
restic backup /ścieżka/źródła        # wykonanie kopii
restic snapshots                     # lista snapshotów
restic ls latest                     # zawartość najnowszego snapshotu
restic restore latest --target /out  # odtworzenie
restic restore <ID> --include ścieżka   # odtworzenie fragmentu
restic dump <ID> /ścieżka/plik       # podgląd/eksport pojedynczego pliku
restic check                         # weryfikacja integralności
restic stats                         # statystyki (efekt deduplikacji)

# Retencja
restic forget --keep-daily 7 --keep-weekly 4 --keep-monthly 6 --prune

# Backup bazy (MariaDB w kontenerze)
docker compose exec -T db mariadb-dump -u USER -pPASS --single-transaction DB > dump.sql

# Off-site (rsync)
rsync -a --delete /repo/ /repo-offsite/

# systemd timer
systemctl --user enable --now backup.timer
systemctl --user list-timers | grep backup
journalctl --user -u backup.service -f
```

---

*Projekt 5. System backupu przyrostowego i odtwarzania — materiały koła DevOps & Virtualization Lab, WSKZ*  
*Kontakt: [nauczanie@pm.me](mailto:nauczanie@pm.me) · Konsultacje: https://chmura.zarnecki.org/apps/calendar/appointment/Pk86wK62KEGr*

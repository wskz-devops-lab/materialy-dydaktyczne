# Wymagania dla uczestników — sprzęt, oprogramowanie i przygotowanie

Dokument zbiera w jednym miejscu to, co warto mieć przygotowane do pracy w kole: najpierw część ogólna (obowiązuje praktycznie każdego), a potem szczegóły dla poszczególnych projektów. Numeracja projektów odpowiada dokumentowi z propozycjami projektów.

Ważne na start: **nie trzeba instalować wszystkiego naraz.** Na pierwsze zajęcia wystarczy zestaw minimalny (opisany na końcu). Resztę dokładamy wtedy, gdy wybierzesz konkretny projekt. Jeśli czegoś nie wiesz albo coś nie chce zadziałać — od tego są konsultacje, spokojnie pomogę.

---

## Część ogólna (dla wszystkich)

### Sprzęt

- Komputer (laptop lub PC) z dostępem do internetu.
- Pamięć RAM: **minimum 8 GB**, komfortowo **16 GB** — maszyny wirtualne i kontenery lubią pamięć.
- Wolne miejsce na dysku: **co najmniej 40–60 GB** na maszyny wirtualne, obrazy i dane. Najlepiej dysk SSD.
- Włączona wirtualizacja sprzętowa w BIOS/UEFI (VT-x dla Intela, AMD-V dla AMD). Bez tego maszyny wirtualne działają wolno albo wcale.
- System operacyjny: Windows, macOS lub Linux — każdy się nadaje. Część komend pokazuję na Linuksie, ale wszystko da się odtworzyć na każdym systemie.

### Konta i dostęp

- **E-mail** podany w [formularzu rekrutacyjnym WSKZ](https://forms.gle/5nTFwo6vqtw9uBt88) (do zaproszeń, spraw formalnych i materiałów).
- **GitHub (organizacja `wskz-devops-lab`)** — konto na <https://github.com> z podpiętym kluczem SSH. Po wypełnieniu formularza otrzymasz zaproszenie do organizacji **`wskz-devops-lab`** (zespół `@wskz-devops-lab/studenci`), gdzie przez [Inkubator Projektów w Issues](https://github.com/wskz-devops-lab/.github/issues/new?template=01_zgloszenie_projektu.yml) bot automatycznie założy dla Ciebie repozytorium projektowe.
- **Zulip (`https://zullip.zarnecki.org`)** — nasze główne centrum komunikacji technicznej (uporządkowane w strumienie i wątki tematyczne) oraz **główny kanał spotkań wideo online** (w wątku `spotkania online`). Imienne zaproszenie wysyła opiekun koła na maila.
- **Nextcloud (`chmura.zarnecki.org`)** — kalendarz zapisów na środowe konsultacje, dodatkowa przestrzeń na pliki oraz zapasowy pokój wideokonferencyjny (Nextcloud Talk).

### Oprogramowanie bazowe

To fundament, na którym oprzemy większość projektów:

- **Edytor kodu** — Visual Studio Code (lub w pełni otwarte VSCodium). Przydatne rozszerzenia: Docker, Remote – SSH, YAML.
- **Git** — system kontroli wersji. Po instalacji ustaw imię i e-mail (`git config --global user.name` oraz `user.email`).
- **Terminal / powłoka:**
  - Windows: zainstaluj **Windows Terminal** oraz **WSL2** z dystrybucją Ubuntu — da Ci to wygodne środowisko linuksowe na Windowsie. To zalecana droga dla większości projektów.
  - macOS: wbudowany Terminal; warto dołożyć menedżer pakietów **Homebrew**.
  - Linux: gotowe — korzystasz z natywnego terminala.
- **Klient SSH** — wbudowany w Linux, macOS i Windows (polecenie `ssh`). Wygeneruj sobie parę kluczy SSH (`ssh-keygen`) i używaj kluczy zamiast haseł.
- **Wirtualizacja** (wybierz jedno):
  - **VirtualBox** — darmowy, działa na Windows, Linux i Intel-Mac; najłatwiejszy na start.
  - Windows zaawansowani: Hyper-V lub WSL2.
  - Linux: **KVM/QEMU** + `virt-manager` (najwydajniejsze).
  - macOS na Apple Silicon (M1/M2/M3): **UTM** (VirtualBox tam nie działa).
- **Obraz systemu do maszyn wirtualnych** — wybierz dystrybucję Linuksa i pobierz jej obraz ISO (trzymaj go pod ręką). Nie narzucam jednej „jedynej słusznej" — opisuję wybór niżej, w sekcji „Którą dystrybucję Linuksa wybrać?".
- **Konteneryzacja** — **Docker** (Docker Desktop na Windows/macOS, Docker Engine na Linux) albo **Podman** + `podman-compose`. Na większości zajęć kontenery to podstawa.
- **Menedżer haseł** — do trzymania danych logowania, kluczy i tokenów (np. KeePassXC lub Bitwarden). Przyda się od pierwszego projektu.

### Którą dystrybucję Linuksa wybrać?

Świadomie nie zmuszam Was do jednej dystrybucji. Sam nie jestem fanem trzymania się na siłę Ubuntu — uważam, że dużo więcej nauczycie się, widząc **dwie różne rodziny** systemów i rozumiejąc, czym się różnią. W realnej pracy DevOps i tak spotkacie obie, więc warto oswoić się z każdą.

**Rodzina Debian / Ubuntu** (menedżer pakietów APT, pakiety `.deb`):

- **Ubuntu Server LTS** — ogromna społeczność, najwięcej poradników, gotowe obrazy w chmurach. Najłagodniejsze wejście dla zupełnie początkujących.
- **Debian (stable)** — bardzo stabilny, minimalny, „czysty" fundament, na którym oparte jest Ubuntu.

**Rodzina RHEL / Red Hat** (menedżer pakietów DNF, pakiety `.rpm`, domyślnie włączony SELinux i `firewalld`):

- **AlmaLinux** lub **Rocky Linux** — darmowe, zgodne z Red Hat Enterprise Linux, bardzo stabilne; to dokładnie ten typ systemu, który realnie stoi w wielu firmach i serwerowniach.
- **Fedora Server** — najnowsze oprogramowanie, „przedsmak" tego, co później trafia do RHEL; świetna do nauki bieżących technologii.
- **CentOS Stream** — wersja rozwojowa tuż przed RHEL.

**Dlaczego warto znać obie rodziny.** Różnią się w praktycznych drobiazgach, które trzeba po prostu poznać: inny menedżer pakietów (`apt` kontra `dnf`), inny format pakietów (`.deb` kontra `.rpm`), inne podejście do zabezpieczeń (rodzina RHEL ma domyślnie SELinux i `firewalld`, co bywa „zaskoczeniem", ale uczy porządnego myślenia o bezpieczeństwie), inne nazwy i wersje pakietów. Sporo narzędzi z naszego ekosystemu — choćby Ansible czy Podman — wywodzi się właśnie z Red Hata, więc znajomość tej rodziny ma realną wartość zawodową.

**Co radzę zrobić.** Na start wybierzcie **jedną** dystrybucję, żeby nie utonąć: jeśli stawiacie pierwsze kroki — może być Debian/Ubuntu albo równie dobrze Fedora czy AlmaLinux. Później, przy którymś z projektów, postawcie maszynę z **drugiej** rodziny i zobaczcie różnice na własne oczy. To kilkanaście minut, a bardzo dużo wyjaśnia. Ja w materiałach będę pokazywał komendy dla obu światów tam, gdzie się różnią.



- Nie wystawiaj usług testowych wprost na publiczny adres bez zabezpieczenia — do dostępu zdalnego używamy VPN/sieci nakładkowej (projekt 6).
- Eksperymenty z bezpieczeństwem rób w **izolowanej sieci wirtualnej**, nie na sieci domowej.
- Wyłączaj nieużywane maszyny wirtualne — oszczędzasz pamięć i baterię.
- Każdy projekt prowadź w dedykowanym repozytorium w organizacji **`wskz-devops-lab` na GitHubie** (założonym automatycznie przez formularz Issues) i notuj kroki w `README.md` — to później Twoja dokumentacja i inżynierskie portfolio.

---

## Wymagania per projekt

Dla każdego projektu podaję, co dodatkowo zainstalować i co przygotować ponad zestaw bazowy.

### 1. Wirtualizacja firmowego środowiska roboczego

- **Do zainstalowania:** Proxmox VE (najlepiej na osobnym/zapasowym komputerze; alternatywnie zagnieżdżony w VirtualBox/VMware) **lub** KVM/QEMU + `virt-manager` na hoście Linux; opcjonalnie Cockpit do zarządzania przez przeglądarkę.
- **Do przygotowania:** 1–2 pliki ISO wybranej dystrybucji (Debian/Ubuntu lub AlmaLinux/Fedora), plan przydziału zasobów (CPU/RAM/dysk), miejsce na snapshoty. Komfortowo 16 GB RAM.

### 2. Konteneryzacja małej usługi biznesowej

- **Do zainstalowania:** Docker (Engine + Compose) lub Podman + `podman-compose`; Python 3.
- **Do przygotowania:** prosta aplikacja do skonteneryzowania (może być przykładowa, np. mały serwis webowy) oraz pomysł na to, co usługa ma robić.

### 3. Automatyczny build po zmianach w repozytorium (CI/CD & DevSecOps)

- **Do zainstalowania:** Git, konto GitHub (w organizacji `wskz-devops-lab`), Docker lub Podman, Python 3 + `pytest`, podstawy basha; w wariancie rozszerzonym (Projekt 17 / DevSecOps): narzędzia analizy bezpieczeństwa (`ruff`, `bandit`, `pip-audit`, `trivy`, `semgrep`, `gitleaks`) oraz opcjonalnie Ansible.
- **Do przygotowania:** repozytorium w organizacji `wskz-devops-lab` (wzorzec: [`demo-cicd-actions`](https://github.com/wskz-devops-lab/demo-cicd-actions)), potok w `.github/workflows/` (lub na naszym laboratoryjnym runnerze Forgejo `CT 100`), kanał powiadomień na **Zulipie** (wątek `dev i testy` oraz `produkcja`) lub e-mail, scenariusz `commit na dev → testy i bramki bezpieczeństwa → merge do main → build Distroless → wdrożenie z auto-rollbackiem`.

### 4. Prywatna chmura i własny office

- **Do zainstalowania:** Docker + Compose; obrazy Nextcloud i OnlyOffice; reverse proxy (Caddy/Traefik/Nginx); certyfikat TLS (Let's Encrypt przy domenie lub certyfikat lokalny do testów).
- **Do przygotowania:** uwaga na zasoby — sam OnlyOffice lubi ok. 4 GB RAM, więc dla całości warto mieć zapas pamięci. Opcjonalnie domena lub DDNS.

### 5. System backupu przyrostowego i odtwarzania

- **Do zainstalowania:** Restic lub BorgBackup; rsync; cron (lub timery systemd); GnuPG/age do szyfrowania.
- **Do przygotowania:** źródło danych do backupu oraz **osobny** cel (drugi dysk, druga maszyna wirtualna lub katalog zdalny). Bez przetestowanego odtworzenia projekt jest niekompletny.

### 6. Bezpieczny dostęp zdalny i sieć nakładkowa

- **Do zainstalowania:** narzędzia WireGuard; konto i klient Tailscale lub ZeroTier (do wyboru); opcjonalnie reverse proxy.
- **Do przygotowania:** co najmniej **dwa** urządzenia lub maszyny wirtualne do testu połączenia z różnych sieci; opcjonalnie DDNS.

### 7. Automatyzacja Linuksa playbookami (Ansible)

- **Do zainstalowania:** Ansible (na Linux, WSL lub macOS); dostęp SSH z kluczami.
- **Do przygotowania:** kilka maszyn docelowych (mogą być wirtualne) jako inventory; pomysł na to, co automatyzujemy (pakiety, użytkownicy, usługi).

### 8. Lokalny klaster Kubernetes i wdrożenie usługi

- **Do zainstalowania:** `kubectl`; jedno z: **kind** lub **minikube** (działają na Dockerze) albo **k3s** w maszynie wirtualnej.
- **Do przygotowania:** komfortowo 8 GB RAM lub więcej; prosta usługa do wdrożenia i manifesty YAML.

### 9. Monitoring usług i reakcji na awarie

- **Do zainstalowania:** Docker + Compose; Prometheus; Grafana; `node_exporter` i ewentualne inne eksportery.
- **Do przygotowania:** usługa lub maszyna do obserwowania; pomysł na metryki i alerty (np. obciążenie, dostępność).

### 10. Mini-platforma usługowa na urządzeniu ARM

- **Do zainstalowania:** obraz systemu (Raspberry Pi OS lub Ubuntu dla ARM); Docker/Podman; narzędzie do nagrania karty (np. Raspberry Pi Imager).
- **Do przygotowania:** urządzenie ARM (Raspberry Pi 3/4/5, Zero 2 W lub podobne), karta microSD i czytnik. **Brak sprzętu nie wyklucza z projektu** — część zadań da się przećwiczyć na maszynie wirtualnej, a sprzęt dołożyć później.

### 11. Własny serwer AI — lokalne modele lub dostęp przez API

- **Do zainstalowania:** **Ollama** (Windows/macOS/Linux) lub llama.cpp; **Open WebUI** (przez Docker) jako interfejs; opcjonalnie brama zgodna z API (np. LiteLLM); do wariantu RAG — baza wektorowa (np. Qdrant) i model osadzeń.
- **Do przygotowania:**
  - Dobór modelu do sprzętu: na 8 GB RAM realne są małe modele (rzędu kilku miliardów parametrów, w wersjach skwantyzowanych); 16 GB daje komfort; karta graficzna z własną pamięcią VRAM mocno przyspiesza, ale **nie jest wymagana**.
  - Miejsce na dysku na modele (od kilku do kilkunastu GB).
  - Wariant „przez API”: ważny klucz dostępowy do wybranego dostawcy (trzymany w menedżerze haseł, nigdy w repozytorium).
- **Uwaga:** serwera AI nie wystawiamy publicznie bez uwierzytelniania i bramy — bezpieczne wystawienie jest częścią projektu.

### 12. Bezpieczny węzeł brzegowy — reverse proxy, TLS i WAF

- **Do zainstalowania:** Caddy, Traefik lub Nginx; fail2ban; CrowdSec; opcjonalnie WAF (Coraza lub ModSecurity); Docker lub maszyna wirtualna jako host.
- **Do przygotowania:** domena lub DDNS do uzyskania certyfikatu; opcjonalnie małe urządzenie ARM. Pamiętaj: bardzo słaby sprzęt (np. Zero 2 W) wystarczy do nauki, ale nie zastąpi ochrony anty-DDoS — to porównujemy w projekcie uczciwie.

### 13. Segmentacja sieci i automatyczna reakcja na atak

- **Do zainstalowania:** nftables (lub iptables); fail2ban; CrowdSec; system wykrywania Suricata lub Zeek.
- **Do przygotowania:** kilka maszyn wirtualnych w **odizolowanej** sieci wirtualnej do bezpiecznego odtworzenia scenariusza ataku i automatycznej izolacji zagrożonego fragmentu.

### 14. Szyfrowanie danych i zarządzanie sekretami

- **Do zainstalowania:** LUKS (cryptsetup); GnuPG; age; SOPS; opcjonalnie HashiCorp Vault (przez Docker).
- **Do przygotowania:** maszyna wirtualna z dodatkowym dyskiem do zaszyfrowania; opcjonalnie klucz sprzętowy (np. YubiKey) oraz sprawdzenie, czy płyta ma TPM, jeśli chcesz wejść w ochronę sprzętową.

### 15. Rozproszone, prywatne przechowywanie danych — IPFS

- **Do zainstalowania:** IPFS (Kubo); IPFS Cluster; age lub GnuPG do szyfrowania treści przed dodaniem; opcjonalnie Nextcloud do porównania.
- **Do przygotowania:** kilka węzłów (maszyny wirtualne lub urządzenia ARM); klucz prywatnej sieci (swarm key); zestaw danych testowych. Pamiętaj, że „prywatność” budujemy świadomie — sam IPFS jej nie zapewnia.

### 16. Laboratorium bezpieczeństwa — analiza ruchu, honeypot, wykrywanie

- **Do zainstalowania:** Wireshark i/lub tcpdump; Suricata lub Zeek; honeypot Cowrie (przez Docker); opcjonalnie Grafana do wizualizacji.
- **Do przygotowania:** **odizolowane** środowisko (osobna maszyna wirtualna lub sieć wirtualna), żeby bezpiecznie obserwować ruch i zdarzenia. Honeypot uruchamiamy wyłącznie w izolacji.

---

## Minimalny zestaw na pierwsze zajęcia

Żeby spokojnie zacząć, na start wystarczy:

1. Działający komputer z włączoną wirtualizacją w BIOS/UEFI (lub dostęp do naszego zdalnego portalu VDI w przeglądarce).
2. Edytor kodu (VS Code, VSCodium lub Zed).
3. Git z ustawionym imieniem i e-mailem oraz konto na **GitHubie** dołączone do organizacji **`wskz-devops-lab`**.
4. Narzędzie do wirtualizacji (VirtualBox, UTM lub KVM/QEMU) i pobrany obraz wybranej dystrybucji (Debian/Ubuntu albo AlmaLinux/Fedora — szczegóły w sekcji o wyborze dystrybucji).
5. Docker albo Podman.
6. Dostęp do komunikatora **Zulip** (`https://zullip.zarnecki.org` — bieżąca komunikacja w wątkach oraz spotkania online).
7. Wygenerowana para kluczy SSH (`ed25519`) podpięta do GitHuba i menedżer haseł (KeePassXC / Bitwarden).

Resztę — w tym narzędzia specyficzne dla wybranego projektu — instalujemy później, krok po kroku.

---

## Krótka notka o bezpieczeństwie

- Usług nie wystawiamy na publiczny adres bez zabezpieczenia; do zdalnego dostępu używamy VPN lub sieci nakładkowej.
- Wszelkie eksperymenty „ofensywne” i honeypoty uruchamiamy wyłącznie w odizolowanym środowisku wirtualnym.
- Sekrety (hasła, klucze, tokeny) trzymamy w menedżerze haseł lub w `Settings → Secrets and variables → Actions` — **nigdy** w repozytorium kodu.
- W razie wątpliwości, zanim coś wystawisz na świat — zapytaj na konsultacjach lub na Zulipie. Lepiej zapytać wcześniej niż naprawiać później.

Przygotowałem też osobną, skróconą [instrukcję instalacji krok po kroku](./zestaw-minimalny.md) dla najpopularniejszych systemów (Windows + WSL2, macOS, Linux) — znajdziecie w niej gotowy przepis na konfigurację zestawu minimalnego, połączenie z organizacją `wskz-devops-lab` na GitHubie oraz automatyczne założenie repozytorium projektowego przez bota w Issues.

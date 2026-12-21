# Instrukcja instalacji — zestaw minimalny (krok po kroku)

Przygotowałem dla Was prosty przepis na skonfigurowanie zestawu minimalnego, czyli tego, co wystarczy, żeby spokojnie wejść w pracę koła. Prowadzę Was przez kolejne kroki dla trzech środowisk: **Windows (z WSL2)**, **macOS** i **Linux**.

Zaznaczam od razu: to są **wymagania wstępne**. Celowo nie wrzucam tu wszystkiego — chcę, żebyście mieli działający fundament, a nie dziesięć narzędzi, z których połowa się przyda dopiero za miesiąc. Każdy z tych kroków będziemy później rozwijać przy konkretnych projektach. Jeśli coś nie zadziała albo nie będziecie pewni — zostawcie to i zapytajcie mnie na konsultacjach. Naprawdę nie ma sensu walczyć samemu godzinami.

Przy każdym kroku piszę krótko, **po co** go robimy, a potem **jak**.

---

## Krok 0. Włączcie wirtualizację w BIOS/UEFI

**Po co:** bez tego maszyny wirtualne i WSL2 będą działać wolno albo wcale.

**Jak:** wejdźcie do BIOS/UEFI (zwykle klawisz `Del`, `F2` lub `F10` przy starcie komputera) i włączcie wirtualizację sprzętową — w zależności od procesora to opcja **Intel VT-x** / **Intel Virtualization Technology** albo **AMD-V** / **SVM Mode**. Zapiszcie i zrestartujcie. Jeśli nie wiecie, gdzie szukać — podajcie mi na konsultacjach model płyty lub laptopa, podpowiem.

---

## Krok 1. Edytor kodu

**Po co:** w nim będziecie pisać konfiguracje, skrypty i dokumentację.

**Jak:** zainstalujcie **Visual Studio Code** (lub w pełni otwarte **VSCodium**, jeśli wolicie). Po instalacji polecam dodać rozszerzenia: *Docker*, *Remote – SSH* oraz *YAML*. To wszystko na teraz — resztę dołożymy w razie potrzeby.

Ciekawostka ZED -<https://zed.dev/>

---

## Krok 2. Terminal i powłoka

**Po co:** to nasze główne miejsce pracy — większość rzeczy robimy z linii poleceń.

### Windows

Polecam Wam **WSL2**, czyli Linuksa działającego wewnątrz Windowsa. To najwygodniejsza droga i oszczędzi Wam wielu drobnych problemów.

1. Otwórzcie **PowerShell jako administrator**.
2. Wpiszcie:

   ```powershell
   wsl --install
   ```

    To zainstaluje WSL2 wraz z domyślną dystrybucją. Jeśli wolicie inną, np. Debiana:

   ```powershell
   wsl --install -d Debian
   ```
3. Zrestartujcie komputer, a przy pierwszym uruchomieniu Linuksa ustawcie nazwę użytkownika i hasło.
4. Zainstalujcie też **Windows Terminal** (ze Sklepu Microsoft) — wygodnie zbiera wszystkie powłoki w jednym oknie.

Od tej pory komendy linuksowe wpisujecie **wewnątrz WSL2**, nie w PowerShellu.

### macOS

1. Terminal macie wbudowany (`Terminal` lub polecam `iTerm2`).
2. Zainstalujcie menedżer pakietów **Homebrew** — bardzo ułatwia instalowanie narzędzi:

   ```bash
   /bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
   ```

### Linux

Tu nie musicie nic robić — korzystacie z natywnego terminala swojej dystrybucji.

---

## Krok 3. Git

**Po co:** Git to system kontroli wersji; w nim trzymamy kod i konfiguracje projektów.

**Jak — instalacja:**

- **Windows (w WSL2) oraz Linux z rodziny Debian/Ubuntu:**

  ```bash
  sudo apt update && sudo apt install -y git
  ```
- **Linux z rodziny RHEL (Fedora / AlmaLinux / Rocky):**

  ```bash
  sudo dnf install -y git
  ```
- **macOS:**

  ```bash
  brew install git
  ```

**Jak — konfiguracja (wykonajcie raz):**

```bash
git config --global user.name "Imię Nazwisko"
git config --global user.email "twoj.adres@example.com"
git config --global init.defaultBranch main
```

Podajcie ten sam adres e-mail, którego używacie na swoim koncie **GitHub** — dzięki temu Wasze commity w organizacji `wskz-devops-lab` będą poprawnie przypisane do Waszego profilu.

---

## Krok 4. Klucz SSH

**Po co:** klucz SSH to wygodny i bezpieczny sposób uwierzytelniania — użyjemy go do pracy z repozytoriami na GitHubie (`wskz-devops-lab`) oraz do logowania na maszyny wirtualne. Bezpieczniejszy i wygodniejszy niż hasła.

**Jak:** wygenerujcie parę kluczy (działa tak samo w WSL2, na macOS i na Linuksie):

```bash
ssh-keygen -t ed25519 -C "twoj.adres@example.com"
```

Zatwierdźcie domyślną lokalizację (`Enter`). Hasło do klucza (*passphrase*) możecie ustawić (zalecane) lub zostawić puste.

Potem wyświetlcie **klucz publiczny** (ten z końcówką `.pub` — tylko ten wklejamy na GitHubie):

```bash
cat ~/.ssh/id_ed25519.pub
```

Skopiujcie całą wyświetloną linię (zaczyna się od `ssh-ed25519 ...`). Klucza **prywatnego** (`~/.ssh/id_ed25519`, bez `.pub`) nigdy nikomu nie wysyłajcie ani nie wrzucajcie do repozytorium.

---

## Krok 5. Połączenie z GitHubem i organizacją koła (`wskz-devops-lab`)

**Po co:** wszystkie projekty koła, Baza Wiedzy oraz repozytoria studenckie działają w naszej wspólnej organizacji na GitHubie: **<https://github.com/wskz-devops-lab>**.

1. **Załóżcie konto na GitHubie** (<https://github.com>), jeśli jeszcze go nie macie, i przyjmijcie zaproszenie do organizacji **`wskz-devops-lab`** (wysłane po wypełnieniu [formularza rekrutacyjnego](https://forms.gle/5nTFwo6vqtw9uBt88)). Wasze konto zostanie automatycznie dodane do zespołu `@wskz-devops-lab/studenci`.
2. **Dodajcie swój klucz publiczny SSH do GitHuba:**
   - Zalogujcie się na GitHubie, kliknijcie swój awatar w prawym górnym rogu → **Settings**,
   - W menu po lewej wybierzcie **SSH and GPG keys** → kliknijcie zielony przycisk **New SSH key**,
   - Nadajcie tytuł (np. `Laptop-WSL2`) i w polu *Key* wklejcie skopiowaną zawartość `~/.ssh/id_ed25519.pub`, po czym kliknijcie **Add SSH key**.
3. **Sprawdźcie połączenie z terminalu:**

   ```bash
   ssh -T git@github.com
   ```

   Przy pierwszym połączeniu wpiszcie `yes`. W odpowiedzi zobaczycie powitanie:
   `Hi TWOJ_LOGIN! You've successfully authenticated, but GitHub does not provide shell access.` — to oznacza, że uwierzytelnianie kluczem SSH działa bezbłędnie!
4. **Automatyczne założenie repozytorium na Twój projekt (Inkubator Projektów w Issues):**
   W naszym kole nie musicie ręcznie zakładać i konfigurować repozytoriów:
   - Otwórzcie **[Formularz zgłoszenia projektu (01–16 lub własny pomysł)](https://github.com/wskz-devops-lab/.github/issues/new?template=01_zgloszenie_projektu.yml)**,
   - Wybierzcie z listy projekt, określcie widoczność (`Prywatne`, `Dla członków koła` lub `Publiczne`) i kliknijcie **Create**,
   - Bot koła w kilkanaście sekund utworzy dla Was repozytorium `projekt-<temat>-<twoj_login>`, nada Wam uprawnienia `Admin` i wklei w komentarzu gotową komendę do sklonowania:

   ```bash
   git clone git@github.com:wskz-devops-lab/projekt-temat-twojlogin.git
   cd projekt-temat-twojlogin
   ```

!!! tip "Dobre praktyki na start i najczęstsze pułapki"
    - **Odpowiadaj w Issues przez przeglądarkę (nie przez e-mail)** — odpowiedź mailowa potrafi wkleić w publiczny wątek tokeny powiadomień GitHuba (`email_token`).
    - **Przed każdym `git commit` sprawdzaj `git diff`** — unikniesz przypadkowo wklejonych komend (`EOFcat <<'EOF'`) i zdublowanych sekcji w `README.md` czy `.gitignore`.
    - **Pracuj przez branch i Pull Request** — ułatwia to code review bezpośrednio w kodzie.
    - Więcej rozwiązań realnych problemów (m.in. przepełnione `/var` w Dockerze, bezpieczne porty w `compose.yaml`, idempotentne Ansible) znajdziesz w poradniku **[Najczęstsze Problemy Studentów](../przewodnik/rozwiazywanie-problemow-studentow.md)**.
5. **Typowy obieg pracy** w projekcie (zalecamy pracę z gałęzią roboczą `dev` lub `feat/...` opisaną w [Przewodniku Członka Koła](https://github.com/wskz-devops-lab/.github/blob/main/INSTRUKCJA_DLA_STUDENTOW.md)):

   ```bash
   git add .
   git commit -m "feat: krótki opis zmiany"
   git push
   ```

**Alternatywa bez SSH (przez HTTPS i Fine-Grained Personal Access Token):** jeśli z jakiegoś powodu port 22 (SSH) jest zablokowany w Waszej sieci, możecie klonować po HTTPS (albo skonfigurować SSH po porcie 443 przez `ssh.github.com`). Przy pracy z tokenem HTTPS trzymajcie go wyłącznie w menedżerze haseł (krok 8) — nigdy w plikach projektu!

---

## Krok 6. Wirtualizacja i obraz systemu

**Po co:** na maszynach wirtualnych będziemy bezpiecznie stawiać serwery i usługi, bez ryzyka dla Waszego głównego systemu.

**Jak — narzędzie do wirtualizacji:**

- **Windows i Linux (Intel/AMD):** najprościej **VirtualBox** ze strony <https://www.virtualbox.org>.
- **Linux, wydajniej:** **KVM/QEMU** z `virt-manager` — w rodzinie Debian/Ubuntu przez `apt`, w rodzinie RHEL przez `dnf`.
- **macOS na Apple Silicon (M1/M2/M3):** **UTM** (VirtualBox tam nie działa dobrze) — <https://getutm.app>.

**Jak — obraz systemu:** pobierzcie ISO wybranej dystrybucji. Nie narzucam jednej — opisałem wybór w pliku z wymaganiami, w sekcji „Którą dystrybucję Linuksa wybrać?". W skrócie: na start wystarczy jedna dystrybucja z dowolnej rodziny (Debian/Ubuntu **albo** Fedora/AlmaLinux), a różnice między rodzinami zobaczymy później na drugiej maszynie. Ja będę pokazywał komendy dla obu światów.

---

## Krok 7. Docker (lub Podman)

**Po co:** w kontenerach uruchamiamy usługi w sposób powtarzalny i odizolowany. To podstawa większości projektów.

**Jak:**

- **Windows i macOS:** zainstalujcie **Docker Desktop** ze strony <https://www.docker.com>. Na Windowsie korzysta z WSL2, który skonfigurowaliśmy w kroku 2.
- **Linux, rodzina Debian/Ubuntu:** zainstalujcie **Docker Engine** według oficjalnej instrukcji Dockera dla Waszej dystrybucji, a potem dodajcie się do grupy `docker`:

  ```bash
  sudo usermod -aG docker $USER
  ```

    
  (po tym wyloguj/zaloguj się ponownie).
- **Linux, rodzina RHEL (Fedora / AlmaLinux / Rocky):** tu naturalnym wyborem jest **Podman**, który jest częścią tego ekosystemu i działa bez demona w tle:

  ```bash
  sudo dnf install -y podman
  ```

    
  Polecenia są w większości zgodne z Dockerem (`podman run`, `podman ps` itd.), więc spokojnie możecie iść tą drogą.

---

## Krok 8. Menedżer haseł

**Po co:** od pierwszego projektu będziecie mieć hasła, klucze i tokeny. Trzymajcie je w jednym, bezpiecznym miejscu — nie w plikach i nie w repozytorium.

**Jak:** zainstalujcie **KeePassXC** (lokalny) lub **Bitwarden** (z synchronizacją). Wybór należy do Was.

---

## Krok 9. Kanały komunikacji i spotkań koła

**Po co:** tu się spotykamy na żywo, omawiamy projekty, dzielimy materiałami i rozwiązujemy problemy techniczne.

**Jak:**
- **Zulip (`https://zullip.zarnecki.org`)** — nasza główna platforma komunikacji (zorganizowana w czytelne strumienie i wątki tematyczne) oraz **główne miejsce spotkań wideo online** (wideokonferencje uruchamiamy bezpośrednio w wątku **`spotkania online`**). Imienne zaproszenie do Zulipa przesyła opiekun koła na adres e-mail podany w formularzu rekrutacyjnym.
- **Kalendarz konsultacji (Nextcloud):** na środowe konsultacje indywidualne lub zespołowe zapisujemy się przez [Kalendarz konsultacji](https://chmura.zarnecki.org/apps/calendar/appointment/Pk86wK62KEGr) (Nextcloud Talk pełni również rolę zapasowego pokoju rozmów).

---

## Lista kontrolna na koniec

Odhaczcie sobie:

- [ ] Wirtualizacja (VT-x / AMD-V) włączona w BIOS/UEFI.
- [ ] Edytor kodu zainstalowany (VS Code / VSCodium / Zed).
- [ ] Terminal gotowy (Windows: WSL2; macOS: Homebrew; Linux: natywnie).
- [ ] Git zainstalowany i skonfigurowany (`user.name`, `user.email`).
- [ ] Klucz SSH (`ed25519`) wygenerowany.
- [ ] Konto na **GitHubie** + dodany klucz SSH + udane `ssh -T git@github.com` + dołączenie do organizacji **`wskz-devops-lab`**.
- [ ] Narzędzie do wirtualizacji + pobrany obraz ISO wybranej dystrybucji (Debian/Ubuntu lub AlmaLinux/Fedora).
- [ ] Docker albo Podman działa.
- [ ] Menedżer haseł zainstalowany (KeePassXC lub Bitwarden).
- [ ] Dostęp do komunikatora **Zulip** (`zullip.zarnecki.org`).

Jeśli wszystko odhaczone — jesteście w 100% gotowi na pierwsze zajęcia i założenie własnego repozytorium przez [Inkubator Projektów w Issues](https://github.com/wskz-devops-lab/.github/issues/new?template=01_zgloszenie_projektu.yml). W razie problemów na którymkolwiek etapie — piszcie śmiało na Zulipie lub na konsultacjach!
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

Podajcie ten sam adres e-mail, którego użyjecie w Codebergu — dzięki temu Wasze commity będą poprawnie podpisane.

---

## Krok 4. Klucz SSH

**Po co:** klucz SSH to wygodny i bezpieczny sposób logowania — użyjemy go do Codeberga i do maszyn wirtualnych. Lepszy niż hasła.

**Jak:** wygenerujcie parę kluczy (działa tak samo w WSL2, na macOS i na Linuksie):

```bash
ssh-keygen -t ed25519 -C "twoj.adres@example.com"
```

Zatwierdźcie domyślną lokalizację (Enter). Hasło do klucza możecie ustawić (zalecane) lub zostawić puste.

Potem wyświetlcie **klucz publiczny** (ten z końcówką `.pub` — tylko ten udostępniamy):

```bash
cat ~/.ssh/id_ed25519.pub
```

Skopiujcie całą wyświetloną linię. Klucza **prywatnego** (bez `.pub`) nigdy nikomu nie wysyłajcie.

---

## Krok 5. Połączenie z Codebergiem

**Po co:** na Codebergu trzymamy repozytoria projektów. To nasza wspólna platforma do kodu i dokumentacji.

1. **Załóżcie konto** na <https://codeberg.org> (jeśli jeszcze nie macie).
2. **Dodajcie swój klucz publiczny:** zalogujcie się, wejdźcie w *Settings → SSH / GPG Keys → Add Key*, wklejcie skopiowany wcześniej klucz publiczny i zapiszcie.
3. **Sprawdźcie połączenie:**

   ```bash
   ssh -T git@codeberg.org
   ```

    Jeśli przy pierwszym razie pojawi się pytanie o zaufanie do hosta — wpiszcie `yes`. W odpowiedzi powinniście zobaczyć powitanie z Waszą nazwą użytkownika. To znaczy, że wszystko działa.
4. **Pobranie repozytorium (klonowanie):**

   ```bash
   git clone git@codeberg.org:nazwa-uzytkownika/nazwa-repozytorium.git
   ```
5. **Typowy obieg pracy** w projekcie:

   ```bash
   git add .
   git commit -m "krótki opis zmiany"
   git push
   ```

**Alternatywa bez SSH (przez HTTPS i token):** jeśli z jakiegoś powodu SSH nie wchodzi w grę, możecie pracować przez HTTPS. Wtedy w *Settings → Applications* wygenerujcie **token dostępu** i używajcie go zamiast hasła przy `git push`. Token to dane wrażliwe — trzymajcie go w menedżerze haseł (krok 8), nie w plikach projektu.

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

## Krok 9. Kanały koła

**Po co:** tu się spotykamy, dzielimy materiałami i zadajemy pytania.

**Jak:** upewnijcie się, że macie dostęp do **Nextcloud Talk** (spotkania) oraz **Mattermost** (bieżąca komunikacja). Linki i zasady są w pliku z informacjami dla uczestników. Jak coś nie działa — dajcie znać, ogarniemy dostęp.

---

## Lista kontrolna na koniec

Odhaczcie sobie:

- [ ] Wirtualizacja włączona w BIOS/UEFI.
- [ ] Edytor kodu zainstalowany.
- [ ] Terminal gotowy (Windows: WSL2; macOS: Homebrew; Linux: natywnie).
- [ ] Git zainstalowany i skonfigurowany (`user.name`, `user.email`).
- [ ] Klucz SSH wygenerowany.
- [ ] Konto na Codebergu + dodany klucz + udane `ssh -T git@codeberg.org`.
- [ ] Narzędzie do wirtualizacji + pobrany obraz wybranej dystrybucji.
- [ ] Docker albo Podman działa.
- [ ] Menedżer haseł zainstalowany.
- [ ] Dostęp do Nextcloud Talk i Mattermost.
- [ ] awaryjnie Discord 

Jeśli wszystko odhaczone — jesteście gotowi na pierwsze zajęcia. To na razie wszystko, czego od Was potrzebuję; resztę będziemy dokładać wspólnie, krok po kroku, pod konkretne projekty. W razie problemów na którymkolwiek etapie — piszcie śmiało, od tego jestem.
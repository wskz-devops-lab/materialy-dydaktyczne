# Integracja Zulip z GitHubem: Powiadomienia o Commitach, Pushach i Repozytoriach

**Koło Naukowe DevOps & Virtualization Lab (WSKZ)**  
*Przewodnik konfiguracji natywnego webhooka Zulip dla całej organizacji GitHub.*

---

## 1. Wprowadzenie

W nowoczesnym zespole inżynierskim platforma komunikacyjna (Zulip) stanowi centralny punkt obserwowalności (SecOps & DevOps Nerve Center).  
Dzięki natywnej integracji z GitHubem, członkowie koła i instruktorzy otrzymują natychmiastowe powiadomienia w dedykowanym kanale (strumieniu) o:
* Każdym nowym zatwierdzeniu (`git commit`) i wypchnięciu zmian (`git push`),
* Powstaniu **nowego repozytorium** w organizacji,
* Zgłoszeniu Pull Requesta, jego recenzji i zmergowaniu,
* Nowych issues, release'ach i wykonaniach potoków CI/CD (GitHub Actions).

Co najważniejsze: Zulip automatycznie kategoryzuje powiadomienia w **osobne wątki (Topics)** nazwane tak jak repozytoria (np. `architektura-proxmox`, `architektura-vdi-opennebula`), dzięki czemu w kanale panuje idealny porządek!

---

## 2. Krok 1: Konfiguracja Bota Webhook w Zulipie

1. Zaloguj się do instancji Zulip koła jako administrator.
2. W prawym górnym rogu kliknij ikonę koła zębatego (Ustawienia) -> wybierz **Ustawienia organizacji** (Organization settings).
3. W menu bocznym po lewej przejdź do: **Boty** (Bots) -> kliknij **Dodaj nowego bota** (Add a new bot).
4. W formularzu bota:
   * **Typ bota (Bot type):** Wybierz **Integracja przychodząca (Incoming webhook)**.
   * **Nazwa (Name):** np. `GitHub Bot`.
   * **Adres e-mail (Bot email):** np. `github-bot@zullip.zarnecki.org` (domena uzupełni się automatycznie).
   * **Domyślny kanał (Default stream):** Wybierz kanał, na który mają trafiać powiadomienia (np. `#github` lub `#devops-powiadomienia`).
5. Kliknij **Utwórz bota** (Create bot).
6. Po utworzeniu bota na liście pojawi się Twój nowy bot. Kliknij ikonę schowka obok pola **Webhook URL**, aby skopiować gotowy adres.

### Budowa adresu Webhooka Zulipa:
Adres ma postać:
```text
https://<TWOJA_DOMENA_ZULIP>/api/v1/external/github?api_key=<KLUCZ_API_BOTA>&stream=github
```
* Możesz dopisać parametr `&stream=nazwa_kanalu`, aby wymusić docelowy kanał.
* Zulip automatycznie utworzy wątek (Topic) o nazwie repozytorium, którego dotyczy zdarzenie!

---

## 3. Krok 2: Konfiguracja Webhooka w Organizacji GitHub

Zamiast dodawać webhook osobno do każdego z 6 repozytoriów, konfigurujemy go **na poziomie całej organizacji** — dzięki temu powiadomienia będą działać automatycznie również dla **wszystkich nowo tworzonych repozytoriów w przyszłości**!

1. Wejdź na stronę główną organizacji na GitHubie:
   ```
   https://github.com/wskz-devops-lab
   ```
2. W górnym menu organizacji kliknij zakładkę **Settings** (Ustawienia organizacji).
3. W menu bocznym po lewej, w sekcji *Code, planning, and automation*, kliknij **Webhooks**.
4. Kliknij przycisk **Add webhook** (w prawym górnym rogu).
5. Wypełnij formularz integracji:
   * **Payload URL:** Wklej skopiowany wcześniej adres z Zulipa:
     `https://<TWOJA_DOMENA_ZULIP>/api/v1/external/github?api_key=<KLUCZ_API>&stream=github`
   * **Content type:** Zmień z `application/x-www-form-urlencoded` na **`application/json`** *(Kluczowe! Zulip wymaga formatu JSON)*.
   * **Secret:** Pozostaw puste.
   * **SSL verification:** Pozostaw włączone (*Enable SSL verification*).
6. **Wybór zdarzeń (Which events would you like to trigger this webhook?):**
   * Wybierz opcję: **Let me select individual events** (Zezwól na wybór indywidualnych zdarzeń).
   * Zaznacz następujące checkboxy:
     * [x] **Pushes** — wysyłanie commitów do gałęzi
     * [x] **Repositories** — *tworzenie nowych repozytoriów, usuwanie, zmiana widoczności public/private*
     * [x] **Pull requests** — tworzenie, edycja i mergowanie PR-ów
     * [x] **Issues** — otwieranie i zamykanie zadań/błędów
     * [x] **Releases** — publikacja nowych wydań i tagów
     * [x] **Workflow runs** / **Workflow jobs** (opcjonalnie) — statusy potoków GitHub Actions
7. Upewnij się, że zaznaczona jest opcja **Active** i kliknij zielony przycisk **Add webhook**.

---

## 4. Krok 3: Weryfikacja Działania

1. GitHub natychmiast wyśle testowe żądanie typu `ping` do Zulipa.
2. Na liście webhooków w GitHubie obok nowego wpisu pojawi się **zielony ptaszek** (kod HTTP 200 OK).
3. W Zulipie, na wybranym kanale (np. `#github`), pojawi się pierwsza testowa wiadomość.
4. Każdy kolejny `git push` wykonany przez studenta lub instruktora natychmiast wyświetli się w kanale z listą zmienionych commitów, autorem oraz bezpośrednimi odnośnikami do diffa w GitHubie.

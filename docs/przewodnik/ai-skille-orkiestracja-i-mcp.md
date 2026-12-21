# Warsztat inżyniera AI: skille, orkiestracja, MCP i pliki sterujące

Koło Naukowe DevOps & Virtualization Lab (WSKZ). Praktyczny przewodnik po pracy z agentami AI w wariancie chmurowym (Claude Code, Antigravity) i lokalnym (Roo Code w VS Code z Ollamą lub vLLM).

## 1. Dlaczego sam czat przestaje wystarczać

Kopiowanie kodu między przeglądarką a edytorem działa przy krótkim skrypcie. W większym repozytorium szybko się sypie: model nie zna reszty plików, pisze rozwlekły, schematyczny tekst, a w każdej nowej rozmowie trzeba mu przypominać te same zasady projektu.

Zamiast jednego długiego czatu lepiej rozdzielić pracę na cztery elementy:

1. Skille (`SKILL.md`), czyli krótkie procedury i wymagania ładowane tylko wtedy, gdy pasują do zadania.
2. Konektory MCP (*Model Context Protocol*), które wystawiają agentowi konkretne funkcje zewnętrznych programów: przeglądarki, bazy artykułów, edytora wideo, generatora mowy czy ComfyUI.
3. Orkiestrację, czyli dzielenie większego celu na osobne podzadania uruchamiane w czystym oknie kontekstu.
4. Pliki sterujące wersjonowane w Gicie (`AGENTS.md`, `CLAUDE.md`, `.roorules`), które agent czyta na starcie sesji.

```mermaid
flowchart LR
    Rules["Pliki sterujące\n(AGENTS.md / CLAUDE.md / .roorules)"] --> Orch["Orkiestrator\n(Antigravity / Claude / Roo Code)"]
    Skills["Skille (SKILL.md)\nDesign, Security, SEO, Nauka"] --> Orch
    Orch --> Cloud["Wariant Chmurowy\n(Claude Code / Antigravity)"]
    Orch --> Local["Wariant Lokalny\n(VS Code + Roo Code + Ollama/vLLM)"]
    Orch --> MCP["Konektory MCP\nVoice Studio, DaVinci, ElevenLabs, ComfyUI, Playwright"]
```

## 2. Wariant chmurowy: Claude Code i Antigravity

Claude Code i Google Antigravity łączą modele chmurowe z bezpośrednim dostępem do terminala, plików projektu, przeglądarki i lokalnych skilli.

### 2.1. Skille jakościowe i deweloperskie

| Skill lub narzędzie | Zastosowanie w praktyce |
| :--- | :--- |
| `taste-skill` (`design-taste-frontend`) | Zainstalowany w `.agents/skills/design-taste-frontend` skill to dokładnie `tasteskill 2.5.1`. Pilnuje spójnego projektu strony bez typowych szablonów z generatorów AI i wymaga sprawdzenia wyniku w prawdziwej przeglądarce. |
| `no-ai-slop` i `humanizer` | Usuwają typowe nawyki modeli z tekstu: sztuczne kontrasty "nie X, lecz Y", nadmiar myślników, napuszone wstępy i puste podsumowania. |
| `unlazy` / `GSD` (*Get Shit Done*) | Zestawy reguł wymuszające doprowadzenie zadania do końca (kod, testy, weryfikacja), bez zostawiania zaślepek i komentarzy `TODO`. |
| `find-skills` i `skill-creator` | Wyszukiwanie gotowych skilli społeczności oraz zamiana własnego powtarzalnego procesu w nowy plik `SKILL.md`. |
| `agent-browser` i `playwright-cli` | Sterowanie prawdziwą przeglądarką: klikanie, wypełnianie formularzy, zrzuty ekranu, podgląd konsoli i testy E2E. |
| `mcp-builder` | Szablony i instrukcje do pisania własnych serwerów MCP w Pythonie lub TypeScript pod dowolne lokalne API. |
| `modern-web-guidance` i `web-design-guidelines` | Aktualne wzorce HTML, CSS i JS (Dialog, Popover, Container Queries, View Transitions, tryb ciemny, dostępność WCAG), dzięki którym agent nie powiela przestarzałych wzorców z danych treningowych. |
| `image-to-code` i `auditkit` | Przerabianie zrzutów ekranu lub makiet na kod oraz szybki audyt jakości i bezpieczeństwa repozytorium. |

### 2.2. Skille naukowe i badawcze (Antigravity)

W Antigravity działają pluginy `scientific-literature` oraz `science-overview`, przydatne przy pracach dyplomowych i przeglądach literatury.

Do wyszukiwania publikacji służą `literature-search-arxiv` (preprinty CS, AI i fizyki), `literature-search-openalex` (metadane, DOI, cytowania, h-index), `literature-search-biorxiv`, `literature-search-europepmc`, `pubmed-database`, `clinical-trials-database` oraz `openfda-database`. Pełne pliki PDF, XML lub źródła LaTeX pobiera `paper-finder`, a `paper-processing` rozbija je na fragmenty tekstu, tabele i figury z koordynatami w dokumencie.

Przy pisaniu pracy szczególnie przydają się dwa narzędzia z własnymi podglądami: `citation-checker` (`citation-check-viewer`), który wyłapuje zmyślone pozycje w bibliografii, sprawdza metadane w CrossRef i OpenAlex oraz porównuje cytowane twierdzenie z treścią PDF-a, a także `dataset-curator` (`curated-dataset-viewer`), wyciągający konkretne pomiary z wielu artykułów do JSON, CSV lub Excela wraz z cytatami źródłowymi.

### 2.3. Pakiet SEO/GEO i dokumenty biurowe w Claude

W lokalnym katalogu skilli Claude (`~/.claude/skills/`) siedzi blisko 30 skilli i subagentów pod SEO oraz GEO (*Generative Engine Optimization*, czyli widoczność treści w wyszukiwarkach AI). Do audytu stron projektów studenckich przydają się m.in. `seo-audit`, `seo-technical`, `seo-geo`, `seo-schema`, `seo-sitemap`, `seo-sxo`, `seo-page`, `seo-agentic` i `seo-performance`. Obok nich dostępne są skille do pracy z dokumentami i badaniami: `pdf`, `docx`, `pptx`, `xlsx`, `deep-research` oraz `chrome-browser`.

### 2.4. Konektory MCP do audio, wideo i grafiki

Protokół MCP pozwala podpiąć do agenta lokalne lub chmurowe aplikacje jako zestaw narzędzi wywoływanych z kodu albo promptu.

| Konektor MCP | Do czego służy |
| :--- | :--- |
| Voice Studio MCP (`voicestudio`) | Lokalny serwer MCP do syntezy mowy, nagrywania lektora, podcastów i materiałów dydaktycznych. Dobry temat na własny projekt w kole (S6 lub Projekt 11), łączący lokalny model TTS z agentem. |
| ElevenLabs MCP | Chmurowa synteza głosu, klonowanie barwy i generowanie efektów dźwiękowych z poziomu narzędzi agenta. |
| DaVinci Resolve MCP | Automatyzacja montażu wideo: cięcie klipów, układanie osi czasu, dodawanie napisów i znaczników. |
| ComfyUI MCP | Uruchamianie lokalnych grafów generowania obrazu i wideo (Flux, SDXL, Wan) na własnym GPU bezpośrednio z zadania agenta. |
| Pinokio i Gepeto | Uruchamianie i pakowanie lokalnych aplikacji AI (ComfyUI, TTS, narzędzia audio i wideo) jako 1-klikowych launcherów. |

## 3. Wariant lokalny: Roo Code w VS Code i tryb Orchestrator

Jeśli chcesz pracować w pełni lokalnie (na własnym GPU przez Ollamę, vLLM lub LM Studio, bez płacenia za tokeny) albo swobodnie mieszać modele od różnych dostawców, zainstaluj w Visual Studio Code wtyczkę Roo Code.

### Jak działa tryb Orchestrator (Boomerang Tasks)

W zwykłym czacie wszystko dzieje się w jednym wątku. Po dwudziestu czy trzydziestu wiadomościach historia puchnie, stare błędy mieszają się z aktualnym kodem, a lokalne modele 8B-32B zaczynają gubić wątek.

Tryb `Orchestrator` w Roo Code rozbija większe zadanie na mniejsze kroki i deleguje każdy z nich do osobnego trybu z czystym oknem kontekstu:

```mermaid
flowchart TD
    User["Student: Zbuduj usługę FastAPI + Docker + testy + README"] --> Orch["Tryb: Orchestrator\n(Dzieli cel na etapy, pilnuje całości)"]
    Orch -->|Podzadanie 1 - czysty kontekst| Arch["Tryb: Architect\n(Projektuje strukturę i plan)"]
    Arch -->|Zwraca gotowy plan| Orch
    Orch -->|Podzadanie 2 - czysty kontekst| Code["Tryb: Code\n(Pisze kod, Dockerfile, compose.yaml)"]
    Code -->|Zwraca podsumowanie zmian| Orch
    Orch -->|Podzadanie 3 - czysty kontekst| Debug["Tryb: Debug\n(Uruchamia pytest i naprawia błędy)"]
    Debug -->|Raport z testów| Orch
```

Każdy podagent dostaje tylko te informacje, których potrzebuje do swojego etapu, a po zakończeniu odsyła `Orchestratorowi` krótkie podsumowanie (stąd nazwa *Boomerang Tasks*). W praktyce daje to cztery konkretne korzyści:

1. Lokalny model na karcie 16 GB VRAM nie dławi się historią sprzed godziny, bo pracuje w krótkim, czystym kontekście.
2. Możesz przypisać różne profile API do różnych trybów: mocniejszy model (chmurowy albo lokalny `gpt-oss:20b` / `qwen2.5-coder:32b`) do `Orchestrator` i `Architect`, a szybszy model lokalny (np. `qwen2.5-coder:7b` lub `14b` z Ollamy) do `Code` i `Ask`.
3. Dla każdego trybu osobno decydujesz o uprawnieniach: `Architect` i `Ask` tylko czytają pliki, natomiast `Code` i `Debug` mogą edytować kod i uruchamiać polecenia w terminalu.
4. W pliku `.roomodes` zdefiniujesz własne tryby, na przykład `DevSecOps Reviewer` (tylko odczyt i audyt `Dockerfile` / `compose.yaml`) albo `Docs Writer` ograniczony do katalogu `docs/`.

### Konfiguracja Roo Code z lokalną Ollamą

1. W VS Code zainstaluj rozszerzenie Roo Code (`RooVeterinaryInc.roo-cline`).
2. W ustawieniach dodaj profil `API Provider: Ollama`, podaj adres `http://127.0.0.1:11434`, wybierz model (np. `qwen2.5-coder:14b` lub `gpt-oss:20b`) i zwiększ `Context Window` (np. do `32768`).
3. Na dolnym pasku Roo Code przełącz tryb na `Orchestrator` i podaj konkretny cel wraz ze sposobem sprawdzenia, np. "Zaimplementuj endpoint `/health`, dodaj `healthcheck` w `compose.yaml` i zweryfikuj przez `pytest`".

## 4. Pliki sterujące agentami (`AGENTS.md`, `CLAUDE.md`, `.roorules`, `SKILL.md`)

Zamiast powtarzać te same wymagania w każdym prompcie, zapisz je w repozytorium Git. Agent wczyta je automatycznie przy uruchomieniu.

### 4.1. Jakie pliki czytają poszczególne narzędzia

| Plik lub katalog | Narzędzie | Zastosowanie |
| :--- | :--- | :--- |
| `AGENTS.md` | Otwarty standard (Codex, Antigravity, Roo Code i część IDE) | Główna instrukcja repozytorium: architektura, komendy build/test, konwencje i zakazy. |
| `CLAUDE.md` | Claude Code | Pamięć projektu i reguły pracy dla Claude; często uzupełnia lub wskazuje `AGENTS.md`. |
| `GEMINI.md` / `.agents/rules/` | Antigravity / Gemini CLI | Reguły projektu oraz globalne preferencje użytkownika. |
| `.roorules` / `.roo/rules/` | Roo Code (VS Code) | Reguły globalne lub przypisane do konkretnego trybu (np. `.roo/rules-code/`, `.roo/rules-architect/`). |
| `.agents/skills/<nazwa>/SKILL.md` | Wspólny format skilli | Procedura z nagłówkiem YAML (`name`, `description`), ładowana dopiero wtedy, gdy zadanie pasuje do opisu. |

### 4.2. Przykładowy plik `AGENTS.md` do repozytorium projektu

Umieść taki plik w katalogu głównym swojego repozytorium `projekt-...`:

```markdown
# Zasady projektu (AGENTS.md)

## Cel i stos technologiczny
- Projekt: Lokalny serwer AI (Ollama + Open WebUI) z automatyzacją Ansible.
- Środowisko: Debian 12, Docker Compose v2, Ansible (`community.docker`).

## Komendy weryfikacyjne (zawsze uruchamiaj po zmianach)
- Walidacja Compose: `docker compose -f compose/compose.yaml config -q`
- Linter Ansible: `ansible-lint ansible/playbook.yml`
- Testy aplikacji: `pytest -q`

## Twarde zasady bezpieczeństwa i higieny
- Nigdy nie wystawiaj portów usług bez logowania na `0.0.0.0` (używaj `127.0.0.1:PORT:PORT`).
- Zawsze przypinaj konkretne wersje obrazów Docker (zakaz tagów `:latest` i `:main`).
- Nigdy nie commituj plików `.env`, kluczy SSH ani wag modeli (`volumes/`).
- Pracuj na osobnym branchu i przed commitem pokaż `git diff`.
```

### 4.3. Przykład własnego pliku `SKILL.md`

Jeśli często prosisz agenta o to samo, na przykład o audyt `Dockerfile` albo przygotowanie raportu z laboratorium, zapisz procedurę w `.agents/skills/moj-audyt-docker/SKILL.md`:

```markdown
---
name: moj-audyt-docker
description: Audytuje Dockerfile i compose.yaml pod kątem bezpieczeństwa (non-root, przypięte tagi, healthcheck, bindowanie 127.0.0.1).
---

# Procedura audytu kontenerów
1. Sprawdź wszystkie pliki `Dockerfile` i `compose.yaml` w repozytorium.
2. Zweryfikuj 4 punkty:
   - brak tagów `:latest` / `:main`,
   - obecność `USER` (non-root) w `Dockerfile`,
   - obecność `healthcheck` dla usług zależnych (bazy danych, Ollama),
   - bindowanie portów administracyjnych wyłącznie na `127.0.0.1`.
3. Zwróć krótką tabelę: Plik | Problem | Konkretna poprawka.
```

## 5. Od czego zacząć w kole

1. Zainstaluj Roo Code w VS Code, podepnij lokalną Ollamę (albo API) i sprawdź tryb `Orchestrator` na jednym zadaniu w swoim projekcie.
2. Dodaj w repozytorium krótki plik `AGENTS.md` z komendami testów i zasadami bezpieczeństwa.
3. W pracy chmurowej (Claude Code lub Antigravity) przetestuj skille jakościowe (`design-taste-frontend`, `humanizer`, `modern-web-guidance`, `playwright-cli`), pakiet naukowy (`literature-search-arxiv`, `citation-checker`) oraz własny konektor MCP, na przykład pod Voice Studio, ComfyUI albo DaVinci Resolve.

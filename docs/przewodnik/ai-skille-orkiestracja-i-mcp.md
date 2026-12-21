# Warsztat Inżyniera AI: Skille, Orkiestracja, MCP i Pliki Sterujące

**Koło Naukowe DevOps & Virtualization Lab (WSKZ)**  
*Dodatkowy przewodnik praktyczny: jak zamienić zwykły czat z LLM w powtarzalny, wieloagentowy warsztat inżynierski — w wariancie chmurowym (Claude Code, Antigravity) i lokalnym (Roo Code w VS Code + Ollama/vLLM).*

---

## 1. Dlaczego sam czat z AI przestaje wystarczać?

Kopiowanie fragmentów kodu między przeglądarką a edytorem sprawdza się przy prostym skrypcie, ale zawodzi w realnych projektach: model gubi kontekst repozytorium, generuje szablonowy „AI slop” i za każdym razem trzeba mu tłumaczyć te same zasady projektu.

Nowoczesna praca z agentami AI opiera się na **czterech filarach**:
1. **Skille (`SKILL.md`)** — reużywalne instrukcje proceduralne i standardy jakości ładowane na żądanie.
2. **Konektory MCP (*Model Context Protocol*)** — ustandaryzowane wtyczki dające agentowi bezpieczny dostęp do zewnętrznych narzędzi (przeglądarki, bazy wiedzy, audio/wideo, ComfyUI, API).
3. **Orkiestracja (Subagenty / Orchestrator)** — dzielenie dużego zadania na mniejsze, izolowane podzadania z czystym oknem kontekstu.
4. **Pliki sterujące (`AGENTS.md`, `CLAUDE.md`, `.roorules`)** — stała „konstytucja” projektu wersjonowana w Gicie.

```mermaid
flowchart LR
    Rules["Pliki sterujące\n(AGENTS.md / CLAUDE.md / .roorules)"] --> Orch["Orkiestrator\n(Antigravity / Claude / Roo Code)"]
    Skills["Skille (SKILL.md)\nDesign, Security, SEO, Nauka"] --> Orch
    Orch --> Cloud["Wariant Chmurowy\n(Claude Code / Antigravity)"]
    Orch --> Local["Wariant Lokalny\n(VS Code + Roo Code + Ollama/vLLM)"]
    Orch --> MCP["Konektory MCP\nVoice Studio, DaVinci, ElevenLabs, ComfyUI, Playwright"]
```

---

## 2. Wariant Chmurowy: Claude Code i Antigravity

Środowiska takie jak **Claude Code** oraz **Google Antigravity** łączą mocne modele chmurowe z bezpośrednim dostępem do terminala, plików, przeglądarki i ekosystemu skilli.

### 2.1. Podstawowy zestaw skilli jakościowych i developerskich

| Skill / narzędzie | Do czego służy w praktyce? |
| :--- | :--- |
| **`taste-skill` (`design-taste-frontend`)** | **Uwaga:** zainstalowany w `.agents/skills/design-taste-frontend` skill to dokładnie **`tasteskill 2.5.1`** (*anti-slop frontend skill*). Wymusza nowoczesny, autorski design stron bez szablonowego wyglądu „AI-made”, z realną weryfikacją w przeglądarce. |
| **`no-ai-slop` & `humanizer`** | Usuwają typowe naleciałości tekstów generowanych przez LLM (sztuczne kontrasty „nie X, lecz Y”, nadmiar myślników, napuszone wstępy, puste podsumowania) — tekst brzmi naturalnie jak pisany przez inżyniera. |
| **`unlazy` / `GSD` (*Get Shit Done*)** | Zestawy reguł i workflow wymuszające na agencie konkretne dowożenie zmian od planu do weryfikacji, zamiast zatrzymywania się na „stubach”, `TODO` i półśrodkach. |
| **`find-skills` & `skill-creator`** | Odkrywanie gotowych skilli społeczności oraz szybkie pakowanie powtarzalnego procesu z własnego projektu w nowy plik `SKILL.md`. |
| **`agent-browser` & `playwright-cli`** | Sterowanie prawdziwą przeglądarką: klikanie, wypełnianie formularzy, zrzuty ekranu, audyt konsoli i automatyczne testy E2E aplikacji webowych. |
| **`mcp-builder`** | Przewodnik i szablony do szybkiego budowania własnych serwerów **MCP** (w Pythonie / TypeScript) łączących agenta z dowolnym lokalnym API lub aplikacją. |
| **`modern-web-guidance` & `web-design-guidelines`** | Aktualne wzorce HTML/CSS/JS (Dialog, Popover, Container Queries, View Transitions, Dark Mode, dostępność WCAG) — eliminują przestarzałe nawyki z danych treningowych modeli. |
| **`image-to-code` & `auditkit`** | Zamiana zrzutu ekranu/makiety bezpośrednio na działający komponent oraz szybki przekrojowy audyt jakości i bezpieczeństwa repozytorium. |

### 2.2. Skille naukowe i badawcze (Antigravity Science)

W Antigravity mamy gotowy pakiet pluginów **`scientific-literature`** oraz **`science-overview`**, przydatny studentom przy pracach dyplomowych, przeglądach literatury i projektach badawczych:

* **Wyszukiwanie publikacji:** `literature-search-arxiv` (preprinty CS/AI/fizyka), `literature-search-openalex` (baza cytowań, DOI, h-index), `literature-search-biorxiv`, `literature-search-europepmc`, `pubmed-database`, `clinical-trials-database`, `openfda-database`.
* **Pobieranie i przetwarzanie prac:** `paper-finder` (pobieranie PDF/XML/LaTeX/suplementów) oraz `paper-processing` (rozbicie PDF i tabel na ustrukturyzowane fragmenty z koordynatami cytowań).
* **Audyt bibliografii i faktów:** `citation-checker` + interaktywny `citation-check-viewer` — wykrywa zmyślone referencje (halucynacje bibliograficzne!), weryfikuje metadane w CrossRef/OpenAlex i sprawdza, czy cytowany artykuł faktycznie potwierdza przypisane mu twierdzenie.
* **Kuracja danych:** `dataset-curator` + `curated-dataset-viewer` — ekstrakcja ustrukturyzowanych pomiarów z wielu artykułów do JSON/CSV/Excela z cytatami źródłowymi.

### 2.3. Pakiet SEO / GEO i dokumenty biurowe (Claude Skills)

W lokalnym katalogu skilli Claude (`~/.claude/skills/`) znajduje się również bogaty zestaw narzędzi wykraczających poza sam kod:
* **SEO i GEO (*Generative Engine Optimization*):** niemal 30 wyspecjalizowanych skilli i definicji subagentów (`seo-audit`, `seo-technical`, `seo-geo` pod cytowalność w wyszukiwarkach AI, `seo-schema`, `seo-sitemap`, `seo-sxo`, `seo-page`, `seo-agentic`, `seo-performance`) — świetne do audytu stron projektów studenckich i portali WWW.
* **Automatyzacja dokumentów i badań:** `pdf`, `docx`, `pptx`, `xlsx`, `deep-research`, `chrome-browser`.

### 2.4. Konektory MCP — łączenie agenta ze światem audio, wideo i grafiki

Protokół **MCP (*Model Context Protocol*)** pozwala podpiąć do agenta dowolne narzędzie kreatywne lub produkcyjne jako zestaw wywoływanych funkcji:

| Konektor MCP | Zastosowanie i potencjał projektowy |
| :--- | :--- |
| **Voice Studio MCP (`voicestudio`)** | Lokalny serwer MCP do syntezy mowy, generowania lektora, podcastów i materiałów dydaktycznych — **świetny temat na własny projekt studencki (S6 / Projekt 11)** łączący lokalne modele TTS z agentem! |
| **ElevenLabs MCP** | Chmurowa synteza głosu wysokiej jakości, klonowanie barwy głosu, efekty dźwiękowe i generowanie ścieżek lektorskich z poziomu promptu. |
| **DaVinci Resolve MCP** | Automatyzacja montażu wideo: cięcie klipów, układanie osi czasu, dodawanie napisów i znaczników bezpośrednio z agenta AI. |
| **ComfyUI MCP** | Uruchamianie lokalnych grafów generowania obrazu/wideo (Flux, SDXL, Wan) na własnym GPU bezpośrednio z workflow agenta. |
| **Pinokio / Gepeto** | Uruchamianie i pakowanie lokalnych aplikacji AI (ComfyUI, TTS, narzędzia audio/wideo) jako 1-klikowych launcherów. |

---

## 3. Wariant Lokalny: Roo Code w VS Code i tryb Orchestrator

Jeśli chcesz pracować **w pełni lokalnie (prywatność, zero kosztów tokenów, własne GPU z Ollama / vLLM / LM Studio)** albo elastycznie łączyć różne modele bez przywiązania do jednego dostawcy, jedną z najlepszych wtyczek do **Visual Studio Code** jest **Roo Code**.

### Dlaczego Roo Code + tryb `Orchestrator` to przełom?

Większość początkujących uruchamia jeden długi wątek czatu do całego projektu. Po 20–30 wiadomościach okno kontekstu puchnie, model zaczyna mieszać stare błędy z nowymi, a lokalne modele 8B–32B gubią wątek.

**Tryb `Orchestrator` (tzw. *Boomerang Tasks*) w Roo Code rozwiązuje ten problem u podstaw:**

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

### Co zyskujesz w praktyce?
1. **Izolowany, czysty kontekst dla każdego kroku:** `Orchestrator` przekazuje podzadaniu tylko to, co potrzebne, a po zakończeniu otrzymuje zwięzłe podsumowanie (jak bumerang). Dzięki temu nawet lokalny model na 16 GB VRAM pracuje ostro i precyzyjnie.
2. **Różne modele do różnych trybów (Profile API):** możesz przypisać mocniejszy model (np. chmurowy lub większy lokalny `gpt-oss:20b` / `qwen2.5-coder:32b`) do `Orchestrator` i `Architect`, a lekki, błyskawiczny model lokalny (np. `qwen2.5-coder:7b` / `14b` z Ollamy) do `Code` i `Ask`.
3. **Pełna kontrola nad uprawnieniami:** dla każdego trybu ustawiasz, czy wolno mu tylko czytać pliki (`Architect`, `Ask`), czy także edytować kod i wykonywać komendy w terminalu (`Code`, `Debug`).
4. **Własne tryby (*Custom Modes*):** w pliku `.roomodes` możesz zdefiniować np. tryb `DevSecOps Reviewer` (tylko odczyt + audyt Dockerfile/compose) albo `Docs Writer` (pisanie wyłącznie w katalogu `docs/`).

### Szybka konfiguracja Roo Code z lokalną Ollamą (3 kroki)
1. W VS Code zainstaluj rozszerzenie **Roo Code** (`RooVeterinaryInc.roo-cline`).
2. W ustawieniach Roo Code dodaj profil **API Provider: Ollama** (adres `http://127.0.0.1:11434`, model np. `qwen2.5-coder:14b` lub `gpt-oss:20b`, ustaw większy `Context Window` np. `32768`).
3. Przełącz tryb w dolnym pasku Roo Code na **`Orchestrator`** i podaj konkretny cel wraz z warunkiem zakończenia (np. *„Zaimplementuj endpoint `/health`, dodaj `healthcheck` w `compose.yaml` i zweryfikuj przez `pytest`”*).

---

## 4. Pliki Sterujące Agentami (`AGENTS.md`, `CLAUDE.md`, `.roorules`, `SKILL.md`)

Największa różnica między chaotycznym „vibe codingiem” a profesjonalną pracą z AI to **pliki sterujące trzymane w repozytorium Git**. Agent czyta je automatycznie na starcie sesji i od razu zna zasady projektu.

### 4.1. Mapa plików sterujących w popularnych narzędziach

| Plik / katalog | Narzędzie | Do czego służy? |
| :--- | :--- | :--- |
| **`AGENTS.md`** | **Otwarty standard** (Codex, Antigravity, Roo Code, wiele IDE) | Uniwersalna instrukcja projektu: architektura, komendy build/test, konwencje kodu i zakazy. |
| **`CLAUDE.md`** | **Claude Code** | Pamięć projektu i reguły pracy dla Claude (często wskazuje lub uzupełnia `AGENTS.md`). |
| **`GEMINI.md` / `.agents/rules/`** | **Antigravity / Gemini CLI** | Reguły projektu i globalne preferencje użytkownika. |
| **`.roorules` / `.roo/rules/`** | **Roo Code (VS Code)** | Reguły globalne lub per tryb (np. `.roo/rules-code/`, `.roo/rules-architect/`). |
| **`.agents/skills/<nazwa>/SKILL.md`** | **Wspólny format skilli** | Procedura wielokrotnego użytku z metadanymi YAML (`name`, `description`) ładowana tylko wtedy, gdy zadanie pasuje do opisu. |

### 4.2. Wzorzec dobrego pliku `AGENTS.md` (gotowiec do repozytorium studenckiego)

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

### 4.3. Anatomia własnego pliku `SKILL.md`

Jeśli zauważysz, że często prosisz agenta o to samo (np. audyt `Dockerfile` pod kątem bezpieczeństwa albo generowanie raportu z laboratorium), zapisz to jako skill w `.agents/skills/moj-audyt-docker/SKILL.md`:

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

---

## 5. Podsumowanie — jak zacząć w kole?

1. **Na co dzień w VS Code (lokalnie lub hybrydowo):** zainstaluj **Roo Code**, podepnij Ollamę lub API i przetestuj tryb **`Orchestrator`** na swoim projekcie z koła.
2. **W każdym repozytorium projektu:** dodaj krótki **`AGENTS.md`** (lub `CLAUDE.md`) z komendami testów i zasadami bezpieczeństwa — od razu podniesiesz jakość generowanego kodu.
3. **W wariancie chmurowym (Claude Code / Antigravity):** korzystaj ze skilli jakościowych (`design-taste-frontend`, `humanizer`, `modern-web-guidance`, `playwright-cli`), pakietu naukowego (`literature-search-arxiv`, `citation-checker`) oraz eksperymentuj z własnymi konektorami **MCP** (np. **Voice Studio**, **ComfyUI**, **DaVinci Resolve**).

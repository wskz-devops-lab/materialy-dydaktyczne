# Warsztat inżyniera AI: skille, orkiestracja, Zoo Code, MCP i pliki sterujące

Koło Naukowe DevOps & Virtualization Lab (WSKZ). Praktyczny przewodnik po pracy z agentami AI w wariancie chmurowym (Claude Code, Google Antigravity) i lokalnym (Zoo Code w Visual Studio Code z Ollamą, vLLM lub LM Studio).

## 1. Od zwykłego czatu do powtarzalnego warsztatu

Kopiowanie fragmentów kodu między przeglądarką a edytorem wystarcza przy krótkim skrypcie. W większym repozytorium szybko przestaje działać: model nie widzi reszty projektu, wkleja schematyczny kod albo rozmyty tekst, a w każdej kolejnej rozmowie trzeba mu przypominać te same zasady.

Rozwiązaniem jest rozdzielenie pracy na cztery elementy:

1. Skille (`SKILL.md`), czyli krótkie procedury i wymagania ładowane dopiero wtedy, gdy pasują do zadania (*progressive disclosure*). Dzięki temu nie zapychają okna kontekstu, gdy nie są potrzebne.
2. Konektory MCP (*Model Context Protocol*), które podpinają do agenta żywe narzędzia i zewnętrzne programy (przeglądarkę, bazę publikacji, edytor wideo, syntezator mowy, ComfyUI, własne API).
3. Orkiestrację, czyli podział dużego zadania na mniejsze, izolowane podzadania uruchamiane w świeżym oknie kontekstu.
4. Pliki sterujące wersjonowane w Gicie (`AGENTS.md`, `CLAUDE.md`, reguły Zoo Code), które agent czyta automatycznie przy uruchomieniu.

```mermaid
flowchart LR
    Rules["Pliki sterujące\n(AGENTS.md / CLAUDE.md / reguły Zoo Code)"] --> Orch["Orkiestrator\n(Antigravity / Claude / Zoo Code)"]
    Skills["Skille (SKILL.md)\nDesign, Security, SEO, Nauka"] --> Orch
    Orch --> Cloud["Wariant Chmurowy\n(Claude Code / Antigravity)"]
    Orch --> Local["Wariant Lokalny\n(VS Code + Zoo Code + Ollama/vLLM)"]
    Orch --> MCP["Konektory MCP\nVoice Studio, DaVinci, ElevenLabs, ComfyUI, Playwright"]
```

Różnica między skillem a serwerem MCP jest prosta: **skill uczy agenta, jak wykonać procedurę krok po kroku**, natomiast **MCP daje mu nowe narzędzia i dostęp do zewnętrznych danych**. W praktyce najczęściej łączy się oba mechanizmy.

## 2. Wariant chmurowy: Claude Code i Google Antigravity

Claude Code i Google Antigravity łączą mocne modele chmurowe z bezpośrednim dostępem do terminala, plików repozytorium, przeglądarki oraz lokalnych skilli. Nowe skille społeczności można wyszukiwać i instalować z terminala przez ekosystem `find-skills` (np. `npx skills find`), a własne trzymać w `.agents/skills/` (wspólny katalog między narzędziami) lub `.claude/skills/`.

### 2.1. Skille jakościowe i deweloperskie

| Skill lub narzędzie | Jak działa w praktyce |
| :--- | :--- |
| `taste-skill` (`design-taste-frontend`) | Zainstalowany w `.agents/skills/design-taste-frontend` skill to dokładnie `tasteskill 2.5.1`. Pilnuje autorskiego projektu strony bez szablonowego wyglądu generatorów AI, narzuca spójny system typografii i marginesów oraz wymaga sprawdzenia efektu w prawdziwej przeglądarce. |
| `no-ai-slop` i `humanizer` | Redagują tekst jak uważny edytor: usuwają sztuczne kontrasty ("nie X, lecz Y"), nadmiar myślników pauzowych, puste podsumowania, ozdobne pogrubienia i napuszone frazesy, zachowując wszystkie fakty. |
| `unlazy` / `GSD` (*Get Shit Done*) | Zestawy reguł wymuszające dowiezienie pełnego rozwiązania od planu po testy, zamiast zostawiania zaślepek, niekompletnych funkcji i komentarzy `TODO`. |
| `find-skills` i `skill-creator` | Pierwszy służy do wyszukiwania gotowych skilli z repozytoriów społeczności w trakcie pracy, drugi pomaga spakować własny, powtarzalny proces w nowy plik `SKILL.md`. |
| `agent-browser` i `playwright-cli` | Dają agentowi sterowanie prawdziwą przeglądarką: nawigacja, klikanie, formularze, zrzuty ekranu, odczyt błędów konsoli i testy E2E po wdrożeniu. |
| `mcp-builder` | Przewodnik i szablony do pisania własnych serwerów MCP w Pythonie (`FastMCP`) lub TypeScript, z poprawną walidacją wejścia i obsługą błędów. |
| `modern-web-guidance` i `web-design-guidelines` | Aktualne wzorce HTML, CSS i JS (natywny `dialog`, `popover`, Container Queries, View Transitions, tryb ciemny, dostępność WCAG), dzięki którym agent nie powiela przestarzałych rozwiązań z danych treningowych. |
| `image-to-code` i `auditkit` | Przerabianie makiety lub zrzutu ekranu na działający kod oraz szybki przegląd jakości i bezpieczeństwa repozytorium. |

Przykładowy łańcuch pracy nad nową stroną lub aplikacją webową w wariancie chmurowym:
1. `modern-web-guidance` sprawdza aktualne standardy HTML/CSS przed napisaniem kodu.
2. `design-taste-frontend` (`tasteskill 2.5.1`) pilnuje układu, typografii i unikania szablonów AI.
3. `agent-browser` lub `playwright-cli` otwiera działającą aplikację w przeglądarce, sprawdza konsolę i robi zrzuty ekranu.
4. `humanizer` / `no-ai-slop` oczyszcza treść dokumentacji i opisów na stronie przed publikacją.

### 2.2. Skille naukowe i badawcze (Antigravity)

W Antigravity działają wbudowane pluginy `scientific-literature` oraz `science-overview`. Przydają się przy pracach inżynierskich, magisterskich, przeglądach literatury i projektach badawczych koła.

Do przeszukiwania baz naukowych służą `literature-search-arxiv` (preprinty CS, AI, fizyka), `literature-search-openalex` (DOI, cytowania, h-index, instytucje), `literature-search-biorxiv`, `literature-search-europepmc`, `pubmed-database`, `clinical-trials-database` oraz `openfda-database`. Pełne artykuły (PDF, XML, LaTeX, suplementy) pobiera `paper-finder`, a `paper-processing` rozkłada PDF i arkusze danych na ustrukturyzowane fragmenty tekstu, tabele i obrazy z koordynatami w źródle.

Przy pisaniu prac dyplomowych najwięcej czasu oszczędzają dwa zestawy z interaktywnymi podglądami:
- `citation-checker` (`citation-check-viewer`): wyciąga bibliografię i przypisane cytowania z manuskryptu, weryfikuje metadane w CrossRef i OpenAlex (wyłapuje zmyślone publikacje), a dla przypisanych twierdzeń sprawdza w pełnym PDF-ie, czy cytowana praca faktycznie je potwierdza.
- `dataset-curator` (`curated-dataset-viewer`): zbiera konkretne parametry i pomiary z wielu artykułów do ujednoliconego schematu JSON, CSV lub Excela, dołączając dokładny cytat źródłowy do każdego wiersza.

Dla projektów historycznych i lingwistycznych dostępny jest również skill `predictingthepast` (modele Aeneas i Ithaca do analizy i datowania tekstów starożytnych).

### 2.3. Pakiet SEO/GEO i dokumenty biurowe w Claude

W lokalnym katalogu skilli Claude (`~/.claude/skills/` oraz `~/.claude/agents/`) znajduje się blisko 30 skilli i definicji subagentów do SEO oraz GEO (*Generative Engine Optimization*, czyli optymalizacji treści pod wyszukiwarki oparte o LLM). Przy projektach webowych i portalu koła przydają się m.in.:
- `seo-audit` i `seo-technical` (indeksowanie, nagłówki, błędy crawl, wydajność),
- `seo-geo` i `seo-agentic` (struktura treści pod cytowalność przez modele AI),
- `seo-schema` i `seo-sitemap` (dane strukturalne JSON-LD, mapy witryn),
- `seo-sxo`, `seo-page`, `seo-content` i `seo-performance`.

Obok nich działają skille do generowania i obróbki dokumentów oraz badań: `pdf`, `docx`, `pptx`, `xlsx`, `deep-research` i `chrome-browser`.

### 2.4. Konektory MCP do audio, wideo i grafiki

Protokół MCP pozwala połączyć agenta z aplikacjami kreatywnymi i multimedialnymi, co otwiera ciekawe tematy projektów w kole.

| Konektor MCP | Zastosowanie |
| :--- | :--- |
| Voice Studio MCP (`voicestudio`) | Lokalny serwer MCP do syntezy mowy, nagrywania lektora, podcastów i materiałów dydaktycznych. Bardzo dobry temat na autorski projekt studencki (S6 lub Projekt 11), łączący lokalny silnik TTS z własnym serwerem MCP. |
| ElevenLabs MCP | Chmurowa synteza mowy, klonowanie barwy głosu i generowanie efektów dźwiękowych bezpośrednio z narzędzi agenta. |
| DaVinci Resolve MCP | Automatyzacja montażu wideo: cięcie klipów, układanie osi czasu, dodawanie napisów i znaczników bez ręcznego klikania powtarzalnych sekwencji. |
| ComfyUI MCP | Uruchamianie lokalnych grafów generowania obrazu i wideo (Flux, SDXL, Wan) na własnym GPU wprost z workflow agenta. |
| Pinokio i Gepeto | Instalacja, uruchamianie i pakowanie lokalnych aplikacji AI (ComfyUI, TTS, narzędzia audio/wideo) jako 1-klikowych launcherów. |

Przykładowy wpis konfigurujący lokalny serwer MCP (np. w konfiguracji Claude lub Zoo Code):

```json
{
  "mcpServers": {
    "voicestudio": {
      "command": "uv",
      "args": ["run", "--directory", "/sciezka/do/voicestudio-mcp", "server.py"]
    }
  }
}
```

## 3. Wariant lokalny: Zoo Code w Visual Studio Code

Jeśli chcesz pracować w pełni lokalnie (prywatność kodu, brak opłat za tokeny, własne GPU przez Ollamę, vLLM albo LM Studio) lub swobodnie łączyć modele lokalne z chmurowymi bez przywiązania do jednego dostawcy, zainstaluj w Visual Studio Code rozszerzenie **Zoo Code** (`ZooCodeOrganization.zoo-code`).

Zoo Code to aktywnie rozwijana przez społeczność kontynuacja (fork starszego projektu Roo Code / Cline), rozbudowana o mechanizmy kluczowe przy dłuższych, autonomicznych sesjach pracy.

### Dlaczego tryb Orchestrator w Zoo Code działa tak dobrze

W klasycznym czacie wszystko toczy się w jednym długim wątku. Po kilkudziesięciu wymianach historia puchnie, stare komunikaty błędów mieszają się z aktualnym kodem, a lokalne modele 8B-32B zaczynają halucynować lub powtarzać te same poprawki.

Zoo Code rozwiązuje to przez modalną architekturę wieloagentową z trybem `Orchestrator`:

```mermaid
flowchart TD
    User["Cel: Zbuduj usługę FastAPI + Docker + testy + README"] --> Orch["Zoo Code: Orchestrator\n(Dzieli cel, koordynuje równoległe podzadania)"]
    Orch -->|Podzadanie 1 - czysty kontekst| Arch["Tryb: Architect\n(Plan i struktura, tylko odczyt)"]
    Arch -->|Zwraca plan| Orch
    Orch -->|Podzadanie 2 - czysty kontekst| Code["Tryb: Code\n(Implementacja, Dockerfile, compose.yaml)"]
    Code -->|Podsumowanie zmian| Orch
    Orch -->|Podzadanie 3 - czysty kontekst| Debug["Tryb: Debug\n(Uruchamia pytest i poprawia błędy)"]
    Debug -->|Raport z weryfikacji| Orch
    Orch -.-> Semble["Semble Codebase Intelligence\n(Semantyczne wyszukiwanie / Qdrant)"]
    Orch -.-> DCG["Destructive Command Guard (DCG)\n(Ochrona terminala)"]
```

Cztery konkretne przewagi Zoo Code w codziennej pracy:

1. Równoległa koordynacja podzadań i czyste okna kontekstu: `Orchestrator` dzieli zadanie na mniejsze kroki, potrafi prowadzić podzadania równolegle, odzyskiwać stan relacji parent/child i izoluje kontekst każdego etapu. Dzięki temu nawet lokalny model na karcie 16 GB VRAM pracuje na krótkim, czystym kontekście.
2. Profile modeli per tryb (BYOK): do `Orchestrator` i `Architect` przypisujesz mocniejszy model (np. lokalny `gpt-oss:20b` / `qwen2.5-coder:32b` lub chmurowy Claude/Gemini), a do rutynowych edycji w `Code` i szybkich pytań w `Ask` lekki model lokalny z Ollamy lub LM Studio.
3. Semble Codebase Intelligence: wbudowane semantyczne indeksowanie i wyszukiwanie w kodzie (z lokalną bazą wektorową, np. Qdrant). Agent sam odnajduje powiązane definicje i moduły w dużym repozytorium bez ręcznego wklejania ścieżek.
4. Destructive Command Guard (DCG): bezpiecznik dla dłuższych sesji autonomicznych. Blokuje groźne polecenia w terminalu (np. ryzykowne `rm`, nadpisania historii Gita, zmiany poza katalogiem roboczym) lub wymusza jawne potwierdzenie, przepuszczając bezpieczne komendy testowe.

Do tego dochodzi natywne wsparcie serwerów MCP, kontrola granic dostępu w projektach multi-root oraz własne tryby robocze (np. dedykowany tryb `DevSecOps Reviewer` tylko do odczytu z audytem `Dockerfile` i `compose.yaml`).

### Szybka konfiguracja Zoo Code z lokalną Ollamą

1. W VS Code zainstaluj wtyczkę `ZooCodeOrganization.zoo-code` (Zoo Code).
2. W ustawieniach profili API dodaj dostawcę `Ollama` (adres `http://127.0.0.1:11434`), wybierz model (np. `qwen2.5-coder:14b` lub `gpt-oss:20b`) i ustaw odpowiednio duże okno kontekstu (np. `32768`).
3. Opcjonalnie włącz indeksowanie kodu (Semble + lokalny kontener Qdrant w Dockerze) dla większych repozytoriów.
4. Na dolnym pasku przełącz tryb na `Orchestrator` i podaj konkretny cel z warunkiem odbioru, np. "Dodaj endpoint `/health`, dopisz `healthcheck` w `compose.yaml`, uruchom `pytest` i wypisz wynik".

## 4. Pliki sterujące agentami (`AGENTS.md`, `CLAUDE.md`, reguły Zoo Code, `SKILL.md`)

Zamiast powtarzać te same zasady w każdym prompcie, zapisz je w repozytorium Git. Agent wczyta je sam przy starcie sesji.

### 4.1. Jakie pliki czytają poszczególne narzędzia

| Plik lub katalog | Narzędzie | Zastosowanie |
| :--- | :--- | :--- |
| `AGENTS.md` | Otwarty standard (Zoo Code, Antigravity, Codex i wiele IDE) | Główna instrukcja projektu: stos technologiczny, komendy build/test, konwencje i zakazy. |
| `CLAUDE.md` | Claude Code | Pamięć projektu i reguły pracy dla Claude; często uzupełnia lub wskazuje `AGENTS.md`. |
| `GEMINI.md` / `.agents/rules/` | Antigravity / Gemini CLI | Reguły repozytorium oraz globalne preferencje użytkownika. |
| Reguły workspace i custom modes w Zoo Code | Zoo Code (VS Code) | Reguły projektu (w tym `AGENTS.md`), granice dostępu multi-root oraz własne tryby pracy. |
| `.agents/skills/<nazwa>/SKILL.md` | Wspólny format skilli | Procedura z nagłówkiem YAML (`name`, `description`), ładowana dopiero wtedy, gdy zadanie pasuje do opisu. |

Dobra zasada przy pisaniu `AGENTS.md`: trzymaj go krótko (zwykle 40-120 linii), wpisuj konkretne komendy weryfikacji i twarde reguły bezpieczeństwa zamiast ogólników w stylu "pisz czysty kod".

### 4.2. Przykładowy plik `AGENTS.md` do projektu w kole

Umieść taki plik w katalogu głównym swojego repozytorium `projekt-...`:

```markdown
# Zasady projektu (AGENTS.md)

## Cel i stos technologiczny
- Projekt: Lokalny serwer AI (Ollama + Open WebUI) z automatyzacją Ansible.
- Środowisko: Debian 12, Docker Compose v2, Ansible (`community.docker`).

## Komendy weryfikacyjne (uruchamiaj po zmianach)
- Walidacja Compose: `docker compose -f compose/compose.yaml config -q`
- Linter Ansible: `ansible-lint ansible/playbook.yml`
- Testy aplikacji: `pytest -q`

## Zasady bezpieczeństwa i higieny
- Nie wystawiaj portów usług bez logowania na `0.0.0.0` (używaj `127.0.0.1:PORT:PORT`).
- Przypinaj konkretne wersje obrazów Docker (bez tagów `:latest` i `:main`).
- Nie commituj plików `.env`, kluczy SSH ani wag modeli (`volumes/`).
- Pracuj na osobnym branchu i przed commitem sprawdź `git diff`.
```

### 4.3. Własny plik `SKILL.md`

Jeśli często zlecasz agentowi tę samą procedurę, na przykład audyt `Dockerfile` albo przygotowanie podsumowania po zajęciach, zapisz ją w `.agents/skills/moj-audyt-docker/SKILL.md`:

```markdown
---
name: moj-audyt-docker
description: Audytuje Dockerfile i compose.yaml pod kątem bezpieczeństwa (non-root, przypięte tagi, healthcheck, bindowanie 127.0.0.1).
---

# Procedura audytu kontenerów
1. Sprawdź wszystkie pliki `Dockerfile` i `compose.yaml` w repozytorium.
2. Zweryfikuj 4 punkty:
   - brak tagów `:latest` i `:main`,
   - obecność `USER` (non-root) w `Dockerfile`,
   - obecność `healthcheck` dla usług zależnych (bazy danych, Ollama),
   - bindowanie portów administracyjnych wyłącznie na `127.0.0.1`.
3. Zwróć krótką tabelę: Plik | Problem | Konkretna poprawka.
```

### 4.4. Minimalny własny serwer MCP w Pythonie (`FastMCP`)

Zbudowanie prostego konektora MCP (np. do podglądu statusu własnego homelabu albo sterowania lokalnym syntezatorem mowy) zajmuje kilkanaście linijek kodu w Pythonie z biblioteką `mcp`:

```python
from mcp.server.fastmcp import FastMCP
import subprocess

mcp = FastMCP("homelab-status")

@mcp.tool()
def docker_ps() -> str:
    """Zwraca listę działających kontenerów Docker na lokalnym hoście."""
    res = subprocess.run(
        ["docker", "ps", "--format", "{{.Names}}\t{{.Status}}\t{{.Ports}}"],
        capture_output=True, text=True, check=False, timeout=10
    )
    return res.stdout or res.stderr

if __name__ == "__main__":
    mcp.run()
```

Takie narzędzie możesz podpiąć jednocześnie do Claude Code, Antigravity i Zoo Code.

## 5. Od czego zacząć w kole

1. Zainstaluj Zoo Code (`ZooCodeOrganization.zoo-code`) w VS Code, podepnij lokalną Ollamę lub API i sprawdź tryb `Orchestrator` na jednym zadaniu w swoim projekcie.
2. Dodaj w repozytorium krótki plik `AGENTS.md` z komendami testów i zasadami bezpieczeństwa.
3. W wariancie chmurowym (Claude Code lub Antigravity) przetestuj skille jakościowe (`design-taste-frontend`, `humanizer`, `modern-web-guidance`, `playwright-cli`), pakiet naukowy (`literature-search-arxiv`, `citation-checker`) oraz zbuduj prosty konektor MCP (np. pod homelab, Voice Studio albo ComfyUI).

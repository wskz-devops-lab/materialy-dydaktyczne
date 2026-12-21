# Warsztat inżyniera AI: skille, orkiestracja, Zoo Code, MCP i pliki sterujące

Koło Naukowe DevOps & Virtualization Lab (WSKZ). Praktyczny przewodnik po pracy z agentami AI w wariancie chmurowym (Claude Code, Google Antigravity) i lokalnym (Zoo Code w Visual Studio Code z Ollamą, vLLM lub LM Studio).

## 1. Od zwykłego czatu do powtarzalnego warsztatu

Kopiowanie fragmentów kodu między przeglądarką a edytorem wystarcza przy krótkim skrypcie. W większym repozytorium szybko przestaje działać: model nie widzi reszty projektu, wkleja schematyczny kod albo rozmyty tekst, a w każdej kolejnej rozmowie trzeba mu przypominać te same zasady.

Rozwiązaniem jest rozdzielenie pracy na cztery elementy:

1. Skille (`SKILL.md`), czyli krótkie procedury i wymagania ładowane dopiero wtedy, gdy pasują do zadania (*progressive disclosure*). Dzięki temu nie zapychają okna kontekstu, gdy nie są potrzebne.
2. Konektory MCP (*Model Context Protocol*), które podpinają do agenta żywe narzędzia i zewnętrzne programy (przeglądarkę, bazę publikacji, generatory multimediów, edytor wideo, syntezator mowy, ComfyUI, własne API).
3. Orkiestrację, czyli podział dużego zadania na mniejsze, izolowane podzadania uruchamiane w świeżym oknie kontekstu.
4. Pliki sterujące wersjonowane w Gicie (`AGENTS.md`, `CLAUDE.md`, `GEMINI.md`, reguły Zoo Code), które agent czyta automatycznie przy uruchomieniu.

```mermaid
flowchart LR
    Rules["Pliki sterujące\n(AGENTS.md / CLAUDE.md / GEMINI.md / Zoo Code)"] --> Orch["Orkiestrator\n(Antigravity / Claude / Zoo Code)"]
    Skills["Skille (SKILL.md)\nDesign, Security, SEO, Nauka"] --> Orch
    Orch --> Cloud["Wariant Chmurowy\n(Claude Code / Antigravity)"]
    Orch --> Local["Wariant Lokalny\n(VS Code + Zoo Code + Ollama/vLLM)"]
    Orch --> MCP["Konektory MCP\nVoice Studio, davinci.ai, Resolve, ElevenLabs, ComfyUI, Context7"]
```

Różnica między skillem a serwerem MCP jest prosta: skill uczy agenta, jak wykonać procedurę krok po kroku, natomiast MCP daje mu nowe narzędzia i dostęp do zewnętrznych danych. W praktyce najczęściej łączy się oba mechanizmy.

## 2. Wariant chmurowy: Google Antigravity i Claude Code

### 2.1. Jak pracować w Google Antigravity (modele, Orchestrator i ustawienia)

Google Antigravity łączy edytor, terminal, wbudowaną przeglądarkę i system subagentów z własnymi modelami oraz możliwością przełączania poziomów rozumowania (*thinking levels*):

| Model w Antigravity | Charakterystyka i kiedy go wybrać |
| :--- | :--- |
| Gemini 4 Neon | Flagowy model rozumujący z regulacją wysiłku (`Low`, `Medium`, `High`, `Extra` / `xhigh`). Dobry do trudnej architektury, debugowania i długich refaktoryzacji. |
| Gemini 4 Carbon | Mocny model ogólny do codziennej pracy programistycznej i analizy kodu. |
| Gemini 4 Hydrogen | Szybki, lekki model dostępny we wszystkich planach (w tym darmowym). Sprawdza się w prostych edycjach i szybkich pytaniach. |
| Orchestrator (`Orchestrator (Neon)` / `Orchestrator (Carbon)`) | Tryb dwumodelowy: paruje silny model planujący (Neon lub Carbon) z szybszym modelem wykonawczym (Hydrogen). Planer dzieli zadanie i pilnuje architektury, a wykonawca szybko realizuje konkretne kroki. |

Przydatne skróty (slash commands) w Antigravity:
- `/plan` i `/grill-me`: zaplanowanie zmian krok po kroku albo krótki wywiad przed kodowaniem, żeby doprecyzować decyzje projektowe.
- `/boost`: głębsza analiza, wieloperspektywiczne podejście i rygorystyczna weryfikacja przy trudnych problemach.
- `/teamwork` i `/swarm`: praca na wielu równoległych agentach w większych zadaniach.
- `/goal`: tryb dla długich, wieloetapowych zadań wymagających pełnego dowiezienia celu.
- `/compact`: kompresja długiego wątku w celu zwolnienia okna kontekstu.
- `/learn` i `/plugin`: utrwalenie wypracowanych reguł oraz zarządzanie pluginami (np. `scientific-literature`, `modern-web-guidance`).

Hierarchia ładowania personalizacji w Antigravity (od najwyższego priorytetu):
1. Katalog projektu (`.agents/rules/`, `.agents/skills/`, `AGENTS.md`, `GEMINI.md` przeszukiwane w górę do katalogu `.git`).
2. Jawne konfiguracje `skills.json` i `plugins.json` w projekcie.
3. Globalna konfiguracja użytkownika w `~/.gemini/config/` (w tym pluginy i `mcp_config.json`).
4. Skille wbudowane w aplikację.

### 2.2. Jak pracować ze skillami w Claude Code i jak sprawdzić, co już masz

W Claude Code skille zapisuje się jako foldery zawierające plik `SKILL.md` (z metadanymi YAML na górze i procedurą w Markdownie). Nazwa folderu staje się komendą wywołania.

Gdzie Claude Code i współdzielone narzędzia trzymają skille:
- `~/.claude/skills/`: globalne skille użytkownika (w tym podkatalog `~/.claude/skills/synced/` z synchronizowanymi skillami konta),
- `.claude/skills/`: skille lokalne dla konkretnego repozytorium,
- `~/.agents/skills/`: wspólny katalog skilli widziany przez wiele narzędzi (m.in. Claude, Antigravity i CLI `npx skills`).

Jak sprawdzić i przeładować skille w trakcie pracy:
- Wpisz `/` w oknie czatu Claude Code, aby otworzyć menu komend i zobaczyć dostępne skille (`/nazwa-skilla`).
- Po dodaniu lub edycji plików `SKILL.md` wpisz `/reload-skills`, żeby przeładować listę bez restartu sesji.
- Jeśli skill nie pojawia się w menu albo nie uruchamia się automatycznie, uruchom `/skill-doctor` do diagnostyki konfiguracji.
- Jeśli chcesz w sekundę wylistować wszystkie skille zainstalowane na dysku (również zsynchronizowane i współdzielone), wykonaj w terminalu:

```bash
find ~/.claude/skills ~/.agents/skills -maxdepth 4 -name "SKILL.md" 2>/dev/null | sort
```

### 2.3. Skille jakościowe i deweloperskie

Nowe skille społeczności można wyszukiwać i instalować z terminala przez `find-skills` (np. `npx skills find`). Najbardziej przydatny zestaw startowy:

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

Przykładowy łańcuch pracy nad nową stroną lub aplikacją webową:
1. `modern-web-guidance` sprawdza aktualne standardy HTML/CSS przed napisaniem kodu.
2. `design-taste-frontend` (`tasteskill 2.5.1`) pilnuje układu, typografii i unikania szablonów AI.
3. `agent-browser` lub `playwright-cli` otwiera działającą aplikację w przeglądarce, sprawdza konsolę i robi zrzuty ekranu.
4. `humanizer` / `no-ai-slop` oczyszcza treść dokumentacji i opisów na stronie przed publikacją.

### 2.4. Skille naukowe i badawcze (Antigravity)

W Antigravity działają wbudowane pluginy `scientific-literature` oraz `science-overview`. Przydają się przy pracach inżynierskich, magisterskich, przeglądach literatury i projektach badawczych koła.

Do przeszukiwania baz naukowych służą `literature-search-arxiv` (preprinty CS, AI, fizyka), `literature-search-openalex` (DOI, cytowania, h-index, instytucje), `literature-search-biorxiv`, `literature-search-europepmc`, `pubmed-database`, `clinical-trials-database` oraz `openfda-database`. Pełne artykuły (PDF, XML, LaTeX, suplementy) pobiera `paper-finder`, a `paper-processing` rozkłada PDF i arkusze danych na ustrukturyzowane fragmenty tekstu, tabele i obrazy z koordynatami w źródle.

Przy pisaniu prac dyplomowych najwięcej czasu oszczędzają dwa zestawy z interaktywnymi podglądami:
- `citation-checker` (`citation-check-viewer`): wyciąga bibliografię i przypisane cytowania z manuskryptu, weryfikuje metadane w CrossRef i OpenAlex (wyłapuje zmyślone publikacje), a dla przypisanych twierdzeń sprawdza w pełnym PDF-ie, czy cytowana praca faktycznie je potwierdza.
- `dataset-curator` (`curated-dataset-viewer`): zbiera konkretne parametry i pomiary z wielu artykułów do ujednoliconego schematu JSON, CSV lub Excela, dołączając dokładny cytat źródłowy do każdego wiersza.

Dla projektów historycznych i lingwistycznych dostępny jest również skill `predictingthepast` (modele Aeneas i Ithaca do analizy i datowania tekstów starożytnych).

### 2.5. Pakiet SEO/GEO i dokumenty biurowe w Claude

W lokalnym katalogu skilli Claude (`~/.claude/skills/` oraz `~/.claude/agents/`) znajduje się blisko 30 skilli i definicji subagentów do SEO oraz GEO (*Generative Engine Optimization*, czyli optymalizacji treści pod wyszukiwarki oparte o LLM). Przy projektach webowych i portalu koła przydają się m.in.:
- `seo-audit` i `seo-technical` (indeksowanie, nagłówki, błędy crawl, wydajność),
- `seo-geo` i `seo-agentic` (struktura treści pod cytowalność przez modele AI),
- `seo-schema` i `seo-sitemap` (dane strukturalne JSON-LD, mapy witryn),
- `seo-sxo`, `seo-page`, `seo-content` i `seo-performance`.

Obok nich działają skille do generowania i obróbki dokumentów oraz badań: `pdf`, `docx`, `pptx`, `xlsx`, `deep-research` i `chrome-browser`.

### 2.6. Konektory MCP: multimedia, kod i własne narzędzia

Protokół MCP pozwala połączyć agenta z aplikacjami kreatywnymi, deweloperskimi i lokalnymi usługami. Poniżej zestaw ciekawszych konektorów wartych przetestowania w kole:

| Konektor MCP | Zastosowanie |
| :--- | :--- |
| `davinci.ai` MCP (`https://mcp.davinci.ai/mcp`) | Zdalny serwer MCP platformy DaVinci AI agregującej 50-80 modeli kreatywnych (m.in. Flux, Kling, Veo, muzyka, lektor). Pozwala generować obrazy, wideo i audio prosto z czatu (Claude, Claude Code, Codex), bez ręcznego skakania po kartach przeglądarki. Do masowych potoków wsadowych platforma udostępnia też klasyczne API. |
| DaVinci Resolve Studio MCP | Lokalny serwer MCP podpinany do programu montażowego DaVinci Resolve Studio (wymaga wersji Studio 18+ i włączenia *External scripting -> Local*). Pozwala agentowi tworzyć projekty, importować media do Media Pool, ciąć ciszę, układać klipy na osi czasu i dodawać znaczniki. |
| Voice Studio MCP (`voicestudio`) | Lokalny serwer MCP do syntezy mowy, nagrywania lektora, podcastów i materiałów dydaktycznych. Bardzo dobry temat na autorski projekt studencki (S6 lub Projekt 11), łączący lokalny silnik TTS z własnym serwerem MCP. |
| ElevenLabs MCP | Chmurowa synteza mowy, klonowanie barwy głosu i generowanie efektów dźwiękowych bezpośrednio z narzędzi agenta (dostępny wariant lokalny i hostowany przez OAuth). |
| ComfyUI MCP (`comfy-mcp`) | Sterowanie lokalnym ComfyUI: odczyt zainstalowanych nodów i modeli, uruchamianie grafów generowania obrazu i wideo (Flux, SDXL, Wan) na własnym GPU wprost z zadania agenta. |
| Context7 MCP i GitHub MCP | Pierwszy pobiera aktualną, wersjonowaną dokumentację bibliotek (koniec z halucynacjami przestarzałych API), drugi obsługuje Issues, Pull Requesty i przegląd kodu na GitHubie. |
| Pinokio i Gepeto | Instalacja, uruchamianie i pakowanie lokalnych aplikacji AI (ComfyUI, TTS, narzędzia audio i wideo) jako 1-klikowych launcherów. |

Przykładowy potok multimedialny łączący kilka serwerów MCP w jednej sesji:
1. Agent pisze krótki scenariusz i generuje ścieżkę lektorską przez lokalny Voice Studio MCP lub ElevenLabs MCP.
2. Do ujęć B-roll i grafik wywołuje `davinci.ai` MCP (chmurowo) albo `comfy-mcp` (lokalnie na własnym GPU).
3. Na końcu przez DaVinci Resolve Studio MCP wrzuca wygenerowane pliki do Media Pool, składa wstępną oś czasu i ustawia znaczniki do ręcznego dopracowania.

Przykładowy wpis konfigurujący lokalny serwer MCP (np. w konfiguracji Claude, Antigravity lub Zoo Code):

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

Jeśli chcesz pracować w pełni lokalnie (prywatność kodu, brak opłat za tokeny, własne GPU przez Ollamę, vLLM albo LM Studio) lub swobodnie łączyć modele lokalne z chmurowymi bez przywiązania do jednego dostawcy, zainstaluj w Visual Studio Code rozszerzenie Zoo Code (`ZooCodeOrganization.zoo-code`).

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

## 4. Pliki sterujące agentami (`AGENTS.md`, `CLAUDE.md`, `GEMINI.md`, reguły Zoo Code, `SKILL.md`)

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

### 4.4. Minimalny własny serwer MCP w Pythonie (`MCPServer` / `FastMCP`)

Zbudowanie prostego konektora MCP (np. do podglądu statusu własnego homelabu albo sterowania lokalnym syntezatorem mowy) zajmuje kilkanaście linijek kodu w Pythonie z biblioteką `mcp` (zgodność z `mcp` 2.x i starszym 1.x):

```python
import subprocess

try:
    from mcp.server.mcpserver import MCPServer as Server
except ImportError:
    from mcp.server.fastmcp import FastMCP as Server

mcp = Server("homelab-status")

@mcp.tool()
def docker_ps() -> str:
    """Zwraca listę działających kontenerów Docker na lokalnym hoście."""
    res = subprocess.run(
        ["docker", "ps", "--format", "{{.Names}}\t{{.Status}}\t{{.Ports}}"],
        capture_output=True, text=True, check=False, timeout=10
    )
    return res.stdout or res.stderr

if __name__ == "__main__":
    mcp.run(transport="stdio")
```

Takie narzędzie możesz podpiąć jednocześnie do Claude Code, Antigravity, Zoo Code i Chatboxa.

### 4.5. Przykład kompletny krok po kroku: serwer MCP tylko do odczytu dla Proxmox VE (`PVEAuditor`)

Jednym z najpraktyczniejszych zastosowań własnego MCP w laboratorium jest podgląd stanu klastra Proxmox VE z poziomu agenta AI (Claude Code, Google Antigravity, Zoo Code albo lokalnego Chatboxa z Ollamą), bez jakiejkolwiek możliwości modyfikacji maszyn wirtualnych.

Gotowy, przetestowany skrypt i plik konfiguracyjny znajdują się w repozytorium koła w katalogu [`architektura-proxmox/mcp_readonly/`](https://github.com/wskz-devops-lab/architektura-proxmox/tree/main/mcp_readonly).

Bezpieczeństwo opiera się na dwóch niezależnych warstwach:
1. Po stronie Proxmoxa tworzysz dedykowanego użytkownika i API Token z wbudowaną rolą `PVEAuditor` (tylko odczyt) oraz flagą `--privsep=1`. Nawet przy błędnej odpowiedzi modelu sam hiperwizor odrzuci każde `POST`, `PUT` lub `DELETE` kodem `403 Forbidden`.
2. Po stronie serwera MCP kod (`proxmox_readonly_mcp.py`) wykonuje wyłącznie zapytania HTTP `GET`, waliduje nazwy węzłów i zwraca krótki, uporządkowany JSON (ważne przy lokalnych modelach 8B-20B w Chatboxie, którym surowe zrzuty API szybko zapychają kontekst).

#### Krok 1: Utwórz token tylko do odczytu na węźle Proxmox VE

Zaloguj się na węzeł Proxmox jako `root` i wykonaj:

```bash
pveum user add mcp-audit@pve --comment "Read-only MCP telemetry"
pveum user token add mcp-audit@pve readonly --privsep=1
pveum aclmod / -user mcp-audit@pve -role PVEAuditor
pveum aclmod / -token 'mcp-audit@pve!readonly' -role PVEAuditor
```

Zapisz wyświetlony sekret (`value`), ponieważ Proxmox pokazuje go tylko raz.

#### Krok 2: Pobierz skrypt i uzupełnij `.env`

```bash
git clone git@github.com:wskz-devops-lab/architektura-proxmox.git
cd architektura-proxmox/mcp_readonly
cp .env.example .env
```

W pliku `.env` (ignorowanym przez `.gitignore`) wpisz adres Proxmoxa i wygenerowany token:

```dotenv
PROXMOX_URL=https://192.168.122.10:8006
PROXMOX_TOKEN_ID=mcp-audit@pve!readonly
PROXMOX_TOKEN_SECRET=WKLEJ_SEKRET_TOKENA
PROXMOX_VERIFY_SSL=false
MCP_TRANSPORT=stdio
```

Serwer wystawia sześć narzędzi wyłącznie odczytowych: `cluster_overview`, `list_guests`, `storage_usage`, `recent_tasks` (z filtrem `errors_only=True`), `node_health_summary` oraz `quick_alerts`.

#### Krok 3: Podepnij serwer do agenta lub Chatboxa

Wariant lokalny (`stdio`, działa w Claude Code, Antigravity, Zoo Code i Chatbox Desktop):

```json
{
  "mcpServers": {
    "proxmox-readonly": {
      "command": "uv",
      "args": [
        "run",
        "--with-requirements",
        "/PEŁNA/ŚCIEŻKA/architektura-proxmox/mcp_readonly/requirements.txt",
        "python3",
        "/PEŁNA/ŚCIEŻKA/architektura-proxmox/mcp_readonly/proxmox_readonly_mcp.py"
      ]
    }
  }
}
```

Wariant sieciowy po LAN lub WireGuard (`streamable-http`, wygodny dla zdalnego Chatboxa z lokalną Ollamą):

```bash
MCP_TRANSPORT=streamable-http MCP_HOST=127.0.0.1 MCP_PORT=8765 \
  uv run --with-requirements requirements.txt python3 proxmox_readonly_mcp.py
```

Wystaw usługę wyłącznie w sieci VPN (WireGuard lub Tailscale) albo za reverse proxy z TLS i hasłem, a w Chatboxie wskaż adres `http://<ADRES_VPN>:8765/mcp`.

Po podpięciu możesz pytać agenta wprost:
- "Uruchom `quick_alerts` na Proxmoxie i wypisz, czy coś wymaga uwagi."
- "Które kontenery LXC i VM zajmują najwięcej pamięci RAM na `pve-node-01`?"
- "Sprawdź ostatnie błędy zadań na `pve-node-01`, szczególnie z nocnych backupów."
- "Ile wolnego miejsca zostało na pulach `local-lvm` i ZFS?"

## 5. Od czego zacząć w kole

1. Zainstaluj Zoo Code (`ZooCodeOrganization.zoo-code`) w VS Code, podepnij lokalną Ollamę lub API i sprawdź tryb `Orchestrator` na jednym zadaniu w swoim projekcie.
2. Dodaj w repozytorium krótki plik `AGENTS.md` z komendami testów i zasadami bezpieczeństwa.
3. W wariancie chmurowym (Google Antigravity z modelem `Orchestrator` lub Claude Code z `/reload-skills` i `/skill-doctor`) przetestuj skille jakościowe (`design-taste-frontend`, `humanizer`, `modern-web-guidance`, `playwright-cli`), pakiet naukowy (`literature-search-arxiv`, `citation-checker`) oraz konektory MCP (`davinci.ai`, DaVinci Resolve Studio, Voice Studio, ComfyUI, Context7).

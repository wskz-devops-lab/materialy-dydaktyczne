# Materiały Dydaktyczne i Baza Wiedzy — DevOps & Virtualization Lab (WSKZ)

Repozytorium zawiera dokumentację techniczną, instrukcje wdrożeniowe oraz karty projektów laboratoryjnych (1–16) Koła Naukowego WSKZ.
Projekt prowadzony jest w modelu Docs-as-Code z wykorzystaniem generatora **MkDocs** oraz motywu **Material for MkDocs**.

## Uruchomienie lokalnego serwera podglądu

Do uruchomienia lokalnego środowiska dokumentacji wymagane jest środowisko Python 3.10+:

```bash
# Instalacja zależności
pip install mkdocs-material

# Uruchomienie lokalnego serwera deweloperskiego
mkdocs serve
```

Po uruchomieniu witryna dostępna jest pod adresem: `http://127.0.0.1:8000/`.

## Publikacja dokumentacji

Budowanie wersji statycznej:
```bash
mkdocs build
```

Bezpośrednia publikacja na gałąź `gh-pages`:
```bash
mkdocs gh-deploy
```

# Witamy w Bazie Wiedzy DevOps & Virtualization Lab

**Wyższa Szkoła Kształcenia Zawodowego (WSKZ)**  
*Otwarte materiały inżynierskie, scenariusze wdrożeniowe i dokumentacja laboratoryjna.*

---

## 🎯 Cel Portalu Wiedzy

Niniejszy portal jest centralnym repozytorium materiałów dydaktycznych i badawczych dla członków Koła Naukowego. Został zaprojektowany w myśl paradygmatu **Docs-as-Code** — dokumentacja jest wersjonowana, czytelna bezpośrednio w repozytorium Git oraz automatycznie publikowana w formie interaktywnej strony internetowej.

!!! tip "Dla kogo są te materiały?"
    Materiały zostały przygotowane z myślą zarówno o osobach stawiających pierwsze kroki w Linuksie i wirtualizacji, jak i o studentach poszukujących zaawansowanych wyzwań z zakresu orkiestracji, klastrów wysokiej dostępności (HA) czy lokalnych serwerów sztucznej inteligencji.

---

## 🗺️ Mapa Sekcji

```mermaid
graph LR
    A[Start] --> B[Wymagania i Środowisko Minimalne]
    B --> C[Ścieżka Praktyczna]
    C --> D[Projekty 1-5: Wirtualizacja, Docker, CI/CD]
    C --> E[Projekty Zaawansowane: K8s, AI, Hardening]
    D --> F[Własne Portfolio Inżynierskie]
    E --> F
```

1. **[Pakiet Startowy](./start/wymagania.md)** — wymagania sprzętowe, konfiguracja terminala i zestaw narzędzi minimalnych.
2. **[Katalog Projektów (1–16)](./projekty/katalog-projektow-1-16.md)** — pełna lista propozycji projektowych obejmująca wirtualizację, sieci, konteneryzację, serwery AI oraz cyberbezpieczeństwo.
3. **[Przewodnik Technologii](./przewodnik/poradnik-devops-lab.md)** — przekrojowy podręcznik systemów operacyjnych, narzędzi DevOps i dobrych praktyk.

---

## 🛠️ Jak korzystać z materiałów?

Każdy z projektów laboratoryjnych łączy trzy warstwy:
* **Uzasadnienie biznesowo-inżynierskie:** Dlaczego firmy i zespoły badawcze wdrażają dane rozwiązanie.
* **Procedurę wdrożenia krok po kroku:** Gotowe, sprawdzone komendy z objaśnieniem parametrów.
* **Kryteria sukcesu i weryfikację:** Wskazówki, jak upewnić się, że usługa działa poprawnie i bezpiecznie.

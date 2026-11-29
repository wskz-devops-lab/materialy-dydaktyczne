# DevOps & Virtualization Lab

## Propozycje projektów dla studentów

### Założenia wspólne

Poniższe projekty mają być realizowane głównie na prywatnym sprzęcie studentów, z moim wsparciem organizacyjnym, merytorycznym i konsultacyjnym. Każdy projekt zakłada pracę indywidualną lub w małej grupie, regularne pokazy postępów oraz końcową prezentację techniczną.

Zależy mi nie tylko na samym uruchomieniu technologii, ale przede wszystkim na zrozumieniu jej zastosowania w realnym środowisku: domowym, firmowym, usługowym i edukacyjnym. Przy każdym projekcie studenci powinni przygotować krótką dokumentację, repozytorium z konfiguracją oraz działający przykład do demonstracji.

Ponieważ koło ma charakter zdalny, a większość uczestników pracuje na własnych laptopach z maszynami wirtualnymi, projekty są tak dobrane, aby dało się je zrealizować lokalnie — bez konieczności posiadania serwerowni czy mocnego sprzętu. Tam, gdzie przydatne jest dodatkowe urządzenie (np. mały komputer ARM), traktujemy je jako opcję rozszerzającą, a nie wymóg. Przy każdym projekcie staram się też zaznaczyć poziom trudności, tak aby osoby początkujące miały łagodne wejście, a osoby bardziej zaawansowane — przestrzeń do rozwoju.

### 1. Wirtualizacja firmowego środowiska roboczego

Projekt polega na przygotowaniu środowiska wirtualizacji, które mogłoby służyć jako mała platforma do uruchamiania maszyn dla pracowników lub do testowania usług firmowych. Uczestnicy poznają, jak planować zasoby, tworzyć maszyny wirtualne, zarządzać snapshotami i oddzielać środowiska.

**Poziom:** podstawowy / średni.

**Technologie i narzędzia:** Proxmox, Cockpit, KVM/QEMU, virt-manager, virsh, Linux, sieci wirtualne, snapshoty.

**Zadania:** przygotowanie hosta, utworzenie kilku maszyn, konfiguracja sieci, opis scenariusza użycia, test tworzenia i odtwarzania snapshotów, pokaz zarządzania środowiskiem.

**Samodzielnie:** instalacja i konfiguracja lokalna, tworzenie maszyn, dokumentacja, testy.

**Mogę pomóc w:** doborze architektury, poradach dotyczących hosta, planowaniu zasobów, analizie błędów.

**Prezentacja wyników:** demo środowiska, krótki opis zastosowania w firmie, pokaz zarządzania maszynami i ich odtwarzania.

### 2. Konteneryzacja małej usługi biznesowej

Projekt zakłada uruchomienie prostej usługi biznesowej w kontenerze, np. interfejsu webowego, prostego panelu administracyjnego albo interpretera Python dostępnego w odizolowanym środowisku. Celem jest pokazanie, jak można bezpiecznie wydzielić usługę i przygotować ją do powtarzalnego uruchamiania.

**Poziom:** podstawowy.

**Technologie i narzędzia:** Docker, Podman, Dockerfile, Docker Compose, Python, Linux, porty, wolumeny.

**Zadania:** przygotowanie obrazu, konfiguracja uruchamiania, opis zależności, testy lokalne, zabezpieczenie dostępu.

**Samodzielnie:** budowa obrazu, konfiguracja Compose, uruchomienie, testy.

**Mogę pomóc w:** review pliku Dockerfile, poprawie struktury projektu, sugestiach dotyczących bezpieczeństwa.

**Prezentacja wyników:** demonstracja działania usługi, pokaz plików konfiguracyjnych i wyjaśnienie, dlaczego konteneryzacja ma sens w małej firmie lub laboratorium.

### 3. Automatyczny build po zmianach w repozytorium

Projekt ma pokazać pełniejszy scenariusz automatyzacji: serwer wykrywa zmianę w repozytorium, pobiera nową wersję, wykonuje build, uruchamia testy, przygotowuje kopię zapasową poprzedniej wersji i wysyła powiadomienie o wyniku procesu. To ma być projekt bardziej „produkcyjny”, a nie tylko demonstracja pojedynczego skryptu.

**Poziom:** średni.

**Technologie i narzędzia:** Git, GitHub Actions, Forgejo Actions (opcjonalnie własny runner), webhooki, CI/CD, shell scripting, Docker/Distroless, Ansible, testy bezpieczeństwa (SAST/DAST/Trivy), powiadomienia (Zulip lub e-mail), backup przed wdrożeniem.

**Zadania:** skonfigurowanie monitora zmian, automatyczne pobranie kodu, wykonanie builda, przygotowanie kopii zapasowej, wysłanie komunikatu o statusie, prosty rollback.

**Samodzielnie:** cały pipeline automatyzacji, testy, dokumentacja, zrzuty lub logi z procesu.

**Mogę pomóc w:** architekturze rozwiązania, wyborze narzędzi, rozbiciu na etapy, debugowaniu webhooków lub skryptów.

**Prezentacja wyników:** pokaz od commita do wdrożenia, prezentacja komunikatu o sukcesie/błędzie, omówienie backupu i rollbacku.

### 4. Prywatna chmura i własny office

Projekt skupia się na zbudowaniu prostego środowiska typu prywatna chmura, które pozwoli przechowywać pliki, współdzielić je, edytować dokumenty i pracować zdalnie w sposób podobny do rozwiązań firmowych. To dobry przykład usługi, która nie jest „czysto informatyczna”, ale bardzo praktyczna.

**Poziom:** podstawowy / średni.

**Technologie i narzędzia:** Nextcloud, OnlyOffice, reverse proxy, SSL/TLS, WebDAV, synchronizacja, Linux, kontenery.

**Zadania:** uruchomienie usługi, konfiguracja użytkowników, udostępnianie plików, integracja dokumentów, podstawowe zasady bezpieczeństwa, opcjonalne backupy.

**Samodzielnie:** wdrożenie lokalne, konfiguracja kont, testy współdzielenia i edycji.

**Mogę pomóc w:** planie architektury, doborze domeny, bezpiecznym wystawieniu usług, review konfiguracji.

**Prezentacja wyników:** demo logowania, przesyłania plików, współdzielenia folderu i pracy na dokumentach w jednym wspólnym środowisku.

### 5. System backupu przyrostowego i odtwarzania

Projekt polega na stworzeniu realnego systemu kopii zapasowych, który nie tylko wykonuje backup, ale także umożliwia odtworzenie danych po awarii, błędzie użytkownika lub nieudanej aktualizacji. Chciałbym, żeby studenci zrozumieli, że backup bez przetestowanego odtworzenia nie jest pełnym rozwiązaniem.

**Poziom:** podstawowy / średni.

**Technologie i narzędzia:** Restic, BorgBackup, rsync, cron, snapshoty, szyfrowanie, polityka retencji, Linux.

**Zadania:** wybór źródła danych, konfiguracja harmonogramu, backup przyrostowy, szyfrowanie, test odtworzenia, opis retencji.

**Samodzielnie:** konfiguracja backupu, testy odtworzenia, przygotowanie dokumentacji.

**Mogę pomóc w:** doborze narzędzia, projektowaniu polityki bezpieczeństwa, planowaniu scenariuszy awarii.

**Prezentacja wyników:** pokaz wykonania kopii, odtworzenia danych i omówienie skutków utraty plików w realnej firmie lub w domu.

### 6. Bezpieczny dostęp zdalny i sieć nakładkowa

Projekt ma pokazać, jak bezpiecznie łączyć urządzenia i usługi przez Internet oraz jak przygotować zdalny dostęp do własnych zasobów bez wystawiania wszystkiego wprost na publiczny adres. Mocno łączy administrację, bezpieczeństwo i praktyczne zastosowania.

**Poziom:** podstawowy / średni.

**Technologie i narzędzia:** WireGuard, Tailscale, ZeroTier, DDNS, firewall, DNS, reverse proxy, VPN.

**Zadania:** skonfigurowanie połączeń, ograniczenie dostępu, test z różnych sieci, opis topologii, zasady bezpieczeństwa.

**Samodzielnie:** konfiguracja endpointów, testy połączenia, dokumentacja scenariuszy.

**Mogę pomóc w:** planie topologii, zabezpieczeniu dostępu, doborze odpowiedniego narzędzia.

**Prezentacja wyników:** pokaz zdalnego dostępu do usługi, schemat sieci i wyjaśnienie, dlaczego to rozwiązanie jest bezpieczne i wygodne.

### 7. Automatyzacja domowego lub firmowego Linuksa playbookami

Projekt ma pokazać, że Ansible i playbooki nie są tylko „serwerowe”, ale można je wykorzystać również w domu, w małej firmie i przy codziennej administracji Linuksem. Uczestnicy mogą zautomatyzować instalację pakietów, konfigurację użytkowników, ustawienia usług albo podstawową konfigurację stacji roboczej.

**Poziom:** średni.

**Technologie i narzędzia:** Ansible, playbooki, inventory, role, SSH, Linux, systemd, pakiety, konfiguracje.

**Zadania:** utworzenie inventory, napisanie playbooków, podział na role, testy idempotencji, dokumentacja.

**Samodzielnie:** cała automatyzacja i testy, opis zastosowania w domu lub firmie.

**Mogę pomóc w:** strukturze ról, architekturze katalogów, dobrych praktykach automatyzacji.

**Prezentacja wyników:** pokaz jednego polecenia, które konfiguruje całą maszynę albo grupę maszyn.

### 8. Lokalny klaster Kubernetes i wdrożenie usługi

Projekt zakłada uruchomienie prostego klastra i wdrożenie do niego jednej lub kilku usług. Chodzi o zrozumienie, jak współpracują ze sobą deploymenty, usługi, ingress i konfiguracja YAML.

**Poziom:** średni / zaawansowany.

**Technologie i narzędzia:** Kubernetes, kind, minikube, k3s, YAML, kubectl, deployment, service, ingress.

**Zadania:** uruchomienie klastra, przygotowanie manifestów, wdrożenie usługi, test aktualizacji, podstawowe skalowanie.

**Samodzielnie:** manifesty, wdrożenia, testy, dokumentacja.

**Mogę pomóc w:** zrozumieniu architektury, poprawie YAML, konfiguracji sieci i ekspozycji usług.

**Prezentacja wyników:** pokaz działającego wdrożenia, wyjaśnienie roli poszczególnych zasobów i krótkie demo zmiany wersji.

### 9. Monitoring usług i reakcji na awarie

Ten projekt może być samodzielnym zadaniem albo warstwą wspierającą inne projekty. Chciałbym, żeby studenci nauczyli się nie tylko uruchamiać usługi, ale też je obserwować, mierzyć i analizować. Monitoring ma pokazać, że infrastruktura to nie tylko uruchomienie, ale również utrzymanie i reakcja na problemy.

**Poziom:** średni.

**Technologie i narzędzia:** Prometheus, Grafana, exporters, alerty, logi, dashboardy, Linux, kontenery.

**Zadania:** skonfigurowanie zbierania metryk, przygotowanie dashboardu, ustawienie alertów, test awarii, interpretacja danych.

**Samodzielnie:** budowa paneli i metryk, uruchomienie zbierania danych, opis wniosków.

**Mogę pomóc w:** architekturze monitoringu, doborze metryk, interpretacji wyników i łączeniu tego z innymi projektami.

**Prezentacja wyników:** pokaz dashboardu, reakcja na błąd lub przeciążenie, omówienie, co wykrywa monitoring i po co jest w firmie.

### 10. Mini-platforma usługowa na urządzeniu ARM

Zamiast skupiać się wyłącznie na Raspberry Pi, projekt pokazuje szersze wykorzystanie platform ARM jako taniej, energooszczędnej i ciekawej bazy dla małej infrastruktury. Może to być pojedyncza płytka, mini-serwer ARM albo inny niewielki komputer o podobnym charakterze.

**Poziom:** średni.

**Technologie i narzędzia:** ARM, Linux, Docker lub Podman, reverse proxy, DDNS, VPN, Nextcloud, monitoring, backup, usługi sieciowe.

**Zadania:** instalacja systemu, wdrożenie usług, przygotowanie dostępu zdalnego, backupy, test stabilności i wydajności.

**Samodzielnie:** instalacja i konfiguracja środowiska, uruchomienie usług, testy.

**Mogę pomóc w:** doborze usług, planie architektury, ocenie ograniczeń sprzętowych i bezpieczeństwa.

**Prezentacja wyników:** pokaz działającej platformy, omówienie oszczędności energii, prostoty obsługi i zastosowań w domu lub małej firmie.

---

## Nowe kierunki projektowe: serwer AI i cyberbezpieczeństwo

Poniższe propozycje rozszerzają ofertę o dwa obszary, które wyraźnie wybrzmiały w ankietach uczestników: własny serwer AI (sporo osób studiuje kierunki związane ze sztuczną inteligencją) oraz cyberbezpieczeństwo (bezpieczeństwo sieci, szyfrowanie, VPN i hardening należą do najczęściej wskazywanych priorytetów). Wszystkie są tak pomyślane, aby dało się je zrealizować zdalnie, na własnym sprzęcie, z opcjonalnym małym urządzeniem dodatkowym.

### 11. Własny serwer AI — lokalne modele lub dostęp przez API

Projekt polega na uruchomieniu własnego serwera AI, czyli usługi, która udostępnia modele językowe przez wygodny interfejs i API. W zależności od posiadanego sprzętu uczestnik może postawić w pełni lokalny model (działający na własnym komputerze, bez wysyłania danych na zewnątrz) albo zbudować bramę, która w sposób kontrolowany korzysta z modeli dostępnych przez API. Ten projekt świetnie pokazuje, że „AI” to nie tylko sam model, ale też cała infrastruktura wokół: uruchamianie, dostęp, bezpieczeństwo, koszty i obserwowalność.

Na słabszym sprzęcie pracujemy na małych modelach i procesorze, na mocniejszym — wykorzystujemy kartę graficzną. To dobry projekt zarówno dla osób z kierunków AI, które chcą zobaczyć stronę serwerową, jak i dla osób od infrastruktury, które chcą oswoić temat modeli.

**Poziom:** podstawowy (lokalny model + interfejs) do zaawansowanego (brama, RAG, monitoring).

**Technologie i narzędzia:** Ollama, llama.cpp, LocalAI, vLLM (opcjonalnie, przy GPU), Open WebUI, brama zgodna z API OpenAI (np. LiteLLM), Docker/Podman, reverse proxy, uwierzytelnianie, opcjonalnie RAG (osadzenia + baza wektorowa, np. Qdrant).

**Zadania:** uruchomienie modelu lub bramy, udostępnienie interfejsu, zabezpieczenie dostępu (uwierzytelnianie, brak publicznego wystawienia bez ochrony), pomiar zużycia zasobów, opcjonalnie dołączenie własnych dokumentów (RAG) i podstawowy monitoring zapytań.

**Samodzielnie:** instalacja i konfiguracja, dobór modelu do możliwości sprzętu, testy, dokumentacja, opis zastosowań.

**Mogę pomóc w:** doborze modelu i architektury do sprzętu, konfiguracji bramy lokalne/API, bezpiecznym wystawieniu usługi, integracji z RAG i monitoringiem.

**Prezentacja wyników:** demo działającego asystenta lub API, omówienie różnicy między modelem lokalnym a dostępem przez API (prywatność danych, koszt, wydajność) oraz pokaz zabezpieczeń i ewentualnego monitoringu.

### 12. Bezpieczny węzeł brzegowy — reverse proxy, TLS i WAF na małym urządzeniu

Projekt zakłada zbudowanie „bramy” chroniącej domowe lub laboratoryjne usługi: pojedynczego punktu wejścia, który kończy szyfrowanie TLS, kieruje ruch do właściwych usług, ogranicza nadużycia i blokuje podejrzane żądania. To bezpośrednia odpowiedź na pomysł postawienia małego urządzenia (np. Raspberry Pi Zero 2 W) w roli lekkiego odpowiednika usług brzegowych typu reverse proxy.

Warto od razu nazwać rzecz po imieniu: takie urządzenie świetnie nadaje się do nauki reverse proxy, certyfikatów, reguł filtrowania i ograniczania ruchu, natomiast realna ochrona przed atakami wolumetrycznymi (DDoS) wymaga zewnętrznej infrastruktury i nie da się jej zastąpić jedną małą płytką. Bardzo słaby sprzęt (jak Zero 2 W) sprawdzi się w prostym laboratorium, ale przy szyfrowaniu i regułach WAF szybko trafia na ograniczenia — dlatego w projekcie porównujemy go z nieco mocniejszym urządzeniem lub maszyną wirtualną i uczciwie oceniamy granice możliwości.

**Poziom:** średni.

**Technologie i narzędzia:** Caddy, Traefik lub Nginx, Let's Encrypt / TLS, fail2ban, CrowdSec, podstawowy WAF (np. Coraza lub ModSecurity), rate limiting, firewall, opcjonalnie urządzenie ARM.

**Zadania:** konfiguracja reverse proxy i certyfikatów, ustawienie reguł ograniczania ruchu i filtrowania, integracja prostego WAF, testy odporności na typowe nadużycia, pomiar obciążenia urządzenia.

**Samodzielnie:** konfiguracja bramy, reguły bezpieczeństwa, testy, dokumentacja i wnioski dotyczące ograniczeń sprzętu.

**Mogę pomóc w:** projektowaniu architektury brzegu sieci, doborze narzędzi, konfiguracji WAF i interpretacji wyników testów.

**Prezentacja wyników:** demo bezpiecznego dostępu do usługi przez bramę, pokaz zablokowania podejrzanego ruchu oraz rzetelne omówienie, co takie rozwiązanie potrafi, a czego nie zastąpi.

### 13. Segmentacja sieci i automatyczna reakcja na atak

Projekt skupia się na tym, jak ograniczać skutki incydentu: jak podzielić sieć na strefy, jak wykrywać podejrzane zachowania i jak automatycznie „odciąć” lub odizolować zagrożony fragment środowiska, zanim problem rozleje się dalej. To rozwinięcie pomysłu na odcinanie części serwera w przypadku ataku — w praktyce realizowane przez segmentację, reguły zapory i automatyczne reakcje.

**Poziom:** średni / zaawansowany.

**Technologie i narzędzia:** VLAN-y i sieci wirtualne, nftables/iptables, fail2ban, CrowdSec, Suricata lub Zeek (wykrywanie), skrypty reakcji, zasada „fail closed”, segmentacja usług w kontenerach.

**Zadania:** zaprojektowanie stref bezpieczeństwa, konfiguracja reguł między strefami, wykrywanie nietypowego ruchu, przygotowanie automatycznej izolacji zagrożonego węzła lub usługi, test scenariusza ataku i odzyskania sprawności.

**Samodzielnie:** projekt segmentacji, konfiguracja reguł i automatyki, testy w środowisku wirtualnym, dokumentacja scenariuszy.

**Mogę pomóc w:** projektowaniu topologii i stref, doborze narzędzi wykrywających, logice automatycznej reakcji i bezpiecznym testowaniu.

**Prezentacja wyników:** symulacja incydentu w laboratorium, pokaz automatycznego odcięcia zagrożonego fragmentu i omówienie, jak ograniczyć „promień rażenia” ataku.

### 14. Szyfrowanie danych i zarządzanie sekretami

Projekt pokazuje, jak chronić dane w spoczynku i w trakcie przesyłania oraz jak porządnie zarządzać hasłami, kluczami i innymi sekretami — zamiast trzymać je w plikach konfiguracyjnych czy repozytorium. To temat, który przewija się we wszystkich pozostałych projektach, więc dobrze opanować go osobno. Uczestnicy zainteresowani sprzętem mogą rozszerzyć projekt o ochronę z użyciem hardware.

**Poziom:** średni.

**Technologie i narzędzia:** LUKS (szyfrowanie dysków), TLS, GnuPG, age, SOPS, opcjonalnie HashiCorp Vault, klucze sprzętowe (np. YubiKey), TPM i secure boot jako element ochrony sprzętowej.

**Zadania:** zaszyfrowanie wybranego nośnika lub kopii zapasowej, konfiguracja szyfrowanej komunikacji, wdrożenie bezpiecznego przechowywania sekretów, opcjonalnie wykorzystanie klucza sprzętowego do uwierzytelniania.

**Samodzielnie:** konfiguracja szyfrowania i menedżera sekretów, testy odtworzenia dostępu, dokumentacja i opis modelu zagrożeń.

**Mogę pomóc w:** doborze narzędzi do skali projektu, projektowaniu obiegu kluczy, omówieniu ochrony sprzętowej i typowych błędów.

**Prezentacja wyników:** pokaz danych nieczytelnych bez klucza, demo bezpiecznego pobrania sekretu przez aplikację oraz omówienie, co realnie daje (i czego nie daje) szyfrowanie.

### 15. Rozproszone, prywatne przechowywanie danych — IPFS i analiza prywatności

Projekt łączy zainteresowanie rozpraszaniem danych na wielu małych węzłach z rzetelną analizą prywatności takich rozwiązań. Punktem wyjścia jest IPFS, często opisywany jako „skrajnie prywatny” czy „zero-knowledge” — i właśnie dlatego to świetny temat, żeby sprawdzić te hasła w praktyce. Domyślnie publiczny IPFS nie jest prywatny: treści są adresowane swoją zawartością i może je pobrać każdy, kto zna identyfikator, a węzeł ogłasza w sieci, że je posiada. „Prywatność” trzeba więc zbudować świadomie — przez szyfrowanie treści przed dodaniem i ewentualnie prywatną sieć (private swarm), a samo „zero-knowledge” to osobna, mocna własność kryptograficzna, której nie zapewnia samo użycie IPFS.

Projekt obejmuje też rozpraszanie danych na wielu małych węzłach z zachowaniem odporności na awarię pojedynczego z nich (replikacja, a w wersji zaawansowanej kody korekcyjne / erasure coding) oraz uczciwe porównanie z prostszą, scentralizowaną alternatywą, taką jak Nextcloud z szyfrowaniem.

**Poziom:** średni / zaawansowany.

**Technologie i narzędzia:** IPFS (Kubo), prywatna sieć (swarm key), IPFS Cluster, szyfrowanie przed dodaniem (np. age/GnuPG), replikacja i opcjonalnie kody korekcyjne, małe węzły (maszyny wirtualne lub urządzenia ARM), Nextcloud jako punkt odniesienia.

**Zadania:** uruchomienie kilku węzłów, zbudowanie prywatnej sieci, zaszyfrowanie i rozproszenie danych, test odporności na utratę węzła, krytyczna analiza, na ile rozwiązanie jest faktycznie prywatne.

**Samodzielnie:** konfiguracja węzłów i replikacji, testy odporności, dokumentacja oraz wnioski dotyczące prywatności.

**Mogę pomóc w:** projektowaniu topologii węzłów, doborze podejścia do szyfrowania, ocenie deklaracji prywatności i porównaniu rozwiązań.

**Prezentacja wyników:** demo odzyskania danych po wyłączeniu jednego z węzłów oraz rzetelna ocena haseł „prywatny” i „zero-knowledge” na tle tego, co projekt faktycznie zapewnia.

### 16. Laboratorium bezpieczeństwa — analiza ruchu, honeypot i wykrywanie zagrożeń

Projekt tworzy bezpieczną „piaskownicę”, w której można obserwować, jak wygląda ruch sieciowy, jak zachowują się typowe ataki i jak je wykrywać. Honeypot, czyli celowo wystawiona przynęta, pozwala bezpiecznie zobaczyć próby nadużyć i nauczyć się czytać ten ruch. To dobre wejście w cyberbezpieczeństwo dla osób, które miały już kontakt z narzędziami typu Wireshark czy platformami ćwiczeniowymi.

**Poziom:** podstawowy (analiza ruchu) do średniego (honeypot, wykrywanie).

**Technologie i narzędzia:** Wireshark / tcpdump, Suricata lub Zeek, honeypot (np. Cowrie), logi, alerty, opcjonalnie wizualizacja w Grafanie, środowisko wirtualne lub odizolowany kontener.

**Zadania:** przechwycenie i analiza ruchu, uruchomienie honeypota w izolacji, skonfigurowanie reguł wykrywania, zebranie i opis zaobserwowanych zdarzeń.

**Samodzielnie:** budowa laboratorium, analiza ruchu, konfiguracja wykrywania, dokumentacja obserwacji.

**Mogę pomóc w:** bezpiecznym odizolowaniu laboratorium, doborze reguł, interpretacji danych i powiązaniu wyników z monitoringiem.

**Prezentacja wyników:** pokaz przechwyconego i zinterpretowanego ruchu, omówienie zdarzeń z honeypota oraz wniosków na temat realnych zagrożeń.

---

### Dodatkowe obszary wspólne

W kilku projektach będę zwracał uwagę na elementy wspólne, które mają dużą wartość praktyczną:

- cyberbezpieczeństwo i ograniczanie dostępu jako domyślny element każdego rozwiązania, a nie dodatek na końcu;
- backup przed wdrożeniem nowej wersji;
- logowanie zdarzeń i analiza błędów;
- bezpieczne zarządzanie sekretami i danymi wrażliwymi;
- dokumentacja techniczna jako część projektu;
- prostota rozwiązania, jeśli ma być użyteczne w firmie lub w domu;
- możliwość pokazania efektu w krótkim, czytelnym demo.

### Jak prezentować rezultaty

Każdy projekt powinien kończyć się konkretnym pokazem i krótkim opisem technicznym. Najlepiej, jeśli pokażecie działanie na żywo, repozytorium z konfiguracją i prostą architekturę rozwiązania.

Dobry format prezentacji to:

- 5–10 minut demonstracji;
- krótki opis celu projektu;
- schemat lub zrzut architektury;
- lista użytych technologii;
- część o napotkanych problemach i wnioskach.

Taki układ pozwoli później łatwo rozwinąć każdy projekt w komplet materiałów dydaktycznych i instrukcji roboczych.

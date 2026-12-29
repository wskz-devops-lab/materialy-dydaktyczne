# Klaster RPC dla lokalnego modelu językowego (llama.cpp)

**Koło Naukowe DevOps & Virtualization Lab (WSKZ)**  
*Przewodnik inżynierski: łączenie pamięci układów graficznych wielu komputerów, dobór sieci i podziału warstw, analiza wąskich gardeł, strojenie zegarów GPU oraz monitoring żywotności.*

!!! tip "Pobierz wersję PDF i kod źródłowy"
    * **[Pobierz kompletny tutorial w formacie PDF (klaster-llm.pdf)](../pliki/klaster-llm.pdf)** (gotowy do wydruku lub pracy offline na drugim ekranie).
    * Członkowie koła mają również dostęp do pełnego repozytorium ze skryptami startowymi, testami i surowymi wynikami: **[`wskz-devops-lab/klaster-llm-rpc`](https://github.com/wskz-devops-lab/klaster-llm-rpc)**.

## 1. Kiedy łączenie komputerów ma sens, a kiedy spowalnia pracę

Pojedyncza karta konsumencka lub laptopowa dysponuje zazwyczaj od 8 do 24 GB pamięci VRAM. Duże modele językowe (klasy 70B lub 120B parametrów) wymagają po skwantyzowaniu od 35 do ponad 60 GB pamięci na same wagi oraz kolejnych kilku gigabajtów na pamięć podręczną rozmowy (cache KV) i bufory robocze.

Gdy model nie mieści się w pamięci kart graficznych jednego komputera, nadmiarowe warstwy trafiają do zwykłej pamięci RAM procesora. Ponieważ wygenerowanie każdego kolejnego tokenu wymaga przejścia sygnału przez wszystkie warstwy po kolei, nawet kilka warstw liczonych z wolnego RAM-u drastycznie hamuje odpowiedź.

Mechanizm RPC w programie `llama.cpp` rozwiązuje ten problem przez przecięcie stosu warstw i wysłanie wybranych odcinków do układów graficznych innych maszyn w sieci.

```mermaid
flowchart LR
    Q["Pytanie wejściowe"] --> W1["Worker RPC (Maszyna B)\npierwsze warstwy modelu"]
    W1 -->|kabel sieciowy / Thunderbolt| G1["Karta GPU 0 (Koordynator)\nśrodkowe warstwy modelu"]
    G1 -->|magistrala PCIe / eGPU| G2["Karta GPU 1 (Koordynator)\nostatnie warstwy modelu"]
    G2 -->|nowy token wraca na początek cyklu| W1
```

Z takiej budowy wynikają dwie podstawowe reguły projektowe:

1. **Pamięć układów się sumuje, ale szybkość pisania pojedynczej odpowiedzi się nie sumuje.** Podczas generowania tekstu (faza *decode*) układy pracują szeregowo jeden po drugim. Kiedy pracuje worker, lokalne karty czekają na jego wynik, a kiedy liczą karty, czeka worker.
2. **Drugi komputer dokładamy wyłącznie wtedy, gdy brakuje lokalnego VRAM-u.** Jeżeli cały model wraz z kontekstem mieści się na kartach jednej maszyny, odpięcie zdalnego workera zawsze przyspieszy generowanie (eliminuje przesyłanie danych po kablu i odblokowuje szybsze warianty jądra Flash Attention).

Równoległa praca wielu układów uruchamia się natomiast podczas czytania długiego pytania wejściowego (faza *prefill*). Serwer tnie długi tekst na mniejsze porcje i przepuszcza je potokowo przez kolejne karty (w logu widnieje wtedy komunikat `pipeline parallelism enabled`).

## 2. Trzy warianty sprzętowe klastra

Wszystkie pomiary referencyjne w tym przewodniku wykonano na zestawie złożonym z laptopa z Linuksem (wbudowana karta RTX A5500 16 GB), zewnętrznej karty RTX 3060 12 GB w obudowie Razer Core X na złączu Thunderbolt oraz MacBooka Pro z układem Apple M3 Pro (ok. 28 GB pamięci dostępnej dla modelu, razem ok. 56 GB).

Dokładnie te same narzędzia obsługują trzy różne topologie laboratoryjne:

| Topologia | Konfiguracja oprogramowania | Charakterystyka i wąskie gardła |
| :--- | :--- | :--- |
| **Jeden komputer + kilka kart (PCIe lub druga obudowa Thunderbolt eGPU)** | Sam `llama-server` w trybie lokalnym (`karty`), bez uruchamiania `ggml-rpc-server`. | Najwyższa wydajność i najniższe opóźnienia. Dwie lokalne karty zachowują pełne wsparcie `Flash Attention over K/V rows`. Złącze Thunderbolt eGPU ma mniejszą przepustowość niż pełne PCIe x16, ale przy jednym strumieniu pisania nie stanowi głównej bariery. |
| **Dwa lub więcej komputerów z Linuksem (karty NVIDIA, AMD lub Intel)** | Koordynator uruchamia `llama-server --rpc ...`, a pozostałe maszyny uruchamiają `ggml-rpc-server` (backend CUDA lub Vulkan). | Łatwe skalowanie pojemności VRAM w pracowni (kolejne adresy podaje się po przecinku: `--rpc 10.10.10.2:50052,10.10.10.3:50052`). Każdy przeskok między komputerami dodaje opóźnienie sieciowe. |
| **Układ mieszany (Linux z kartami NVIDIA + macOS Apple Silicon)** | Linux przechowuje plik GGUF i wystawia API, a Mac liczy swoją część przez backend Metal + RPC (bez kopiowania modelu na Maca). | Świetny sposób na wykorzystanie dużej pamięci wspólnej Maca (24–128 GB). Trzeba pamiętać o niższej przepustowości pamięci w bazowych układach Apple (np. 150 GB/s w M3 Pro kontra 360 GB/s w RTX 3060). |

```mermaid
flowchart TD
    subgraph Koordynator ["Maszyna A: Koordynator (Linux)"]
        GGUF[("Plik modelu GGUF\nna dysku NVMe")]
        SRV["llama-server\nAPI HTTP 127.0.0.1:8083"]
        CUDA0["Lokalna karta GPU 0\n(np. gniazdo PCIe)"]
        CUDA1["Lokalna karta GPU 1\n(np. PCIe lub Thunderbolt eGPU)"]
        RAM["RAM hosta\n(opcjonalne tabele CPU_Mapped)"]
    end

    subgraph WorkerB ["Maszyna B: Worker RPC (Linux lub macOS)"]
        RPCB["ggml-rpc-server\n10.10.10.2:50052"]
        GPUB["Układ graficzny B\n(CUDA / Metal / Vulkan)"]
    end

    subgraph WorkerC ["Maszyna C: Opcjonalny drugi Worker"]
        RPCC["ggml-rpc-server\n10.10.10.3:50052"]
        GPUC["Układ graficzny C"]
    end

    GGUF --> SRV
    SRV --> CUDA0
    SRV --> CUDA1
    SRV --> RAM
    SRV <-->|Kabel punkt-punkt lub szybki LAN| RPCB --> GPUB
    SRV -.->|Opcjonalnie kolejny węzeł| RPCC --> GPUC
```

!!! danger "Bezpieczeństwo: protokół RPC nie ma uwierzytelniania"
    Proces `ggml-rpc-server` przyjmuje surowe grafy obliczeń bez żadnego hasła, tokenu ani szyfrowania TLS. Twórcy `llama.cpp` wprost oznaczają go jako mechanizm eksperymentalny przeznaczony do izolowanych sieci. Nigdy nie uruchamiaj workera na adresie `0.0.0.0`, na publicznym adresie IP ani w otwartej sieci uczelnianej. Bindowanie wykonuj wyłącznie do interfejsu bezpośredniego kabla między komputerami albo prywatnego tunelu VPN (np. WireGuard / Tailscale).

## 3. Co naprawdę płynie przez kabel (anatomia protokołu RPC)

Uruchomienie workera ze zmienną diagnostyczną `GGML_RPC_DEBUG=1` przy małym modelu testowym odsłania cały przebieg komunikacji między komputerami:

```text
[accept] accepted client connection
[hello] version: 12.0.0
[alloc_buffer] device: 0, size: 92.17 MiB      <- rezerwacja pamięci na wagi warstw
[alloc_buffer] device: 0, size: 23.06 MiB      <- rezerwacja pamięci na cache KV
[alloc_buffer] device: 0, size: 5.51 MiB       <- rezerwacja na bufor obliczeń
[graph_compute] device: 0, uid: 27, n_nodes: 1278, n_tensors: 1740
[graph_recompute] device: 0, uid: 27
[graph_recompute] device: 0, uid: 27
```

1. Na starcie oba procesy uzgadniają wersję protokołu (`version: 12.0.0`). Dlatego oba komputery muszą korzystać z binarek zbudowanych z tego samego commita.
2. Koordynator rezerwuje na workerze bufory pamięci i wysyła przez sieć tylko te warstwy pliku GGUF, które przypadły workerowi. Drugi komputer nie potrzebuje pliku modelu na własnym dysku.
3. Przy pierwszym tokenie koordynator przesyła pełny przepis obliczeń (`graph_compute`), a przy każdym kolejnym wywołuje już tylko zwięzłe `graph_recompute` z nowym wektorem aktywacji (dla modelu 35B w naszych pomiarach z workera wracało ok. 0,8 MB danych na jeden wygenerowany token).

Parametry sieci wpływają więc na dwie odrębne fazy: **przepustowość (Gb/s)** decyduje o tym, czy model załaduje się w kilkanaście sekund czy w trzy minuty, natomiast **opóźnienie (ms)** odejmuje czas od każdego pojedynczego tokenu odpowiedzi.

## 4. Rachunek pamięci: ile VRAM naprawdę potrzebuje model

Przed spinaniem kabli sprawdź dostępną pamięć na swoich urządzeniach:

```bash
# Na maszynie z kartami NVIDIA:
nvidia-smi --query-gpu=name,memory.total,memory.free --format=csv
```

Na komputerach Mac z układami Apple Silicon pamięć jest wspólna dla systemu i grafiki. Domyślnie macOS pozwala zablokować pod układ graficzny około 65–75% całkowitego RAM-u (w naszym MacBooku z 36 GB RAM worker zgłaszał `28753 MiB free`). Jeżeli masz Maca z dużą pamięcią i potrzebujesz oddać modelowi kilka dodatkowych gigabajtów, możesz tymczasowo podnieść limit systemowy (zostawiając co najmniej 6–8 GB dla samego macOS):

```bash
# Opcjonalnie na macOS (przykład dla maszyny 64 GB, limit 52 GB = 53248 MB):
sudo sysctl iogpu.wired_limit_mb=53248
```

Każdy model zajmuje na układach graficznych sumę trzech składników:

$$\text{Zajęty VRAM} = \text{Wagi warstw} + \text{Pamięć podręczna KV} + \text{Bufory obliczeń}$$

* **Wagi warstw** w większości modeli gęstych odpowiadają w przybliżeniu rozmiarowi pliku `.gguf` na dysku. Jeśli masz już pobrane modele w Ollamie, możesz wskazać ich pliki bez ponownego pobierania:
  ```bash
  ollama show nemotron-mini:4b --modelfile | grep ^FROM
  ls -lh ŚCIEŻKA_Z_POPRZEDNIEGO_POLECENIA
  ```
* **Pamięć podręczna KV** rośnie wraz z ustawioną długością okna kontekstu (`-c`). Zapisanie kluczy i wartości w precyzji 4-bitowej (`-ctk q4_0 -ctv q4_0` wraz z wymaganym `-fa on`) zmniejsza jej rozmiar około czterokrotnie względem domyślnych 16 bitów.
* **Bufory obliczeń (`compute buffer`)** wymagają zazwyczaj od 0,8 do 1,5 GB na każdy układ biorący udział w pracy.

### Dlaczego rozmiar pliku na dysku bywa mylący (przykład Qwen4 35B kontra Ornith 122B)

Plik modelu Qwen4 35B A3B (`Q4_K_M`) zajmuje na dysku **36 GB** (ok. 34 400 MiB). Dwie karty w laptopie testowym miały łącznie **28 672 MiB**, więc na pierwszy rzut oka wydawało się, że uruchomienie go z kontekstem 256 tys. tokenów bez trzeciego komputera jest niemożliwe. Rzeczywisty rozkład z logu serwera pokazał coś innego:

| Urządzenie (podział 22/11/8, okno 256k) | Wagi (MiB) | Cache KV i stan (MiB) | Bufory (MiB) | Razem (MiB) |
| :--- | ---: | ---: | ---: | ---: |
| Mac M3 Pro (`RPC0`) | 11 336 | 938 | 811 | 13 085 |
| RTX A5500 (`CUDA0`) | 5 253 | 557 | 1 322 | 7 132 |
| RTX 3060 (`CUDA1`) | 3 575 | 368 | 1 327 | 5 270 |
| **Suma na układach graficznych** | **20 164** | **1 863** | **3 460** | **25 487** |
| Pamięć hosta Linuksa (`CPU_Mapped`) | 13 701 | 0 | 316 | 14 017 |

Model ten posiada wielką tabelę osadzeń PLE (`13 428 MiB`), z której podczas generowania czytane są pojedyncze wiersze. Program `llama.cpp` celowo zostawia ją w RAM-ie lub mapuje z dysku (`CPU_Mapped`), a na układy graficzne wysyła wyłącznie aktywne warstwy (20,1 GB) oraz niewielki cache KV (pełną uwagę ma tu co czwarta warstwa). Całość wymagała na kartach 25,5 GB i po zdjęciu zbędnych rezerw zmieściła się na samych dwóch kartach Linuksa.

Zupełnie inaczej wyglądał model gęsty **Ornith 1.5 122B** (`UD-IQ3_XXS`, plik 49,5 GB): tam w pamięci hosta zostało zaledwie 500 MiB, a na układy graficzne musiało trafić **44 152 MiB** samych wag (łącznie z buforami prawie 49 GB). Rozmiar pliku traktuj więc jako punkt wyjścia, a rozstrzygający werdykt odczytuj zawsze z wierszy `buffer size` w logu serwera.

## 5. Zestawienie bezpośredniego połączenia sieciowego

Najniższe opóźnienia i najwyższą stabilność daje bezpośrednie spięcie dwóch komputerów certyfikowanym przewodem **Thunderbolt 3/4** (lub USB4) bez przełączników i routerów po drodze. Zwykły kabel Ethernet 1 Gb/s lub 2.5 Gb/s również działa poprawnie, wydłuży jedynie start dużego modelu.

### Pułapka „zwykłego kabla USB-C 10 Gb/s”

Po podłączeniu przewodu między portami załaduj moduł jądra na Linuksie i sprawdź nazwę utworzonego interfejsu:

```bash
sudo modprobe thunderbolt-net
ip -br link
```

Szukasz interfejsu o nazwie **`thunderbolt0`**. Jeżeli zamiast niego pojawił się interfejs w stylu `enp57s0u1`, użyty przewód nie zestawił mostu Thunderbolt, lecz zwykłą sieć USB w standardzie **CDC NCM**. W naszych eksperymentach taki przewód również raportował prędkość 10 Gb/s, ale miał pięciokrotnie wyższe opóźnienie (`2,0 ms` zamiast `0,4 ms`). Wymiana na właściwy kabel Thunderbolt natychmiast przełączyła połączenie na `thunderbolt0`.

### Konfiguracja adresacji punkt-punkt (`/30`)

Wydzielamy małą, odizolowaną podsieć na dokładnie dwa adresy (`10.10.10.1` oraz `10.10.10.2`, maska `255.255.255.252`). Upewnij się jedynie, że ten zakres nie koliduje z Twoją siecią lokalną.

=== "Koordynator (Linux)"

    ```bash
    sudo nmcli con add type ethernet ifname thunderbolt0 con-name klaster \
      ipv4.method manual ipv4.addresses 10.10.10.1/30 ipv6.method disabled
    sudo nmcli con up klaster
    ```

=== "Worker na drugim Linuksie"

    ```bash
    # Podmień thunderbolt0 na nazwę swojego interfejsu (np. enp3s0 przy zwykłej skrętce Ethernet)
    sudo nmcli con add type ethernet ifname thunderbolt0 con-name klaster \
      ipv4.method manual ipv4.addresses 10.10.10.2/30 ipv6.method disabled
    sudo nmcli con up klaster
    ```

=== "Worker na macOS"

    1. Otwórz **Ustawienia systemowe -> Sieć -> Most Thunderbolt -> Szczegóły -> TCP/IP**.
    2. Ustaw **Konfiguruj IPv4: Ręcznie**.
    3. Wpisz **Adres IP:** `10.10.10.2` oraz **Maska podsieci:** `255.255.255.252`.
    4. Pole **Router** pozostaw całkowicie **puste** (wpisanie tam adresu koordynatora odetnie Maca od Internetu na drugim interfejsie).

### Pomiar kontrolny łącza (`ping` oraz `iperf3`)

Zanim uruchomisz jakikolwiek model, zmierz i zapisz parametry samego kabla:

```bash
# Na maszynie workera (macOS: brew install iperf3 / Linux: sudo apt install iperf3):
iperf3 -s

# Na koordynatorze:
ping -c 10 10.10.10.2
iperf3 -c 10.10.10.2
```

Porównanie czterech połączeń sprawdzonych na naszym zestawie testowym pokazuje, dlaczego ten krok oszczędza godziny szukania błędów:

| Sprawdzone połączenie | Średni `ping` | Zmierzona przepustowość | Czas ładowania Qwen4 (22/11/8) | Pisanie (przed strojeniem zegarów) |
| :--- | ---: | ---: | ---: | ---: |
| Sieć przekaźnikowa po Wi-Fi (Tailscale relay) | ~92,0 ms | ~150 Mb/s | przerwane po 6 min (wysłano 1,19 GB) | 0,77 tok/s (mały model 4B) |
| Router po kablu Ethernet + bezpośredni Tailscale | 4,3 ms | ~810 Mb/s (link 1 Gb/s) | ok. 155 s | 8,8–10,9 tok/s |
| Przewód USB-C w trybie sieci USB (`CDC NCM`) | 2,0 ms | link 10 Gb/s | nie mierzono | nie mierzono |
| Bezpośredni most Thunderbolt (`thunderbolt0`) | **0,4 ms** | **~9,5 Gb/s** | **17 s** | 12,7–33,7 tok/s (44 tok/s po korekcie zegarów) |

## 6. Kompilacja `llama.cpp` ze spójnego commita

Pobierz kod źródłowy i przełącz go na dokładnie tę samą rewizję na wszystkich maszynach w klastrze:

```bash
mkdir -p ~/klaster-llm && cd ~/klaster-llm
git clone https://github.com/ggml-org/llama.cpp
git -C llama.cpp checkout 7b923e60af99239b876f33c192b736623ab573cf
```

Następnie skompiluj odpowiednie cele (`--target`) zależnie od posiadanego sprzętu:

=== "Linux: Karty NVIDIA (CUDA)"

    ```bash
    # Flaga CMAKE_CUDA_ARCHITECTURES=86 kompiluje kod tylko dla kart Ampere (RTX 30xx / A5500).
    # Dla serii RTX 40xx wpisz 89, dla RTX 20xx wpisz 75, albo usuń tę opcję przy mieszanych generacjach.
    cmake -S llama.cpp -B build-cuda-rpc -DCMAKE_BUILD_TYPE=Release \
      -DGGML_CUDA=ON -DGGML_RPC=ON -DCMAKE_CUDA_ARCHITECTURES=86
    cmake --build build-cuda-rpc -j --target llama-server ggml-rpc-server
    ```

=== "macOS: Apple Silicon (Metal)"

    ```bash
    # Wymaga narzędzi wiersza poleceń: xcode-select --install oraz CMake
    cmake -S llama.cpp -B build-metal-rpc -DCMAKE_BUILD_TYPE=Release \
      -DGGML_METAL=ON -DGGML_RPC=ON
    cmake --build build-metal-rpc -j --target ggml-rpc-server
    ```

=== "Linux: Karty AMD / Intel (Vulkan)"

    ```bash
    # Wymaga pakietów vulkan-headers, vulkan-icd-loader oraz shaderc (glslc)
    cmake -S llama.cpp -B build-vulkan-rpc -DCMAKE_BUILD_TYPE=Release \
      -DGGML_VULKAN=ON -DGGML_RPC=ON
    cmake --build build-vulkan-rpc -j --target llama-server ggml-rpc-server
    ```

Po kompilacji potwierdź na obu maszynach skrót wersji (`git -C ~/klaster-llm/llama.cpp rev-parse --short HEAD` powinno zwrócić `7b923e60a`). W nowszych wydaniach `llama.cpp` plik wykonywalny workera nosi nazwę `ggml-rpc-server` (w starszych opisach spotkasz nieaktualną nazwę `rpc-server`).

## 7. Od próby na małym modelu do usługi systemowej

### Krok 1: Test toru RPC na małym modelu (3B–4B)

Zawsze weryfikuj połączenie na niewielkim pliku GGUF (2–3 GB), zanim wyślesz przez sieć kilkadziesiąt gigabajtów.

Na drugim komputerze uruchom worker przypięty do adresu z kabla:

```bash
~/klaster-llm/build-metal-rpc/bin/ggml-rpc-server -H 10.10.10.2 -p 50052
```

Na koordynatorze sprawdź, czy widzi zarówno lokalne karty, jak i zdalne urządzenie `RPC0`:

```bash
cd ~/klaster-llm/build-cuda-rpc/bin
./llama-server --rpc 10.10.10.2:50052 --list-devices
```

Oczekiwany wydruk:

```text
CUDA0   : NVIDIA RTX A5500 Laptop GPU (16003 MiB, 15792 MiB free)
CUDA1   : NVIDIA GeForce RTX 3060 (11930 MiB, 11812 MiB free)
RPC0    : 10.10.10.2:50052 (28753 MiB, 28752 MiB free)
```

Uruchom próbny serwer z równym podziałem `-ts 1,1,1` i wyślij krótkie zapytanie kontrolne w drugim terminalu:

```bash
# Terminal 1 na koordynatorze:
./llama-server -m /sciezka/do/malego-modelu.gguf \
  --rpc 10.10.10.2:50052 -c 4096 -ngl all -ts 1,1,1 \
  --host 127.0.0.1 --port 8083

# Terminal 2 na koordynatorze:
curl http://127.0.0.1:8083/health
curl http://127.0.0.1:8083/v1/chat/completions \
  -H 'Content-Type: application/json' \
  -d '{"messages":[{"role":"user","content":"Odpowiedz jednym słowem: gotowe."}]}'
```

Dopóki model przesyła wagi do workera, `/health` zwraca kod HTTP `503`. Po przejściu w stan `{"status":"ok"}` odpowiedź z `/v1/chat/completions` zwróci obiekt `timings` z prędkością czytania (`prompt_per_second`) oraz pisania (`predicted_per_second`).

### Krok 2: Skrypty produkcyjne i izolacja przez `systemd-run --user`

Uruchamianie dużego serwera bezpośrednio w oknie terminala lub z wnętrza sesji edytora jest kruche: zamknięcie okna przerywa pracę i wymaga ponownego przesyłania dziesiątek gigabajtów. W repozytorium `klaster-llm-rpc` rozdzieliliśmy konfigurację na trzy czytelne pliki.

**Plik konfiguracyjny `skrypty/klaster.env`:**

```bash
LLAMA_BIN="$HOME/klaster-llm/build-cuda-rpc/bin"
MODEL="$HOME/klaster-llm/modele/model.gguf"
ALIAS="moj-model"

# Adres workera na bezpośrednim kablu (nigdy adres publiczny)
WORKER="10.10.10.2:50052"

# Okno kontekstu i proporcje podziału warstw (w PODZIAL_KLASTER pierwszy jest worker RPC)
KONTEKST=262144
PODZIAL_KLASTER="22,11,8"
PODZIAL_KARTY="23,18"

PORT=8083
USLUGA="klaster-llm"
```

**Skrypt workera `skrypty/worker.sh` (działa na macOS i Linuksie):**

```bash
#!/usr/bin/env bash
set -euo pipefail
ADRES=${1:?Podaj adres tej maszyny na kablu, np. 10.10.10.2}
PORT=${2:-50052}

if [ "$ADRES" = "0.0.0.0" ] || [ "$ADRES" = "::" ]; then
  echo "RPC nie ma uwierzytelniania. Podaj konkretny adres, nie $ADRES." >&2
  exit 1
fi

BIN=${RPC_BIN:-}
if [ -z "$BIN" ]; then
  for kat in build-metal-rpc build-cuda-rpc build-vulkan-rpc; do
    kandydat="$HOME/klaster-llm/$kat/bin/ggml-rpc-server"
    [ -x "$kandydat" ] && { BIN="$kandydat"; break; }
  done
fi
[ -n "$BIN" ] && [ -x "$BIN" ] || { echo "Nie ma programu ggml-rpc-server (ustaw RPC_BIN)." >&2; exit 1; }

echo "Worker ($BIN) na $ADRES:$PORT. Zatrzymanie: Ctrl+C."
if command -v caffeinate >/dev/null; then
  exec caffeinate -dims "$BIN" -H "$ADRES" -p "$PORT"   # macOS: blokuje usypianie
fi
exec "$BIN" -H "$ADRES" -p "$PORT"
```

**Skrypt koordynatora `skrypty/start.sh`:**

```bash
#!/usr/bin/env bash
set -euo pipefail
KAT=$(cd "$(dirname "$(readlink -f "$0")")" && pwd)
CONF=${KLASTER_ENV:-$KAT/klaster.env}
[ -r "$CONF" ] || { echo "Skopiuj klaster.env.example do klaster.env i uzupełnij go." >&2; exit 1; }
source "$CONF"
TRYB=${1:-}
SERWER=$LLAMA_BIN/llama-server
[ -x "$SERWER" ] || { echo "Nie ma programu: $SERWER" >&2; exit 1; }
[ -r "$MODEL" ] || { echo "Nie ma pliku modelu: $MODEL" >&2; exit 1; }

case "$TRYB" in
  karty)   PODZIAL=${2:-$PODZIAL_KARTY};   RPC=() ;;
  klaster) PODZIAL=${2:-$PODZIAL_KLASTER}; RPC=(--rpc "$WORKER") ;;
  *) echo "Użycie: $0 karty|klaster [podział]" >&2; exit 1 ;;
esac

# Pojedynczy worker obsługuje jednego klienta naraz, więc najpierw zwalniamy stare połączenie
if [ -z "${PIERWSZY_PLAN:-}" ]; then
  systemctl --user stop "$USLUGA" 2>/dev/null || true
fi

if [ "$TRYB" = klaster ]; then
  gotowy=
  for _ in 1 2 3 4 5; do
    if timeout 3 bash -c "</dev/tcp/${WORKER%:*}/${WORKER##*:}" 2>/dev/null; then gotowy=1; break; fi
    sleep 1
  done
  [ -n "$gotowy" ] || { echo "Worker $WORKER nie odpowiada. Uruchom worker.sh na drugim komputerze." >&2; exit 1; }
  sleep 1
fi

ARGI=(-m "$MODEL" "${RPC[@]}"
  -c "$KONTEKST" -np 1 -ctk q4_0 -ctv q4_0 -fa on
  -ngl all --fit off -ts "$PODZIAL"
  --alias "$ALIAS" --host 127.0.0.1 --port "$PORT" -lv 4)

LOG=$KAT/../serwer.log
[ -s "$LOG" ] && mv "$LOG" "${LOG%.log}-$(date +%Y%m%d-%H%M%S).log"
LOG=$(readlink -m "$LOG")
systemd-run --user --unit="$USLUGA" --collect \
  -p StandardOutput=append:"$LOG" -p StandardError=append:"$LOG" \
  -E CUDA_DEVICE_ORDER=PCI_BUS_ID -E CUDA_DISABLE_PERF_BOOST=0 \
  "$SERWER" "${ARGI[@]}"
```

Znaczenie kluczowych flag w tablicy `ARGI`:

| Flaga | Rola w klastrze |
| :--- | :--- |
| `-c 262144` i `-np 1` | Przydzielenie pełnego okna 256 tys. tokenów dla jednego aktywnego slotu rozmowy (brak podziału bufora na wielu użytkowników). |
| `-ctk q4_0 -ctv q4_0 -fa on` | Czterobitowa kwantyzacja kluczy i wartości cache KV. Wymaga aktywnego Flash Attention (`-fa on`), w przeciwnym razie serwer zgłosi błąd przy starcie. |
| `-ngl all --fit off` | Wymuszenie wysłania wszystkich warstw na układy graficzne i wyłączenie zachowawczej rezerwy pamięci (szczegóły w rozdziale 8). |
| `-ts 22,11,8` | Proporcje podziału warstw (*tensor split*): `llama.cpp` przypisuje pierwsze liczby zdalnym urządzeniom `RPC`, a następne lokalnym kartom w kolejności magistrali PCI (`CUDA_DEVICE_ORDER=PCI_BUS_ID`). |
| `--host 127.0.0.1 -lv 4` | Ograniczenie dostępu HTTP do maszyny lokalnej oraz szczegółowy log alokacji buforów. |

## 8. Strojenie wydajności: od 9 do 86 tokenów na sekundę

Historia optymalizacji modelu Qwen4 35B A3B na naszym sprzęcie pokazuje, jak trzy niezależne czynniki potrafią niemal dziesięciokrotnie zmienić prędkość tego samego modelu.

### Krok A: Zegary kart NVIDIA między tokenami (`CUDA_DISABLE_PERF_BOOST`)

Po zastąpieniu routera 1 Gb/s bezpośrednim przewodem Thunderbolt 10 Gb/s czas ładowania modelu spadł ze 155 do 17 sekund, ale szybkość pisania mocno falowała w przedziale **12,7–33,7 tok/s**.

Obserwacja taktowania kart co sekundę podczas generowania odpowiedzi ujawniła przyczynę:

```bash
nvidia-smi --query-gpu=name,clocks.sm,utilization.gpu,power.draw --format=csv -l 1
grep -r CUDA_DISABLE_PERF_BOOST /usr/lib/environment.d /etc/environment*
```

W klastrze każda karta liczy swój wycinek warstw w kilka milisekund, po czym czeka na sąsiedni układ. Pakiet systemowy na Linuksie ustawiał w `/usr/lib/environment.d/` zmienną `CUDA_DISABLE_PERF_BOOST=1`, przez co sterownik w każdej mikro-przerwie zrzucał zegary rdzeni do 210–750 MHz.

Ustawienie `CUDA_DISABLE_PERF_BOOST=0` wyłącznie dla procesu `llama-server` przyniosło natychmiastowy skok:

| Parametr (podział 22/11/8, Thunderbolt) | Przed korektą (`=1`) | Po korekcie (`=0`) |
| :--- | ---: | ---: |
| Taktowanie rdzeni RTX A5500 | 210–750 MHz | **1 500 MHz** |
| Taktowanie rdzeni RTX 3060 | 210–1 057 MHz | **1 837 MHz** |
| Pisanie odpowiedzi (120 tokenów) | 12,7–33,7 tok/s | **43,6–44,1 tok/s** |
| Czytanie krótkiego pytania (306 tokenów) | 195 tok/s | **346 tok/s** |
| Pobór mocy kart w stanie gotowości | ok. 14 W | 34 W i 41 W |

### Krok B: Procedura przesuwania podziału warstw (`-ts`)

Mając stabilne zegary, sprawdzamy w logu rzeczywiste zużycie VRAM (`grep -E 'offloaded|buffer size|parallelism' serwer.log`) i stopniowo przenosimy warstwy z wolniejszego węzła sieciowego na szybsze karty lokalne, zostawiając ok. 1,5 GB marginesu na karcie:

| Podział (Mac / A5500 / RTX 3060) | Pisanie | Czytanie 4,6 tys. tokenów | Zajęty VRAM (A5500 / RTX 3060) |
| :--- | ---: | ---: | ---: |
| `22 / 11 / 8` | 44 tok/s | 535 tok/s | 7 404 MiB / 5 439 MiB |
| `8 / 18 / 15` | 52 tok/s | 1 116 tok/s | 11 038 MiB / 9 159 MiB |
| `4 / 20 / 17` | 52 tok/s | 1 280 tok/s | 12 130 MiB / 10 159 MiB |
| **`0 / 23 / 18` (tryb `karty`, bez Maca)** | **86 tok/s** | **2 626 tok/s** | 14 142 MiB / 10 237 MiB |

Pełny kontekst **250 150 tokenów** na samych dwóch kartach został przeczytany w **111 sekund** (`2 262 tok/s`) zamiast wcześniejszych 15 minut przez router (temperatura A5500 osiągnęła na końcu testu 73°C). Skok między wierszem trzecim a czwartym wynika zarówno z pominięcia kabla i wolniejszej pamięci Maca, jak i z automatycznego włączenia `Flash Attention over K/V rows`, które przy aktywnej warstwie RPC jest wyłączane.

### Krok C: Dlaczego domyślna Ollama nie mieściła tego samego modelu nawet przy 16k

Na tym samym laptopie domyślna usługa Ollama (0.40.26) już przy oknie 16k wypychała ok. 5,5 GB warstw Qwen4 do RAM-u i osiągała 44 tok/s. Złożyły się na to cztery bezpieczniki przeznaczone dla komputerów biurowych: automatyczne zostawianie 1,9–3,0 GB rezerwy VRAM na każdej karcie, stałe wczytywanie modułu obrazu CLIP (~1,15 GB) oraz aktywny moduł MTP. W naszym skrypcie wyłączyliśmy je flagą `--fit off`, zyskując dwukrotny wzrost szybkości i pełne okno 256k.

!!! warning "Kiedy nie używać `--fit off`"
    Gdy na karcie zostaje niespełna 1,8 GB wolnej pamięci, włączenie drugiego programu korzystającego z GPU (np. ComfyUI lub gry) natychmiast wywoła błąd `out of memory`. Na komputerze współdzielonym z innymi zadaniami usuń ze skryptu opcje `--fit off`, `-ngl all` oraz `-ts`.

## 9. Porównanie trzech modeli i analiza wąskiego gardła dla 122B

### Dwie karty lokalne (28 GB VRAM): 35B w 4 bitach kontra 74B w 2 bitach

Przed ponownym włączeniem Maca porównaliśmy na samych dwóch kartach Linuksa dwa modele mieszczące się w 28 GB VRAM przy oknie 256k:

| Mierzona cecha | Qwen4 35B A3B (4 bity, Q4_K_M) | Nemotron 3.5 Bolt 74B (2 bity, IQ2_XXS) |
| :--- | ---: | ---: |
| Warstwy na kartach GPU | 42 / 42 | 89 / 89 |
| Pisanie odpowiedzi | **82–87 tok/s** | 50 tok/s |
| Czytanie ~4,6 tys. tokenów | **2 449 tok/s** | 1 331 tok/s |
| Pełny kontekst ~250 tys. tokenów | **111 s** (kod odnaleziony) | 280 s (kod odnaleziony) |
| Wywołanie narzędzia (`tool_calls`) i testy Pythona | zaliczone (1,9 s bez myślenia) | zaliczone (3,1 s bez myślenia) |

Przy ładowaniu 74-miliardowego Nemotrona na karcie RTX 3060 (12 GB) zabrakło miejsca na pełny bufor obliczeń i serwer samoczynnie wyłączył `pipeline parallelism`, co spowolniło czytanie długiego kontekstu. W rzeczywistej pracy programistycznej (9-minutowa sesja 49 zapytań do Qwen4 z kontekstem rosnącym do 67 tys. tokenów) 94% kontekstu było pobierane z pamięci podręcznej KV, a średnie tempo pisania wyniosło **77 tok/s**.

### Pełny klaster trzech układów (56 GB): Ornith 1.5 122B

Model **Ornith 1.5 122B** (`UD-IQ3_XXS`, plik 49,5 GB) wymaga ponad 44 GB na same wagi warstw, więc na dwóch kartach (28 GB) nie mógłby działać w VRAM-ie. Dopiero połączenie obu kart z Makiem przez Thunderbolt pozwoliło umieścić wszystkie 50 warstw na układach graficznych:

| Urządzenie (podział 27/12/11, okno 256k) | Wagi (MiB) | Cache KV i stan (MiB) | Bufory (MiB) | Razem (MiB) |
| :--- | ---: | ---: | ---: | ---: |
| Mac M3 Pro (`RPC0`) | 22 358 | 951 | 905 | 24 214 |
| RTX A5500 (`CUDA0`) | 12 431 | 469 | 904 | 13 804 |
| RTX 3060 (`CUDA1`) | 9 363 | 457 | 904 | 10 724 |
| RAM Linuksa | 500 | 0 | 280 | 780 |

* **Działanie i kontekst roboczy:** Na krótkie pytania model 122B pisze z prędkością **20–23 tok/s**. Przeczytał też pełne okno **252 741 tokenów** i poprawnie wyciągnął ukryte hasło, jednak przy oknie 256k brakowało bufora na RTX 3060 (brak `pipeline parallelism`) i czytanie całości trwało ok. 74 minut. Obniżenie kontekstu do **98 304 tokenów** przywróciło równoległy potok czytania: w wieloturowej próbie sześciu zadań na prawdziwym kodzie (rozmowa rosnąca od 29 do 88 tys. tokenów) Ornith 122B zaliczył **6/6 zadań** w 782 sekundy (mniejszy Qwen4 35B na dwóch kartach wykonał ten sam zestaw w 45 sekund).
* **Gdzie leży wąskie gardło:** Przetestowanie siedmiu różnych kombinacji parametrów (`-ub 1024`, `-ub 2048`, inne podziały `-ts`, cache `q8_0`, MTP) poprawiło wynik najwyżej o 7%. Odpowiedź przyniosła telemetria zbierana co 5 sekund przez nasz skrypt monitorujący:

| Wskaźnik z monitora podczas pracy Ornitha 122B | Pełny test 256k | Sesja 6 zadań z kodem (96k) |
| :--- | ---: | ---: |
| Odsetek pomiarów, w których **obie karty NVIDIA miały 0% użycia** | **91%** | **76%** |
| Średnie obciążenie rdzeni A5500 oraz RTX 3060 | 5% oraz 5% | 3% oraz 11% |
| Średni ruch sieciowy w kablu Thunderbolt 10 Gb/s | **129 Mb/s** | **121 Mb/s** |

Kabel 10 Gb/s pozostawał niemal pusty (~1,2% wykorzystania pasma), a szybkie karty NVIDIA przez ponad trzy czwarte czasu czekały. Ponad połowa wag modelu 122B leżała na MacBooku M3 Pro, którego pamięć zunifikowana ma przepustowość **150 GB/s** (dla porównania zewnętrzna RTX 3060 ma **360 GB/s**). Ponieważ generowanie każdego tokenu wymaga przewalenia wszystkich wag przez szynę pamięci, tempo całego klastra zostało podyktowane przez najwolniejszy układ z największym kawałkiem modelu. Zastąpienie takiego workera drugim komputerem ze stacjonarną kartą 24 GB (lub drugą kartą Thunderbolt eGPU) przyniosłoby kilkukrotne przyspieszenie na tym samym kablu.

## 10. Monitoring żywotności (`/slots` zamiast `/health`) i powtarzalne testy

### Dlaczego `/health` potrafi wprowadzić w błąd

Podczas jednego z testów 256k drugi komputer odłączył się od sieci po przeczytaniu 114,7 tys. tokenów. Endpoint `http://127.0.0.1:8083/health` na koordynatorze nadal zwracał `{"status":"ok"}` z kodem HTTP 200, mimo że zapytanie wisiało bez ruchu na zerwanym połączeniu RPC.

Skrypt `monitoring/monitor.py` omija tę pułapkę na dwa sposoby:
1. Zamiast otwierać testowe połączenie TCP do portu `50052` (co zablokowałoby jednowątkowego workera obsługującego jednego klienta naraz), bada obecność drugiego komputera lekkim pakietem ICMP `ping`.
2. Co 5 sekund odpytuje punkt końcowy `/slots` na koordynatorze i sprawdza krotkę `(is_processing, n_prompt_tokens_processed, n_decoded)`. Jeżeli serwer zgłasza zajętość (`is_processing == 1`), a liczniki przeczytanych i napisanych tokenów nie zmieniły się przez **120 sekund**, monitor zapisuje alarm w `alarmy.log`.

```bash
# Uruchomienie monitoringu (zapisuje wyłącznie liczby do stan-DATA.csv, bez treści rozmów):
python3 monitoring/monitor.py --worker 10.10.10.2:50052 --siec thunderbolt0
```

Po utracie łączności z workerem zawsze uruchom ponownie najpierw `worker.sh` na drugim komputerze, a dopiero potem `start.sh klaster` na koordynatorze, ponieważ wagi przesłane wcześniej do RAM-u/VRAM-u workera przepadły.

### Zestaw testów wydajnościowych i funkcjonalnych

Wszystkie testy w repozytorium korzystają wyłącznie z biblioteki standardowej Pythona i same odrzucają pierwsze, zimne zapytanie rozgrzewające układy:

```bash
# 1. Czysta szybkość generowania (3 próby po 200 tokenów, cache_prompt=False, temp=0):
python3 testy/test_klastra.py pisanie

# 2. Szybkość czytania i test pamięci długiego kontekstu (ukryty kod w losowym dzienniku):
#    10 linii ~ 300 tokenów, 400 linii ~ 11,7 tys. tokenów, 8250 linii ~ 250 tys. tokenów
python3 testy/test_klastra.py czytanie 10 400

# 3. Testy praktyczne: dwuturowy cache KV, wywołanie narzędzi (tool_calls) i kod z testami assert:
python3 testy/test_funkcji.py wszystko
```

W teście `cache` zobaczysz bezpośrednio, jak działa współdzielenie prefiksu rozmowy w `llama-server`: w naszym pomiarze na pełnym oknie 250 tys. tokenów pierwsza tura liczyła się przez prawie 15 minut, natomiast drugie pytanie do tego samego tekstu pobrało `249 634` tokeny z pamięci KV i ruszyło z odpowiedzią po **6,3 sekundy**.

## 11. Diagnostyka typowych problemów z logów

Zanim uznasz, że model działa z pełną mocą, przejrzyj `serwer.log` pod kątem linii zaczynających się od `E` (błąd) lub `W` (ostrzeżenie). Szczególnie łatwa do przeoczenia jest cicha utrata potoku równoległego:

```text
E ggml_backend_cuda_buffer_type_alloc_buffer: allocating 1352.07 MiB
  on device 1: cudaMalloc failed: out of memory
W sched_reserve: compute buffer allocation failed, retrying without
  pipeline parallelism
I srv  server_run_i: model loaded
```

Serwer kończy wówczas ładowanie napisem `model loaded`, ale czytanie długich wsadów zwalnia, bo układy nie przetwarzają już porcji równocześnie.

| Objaw | Przyczyna i naprawa |
| :--- | :--- |
| Brak urządzenia `RPC0` po wywołaniu `--list-devices` | Worker nie działa, słucha na innym adresie IP w `-H` albo zapora systemowa na drugim komputerze blokuje port TCP `50052`. |
| Koordynator nie może połączyć się z uruchomionym workerem | `ggml-rpc-server` obsługuje tylko jedno połączenie naraz. Zatrzymaj poprzedni proces `llama-server` (`systemctl --user stop klaster-llm`). |
| Ładowanie wag trwa kilka minut mimo szybkiego kabla | Ruch idzie przez Wi-Fi albo router z konwersją podsieci. Sprawdź `ping` oraz `iperf3 -c` na adresie podanym w `WORKER`. |
| `/health` zwraca `ok`, ale klient nie dostaje żadnej odpowiedzi | Połączenie z workerem zostało zerwane w trakcie pracy. Sprawdź `/slots` lub `alarmy.log`, po czym zrestartuj najpierw worker, a następnie serwer. |
| Duże skoki `tok/s` między kolejnymi odpowiedziami | Zwalnianie zegarów kart NVIDIA w krótkich przerwach na odpowiedź sąsiada. Upewnij się, że proces serwera startuje z `CUDA_DISABLE_PERF_BOOST=0`. |
| Błąd `cudaMalloc failed: out of memory` przy starcie | Zmniejsz `KONTEKST` w `klaster.env` (np. z `262144` na `98304`), przesuń część wag w `-ts` na pojemniejszy układ i zamknij inne programy korzystające z GPU. |
| Błąd `quantized V cache requires flash_attn` | Kwantyzacja `-ctv q4_0` nie działa bez flagi `-fa on`. Dodaj `-fa on` albo zrezygnuj z kwantyzacji cache KV. |

## 12. Zadania laboratoryjne dla członków koła

1. **Porównanie łączy na dwóch maszynach:** Zbuduj `llama.cpp` na dwóch komputerach (np. dwa laptopy z Linuksem albo stacja PC + laptop), uruchom model klasy 3B–8B i zestaw w tabeli `ping`, wynik `iperf3`, czas ładowania wag oraz `tok/s` dla sieci Wi-Fi, skrętki 1 Gb/s i bezpośredniego przewodu.
2. **Inspekcja ramek `graph_recompute`:** Uruchom worker ze zmienną `GGML_RPC_DEBUG=1`, wyślij zapytanie z limitem `"max_tokens": 32` i porównaj liczbę wywołań `graph_recompute` w logu workera z polem `predicted_n` zwróconym przez serwer.
3. **Symulacja awarii węzła i test monitora:** Uruchom `monitoring/monitor.py`, wyślij długie zapytanie i rozłącz przewód sieciowy w trakcie odpowiedzi. Zmierz czas do pojawienia się wpisu `ALARM zapytanie` w `alarmy.log` i porównaj go z odpowiedzią `curl http://127.0.0.1:8083/health`.
4. **Klaster RPC kontra zwykły RAM hosta:** Wybierz model przekraczający o 30–50% pamięć VRAM jednego komputera i porównaj prędkość czytania oraz pisania w dwóch wariantach: nadmiarowe warstwy zrzucone do RAM-u CPU na jednej maszynie kontra pełny offload wszystkich warstw na drugi komputer przez RPC.

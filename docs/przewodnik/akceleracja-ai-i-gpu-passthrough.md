# Akceleracja AI i GPU Passthrough: Lokalne Modele Językowe na Własnym Serwerze

**Koło Naukowe DevOps & Virtualization Lab (WSKZ)**  
*Przewodnik laboratoryjny: Wirtualizacja kart graficznych (IOMMU / VFIO), inferencja modeli językowych (vLLM, Ollama) oraz współdzielenie GPU.*

---

## 1. Wprowadzenie: Po co GPU w Wirtualizacji?

Większość studentów kierunków informatycznych i AI korzysta z modeli językowych przez publiczne chmury (OpenAI, Anthropic). Niesie to jednak poważne ograniczenia:
* **Prywatność i RODO:** Przesyłanie danych firmy lub uczelni do zewnętrznych serwerów narusza suwerenność danych.
* **Koszty subskrypcji i API:** Koszty tokenów przy setkach zapytań rosną lawinowo.
* **Brak kontroli:** Ograniczenia rate-limitów i brak możliwości dostrajania wag modelu (*Fine-Tuning / LoRA*).

Uruchomienie **własnego serwera AI** opartego na fizycznym hypervisorze rozwiązuje te problemy. Aby jednak model działał szybko, wirtualna maszyna musi mieć **bezpośredni dostęp do fizycznej karty graficznej (GPU Passthrough)**.

---

## 2. Architektura Sprzętowa: IOMMU i Sterowniki VFIO

Hiperwizor nie może współdzielić karty graficznej w sposób naiwny bez sprzętowego wsparcia procesora:

```mermaid
flowchart TD
    subgraph Host ["Serwer Fizyczny (Host)"]
        CPU["Procesor x86_64 z IOMMU (Intel VT-d / AMD-Vi)"]
        PCIeBus["Magistrala PCIe x16 (Grupa IOMMU)"]
        GPU["Fizyczna Karta Graficzna (NVIDIA RTX / Tesla)"]
        VFIODriver["Sterownik jądra VFIO-PCI (Brak obciążenia hosta)"]
    end

    subgraph GuestVM ["Maszyna Wirtualna Gościa (AI Workstation)"]
        GuestDriver["Oficjalny sterownik NVIDIA CUDA"]
        CUDARuntime["Środowisko uruchomieniowe PyTorch / CUDA 12.x"]
        LLMEngine["Silnik Inferencji: vLLM (PagedAttention) / Ollama"]
        OpenWebUI["Interfejs Użytkownika Open WebUI (Port 8080)"]
    end

    GPU --> PCIeBus --> CPU
    PCIeBus -->|Izolacja sprzętowa| VFIODriver
    VFIODriver -->|Bezpośrednie mapowanie pamięci VRAM| GuestVM
    GuestDriver --> CUDARuntime --> LLMEngine --> OpenWebUI
```

### 2.1. Weryfikacja Grup IOMMU w Terminalu
Przed przekazaniem GPU upewnij się, że karta znajduje się w odizolowanej grupie IOMMU (nie współdzieli grupy z dyskiem SATA czy kontrolerem USB):

```bash
for d in /sys/kernel/iommu_groups/*/devices/*; do
    n=${d#*/iommu_groups/*}; n=${n%%/*}
    printf 'IOMMU Group %s ' "$n"
    lspci -nns "${d##*/}"
done | grep -iE 'vga|3d|nvidia'
```

![Weryfikacja Grup IOMMU w CLI](../img/fig_proxmox_iommu_cli.png)

### 2.2. Konfiguracja Jądra i Blacklist Sterowników Host-a
Aby host (Proxmox / AlmaLinux) nie przejmował karty graficznej, dodajemy wpisy w pliku `/etc/modprobe.d/blacklist.conf`:
```text
blacklist nouveau
blacklist nvidia
blacklist nvidia_drm
blacklist nvidia_modeset
options nouveau modeset=0
```
W pliku `/etc/default/grub` dopisujemy:
```text
GRUB_CMDLINE_LINUX="... intel_iommu=on iommu=pt"
```
I regenerujemy plik startowy: `update-grub` lub `grub2-mkconfig`.

---

## 3. Przekazanie GPU do Maszyny Wirtualnej w GUI

W panelu Proxmox VE:
1. Zaznacz maszynę wirtualną AI -> **Hardware** -> **Add** -> **PCI Device**.
2. Wybierz kartę graficzną NVIDIA.
3. Zaznacz checkboxy:
   * **All Functions** (karta graficzna + kontroler audio HDMI),
   * **Primary GPU** (karta stanie się głównym wyświetlaczem),
   * **PCI-Express** (wymusza optymalną magistralę PCIe w QEMU).

![Konfiguracja PCI Passthrough w GUI](../img/fig_proxmox_iommu_gui.png)

Po uruchomieniu maszyny polecenie `nvidia-smi` wewnątrz systemu gościa wyświetli pełną specyfikację fizycznej karty graficznej!

---

## 4. Stos Oprogramowania AI: Ollama, vLLM i PagedAttention

Po przekazaniu GPU do wirtualnej maszyny instalujemy nowoczesny stos inferencji sztucznej inteligencji:

### 4.1. Ollama — Najprostsze Wdrożenie dla Programistów
Uruchomienie modelu językowego wymaga zaledwie jednego polecenia:
```bash
# Instalacja Ollama
curl -fsSL https://ollama.com/install.sh | sh

# Pobranie i uruchomienie otwartego modelu (np. Qwen 2.5 lub Llama 3.1)
ollama run qwen2.5:7b
```
Ollama natywnie wystawia API kompatybilne z OpenAI pod adresem: `http://localhost:11434/v1`.

### 4.2. vLLM — Silnik Inferencji Przemysłowej i PagedAttention
Gdy z serwera korzysta jednocześnie wielu studentów lub agentów, standardowa biblioteka PyTorch szybko kończy pamięć VRAM ze względu na fragmentację pamięci podręcznej kluczy i wartości (*KV-cache*).  
Silnik **vLLM** implementuje algorytm **PagedAttention** (wzorowany na wirtualnej pamięci stronnicowanej z systemów operacyjnych):
* Pamięć VRAM alokowana jest w małych, nieciągłych stronach blokowych,
* Zapewnia **3-5x wyższą przepustowość zapytań (throughput)** w porównaniu do standardowych bibliotek HuggingFace,
* Idealny do obsługi zapytań współbieżnych w laboratoriach akademickich.

```bash
# Uruchomienie serwera vLLM jako usługi API
python3 -m vllm.entrypoints.openai.api_server \
  --model Qwen/Qwen2.5-7B-Instruct \
  --port 8000 \
  --gpu-memory-utilization 0.90 \
  --max-model-len 8192
```

---

## 5. Wyniki Badań Doktorskich: Koegzystencja i Preempcja GPU

W ramach badań doktorskich prowadzonych w naszym laboratorium rozwiązaliśmy problem **efektywnego wykorzystania drogich serwerów z GPU**:
* W ciągu dnia, podczas ćwiczeń laboratoryjnych, karta GPU jest przydzielona do maszyn studentów (grafika 3D, CAD, analiza danych).
* W nocy, gdy pracownia stoi pusta, zautomatyzowany skrypt preempcyjny (*GPU Preemption*) automatycznie odłącza GPU od maszyn VDI i przekazuje je do klastra obliczeniowego sztucznej inteligencji (trening modeli, wsadowe przetwarzanie dokumentów, generowanie embeddingów RAG).
* Rano, przed rozpoczęciem zajęć, pamięć VRAM jest atomowo zwalniana, a środowisko laboratoryjne powraca do dyspozycji studentów.

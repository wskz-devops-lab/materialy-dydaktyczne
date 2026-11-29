# Projekt 8. Lokalny Klaster Kubernetes (K3s) i Deklaratywny GitOps z ArgoCD

**DevOps & Virtualization Lab — WSKZ**  
Prowadzący: Przemysław Żarnecki · Wersja: 1.0

---

## 1. Kontekst Inżynieryjny i Cel Projektu

Współczesna inżynieria platformowa (Platform Engineering) opiera się na dwóch fundamentach: **konteneryzacji pod nadzorem orkiestratora Kubernetes** oraz **podejściu GitOps**, w którym stan pożądany klastra jest w 100% zdefiniowany w repozytorium Gita.

Dla studentów pełny Kubernetes (k8s upstream / kubeadm) bywa barierą wejścia ze względu na ogromny narzut zasobowy (etcd, apiserver, kubelet na wielu maszynach). W środowisku laboratoryjnym standardem branżowym jest **K3s** — certyfikowana przez CNCF, lekka dystrybucja Kubernetesa zużywająca poniżej 512 MB RAM, idealna do uruchomienia wewnątrz maszyn wirtualnych KVM lub kontenerów LXC na platformie Proxmox VE.

Celem Projektu 8 jest:
1. Zbudowanie wielowęzłowego klastra **K3s (1x Control Plane + 2x Worker Nodes)** w oparciu o infrastrukturę zwirtualizowaną.
2. Wdrożenie kontrolera dostępu **Ingress-NGINX** oraz menedżera certyfikatów **cert-manager**.
3. Instalacja i konfiguracja silnika **ArgoCD** do automatycznej synchronizacji deklaratywnych manifestów z repozytorium GitHub.
4. Praktyczna demonstracja mechanizmu **Self-Healing** (automatyczna naprawa klastra w razie celowego usunięcia wdrożenia).

---

## 2. Architektura Systemowa

```mermaid
flowchart TD
    subgraph GitRepository ["Repozytorium Git (GitHub: wskz-devops-lab)"]
        Manifests["Manifesty K8s / Helm Charts\n(Deployment, Service, Ingress)"]
    end

    subgraph ProxmoxCluster ["Środowisko KVM / Proxmox VE"]
        subgraph K3sControlPlane ["Węzeł k3s-master (Control Plane)"]
            K3sServer["K3s Server (API, SQLite/etcd)"]
            ArgoCD["ArgoCD Controller & Server"]
        end
        
        subgraph K3sWorkers ["Węzły Obliczeniowe (K3s Workers)"]
            W1["k3s-worker-01\n(Pods, Ingress Controller)"]
            W2["k3s-worker-02\n(Pods, Aplikacje Studenckie)"]
        end
    end

    Manifests -->|Automatyczny Polling / Webhook| ArgoCD
    ArgoCD -->|Reconcile Loop / Stan Pożądany| K3sServer
    K3sServer -->|Orkiestracja Kubelet| W1
    K3sServer -->|Orkiestracja Kubelet| W2
    Klient[Użytkownik Koła] -->|HTTPS Ingress| W1
```

---

## 3. Realizacja Krok po Kroku

### Krok 1 — Wdrożenie Węzła Głównego (K3s Server)
Na maszynie wirtualnej `k3s-master` (Ubuntu 24.04 LTS / Debian 12) uruchamiamy instalator K3s z wyłączonym wbudowanym Traefikiem (na rzecz Ingress-NGINX):
```bash
curl -sfL https://get.k3s.io | INSTALL_K3S_EXEC="--disable traefik --flannel-backend=vxlan" sh -
```

Sprawdzamy token dołączenia dla workerów:
```bash
sudo cat /var/lib/rancher/k3s/server/node-token
```

### Krok 2 — Dołączenie Węzłów Roboczych (K3s Agents)
Na węzłach `k3s-worker-01` i `k3s-worker-02`:
```bash
curl -sfL https://get.k3s.io | K3S_URL=https://<IP_K3S_MASTER>:6443 \
  K3S_TOKEN="<NODE_TOKEN>" sh -
```

Weryfikacja stanu klastra na węźle głównym:
```bash
sudo kubectl get nodes -o wide
```

### Krok 3 — Wdrożenie ArgoCD (GitOps Engine)
Tworzymy dedykowany namespace i wdrażamy oficjalne manifesty ArgoCD:
```bash
sudo kubectl create namespace argocd
sudo kubectl apply -n argocd -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml
```

Pobieramy domyślne hasło administratora ArgoCD:
```bash
sudo kubectl -n argocd get secret argocd-initial-admin-secret -o jsonpath="{.data.password}" | base64 -d && echo
```

### Krok 4 — Deklaracja Aplikacji GitOps (`Application CRD`)
Tworzymy plik `application-demo.yaml`, który instruuje ArgoCD, aby monitorował zmiany w repozytorium koła:

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: demo-student-service
  namespace: argocd
spec:
  project: default
  source:
    repoURL: 'https://github.com/wskz-devops-lab/materialy-dydaktyczne.git'
    targetRevision: HEAD
    path: k8s-manifests/demo-service
  destination:
    server: 'https://kubernetes.default.svc'
    namespace: default
  syncPolicy:
    automated:
      prune: true
      selfHeal: true
```

---

## 4. Efekty Kształcenia i Weryfikacja

Po ukończeniu projektu student potrafi:
* Diagnozować problemy w sieci CNI (Flannel/Calico) oraz routingu Ingress.
* Wdrażać aplikacje bez używania `kubectl apply` na produkcji — cała zmiana przechodzi przez `git commit & push`.
* Wyjaśnić różnicę między modelem *Push-based CI/CD* (np. GitHub Actions z kluczami SSH do serwera) a *Pull-based GitOps* (ArgoCD agent działający wewnątrz klastra bez otwierania portów do sieci publicznej).


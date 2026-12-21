# Projekt 8. Klaster Kubernetes (K3s / k3d) i Deklaratywny GitOps z Ekosystemem Argo

**DevOps & Virtualization Lab — WSKZ**  
Prowadzący: Przemysław Żarnecki · Wersja: 2.0

---

## 1. Kontekst Inżynieryjny i Cel Projektu

Współczesna inżynieria platformowa (*Platform Engineering*) opiera się na dwóch fundamentach: **orkiestracji kontenerów (Kubernetes)** oraz **podejściu GitOps**, w którym cały pożądany stan klastra zapisany jest deklaratywnie w repozytorium Git (*Single Source of Truth*).

W tradycyjnym modelu **Push** serwer CI (np. GitHub Actions, GitLab CI) wykonuje `kubectl apply -f k8s/`, co oznacza konieczność trzymania kluczy administratora (`kubeconfig`) poza klastrem, brak stałej kontroli nad dryfem konfiguracji (*Configuration Drift*) i utrudnione wycofywanie zmian. **GitOps (model Pull)** odwraca tę zależność: kontroler **Argo CD** działa **wewnątrz klastra**, sam pobiera zatwierdzony stan z Gita i ciągle uzgadnia go z rzeczywistością (*Continuous Reconciliation*).

Celem Projektu 8 jest:
1. Zbudowanie 3-węzłowego klastra Kubernetes — do wyboru:
   - **Ścieżka Szybka (na własnym laptopie):** **`k3d`** (pełny K3s uruchomiony w kontenerach Dockera w ~15 sekund, zero śmieci w systemie hosta),
   - **Ścieżka Klastrowa (serwerowa / Proxmox VE):** **K3s bare-metal / KVM** (1× Control Plane + 2× Worker Nodes).
2. Wdrożenie **Argo CD** i opanowanie wzorca **dwóch repozytoriów** (App Repo vs GitOps/Config Repo).
3. Przeprowadzenie 3 eksperymentów GitOps: **skalowanie przez Git**, **sabotaż i Self-Healing**, oraz **natychmiastowy rollback przez `git revert`**.
4. Wdrożenie wielousługowych aplikacji przez Git oraz **Helm** (w tym rejestr OCI) i poznanie pozostałych filarów ekosystemu **CNCF Argo** (*Argo Rollouts*, *Argo Workflows*, *Argo Events*).

---

## 2. Cztery Filary Ekosystemu CNCF Argo

Projekt **Argo** to rodzina czterech wyspecjalizowanych kontrolerów natywnych dla Kubernetesa:

| Narzędzie | Rola w klastrze | Co zastępuje / rozwiązuje? |
| :--- | :--- | :--- |
| **Argo CD** | Deklaratywne wdrażanie aplikacji (GitOps) | Ręczne `kubectl apply` i skrypty deploy w CI |
| **Argo Rollouts** | Progressive Delivery (Canary, Blue-Green, auto-rollback) | Ograniczenia zwykłego `RollingUpdate` w `Deployment` |
| **Argo Workflows** | Silnik potoków zadań (DAG) oparty o Pody | Jenkins / Apache Airflow w klastrze K8s (CI, ETL, ML/GPU) |
| **Argo Events** | Reakcja na zdarzenia (Webhook, S3/MinIO, Kafka, Cron) | Skrypty nasłuchujące i ręczne wyzwalanie zadań |

```mermaid
flowchart TD
    subgraph GitRepository ["Repozytorium GitOps (GitHub / Gitea)"]
        Manifests["Manifesty K8s / Helm Charts / Kustomize\n(Single Source of Truth)"]
    end

    subgraph K8sCluster ["Klaster Kubernetes (k3d na laptopie lub K3s na Proxmox VE)"]
        subgraph ArgoNS ["Namespace: argocd"]
            ArgoServer["argocd-server\n(UI / API / RBAC)"]
            RepoServer["argocd-repo-server\n(Render YAML / Helm)"]
            AppCtrl["argocd-application-controller\n(Pętla Reconcile: Synced vs OutOfSync)"]
        end

        subgraph Workloads ["Węzły Robocze (Workers / Agents)"]
            Traefik["Traefik Ingress Controller\n(HTTP/HTTPS routing)"]
            Apps["Aplikacje: voting-app, Gitea + PostgreSQL, Ghost CMS"]
        end
    end

    Manifests -->|Pull / Polling / Webhook| RepoServer
    RepoServer --> AppCtrl
    AppCtrl -->|Continuous Reconciliation + Self-Heal| Workloads
    Klient[Przeglądarka / Student] -->|Ingress / port-forward| Traefik
    Traefik --> Apps
```

---

## 3. Wybór Środowiska Startowego: `k3d` vs `K3s` vs pełny `kubeadm`

| Kryterium | Pełny K8s (`kubeadm`) | Bare-metal `K3s` | `k3d` (K3s w Dockerze) |
| :--- | :--- | :--- | :--- |
| **Czas uruchomienia** | 20–40 minut | ~30 sekund | **~15 sekund** |
| **Liczba maszyn / VM** | Minimum 2–3 osobne VM | 1–3 hosty Linux | **3 węzły na 1 laptopie** |
| **Zużycie RAM (idle)** | 2–4 GB na każdy węzeł | ~500 MB | **~500–700 MB łącznie** |
| **Wpływ na system hosta** | Modyfikuje `systemd`, `sysctl`, sieć | Zapisuje w `/etc/rancher` | **Zero śmieci** (sprzątanie 1 komendą) |
| **Zgodność API K8s / Argo** | 100% | 100% (certyfikat CNCF) | **100% (dokładnie ten sam K3s)** |

!!! tip "Kompletny tutorial instalacyjny krok po kroku"
    Gotowe komendy instalacji narzędzi dla **CachyOS/Arch**, **Fedory** i **Ubuntu/Debian/WSL2**, szczegółowe wprowadzenie do **Helma** oraz instrukcję przejścia z `port-forward` na **Ingress** znajdziesz w osobnym poradniku: **[Tutorial Argo CD i GitOps krok po kroku (`k3d`)](../przewodnik/gitops-argo-cd-k3d.md)**.

---

## 4. Realizacja Krok po Kroku

### Krok 1 — Utworzenie 3-węzłowego klastra

=== "Wariant A: k3d na laptopie (15 sekund)"
    ```bash
    k3d cluster create argo-lab \
      --agents 2 \
      -p "8080:80@loadbalancer" \
      -p "8443:443@loadbalancer"

    kubectl get nodes -o wide
    ```

=== "Wariant B: K3s na VM (Proxmox VE / KVM)"
    Na węźle `k3s-master`:
    ```bash
    curl -sfL https://get.k3s.io | INSTALL_K3S_EXEC="--flannel-backend=vxlan" sh -
    sudo cat /var/lib/rancher/k3s/server/node-token
    ```
    Na węzłach `k3s-worker-01` i `k3s-worker-02`:
    ```bash
    curl -sfL https://get.k3s.io | K3S_URL=https://<IP_K3S_MASTER>:6443 \
      K3S_TOKEN="<NODE_TOKEN>" sh -
    ```

### Krok 2 — Instalacja Argo CD i pierwsze logowanie
```bash
kubectl create namespace argocd
kubectl apply -n argocd -f \
  https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml

# Oczekiwanie na uruchomienie wszystkich Podów (1/1 Running)
kubectl get pods -n argocd -w

# Pobranie początkowego hasła administratora (użytkownik: admin)
kubectl -n argocd get secret argocd-initial-admin-secret \
  -o jsonpath="{.data.password}" | base64 -d; echo

# Otwarcie panelu webowego pod https://localhost:9443
kubectl port-forward svc/argocd-server -n argocd 9443:443
```

### Krok 3 — Wdrożenie wielousługowej aplikacji (Git + Helm)

Poniżej przykłady rzeczywistych wdrożeń przetestowanych na żywo w Argo CD — **5-mikroserwisowa aplikacja z Gita (`voting-app`)** oraz **własny serwer Git z bazą PostgreSQL (`gitea` przez Helm)**:

```yaml
# voting-app (5 mikroserwisów z repozytorium Git)
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: voting-app
  namespace: argocd
spec:
  project: default
  source:
    repoURL: https://github.com/dockersamples/example-voting-app.git
    targetRevision: HEAD
    path: k8s-specifications
  destination:
    server: https://kubernetes.default.svc
    namespace: voting-app
  syncPolicy:
    automated:
      prune: true       # Usuwa z klastra zasoby skasowane z Gita
      selfHeal: true    # Automatycznie naprawia ręczne zmiany wykonane przez kubectl
    syncOptions:
      - CreateNamespace=true
```

![Widok aplikacji w Argo CD — gitea, podinfo-helm i voting-app](../img/argo-live-3apps.jpg)
*Widok główny panelu Applications w Argo CD z trzema zsynchronizowanymi (`Synced` / `Healthy`) aplikacjami: `gitea` (Helm), `podinfo-helm` (Helm) oraz `voting-app` (Git).*

![Drzewo zasobów Gitea + PostgreSQL w Argo CD](../img/argo-live-gitea-tree.jpg)
*Widok Application Details Tree dla `gitea` — pełna wizualizacja zasobów: trwałe dyski `PVC`, `Secret`, `Service`, `Deployment -> ReplicaSet -> Pod` oraz `StatefulSet` bazy PostgreSQL.*

### Krok 4 — Trzy obowiązkowe eksperymenty GitOps
1. **Skalowanie przez Git:** zmień `replicas: 2` na `4` w swoim Config Repo, wykonaj `git commit && git push` i obserwuj w UI Argo CD przejście `OutOfSync -> Synced` oraz pojawienie się nowych Podów.
2. **Sabotaż i Self-Healing:** wykonaj `kubectl delete deployment <nazwa> -n <namespace>` przy włączonym `selfHeal: true` i pokaż w terminalu (`kubectl get pods -w`), że Argo CD samo odbudowuje usunięty Deployment w kilka sekund.
3. **Błyskawiczny Rollback:** wykonaj `git revert HEAD --no-edit && git push` — klaster wraca do poprzedniej konfiguracji z pełnym śladem audytowym w historii Gita.

---

## 5. Wzorce Produkcyjne (Dla Chętnych i Na Ocenę Celującą)

* **App of Apps oraz ApplicationSet:** jedna nadrzędna aplikacja Argo CD wdrażająca cały stos klastra (Ingress + monitoring + aplikacje) lub generatory (`List`, `Cluster`, `Pull Request Generator` tworzący tymczasowe środowiska per PR).
  ![Wzorzec App of Apps w Argo CD](../img/application-of-applications.png)
* **Sync Waves i Resource Hooks:** kontrola kolejności wdrożeń (`PreSync` na migracje bazy danych, `Sync` na aplikację, `PostSync` na smoke tests).
* **Zarządzanie sekretami w GitOps:** nigdy nie zapisujemy jawnego `kind: Secret` (Base64 to kodowanie, nie szyfrowanie!) w Gicie — stosujemy **Bitnami Sealed Secrets** (`kubeseal`) lub **External Secrets Operator (ESO)**.
* **Argo Rollouts (Canary + Prometheus):** stopniowe przełączanie ruchu (np. 20% → 50% → 100%) z automatycznym wycofaniem przy wzroście błędów HTTP 5xx.
* **Argo Workflows + Argo Events:** potoki DAG uruchamiane jako Pody (np. automatyczne przetwarzanie danych lub zadania AI/ML po zdarzeniu webhook / wrzuceniu pliku do S3/MinIO).

---

## 6. Kryteria Zaliczenia

Po ukończeniu projektu student demonstruje:
1. Działający klaster `k3d` lub `K3s` z zainstalowanym **Argo CD** i własnym repozytorium GitOps.
2. Live demo **3 eksperymentów GitOps** (zmiana w Gicie, sabotaż `kubectl delete` + samonaprawa `selfHeal`, rollback `git revert`).
3. Wdrożenie co najmniej jednej aplikacji wielousługowej lub opartej o **Helm Chart** (np. `voting-app`, `gitea`, `ghost`, `kube-prometheus-stack`) z udostępnieniem przez **Traefik Ingress** (zamiast samego `port-forward`).
4. Wyjaśnienie różnicy między **Push CI/CD** a **Pull GitOps** oraz zasad bezpiecznego trzymania sekretów w Gicie.

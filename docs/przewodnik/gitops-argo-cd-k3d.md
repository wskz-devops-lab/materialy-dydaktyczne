# Tutorial Krok po Kroku: Argo CD, Helm i GitOps na `k3d`

**Koło Naukowe DevOps & Virtualization Lab (WSKZ)**  
*Praktyczny przewodnik warsztatowy: od czystego laptopa (CachyOS / Fedora / Ubuntu / WSL2) do działającego 3-węzłowego klastra K3s w `k3d`, Argo CD, aplikacji Helm/OCI, Ingressa i wzorców produkcyjnych.*

---

## 1. Krok 0 — Porządki w kontenerach (opcjonalnie przed startem)

Jeśli na laptopie masz mało miejsca w `/var/lib/docker`, sprawdź zużycie dysku i usuń stare, nieużywane obrazy:

```bash
docker system df
docker system prune -af --volumes
```

---

## 2. Krok 1 — Instalacja narzędzi (`docker`, `kubectl`, `k3d`, `helm`, `argocd`)

Różnice między dystrybucjami występują wyłącznie w tym jednym kroku. Od Kroku 2 wszystkie komendy są identyczne.

=== "CachyOS / Arch Linux"
    ```bash
    sudo pacman -Syu --needed docker kubectl k3d helm argocd git
    sudo systemctl enable --now docker
    sudo usermod -aG docker $USER && newgrp docker
    ```

=== "Fedora (Workstation / Server)"
    ```bash
    sudo dnf -y install dnf-plugins-core git curl
    sudo dnf config-manager addrepo --from-repofile=https://download.docker.com/linux/fedora/docker-ce.repo
    sudo dnf -y install docker-ce docker-ce-cli containerd.io kubernetes-client helm
    sudo systemctl enable --now docker
    sudo usermod -aG docker $USER && newgrp docker

    curl -s https://raw.githubusercontent.com/k3d-io/k3d/main/install.sh | bash
    curl -sSL -o argocd-linux-amd64 https://github.com/argoproj/argo-cd/releases/latest/download/argocd-linux-amd64
    sudo install -m 555 argocd-linux-amd64 /usr/local/bin/argocd && rm argocd-linux-amd64
    ```

=== "Ubuntu / Debian / Windows WSL2"
    ```bash
    sudo apt-get update && sudo apt-get install -y docker.io git curl apt-transport-https
    sudo systemctl enable --now docker || sudo service docker start
    sudo usermod -aG docker $USER && newgrp docker

    curl -LO "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl"
    sudo install -o root -g root -m 0755 kubectl /usr/local/bin/kubectl && rm kubectl
    curl -s https://raw.githubusercontent.com/k3d-io/k3d/main/install.sh | bash
    curl https://raw.githubusercontent.com/helm/helm/main/scripts/get-helm-3 | bash
    curl -sSL -o argocd-linux-amd64 https://github.com/argoproj/argo-cd/releases/latest/download/argocd-linux-amd64
    sudo install -m 555 argocd-linux-amd64 /usr/local/bin/argocd && rm argocd-linux-amd64
    ```

---

## 3. Krok 2 — Klaster `k3d` w 15 sekund i instalacja Argo CD

```bash
# 1. Utworzenie 3-węzłowego klastra (1 server + 2 agenty) z mapowaniem Ingressa (Traefik)
k3d cluster create argo-lab \
  --agents 2 \
  -p "8080:80@loadbalancer" \
  -p "8443:443@loadbalancer"

kubectl get nodes -o wide

# 2. Instalacja Argo CD
kubectl create namespace argocd
kubectl apply -n argocd -f \
  https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml

kubectl get pods -n argocd -w
```

Po uzyskaniu statusu `1/1 Running` odczytujemy hasło startowe i wystawiamy panel webowy:

```bash
kubectl -n argocd get secret argocd-initial-admin-secret \
  -o jsonpath="{.data.password}" | base64 -d; echo

kubectl port-forward svc/argocd-server -n argocd 9443:443
```

W drugim terminalu logujemy się przez CLI i zmieniamy hasło:
```bash
argocd login localhost:9443 --username admin --insecure
argocd account update-password
```

---

## 4. Krok 3 — Własne repozytorium GitOps i 3 eksperymenty

Dobrą praktyką jest rozdzielenie **App Repo** (kod aplikacji + `Dockerfile` + CI) od **Config / GitOps Repo** (manifesty YAML, `values.yaml`), aby aktualizacja manifestu przez CI nie wywoływała pętli budowania.

1. Utwórz repozytorium GitOps z katalogiem `apps/hello/` zawierającym `deployment.yaml` (`replicas: 2`, obraz `nginxdemos/hello:plain-text`) i `service.yaml` (`ClusterIP`, port `80`).
2. Zastosuj pojedynczy obiekt `kind: Application` (z `prune: true` i `selfHeal: true`).
3. Wykonaj 3 eksperymenty:
   - **Skalowanie przez Git:** zmień `replicas: 2` → `4`, zrób `git commit && git push`, wywołaj `argocd app get hello-web --refresh`.
   - **Sabotaż i Self-Healing:** uruchom `kubectl delete deployment hello-web -n demo` i obserwuj w `kubectl get pods -n demo -w` automatyczną odbudowę.
   - **Rollback:** `git revert HEAD --no-edit && git push` — Argo CD przywróci `replicas: 2`.

---

## 5. Krok 4 — Helm i prawdziwe aplikacje wielousługowe w Argo CD

**Helm** to menedżer pakietów dla Kubernetesa (odpowiednik `apt`/`dnf`/`pacman`). Składa się z:
* **Chart** — paczka szablonów (`Chart.yaml`, `templates/`, domyślne `values.yaml`),
* **Values** — Twoje nadpisania parametrów dla `dev` / `staging` / `prod`,
* **Release** — konkretna instalacja Charta w klastrze.

Podstawowe komendy Helma do lokalnego podglądu przed wrzuceniem do Argo CD:
```bash
helm repo add podinfo https://stefanprodan.github.io/podinfo
helm show values podinfo/podinfo | head -n 30
helm template moj-test podinfo/podinfo --set replicaCount=2
```

### Gotowe wdrożenia produkcyjne do przetestowania w Argo CD

=== "Gitea + PostgreSQL (Helm Chart)"
    ```bash
    cat << 'EOF' | kubectl apply -f -
    apiVersion: argoproj.io/v1alpha1
    kind: Application
    metadata:
      name: gitea
      namespace: argocd
    spec:
      project: default
      source:
        repoURL: https://dl.gitea.com/charts/
        chart: gitea
        targetRevision: 12.7.0
        helm:
          valuesObject:
            postgresql-ha: { enabled: false }
            postgresql: { enabled: true }
            gitea:
              admin: { username: gitea_admin, password: Admin12345! }
      destination:
        server: https://kubernetes.default.svc
        namespace: gitea
      syncPolicy:
        automated: { prune: true, selfHeal: true }
        syncOptions: [ CreateNamespace=true ]
    EOF
    ```

=== "Ghost CMS + MySQL (OCI Helm)"
    ```bash
    cat << 'EOF' | kubectl apply -f -
    apiVersion: argoproj.io/v1alpha1
    kind: Application
    metadata:
      name: ghost
      namespace: argocd
    spec:
      project: default
      source:
        repoURL: registry-1.docker.io/bitnamicharts
        chart: ghost
        targetRevision: 25.0.4
        helm:
          valuesObject:
            global: { security: { allowInsecureImages: true } }
            image: { repository: bitnamilegacy/ghost }
            mysql: { image: { repository: bitnamilegacy/mysql } }
            service: { type: ClusterIP }
            ghostHost: localhost:2368
            ghostUsername: admin
            ghostPassword: GhostAdmin123!
            ghostEmail: admin@example.local
      destination:
        server: https://kubernetes.default.svc
        namespace: ghost
      syncPolicy:
        automated: { prune: true, selfHeal: true }
        syncOptions: [ CreateNamespace=true ]
    EOF
    ```

=== "Voting App (5 mikroserwisów z Gita)"
    ```bash
    cat << 'EOF' | kubectl apply -f -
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
        automated: { prune: true, selfHeal: true }
        syncOptions: [ CreateNamespace=true ]
    EOF
    ```

---

## 6. `port-forward` vs `Ingress` (Traefik w K3s/k3d)

`kubectl port-forward` to wyłącznie tymczasowy tunel debugowy na laptopie. W docelowej konfiguracji K3s/k3d korzysta z wbudowanego **Traefika** (`Ingress Controller`):
* uruchamiasz klaster z mapowaniem portu LoadBalancera (`-p "8080:80@loadbalancer"`),
* dodajesz do repozytorium Git obiekt `kind: Ingress` (np. `host: gitea.localhost`),
* przeglądarka kieruje ruch `http://gitea.localhost:8080` wprost do odpowiedniej usługi bez ręcznego otwierania tuneli.

---

## 7. Sprzątanie po warsztatach

Cały 3-węzłowy klaster usuwasz jedną komendą, zostawiając system operacyjny całkowicie czysty:

```bash
k3d cluster delete argo-lab
```

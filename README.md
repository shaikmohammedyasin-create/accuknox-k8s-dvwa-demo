# AccuKnox Solution Engineer Trainee — Problem Statement 2: Local Kubernetes + DVWA Lab

Complete local Kubernetes lab deploying **DVWA** (`cytopia/docker-dvwa` with a single-pod fallback manifest), showcasing **3 documented attack surfaces** (SQL Injection, Command Injection, Reflected XSS), plus a bonus **KubeArmor** runtime enforcement policy.

> **Safety Notice:** DVWA is intentionally vulnerable. Keep exposure strictly on `127.0.0.1` via `kubectl port-forward`. Never expose this Service via LoadBalancer or public Ingress.

## 1. Prerequisites
- Windows 11 / Linux / macOS with **Docker Desktop** running
- `minikube` (or `kind`) and `kubectl` installed

## 2. Spin Up Local Cluster & Deploy DVWA

```bash
# Start local Kubernetes cluster (using Docker driver)
minikube start --driver=docker

# Apply namespace, ConfigMap/Secret, MariaDB, and cytopia/dvwa manifests
kubectl apply -f k8s/00-namespace.yaml
kubectl apply -f k8s/01-config-and-secret.yaml
kubectl apply -f k8s/02-mariadb.yaml
kubectl apply -f k8s/03-dvwa-cytopia.yaml

# Wait for pods to become Ready
kubectl get pods,svc -n dvwa -w
```

> **Known upstream fallback (`cytopia/docker-dvwa` Issues #32 / #34):**  
> `cytopia/dvwa` was last pushed March 10, 2023, and some users report `setup.php` leaving the database empty on 2-pod MariaDB setups. If login fails after clicking **Create / Reset Database**, swap to the tested single-container fallback:
> ```bash
> kubectl delete -f k8s/03-dvwa-cytopia.yaml -f k8s/02-mariadb.yaml
> kubectl apply -f k8s/fallback-single-pod-dvwa.yaml
> kubectl get pods,svc -n dvwa -w
> ```

## 3. Access DVWA on Localhost

```bash
kubectl port-forward -n dvwa service/dvwa-service 8080:80
```

1. Open `http://127.0.0.1:8080/setup.php` and click **Create / Reset Database**.
2. Log in at `http://127.0.0.1:8080/login.php` with **`admin` / `password`**.
3. Open **DVWA Security** in the left sidebar → set level to **`low`** → click **Submit**.

## 4. Showcase 3 Documented Attack Surfaces (Security Level: `low`)

| # | Attack Surface | Path & Method | Localhost Payload | Expected Evidence | Remediation |
|---|---|---|---|---|---|
| 1 | **SQL Injection** | `/vulnerabilities/sqli/` (`GET`, `id`) | `' OR '1'='1` | Dumps all rows in `users` table (`First name` / `Surname`) instead of 1 record | Parameterized queries (PDO prepared statements) + input typing |
| 2 | **Command Injection** | `/vulnerabilities/exec/` (`POST`, `ip`) | `127.0.0.1; id` | Ping output followed by `uid=33(www-data) gid=33(www-data)...` | Avoid `shell_exec`; strict IPv4 allowlist + argument array |
| 3 | **Reflected XSS** | `/vulnerabilities/xss_r/` (`GET`, `name`) | `<script>alert('XSS')</script>` | Unescaped script executes in browser, popping alert box `XSS` | Context-aware output encoding (`htmlspecialchars`) + CSP |

### Optional CLI Check
After logging in via browser and grabbing your `PHPSESSID` cookie:
```bash
export PHPSESSID="<your-session-cookie>"
bash scripts/verify-attacks.sh
```

## 5. Bonus: Runtime Enforcement with KubeArmor (AccuKnox Tie-In)

`kubearmor/block-nc-and-passwd.yaml` is provided as a least-privilege hardening policy. *(In this lab environment, inline KubeArmor enforcement was skipped because the Docker Desktop WSL2 minikube node kernel `6.18.33.2-microsoft-standard-WSL2` does not expose `/sys/kernel/security/lsm` or `/sys/kernel/security/apparmor` inside the node container. No fake KubeArmor screenshots are included.)*

If KubeArmor is installed on a cluster with BPF-LSM, AppArmor, or SELinux enabled (`karmor install`):
```bash
kubectl annotate ns dvwa kubearmor-visibility="process, file, network" --overwrite
kubectl apply -f kubearmor/block-nc-and-passwd.yaml
```
This policy runs in `Block` mode for pods labeled `app: dvwa` in namespace `dvwa`, blocking `/bin/nc` execution and `/etc/passwd` access at the Linux kernel LSM boundary. *(In production, always test with `action: Audit` first before switching to `Block`.)*

## 6. Demo Screenshots

All screenshots below were captured from a live `minikube v1.39.0` (Kubernetes `v1.37.0`) cluster running the single-pod fallback image (`vulnerables/web-dvwa:latest`) with DVWA security level set to `low`.

### Cluster & Pods
![Cluster & Pods](screenshots/01-cluster-pods.png)
*Live `minikube status`, `kubectl get pods,svc -n dvwa`, and deployed container image (`vulnerables/web-dvwa:latest`).*

### SQL Injection (`' OR '1'='1`)
![SQL Injection Demo](screenshots/02-sqli-demo.png)
*SQL Injection payload `' OR '1'='1` on `/vulnerabilities/sqli/` dumping all 5 rows from the `users` table.*

### Command Injection (`127.0.0.1; id`)
![Command Injection Demo](screenshots/03-cmdi-demo.png)
*Command Injection payload `127.0.0.1; id` on `/vulnerabilities/exec/` returning ping output followed by `uid=33(www-data)`.*

### Reflected XSS (`<script>alert('XSS')</script>`)
![Reflected XSS Demo](screenshots/04-xss-demo.png)
*Reflected XSS payload `<script>alert('XSS')</script>` on `/vulnerabilities/xss_r/` — unescaped script executed in headless Chromium and captured via Playwright's dialog listener banner (`alert` / `"XSS"`).*

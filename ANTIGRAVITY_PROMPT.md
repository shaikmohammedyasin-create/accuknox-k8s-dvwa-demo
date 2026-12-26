# Antigravity Autonomous Execution Prompt — AccuKnox PS-2 (DVWA on Kubernetes)

You are completing **Problem Statement 2** of the **AccuKnox Solution Engineer Trainee** technical assessment using the files already inside this repository folder (`accuknox-k8s-dvwa-demo`).

## Goal
Deploy DVWA on a local `minikube` Kubernetes cluster, demonstrate **3 documented attack surfaces** (SQL Injection, Command Injection, Reflected XSS), capture clean non-empty PNG screenshots, update `README.md`, and push everything to a **public GitHub repository** named `accuknox-k8s-dvwa-demo`.

## Hard Safety & Integrity Rules
- **Never fabricate outputs or screenshots.** Every screenshot must come from the real running cluster and browser/CLI session.
- **Do not delete or modify** `kubearmor/block-nc-and-passwd.yaml` or `DEFENSE_QA.md`.
- If Docker Desktop, `minikube`, Playwright, or GitHub auth (`gh` / `git`) is unavailable or blocked, stop at that exact step and tell me the single command/action I need to perform.

## Step-by-Step Instructions

### 1. Pre-flight Check
- Verify `docker`, `minikube`, `kubectl`, and `git` (plus `gh` if available) are installed and working.
- Confirm Docker daemon is running (`docker info`). If not, pause and ask me to open Docker Desktop.
- Ensure `screenshots/` directory exists.

### 2. Start Cluster & Deploy DVWA
- Start minikube with the Docker driver if not already running:
  ```bash
  minikube start --driver=docker
  ```
- Apply the namespace and **single-pod DVWA fallback** (preferred over `cytopia/dvwa:php-8.1` because the 2023 image has a documented empty-DB `setup.php` issue):
  ```bash
  kubectl apply -f k8s/00-namespace.yaml
  kubectl apply -f k8s/fallback-single-pod-dvwa.yaml
  kubectl wait --for=condition=ready pod -l app=dvwa -n dvwa --timeout=180s
  kubectl get pods,svc -n dvwa
  ```
- Validate YAML syntax across all manifests in `k8s/` and `kubearmor/`.

### 3. Capture Cluster Screenshot
- Save `screenshots/01-cluster-pods.png` showing real output of:
  - `minikube status`
  - `kubectl get pods,svc -n dvwa`
  - (You can render the real terminal stdout cleanly to a PNG via Playwright HTML snapshot or terminal capture — do NOT invent lines.)

### 4. Port-Forward DVWA Locally
- Run in background and keep alive during Step 5:
  ```bash
  kubectl port-forward -n dvwa svc/dvwa 8080:80
  ```
- Verify `http://localhost:8080` responds (HTTP 200 or 302 redirect to `setup.php`/`login.php`).

### 5. Execute & Capture All 3 Attack Surfaces
Using a browser automation tool (Playwright Chromium preferred):
1. Navigate to `http://localhost:8080`.
2. If prompted by `setup.php`, click **Create / Reset Database**.
3. Log in with default credentials: `admin` / `password`.
4. Go to **DVWA Security** -> select **`low`** -> click **Submit**.
5. Capture these 3 screenshots (full viewport, clear output visible):
   - **SQL Injection** -> `http://localhost:8080/vulnerabilities/sqli/`
     - Payload: `' OR '1'='1`
     - Confirm multiple user records appear (e.g., `admin`, `Gordon Brown`, etc.).
     - Save as `screenshots/02-sqli-demo.png`.
   - **Command Injection** -> `http://localhost:8080/vulnerabilities/exec/`
     - Payload: `127.0.0.1; id`
     - Confirm ping output **plus** `uid=...` from `id` command appears.
     - Save as `screenshots/03-cmdi-demo.png`.
   - **Reflected XSS** -> `http://localhost:8080/vulnerabilities/xss_r/`
     - Payload: `<script>alert('XSS')</script>`
     - Capture the alert dialog if supported (or capture the rendered page + intercepted dialog message banner / DOM proof) and clearly note in your final message how XSS was captured so I can double-check it.
     - Save as `screenshots/04-xss-demo.png`.

### 6. Update `README.md`
- Embed all 4 screenshots under a clear **Demo Screenshots** section with crisp 1-line captions:
  - `![Cluster & Pods](screenshots/01-cluster-pods.png)`
  - `![SQL Injection Demo](screenshots/02-sqli-demo.png)`
  - `![Command Injection Demo](screenshots/03-cmdi-demo.png)`
  - `![Reflected XSS Demo](screenshots/04-xss-demo.png)`
- Keep the existing architecture explanation, `cytopia/dvwa` vs single-pod fallback note, remediation table, and `kubearmor/block-nc-and-passwd.yaml` section intact.
- Do **not** include any fake KubeArmor execution screenshots unless you actually install KubeArmor on the node and run it.

### 7. Optional Bonus (Only if Time & Kernel Support Allow)
- Check whether the minikube node supports LSM enforcement (do not fail the task if not).
- If skipped, clearly note in `README.md` that `kubearmor/block-nc-and-passwd.yaml` is provided as a least-privilege hardening policy.

### 8. Push to Public GitHub Repo
- Initialize git if needed (`git init -b main`).
- Add all files including `screenshots/*.png` (make sure `.gitignore` does NOT ignore `screenshots/`).
- Commit with message: `Complete AccuKnox PS-2 DVWA Kubernetes lab with attack demos`.
- Create or push to public GitHub repo: **`accuknox-k8s-dvwa-demo`** (e.g. `gh repo create accuknox-k8s-dvwa-demo --public --source=. --remote=origin --push`).
- Verify every screenshot exists and is non-empty (`ls -lh screenshots/`).

## Final Output Required From You
Return:
1. Public GitHub repository URL.
2. Exact file list & byte sizes in `screenshots/`.
3. Confirmation of which DVWA image was deployed (`vulnerables/web-dvwa:latest` fallback vs `cytopia/dvwa:php-8.1`).
4. Any step that was skipped or needs manual visual verification (especially the XSS alert screenshot).

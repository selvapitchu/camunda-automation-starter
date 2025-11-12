
#  Camunda 8 Local Workflow Demo (Zeebe + Operate + Node Worker)

End-to-end local setup for Camunda 8 using **Docker Desktop** and **Node.js**, including:
- Zeebe Workflow Engine
- Operate & Tasklist UIs
- Local Node.js Worker (`notify-email` example)
- BPMN model deployment and instance trigger

---

##  1. Install Prerequisites (Windows)

### 🐳 Docker Desktop
**Download:** [https://www.docker.com/products/docker-desktop](https://www.docker.com/products/docker-desktop)

1. Install **Docker Desktop for Windows (WSL2)** → keep default options.  
2. Start Docker Desktop → wait until it says **"Docker Engine is running"**.  
3. Go to ⚙ **Settings → Resources → Memory** → allocate **4 GB minimum** → **Apply & Restart**.  
4. Verify in PowerShell:
   ```powershell
   docker --version
````

✅ Example: `Docker version 27.x.x, build ...`

---

### 🟩 Node.js + npm

**Download:** [https://nodejs.org/en/download](https://nodejs.org/en/download)

1. Download **LTS (Recommended)** Windows Installer (.msi).
2. During install → **tick “Add to PATH”** → Finish.
3. Verify installation:

   ```powershell
   node -v
   npm -v
   ```

   ✅ Example:

   ```
   v20.17.0
   10.5.2
   ```

---

## 📦 2. Download Source Code

**Project zip:** [camunda-automation-starter.zip](sandbox:/mnt/data/camunda-automation-starter.zip)

1. Download and extract to:

   ```
   C:\Users\Selva\Documents\GIT\camunda-automation-starter
   ```
2. (Optional) Move outside OneDrive if Docker runs slow.

Directory structure:

```
camunda-automation-starter/
 ├─ bpmn/intake-approval.bpmn
 ├─ dmn/routing.dmn
 ├─ workers/
 ├─ infra/docker-compose.yml
 ├─ docs/
 └─ README.md
```

---

## ⚙️ 3. Start Full Camunda Stack

```powershell
cd C:\Users\Selva\Documents\GIT\camunda-automation-starter\infra
Copy-Item .env.example .env -Force
docker compose pull
docker compose up -d
docker compose ps
```

✅ Expect all 4 containers:

```
infra-elasticsearch-1   Up (healthy)
infra-zeebe-1           Up (healthy)
infra-operate-1         Up (healthy)
infra-tasklist-1        Up (healthy)
```

### Quick health checks:

```powershell
Test-NetConnection -ComputerName localhost -Port 26500   # Zeebe → True
Invoke-WebRequest http://localhost:9600/actuator/health | Select-Object -ExpandProperty Content
Test-NetConnection -ComputerName localhost -Port 8081    # Operate UI → True
```

Then open [http://localhost:8081](http://localhost:8081) → Operate UI.

---

## 🧩 4. Verify BPMN Model

Open `bpmn/intake-approval.bpmn` and confirm header contains:

```xml
xmlns:zeebe="http://camunda.org/schema/zeebe/1.0"
```

and process tag:

```xml
<bpmn:process id="Process_IntakeApproval_v1" isExecutable="true">
```

The service task should look like:

```xml
<zeebe:taskDefinition type="notify-email" />
```

---

## ⚡ 5. Prepare Worker Environment

```powershell
cd C:\Users\Selva\Documents\GIT\camunda-automation-starter\workers
Copy-Item .env.example .env -Force   # ZEEBE_ADDRESS=localhost:26500
npm install
```

> ⚠️ If PowerShell blocks npm scripts:
>
> ```powershell
> Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass
> ```

---

## 🚢 6. Deploy Workflow

```powershell
npm run deploy
```

✅ Output:

```json
{
  "processes": [
    { "bpmnProcessId": "Process_IntakeApproval_v1", "version": 1, ... }
  ]
}
```

---

## 🧑‍💻 7. Start the Worker

```powershell
npm start
```

Expected log:

```
[worker] connecting to localhost:26500 …
```

Keep this terminal open.

---

## ▶️ 8. Start an Instance

Open a **new PowerShell window**:

```powershell
cd C:\Users\Selva\Documents\GIT\camunda-automation-starter\workers
Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass
npm run seed
```

✅ You’ll see:

```
Starting instance for bpmnProcessId: Process_IntakeApproval_v1
Instance started: { processInstanceKey: ... }
```

and in the worker window:

```
[email] to=jane.smith@example.org subj="Welcome to the demo" body="This is a mock notification…"
```

---

## 📊 9. View in Operate

Open [http://localhost:8081](http://localhost:8081)
Your instance will move through **Start → Notify Email → End**.

---

## 🔁 10. Common Issues & Fixes

| Symptom                                   | Cause / Fix                                                                   |
| ----------------------------------------- | ----------------------------------------------------------------------------- |
| ❌ `ECONNREFUSED 127.0.0.1:26500`          | Zeebe not up → redo Step 3; ensure Docker has ≥4 GB memory                    |
| ❌ `zeebe:taskDefinition prefix not bound` | Missing `xmlns:zeebe="http://camunda.org/schema/zeebe/1.0"` in BPMN           |
| ❌ `NOT_FOUND key '0'`                     | In `seed.js`, use your actual `<process id>` (`Process_IntakeApproval_v1`)    |
| ⚠ Operate not loading on 8081             | Increase Docker memory, then `docker compose down -v && docker compose up -d` |
| ⚠ PowerShell blocks npm                   | Run `Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass`              |

---

## 🧭 11. Everyday Short Version

```powershell
# Start stack
cd infra && docker compose up -d

# Deploy + worker
cd ..\workers
Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass
npm run deploy
npm start   # keep open

# New window → seed instance
cd ..\workers
npm run seed

# View UI
# http://localhost:8081
```

---

## 🧱 Tech Stack Summary

| Component          | Purpose                     |
| ------------------ | --------------------------- |
| **Zeebe**          | Workflow engine             |
| **Operate**        | Process monitoring UI       |
| **Tasklist**       | Human tasks (optional demo) |
| **Elasticsearch**  | Workflow state storage      |
| **Node.js Worker** | External task handler       |
| **BPMN**           | Workflow definition         |

---

## 🧰 Folder Overview

```
infra/     → Docker Compose & environment
bpmn/      → BPMN workflow models
dmn/       → Decision tables
workers/   → Node.js Zeebe workers (JS)
docs/      → Documentation
```

---

## 🎯 Result

After following all steps:

* Docker containers healthy ✅
* BPMN deployed ✅
* Worker running ✅
* Instance executed ✅
* View completed workflow in **Operate UI** ✅

---

**Enjoy your working Camunda 8 Local Environment!**
 *Author: Pitchiah “Selva” Natarajan*


It’s useful to pin on the repo homepage while keeping this long one as `docs/SETUP.md`.
```

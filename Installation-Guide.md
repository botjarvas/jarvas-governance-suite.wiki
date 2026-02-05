# 💻 Installation & Quick Start Guide

**Jarvas Wrapper v1.0.0** uses a containerized **Control–Agent architecture**.
This ensures a consistent, secure environment, ready for enterprise-scale execution.

---

## 1️⃣ Prerequisites

Ensure your host machine has the following installed:

- **Docker** and **Docker Compose** (v3.8+)
- **Git**
- **Bash** 4.0+

---

## 2️⃣ Setting Up the Stack

Clone the repository and build the services.
This prepares both the **Control Plane (Brain)** and the **Agent (Worker)**.

```bash
# Clone the repository
git clone https://github.com/botjarvas/jarvas-wrapper.git
cd jarvas-wrapper

# Launch the services in detached mode
docker-compose up --build -d
```

### 🔍 Expected Output

```text
[+] Building 12.4s (Step-by-step build logs...)
[+] Running 2/2
 ⠿ Container jarvas-control  Started
 ⠿ Container jarvas-agent    Started
```

---

## 3️⃣ Verifying the Deployment

### Check Container Status

```bash
docker ps
```

You should see:
- `jarvas-control` exposed on port **5000**
- `jarvas-agent` running and healthy

### Test Control API

```bash
curl http://localhost:5000/health
```

Expected response:

```json
{"status":"healthy","version":"1.0.0"}
```

---

## 4️⃣ Running Your First Skill Audit

The Agent is pre-configured to communicate with the Control service.
You can trigger an audit directly from inside the Agent container.

```bash
docker exec -it jarvas-agent /bin/bash -c "./tools/jarvas_lite_run.sh run --action test_audit"
```

---

## 5️⃣ Persistence & Evidence

All audit results and immutable evidence are stored on the host machine:

```text
./data/runs/
```

This directory is mounted directly from the Agent container.

### View Recent Audit Runs

```bash
ls -la ./data/runs/
```

---

## 🛠️ Configuration

Agent behaviour can be customised via:

- `.env`
- `docker-compose.yml`

### Key Environment Variables

| Variable | Description |
|--------|-------------|
| `CONTROL_URL` | URL of the Control service (change if remote) |
| `RUNS_DIR` | Path where immutable audit evidence is stored |

---

## 📌 Executive Summary

- Fully containerized Control–Agent architecture.
- Deterministic, reproducible setup via Docker Compose.
- Simple health checks for operational validation.
- Immutable audit evidence persisted on the host.
- Ready for local use or CI/CD integration.

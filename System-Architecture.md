# 🏗️ System Architecture — Control & Agent Model

The **Jarvas Wrapper** operates on a **decoupled Control Plane / Data Plane architecture**.
This design enables **centralised governance** while allowing **distributed agents** to execute audits close to the target environments.

---

## 🧱 Core Components

As defined in `docker-compose.yml`, the platform runs two primary services.

---

### 1️⃣ Control Service (Port 5000)

The **Control Service** is the *brain* of the platform.

**Responsibilities**
- Central orchestration
- Configuration management
- Receiving and processing audit reports
- API exposure for UI, automation, and integrations

**Implementation**
- **Source:** `./control`
- **Role:** Control Plane
- **Interface:** HTTP / REST API

---

### 2️⃣ Agent Service

The **Agent Service** is the *worker* component.

It continuously listens for instructions, executes skills locally, and reports results back to the Control service.

**Responsibilities**
- Local execution of skills
- Evidence collection
- Secure reporting to Control Plane

**Implementation**
- **Context:** `./tools/Dockerfile.agent`
- **Role:** Data Plane
- **Communication:** Uses `CONTROL_URL`
- **Persistence:** Shared `/data` volume

---

## 🛰️ Architecture Workflow (ASCII)

```text
        [ USER / API / UI ]
                 |
         ________V________
        |                 |
        |  CONTROL PLANE  |  <--- Port 5000
        |_________________|
                 ^
                 |  (HTTP / REST)
         ________V________
        |                 |
        |  AGENT SERVICE  |  <--- Executes Skills
        |_________________|
         /       |           [/config]  [/runs]  [/skills]
```

---

## 🚀 Deployment

To launch the full stack, ensure environment variables are configured and run:

```bash
docker-compose up --build -d
```

---

## 🌍 Environment Variables

The Agent relies on the following key variables:

| Variable | Purpose |
|--------|--------|
| `CONFIG_DIR` | Path to security, policy, and redaction rules |
| `RUNS_DIR` | Destination for immutable audit evidence |
| `CONTROL_URL` | Endpoint where the Agent reports findings |

---

## 📦 Volume Strategy

Mapped volumes ensure persistence even when containers are recreated.

| Host Path | Container Path | Description |
|---------|----------------|-------------|
| `./data` | `/data` | Shared storage for configs and audit runs |
| `./control` | `/app` | Live code and configuration for Control service |

---

## 🔒 Scalability & Topology

This architecture supports **horizontal scaling**:

- Single Control instance
- Multiple Agents across different hosts or networks
- All Agents report to the same Control Plane

This enables:
- Centralised governance
- Distributed execution
- Clear separation of trust boundaries

---

## 📌 Executive Summary

- Decoupled Control Plane and Data Plane
- Centralised orchestration with distributed execution
- Immutable evidence via shared volumes
- Horizontally scalable Agent model
- Designed for enterprise and multi-environment deployments

# 🏗️ System Architecture: Control & Agent Model

The Jarvas Wrapper operates on a decoupled **Control-Plane** and **Data-Plane** architecture. This ensures centralized governance while allowing agents to execute audits across distributed environments.

## 🧱 The Core Components

As defined in our `docker-compose.yml`, the suite runs two primary services:

### 1. Control Service (`port 5000`)
The "Brain" of the operation. It manages configurations, receives reports from agents, and provides the API interface for the suite.
* **Source:** `./control`
* **Purpose:** Orchestration, API management, and centralized log collection.

### 2. Agent Service
The "Worker". This container stays listening for instructions, executes the skills locally, and communicates results back to the Control service.
* **Context:** `./tools/Dockerfile.agent`
* **Communication:** Connected via `CONTROL_URL` to the control plane.
* **Persistence:** Uses a shared `/data` volume for configurations and audit runs.

---

## 🛰️ Architecture Workflow (ASCII)

```text
       [ USER / API / UI ]
                |
        ________V________
       |                 |
       |  CONTROL PLANE  | <--- Port 5000
       |_________________|
                ^
                | (HTTP / REST)
        ________V________
       |                 |
       |  AGENT SERVICE  | <--- Executes Skills
       |_________________|
       /        |        \
  [/config]  [/runs]  [/skills]
🚀 Deployment Guide
To launch the full stack, ensure you have your environment variables set and run:

Bash
docker-compose up --build -d
Environment Variables
The Agent relies on these key variables to maintain the link:

CONFIG_DIR: Path for security and redaction rules.

RUNS_DIR: Destination for immutable audit evidence.

CONTROL_URL: The endpoint where the Agent reports findings.

Volume Strategy
We use mapped volumes to ensure data persistence even if containers are recreated:

./data:/data -> Shared storage for the Agent.

./control:/app -> Live code/config for the Control service.

🔒 Scalability
This architecture allows you to run one Control instance and multiple Agents across different servers, all reporting to the same central governance dashboard.
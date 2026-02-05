# 💻 Installation & Quick Start Guide

Jarvas Wrapper v1.0.0 uses a containerized **Control-Agent** architecture. This ensures that the environment is consistent, secure, and ready for enterprise scale.

## 1. Prerequisites
Ensure your host machine has:
* **Docker** & **Docker Compose** (v3.8+)
* **Git**
* **Bash 4.0+**

## 2. Setting Up the Stack
Clone the repository and build the services. This will prepare both the **Control Plane** (Brain) and the **Agent** (Worker).

```bash
# Clone the repository
git clone [https://github.com/botjarvas/jarvas-wrapper.git](https://github.com/botjarvas/jarvas-wrapper.git)
cd jarvas-wrapper

# Launch the services in detached mode
docker-compose up --build -d
🔍 Expected Output:
Plaintext
[+] Building 12.4s (Step-by-step build logs...)
[+] Running 2/2
 ⠿ Container jarvas-control  Started
 ⠿ Container jarvas-agent    Started
3. Verifying the Deployment
Check if the services are healthy and communicating:

Check Container Status:

Bash
docker ps
You should see jarvas-control on port 5000 and jarvas-agent running.

Test Control API:

Bash
curl http://localhost:5000/health
Expected: {"status": "healthy", "version": "1.0.0"}

4. Running Your First Skills Audit
The Agent is pre-configured to communicate with the Control service. You can trigger an audit via the Agent's internal tools:

Bash
# Execute a test skill inside the agent container
docker exec -it jarvas-agent /bin/bash -c "./tools/jarvas_lite_run.sh run --action test_audit"
5. Persistence & Evidence
All audit results and evidence are stored in the ./data/runs directory on your host machine, mapped directly from the Agent container.

Bash
# View recent audit logs
ls -la ./data/runs/
🛠️ Configuration
To modify how the Agent behaves, edit the .env file or the environment section in docker-compose.yml:

CONTROL_URL: Change this if your Control service is on a different IP.

RUNS_DIR: Change where the immutable evidence is stored.
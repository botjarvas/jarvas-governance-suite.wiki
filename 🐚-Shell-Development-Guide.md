This page defines the **technical baseline** for developing *Skills* compatible with the **Jarvas Wrapper**.
It serves as the reference skeleton to ensure correct integration with the Audit Engine.

> Note: Approximately **96%** of the Jarvas Wrapper is implemented in **Shell**, so adhering to these standards is essential.

---

## 📐 Skill Structure

Every script located in the `/skills` directory must follow the standard template below:

```bash
#!/bin/bash
# Description: Brief explanation of what this skill audits.
# Pillar: (e.g., Cyber Security, FinOps, Compliance)

set -e  # Exit on error
set -u  # Error on unset variables

# 1. Audit Logic
echo "[INFO] Starting audit..."
RESULT=$(command_to_test)

# 2. Evidence Collection
# Jarvas runner captures STDOUT, but findings must be structured here.
if [ "$RESULT" == "EXPECTED_VALUE" ]; then
    echo "[SUCCESS] Compliance check passed."
    exit 0
else
    echo "[VIOLATION] Security risk detected: $RESULT"
    exit 2  # Exit code 2 signals a compliance risk
fi
```

---

## ✅ Best Practices

### 🔒 Non-Destructive
Skills must **only read and audit**.
Never change system state unless the skill is explicitly designed for *auto-remediation*.

### 🔐 Secret Masking
Never `echo` passwords, tokens, or secrets.
Use:
- `sed` for masking
- or the Jarvas internal redaction engine

### 🚦 Exit Codes Matter
Exit codes are a functional contract with Jarvas:

| Code | Meaning |
|----:|---------|
| `0` | Audit passed |
| `2` | Compliance violation detected |
| `1` | Technical script error |

### 📦 Structured Output (Optional)
Whenever possible:
- Generate additional output in a temporary JSON file
- Enables parsing by the control service
- Feeds the AI Engine for enriched reports

---

## 🛠️ Testing Your Skill

Always test locally before integrating into an Agent:

```bash
./tools/jarvas_lite_run.sh run   --action dev_test   --command "skills/my_new_skill.sh"
```

---

## 📌 Executive Summary

- Shell is the core language of Jarvas.
- Predictable structure ensures automatic integration.
- Exit codes are the contract with the Audit Engine.
- Well-structured STDOUT improves reporting and AI interpretation.

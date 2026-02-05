# ✅ Skill Authoring Checklist — Jarvas

This checklist defines the **minimum technical and governance requirements** for authoring a Skill compatible with the **Jarvas Wrapper**.
It should be used during **development, code review, and approval** phases.

---

## 1️⃣ General Requirements

- [ ] Skill is implemented in **Shell (bash)**.
- [ ] Script is executable (`chmod +x`).
- [ ] Script is located under the `/skills` directory.
- [ ] Filename is descriptive and uses `snake_case`.
- [ ] Skill purpose is **audit-only** (read-only), unless explicitly marked as auto-remediation.

---

## 2️⃣ Header & Metadata

- [ ] Script starts with a valid shebang:
  ```bash
  #!/bin/bash
  ```
- [ ] `Description` header is present and clear.
- [ ] `Pillar` is defined (e.g. Cyber Security, FinOps, Compliance).
- [ ] No hard-coded environment-specific values.

Example:
```bash
# Description: Checks for exposed SSH configuration
# Pillar: Cyber Security
```

---

## 3️⃣ Safety & Reliability

- [ ] `set -e` is enabled (exit on error).
- [ ] `set -u` is enabled (unset variables fail).
- [ ] All external commands are validated or guarded.
- [ ] Script fails safely on unexpected conditions.

---

## 4️⃣ Audit Logic

- [ ] Audit logic is deterministic and idempotent.
- [ ] Checks are explicit and easy to interpret.
- [ ] Results are captured in variables (no inline magic).
- [ ] No system state is modified.

---

## 5️⃣ Output & Evidence

- [ ] STDOUT messages are structured and meaningful.
- [ ] Uses standard prefixes:
  - `[INFO]`
  - `[SUCCESS]`
  - `[VIOLATION]`
- [ ] Evidence is human-readable.
- [ ] Optional: Evidence is also written to a temporary JSON file.

---

## 6️⃣ Exit Codes (Critical)

- [ ] `exit 0` → Audit passed.
- [ ] `exit 2` → Compliance violation detected.
- [ ] `exit 1` → Technical or execution error.
- [ ] Exit codes are consistent across all branches.

---

## 7️⃣ Secrets & Sensitive Data

- [ ] No passwords, tokens, or secrets are echoed.
- [ ] Output is scrubbed using `sed` or equivalent.
- [ ] Compatible with Jarvas redaction engine.

---

## 8️⃣ Performance & Scope

- [ ] Skill executes within reasonable time.
- [ ] No infinite loops or uncontrolled recursion.
- [ ] Resource usage is minimal.
- [ ] Scope is clearly limited to the audit objective.

---

## 9️⃣ Local Testing

- [ ] Skill was tested locally before commit.
- [ ] Test executed via Jarvas wrapper:
  ```bash
  ./tools/jarvas_lite_run.sh run     --action dev_test     --command "skills/my_skill.sh"
  ```
- [ ] Exit code validated.
- [ ] Output reviewed manually.

---

## 🔟 Governance & Review

- [ ] Skill reviewed by a second party.
- [ ] Checklist fully completed.
- [ ] Skill approved for inclusion in repository.
- [ ] Documentation updated if required.

---

## 📌 Final Gate

> A Skill **must not** be merged or deployed unless **all mandatory checklist items are satisfied**.

This checklist acts as a **contract** between Skill authors, reviewers, and the Jarvas Audit Engine.

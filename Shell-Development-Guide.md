# 🐚 Shell Development Guide

Esta página define o **guia técnico base** para desenvolvimento de *Skills* compatíveis com o **Jarvas Wrapper**.
Funciona como o esqueleto de referência para garantir integração correta com o Audit Engine.

> Nota: Cerca de **96%** do Jarvas Wrapper é implementado em **Shell**, pelo que o cumprimento destas regras é essencial.

---

## 📐 Estrutura de uma Skill

Cada script localizado no diretório `/skills` deve seguir o template padrão abaixo:

```bash
#!/bin/bash
# Description: Breve explicação do que esta skill audita.
# Pillar: (ex: Cyber Security, FinOps, Compliance)

set -e  # Termina em erro
set -u  # Erro em variáveis não definidas

# 1. Lógica de Auditoria
echo "[INFO] Starting audit..."
RESULT=$(command_to_test)

# 2. Recolha de Evidências
# O runner Jarvas captura STDOUT, mas as conclusões devem ser estruturadas aqui.
if [ "$RESULT" == "EXPECTED_VALUE" ]; then
    echo "[SUCCESS] Compliance check passed."
    exit 0
else
    echo "[VIOLATION] Security risk detected: $RESULT"
    exit 2  # Exit code 2 indica risco de compliance
fi
```

---

## ✅ Boas Práticas

### 🔒 Não Destrutivo
As *skills* devem **apenas ler e auditar**.
Nunca alterar o estado do sistema, exceto se a skill for explicitamente de *auto-remediation*.

### 🔐 Mascaramento de Segredos
Nunca fazer `echo` de passwords, tokens ou segredos.
Utilizar:
- `sed` para mascaramento
- ou o motor interno de *redaction* do Jarvas

### 🚦 Exit Codes Importam
Os códigos de saída são interpretados diretamente pelo Jarvas:

| Código | Significado |
|------:|-------------|
| `0`   | Auditoria passou |
| `2`   | Violação de compliance |
| `1`   | Erro técnico no script |

### 📦 Output Estruturado (Opcional)
Sempre que possível:
- Gerar output adicional num ficheiro JSON temporário
- Permite parsing pelo serviço de controlo
- Alimenta o AI Engine para relatórios enriquecidos

---

## 🛠️ Testar a Skill

Antes de integrar no Agent, testa sempre localmente:

```bash
./tools/jarvas_lite_run.sh run   --action dev_test   --command "skills/my_new_skill.sh"
```

---

## 📌 Resumo Executivo

- Shell é a linguagem base do Jarvas.
- Estrutura previsível garante integração automática.
- Exit codes são contrato funcional com o Audit Engine.
- STDOUT bem estruturado melhora relatórios e IA.

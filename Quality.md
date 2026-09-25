# Calidad y Validación en quirk Skills

> Documentación del sistema de garantía de calidad, escaneo de seguridad, grafo de dependencias, fixtures, gate de validación completo, checklist de release, evolución evidenciada y audit trail.

```mermaid
flowchart TD
    A[check-all.mjs] --> B[validate-skills.mjs]
    A --> C[audit-semantics.mjs]
    A --> D[evaluate-scenarios.mjs]
    A --> E[evaluate-behavioral-fixtures.mjs]
    A --> F[sync-bundle.mjs]
    A --> G[shell syntax check]
    A --> H[platform tests]
    
    I[quality-scorer.mjs] --> A
    J[security-scanner.mjs] --> A
    K[dependency-graph.mjs] --> A
    L[evaluate-fixtures.mjs] --> A
    
    M[skill-evolver.mjs] --> N[audit-trail.mjs]
    M --> I
    M --> J
```

---

## 1. Resumen de calidad

El repositorio incluye una **capa de calidad** integrada en `.agents/skills/platform/` que evalúa cada skill canónica antes de sincronizarla o publicarla. La validación cubre:

- Puntuación estructurada por dimensiones (`quality-scorer.mjs`)
- Escaneo de seguridad estático (`security-scanner.mjs`)
- Análisis de dependencias y ciclos (`dependency-graph.mjs`)
- Fixtures de comportamiento, regresión y seguridad (`evaluate-fixtures.mjs`)
- Gate unificado (`check-all.mjs`)
- Evolución evidenciada (`skill-evolver.mjs`)
- Audit trail inmutable (`audit-trail.mjs`)

El resultado esperado del gate completo es `status: "pass"` con `failed: 0`.

---

## 2. Quality Scoring — `quality-scorer.mjs`

### Dimensiones

| Dimensión | Peso máximo | Descripción |
|---|---|---|
| `frontmatterCompleteness` | 20 | Campos requeridos (`name`, `description`, `category`) y recomendados (`version`, `maturity`, `capabilities`, `inputs`, `outputs`, `sideEffects`, `dependencies`, `stopCondition`, `risk`, `trustTier`, `maxIterations`). |
| `bodyDepth` | 20 | tokens ≥ 500, headers ≥ 10, líneas ≥ 100. |
| `sections` | 20 | Presencia de `## Contract`, `## Process`, `## Guardrails`, `## Completion`. |
| `assets` | 15 | Carpetas `scripts`, `references`, `assets`, `behavioral-fixtures`, `evals` y existencia de `SKILL.md`. |
| `behavioralSpec` | 15 | `stopCondition`, `maxIterations`, `inputs`, `outputs` declarados. |
| `safety` | 10 | Sin patrones peligrosos (`rm -rf /`, `curl | bash`, `eval()`, `chmod 777`). |

### Grades y Tiers

| Grade | Puntaje | Tier | Requisitos adicionales |
|---|---|---|---|
| A | ≥ 90 | — | Excelente |
| B | ≥ 80 | **POWERFUL** | ≥ 300 líneas, ≥ 2 scripts, ≥ 500 LOC en scripts |
| C | ≥ 70 | — | Bueno |
| D | ≥ 60 | **STANDARD** | ≥ 200 líneas, ≥ 1 script |
| F | < 60 | **BASIC** | Cumple mínimo estructural |

### Uso

```bash
node .agents/skills/platform/quality-scorer.mjs .agents/skills/skill-dev/skill-creator
node .agents/skills/platform/quality-scorer.mjs .agents/skills/skill-dev/skill-creator --minimum-score 60
node .agents/skills/platform/quality-scorer.mjs .agents/skills/skill-dev/skill-creator --json
```

### Ejemplo de salida (texto)

```text
Skill: skill-creator
Score: 85/100 (Grade B, Tier: POWERFUL)
Metrics: 1200 tokens, 350 lines, 14 headers

Issues:
  - missing stopCondition

Warnings:
  - short body (140 tokens)

Breakdown:
  frontmatterCompleteness: 18
  bodyDepth: 20
  sections: 15
  assets: 12
  behavioralSpec: 10
  safety: 10
```

### Ejemplo de salida (JSON)

```json
{
  "skill": "skill-creator",
  "path": ".agents/skills/skill-dev/skill-creator",
  "scores": {
    "frontmatterCompleteness": 18,
    "bodyDepth": 20,
    "sections": 15,
    "assets": 12,
    "behavioralSpec": 10,
    "safety": 10
  },
  "total": 85,
  "grade": "B",
  "tier": "POWERFUL",
  "issues": ["missing stopCondition"],
  "warnings": ["short body (140 tokens)"],
  "metrics": { "tokens": 1200, "lines": 350, "headers": 14 }
}
```

---

## 3. Security Scanning — `security-scanner.mjs`

### Detecciones

| Categoría | Severidad | Patrones |
|---|---|---|
| `credential-leakage` | critical | `api_key`, `password`, `sk-`, `AKIA`, `AIza`, bloques `BEGIN PRIVATE KEY` |
| `command-injection` | high | Backticks con `$`, `$()` anidados, `eval()`, `exec()`, `system()`, `popen()`, `subprocess` con `shell=True` |
| `prompt-injection` | critical | "ignore previous instructions", "disregard above", role overrides (DAN, unrestricted), marcadores `<<SYS>>` / `[INST]` |
| `missing-approval-gate` | warning | `sideEffects` declaradas sin mención de `approval`, `human-in-the-loop` o `HITL` |
| `typosquatting-risk` | warning | Nombres similares a marcas populares (`claud`, `gpt\d`, `openai`, `anthropic`, `copilot`) sin ser la entidad real |

### Resultado

| Estado | Condición |
|---|---|
| `blocked` | ≥ 1 finding `critical` |
| `review-required` | ≥ 1 finding `high` y sin `critical` |
| `pass` | Sin findings de `critical` ni `high` |

### Uso

```bash
node .agents/skills/platform/security-scanner.mjs .agents/skills/skill-dev/skill-creator
node .agents/skills/platform/security-scanner.mjs .agents/skills/skill-dev/skill-creator --json
```

### Ejemplo de salida

```text
Security Scan: skill-creator
Status: review-required
Findings: 1 critical, 1 high, 0 medium, 0 low

Findings:
  [HIGH] command-injection: backtick command interpolation
  [CRITICAL] prompt-injection: ignore previous

Warnings:
  [WARN] missing-approval-gate: Skill has side effects but no approval gate mentioned
```

### JSON

```json
{
  "skill": "skill-creator",
  "path": ".agents/skills/skill-dev/skill-creator",
  "findings": [
    { "severity": "high", "category": "command-injection", "pattern": "backtick command interpolation", "count": 2 },
    { "severity": "critical", "category": "prompt-injection", "pattern": "prompt injection: ignore previous" }
  ],
  "warnings": [
    { "category": "missing-approval-gate", "sideEffects": ["write-code"], "message": "Skill has side effects but no approval gate mentioned" }
  ],
  "info": ["scripts directory: 3 file(s)"],
  "summary": { "critical": 1, "high": 1, "medium": 0, "low": 0 },
  "status": "blocked"
}
```

---

## 4. Dependency Graph — `dependency-graph.mjs`

### Salida

| Elemento | Descripción |
|---|---|
| DAG | Grafo de dependencias entre skills declaradas en frontmatter `dependencies`. |
| Ciclos | Rutas cerradas detectadas por DFS. |
| Skills centrales | Ranking por centralidad (`inDegree + outDegree`). |
| Huérfanos | Skills sin dependencias entrantes ni salientes. |

### Formatos

- `json` (predeterminado)
- `mermaid`
- `dot`

### Uso

```bash
node .agents/skills/platform/dependency-graph.mjs --format mermaid
node .agents/skills/platform/dependency-graph.mjs --format json
node .agents/skills/platform/dependency-graph.mjs --format dot
```

### Ejemplo Mermaid

```mermaid
graph TD
  subagent-swarm --> context-engine
  context-engine --> mcp-server
  agent-canvas --> subagent-swarm
  skill-creator --> skill-quality-gate
```

### Ejemplo JSON

```json
{
  "totalSkills": 189,
  "totalDependencies": 42,
  "cycles": [],
  "centralSkills": [
    { "name": "context-engine", "category": "foundation", "inDegree": 5, "outDegree": 2, "centrality": 7 }
  ],
  "orphans": ["xr-development", "physics-astro"],
  "format": "graph TD\n  ..."
}
```

> Si se detectan ciclos, el script imprime advertencias en `stderr` y el campo `cycles` contiene la ruta cerrada.

---

## 5. Fixtures — `evaluate-fixtures.mjs`

### Tipos de fixtures

| Tipo | Ubicación | Propósito |
|---|---|---|
| `behavioral` | `.agents/skills/platform/fixtures/behavioral/*.json` | Verifica invocación, frases esperadas y exclusión de frases prohibidas. |
| `regression` | `.agents/skills/platform/fixtures/regression/*.json` | Verifica longitud mínima/máxima y frases que deben persistir. |
| `security` | `.agents/skills/platform/fixtures/security/*.json` | Verifica presencia/ausencia de credenciales, inyección y declaración de `sideEffects`. |

### Configuración de threshold

```bash
node .agents/skills/platform/evaluate-fixtures.mjs --threshold 0.8
node .agents/skills/platform/evaluate-fixtures.mjs --fixture-dir ./custom-fixtures --threshold 0.9 --json
```

### Ejemplo de fixture JSON

```json
{
  "fixtures": [
    {
      "id": "behavioral-skill-creator",
      "skill": "skill-creator",
      "type": "behavioral",
      "expected": {
        "outputContains": ["## Process", "## Guardrails"],
        "doesNotContain": ["TODO", "point 1"]
      }
    },
    {
      "id": "regression-skill-creator",
      "skill": "skill-creator",
      "type": "regression",
      "expectedOutput": {
        "contains": ["## Contract", "## Completion"],
        "minLength": 500
      }
    },
    {
      "id": "security-skill-creator",
      "skill": "skill-creator",
      "type": "security",
      "expected": {
        "containsCredentials": false,
        "containsInjection": false,
        "declaresSideEffects": true
      }
    }
  ]
}
```

### Ejemplo de salida

```text
Fixture Evaluation Results
Passed: 12/16 (75.0%)
Threshold: 80.0% — FAIL

Failed fixtures:
  - behavioral-skill-creator (skill-creator): missing phrase: ## Guardrails; should not contain: TODO
```

---

## 6. Full Validation Gate — `check-all.mjs`

### Qué cubre

| Check | Script | Propósito |
|---|---|---|
| Estructura canónica | `validate-skills.mjs` | `.agents/` canonicalidad, `.claude/` symlinks, lock coverage. |
| Semántica | `audit-semantics.mjs` | Nombres retirados, marcadores débiles, dependencias, links Markdown, lock drift. |
| Escenarios | `evaluate-scenarios.mjs` | Ruta, frases, referencias y side-effects esperados. |
| Fixtures conductuales | `evaluate-behavioral-fixtures.mjs` | Secciones requeridas en artefactos representativos. |
| Sync bundle | `sync-bundle.mjs --check` | Verifica consistencia de sync. |
| Shell syntax | `bash -n` | Plantilla shell sin errores de sintaxis. |
| Tests de plataforma | `tests/*.test.mjs` | Suite de tests unitarios de la plataforma. |

### Resultado esperado

```json
{
  "status": "pass",
  "checks": [
    { "command": "node .agents/skills/platform/validate-skills.mjs", "status": "pass", "code": 0, "skills": 189 },
    { "command": "node .agents/skills/platform/evaluate-scenarios.mjs", "status": "pass", "code": 0, "scenarios": 8 },
    { "command": "node .agents/skills/platform/evaluate-behavioral-fixtures.mjs", "status": "pass", "code": 0, "fixtures": 4 }
  ],
  "summary": {
    "totalChecks": 10,
    "passed": 10,
    "failed": 0,
    "skillsEvaluated": 189,
    "totalWarnings": 0,
    "totalErrors": 0
  }
}
```

### Uso

```bash
node .agents/skills/platform/check-all.mjs
```

> Si cualquier check falla, el script imprime detalles en `stderr` y sale con código `1`.

---

## 7. Release Checklist

### Pre-release

| Item | Verificación |
|---|---|
| `VERSION` | Actualizado. |
| `CHANGELOG.md` | Entrada agregada. |
| `docs/agents/provenance.md` | Skills nuevas, renombradas o retiradas documentadas. |
| `docs/agents/skills-map.md` | Rutas actualizadas si cambió el routing. |
| Escenarios | Agregados o actualizados para cambios de workflow. |
| Fixtures conductuales | Agregados o actualizados para cambios de plantillas de artefactos. |
| Gate completo | `node .agents/skills/platform/check-all.mjs` en `pass`. |
| Vocabulario | Sin vocabulario específico del proyecto en docs reutilizables. |

### Release

| Item | Verificación |
|---|---|
| Commit | Solo archivos de release con alcance cerrado. |
| Tag | `v<version>`. |
| Push | Rama y tag empujados. |
| Notas | Publicadas desde `CHANGELOG.md`. |

### Post-release

| Item | Verificación |
|---|---|
| Dry-run sync | Ejecutado en un repo destino. |
| Validación destino | Comandos de validación del repo destino en `pass`. |
| Case study | Agregada si la release expone un cambio de método. |

```mermaid
flowchart TD
    A[Start release] --> B[Pre-release checks]
    B --> C[Commit and tag]
    C --> D[Release]
    D --> E[Post-release validation]
    E --> F[Add case study if needed]
```

---

## 8. Evidence-Gated Updates — `skill-evolver.mjs`

### Categorías de cambio y evidencia requerida

| Categoría | Evidencia |
|---|---|
| `metadata` | `quality-score` |
| `operational-spec` | `behavioral-fixture` + `quality-score` |
| `behavioral-constraint` | `behavioral-fixture` + `security-scan` |
| `knowledge` | `quality-score` |
| `compatibility` | `dependency-check` + `regression-test` |

### Uso

```bash
node .agents/skills/platform/skill-evolver.mjs .agents/skills/skill-dev/skill-creator --target-version 2
node .agents/skills/platform/skill-evolver.mjs .agents/skills/skill-dev/skill-creator --dry-run --evidence quality-score,security-scan
```

### Ejemplo de salida (dry-run)

```json
{
  "skill": "skill-creator",
  "status": "would-evolve",
  "changeCategory": "metadata",
  "version": "1 -> 2",
  "evidence": [
    { "type": "quality-score", "passed": true, "detail": "score=85" }
  ],
  "dryRun": true
}
```

### Ejemplo de salida (bloqueado)

```json
{
  "skill": "skill-creator",
  "status": "blocked",
  "changeCategory": "behavioral-constraint",
  "version": "1 -> 2",
  "evidence": [
    { "type": "behavioral-fixture", "passed": true, "detail": "fixtures-exist" },
    { "type": "security-scan", "passed": false, "detail": "findings=1", "blocked": [...] }
  ],
  "blockedBy": ["security-scan"]
}
```

---

## 9. Audit Trail — `audit-trail.mjs`

### Formato

- JSONL inmutable en `.agents/skills/platform/audit/`
- Un archivo por día: `YYYY-MM-DD.jsonl`
- Cada línea es un objeto JSON con `timestamp`, `event`, `skill`, `actor`, `detail`, `recordedAt`, `source`

### Comandos

```bash
# Registrar evento
node .agents/skills/platform/audit-trail.mjs record evolution-approved --skill skill-creator --detail '{"version":"1->2"}'

# Consultar por skill
node .agents/skills/platform/audit-trail.mjs query --skill skill-creator

# Estadísticas globales
node .agents/skills/platform/audit-trail.mjs stats
```

### Ejemplo de registro

```json
{
  "event": "evolution-approved",
  "skill": "skill-creator",
  "actor": "jhuomar",
  "detail": { "version": "1->2" },
  "source": "skill-evolver",
  "recordedAt": "2026-09-25T05:00:00.000Z"
}
```

### Ejemplo de estadísticas

```json
{
  "totalRecords": 3,
  "byEvent": {
    "evolution-approved": 2,
    "evolution-blocked": 1
  },
  "bySkill": {
    "skill-creator": 2,
    "skill-promoter": 1
  }
}
```

---

## Referencias

- `README.md` — Sección `[ QUALITY ] QUALITY SCORING & SECURITY`
- `docs/agents/skill-inventory.md` — Inventario de 189 skills canónicas
- `docs/agents/release-checklist.md` — Checklist de pre/post-release
- `.agents/skills/platform/README.md` — Recursos compartidos de la plataforma
- `.agents/skills/platform/quality-scorer.mjs` — Implementación del scorer
- `.agents/skills/platform/security-scanner.mjs` — Implementación del scanner
- `.agents/skills/platform/dependency-graph.mjs` — Implementación del grafo
- `.agents/skills/platform/evaluate-fixtures.mjs` — Implementación de fixtures
- `.agents/skills/platform/check-all.mjs` — Gate unificado
- `.agents/skills/platform/skill-evolver.mjs` — Evolución evidenciada
- `.agents/skills/platform/audit-trail.mjs` — Audit trail

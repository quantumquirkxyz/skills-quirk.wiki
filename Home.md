# quirk Skills — Wiki Home

> **Portable workflow system for moving software work from intent to validated delivery.**

---

## Navegación

| Página | Descripción |
|---|---|
| [Home](Home.md) | Página principal del wiki |
| [Method](Method.md) | El método quirk: principios, vocabulario y flujo canónico |
| [Skills-Catalog](Skills-Catalog.md) | Catálogo completo de skills por categoría |
| [Installation](Installation.md) | Guía de instalación y sincronización |
| [Architecture](Architecture.md) | Visión general de la arquitectura del bundle |
| [Governance](Governance.md) | Lifecycle, auditoría y gates de calidad |
| [FAQ](FAQ.md) | Preguntas frecuentes |

---

## Bienvenida

`quirk Skills` es un sistema de flujo de trabajo portable para mover el trabajo de software desde la intención hasta la entrega validada. Está diseñado para repositorios donde el trabajo debe pasar de una intención ambigua a una entrega revisada sin perder contexto, ampliar el alcance ni ocultar riesgos.

El bundle contiene **189 skills canónicas** distribuidas en categorías como backend, frontend, DevOps, IA/ML, ciberseguridad, física, matemáticas, finanzas, cuantitativo, Web3 y más. Sigue el `quirk` method: clarificar antes de construir, preservar contexto, dividir el trabajo en slices reclamables, revisar contra los ejes Standards y Spec por separado, reparar con un plan explícito, y hacer merge solo con evidencia limpia.

---

## ¿Qué es quirk Skills?

`quirk Skills` es un **sistema de workflow portable** para el desarrollo de software asistido por agentes. Se instala en cualquier repositorio y se especializa a través de `CONTEXT.md`, ADRs, configuración del issue tracker y skills específicas del stack.

### Definición

Un **skill** es una unidad de instrucción especializada empaquetada como un archivo `SKILL.md` con un lockfile canónico (`skills-lock.json`). Cada skill encapsula conocimiento, flujos de trabajo y artefactos para una tarea o dominio específico.

### Propósito

- **Reducir la deriva contextual** entre sesiones de agente.
- **Hacer el workflow explícito** y reproducible.
- **Separar la especialización** del método de la especialización del dominio.
- **Permitir la instalación** en cualquier repo con mínima fricción.

### Características clave

| Característica | Descripción |
|---|---|
| **Skills canónicas** | 189 skills en `.agents/skills/` con lockfile de hashes SHA-256 |
| **Vista de compatibilidad** | Symlinks en `.claude/skills/` para consumidores que esperan ese layout |
| **Vocabulario local** | `CONTEXT.md` define términos de dominio específicos del repo |
| **Método explícito** | Flujo clarificar → preservar → dividir → revisar → reparar → enviar |
| **Artefactos duraderos** | Specs, tickets, PR bodies, planes de revisión y handoffs |
| **Validación automatizada** | `check-all.mjs` ejecuta 8 escenarios y 4 fixtures de comportamiento |
| **Instalación portable** | Scripts de sync para greenfield y repos existentes |

---

## El quirk Method

El `quirk` method prescribe un flujo de trabajo en **6 etapas**:

| Etapa | Skill(s) | Acción |
|---|---|---|
| **1. Clarificar** | `setup-quirk-skills` → `ask-to` → `grill-with-docs` | Entender el problema antes de construir |
| **2. Preservar contexto** | `context-pack`, `context-engine` | Empaquetar lecturas frescas y procedencia para el siguiente skill |
| **3. Dividir en slices** | `to-spec` → `to-tickets` | Romper el trabajo en tickets estrechos, completos y reclamables |
| **4. Revisar** | `review-pr` | Medir contra Standards y Spec por separado |
| **5. Reparar** | `plan-review-fixes` → `implement-review-fixes` | Planificar y ejecutar correcciones explícitas |
| **6. Enviar** | `ship-subissue` | Merge y cierre solo con evidencia limpia |

### Flujo canónico

```mermaid
flowchart TD
    A[setup-quirk-skills] --> B[ask-to]
    B --> C[grill-with-docs]
    C --> D[to-spec]
    D --> E[to-tickets]
    E --> F[implement]
    F --> G[publish-open-pr]
    G --> H[review-pr]
    H --> I{findings?}
    I -->|sí| J[review-fix-loop]
    J --> H
    I -->|no| K[ship-subissue]
```

### Principios rectores

```mermaid
mindmap
    root((quirk Method))
        Contexto antes de acción
        Preguntas antes de compromisos
        Artefactos sobre vibes
        Slices verticales sobre dumps horizontales
        Medición antes de reparación
        Estado de rama antes de reparación
        Especialización local del repo
        Fallar cerrado ante incertidumbre
```

- **Contexto antes de acción.** Construye un context pack fresco antes de trabajar en tareas amplias. Prefiere documentos del repo, ADRs, estado del issue tracker y evidencia directa del código sobre la memoria.
- **Preguntas antes de compromisos.** Usa `grill` o `grill-with-docs` cuando el trabajo sea ambiguo. Las decisiones se toman con el usuario, no se adivinan.
- **Artefactos sobre vibes.** Las especificaciones, tickets, cuerpos de PR, planes de revisión, notas de implementación, ADRs y handoffs deben ser lo suficientemente duraderos como para que otro agente los consuma después.
- **Slices verticales sobre dumps horizontales.** Los tickets deben ser rutas estrechas y completas a través de comportamiento, validación y entrega.
- **Medición antes de reparación.** `review-pr` mide Standards y Spec por separado. `plan-review-fixes` planifica. `implement-review-fixes` ejecuta. `ship-subissue` envía.
- **Estado de rama antes de reparación.** Si una rama de PR está en conflicto, resuelve ese problema de estado de rama primero con `resolving-merge-conflicts`, luego vuelve a la revisión y reparación.
- **Especialización local del repo.** Cada proyecto posee su propio lenguaje de dominio, configuración del tracker, comandos y límites de riesgo.
- **Fallar cerrado ante incertidumbre.** Puntos fijos faltantes, planes obsoletos, trazabilidad de issues poco clara, bloqueadores sin resolver y validaciones omitidas deben ser visibilizados.

### Vocabulario esencial

| Término | Significado |
|---|---|
| **Context pack** | Conjunto acotado de lecturas frescas y procedencia para el siguiente skill |
| **Lenguaje de dominio** | Términos elegidos por el proyecto, registrados en `CONTEXT.md` y ADRs |
| **Seam** | Límite público donde el diseño, la implementación, las pruebas o las operaciones se vuelven explícitas |
| **Tracer bullet** | Ticket que hace funcionar un comportamiento end-to-end estrecho |
| **Frontier** | Tickets que están desbloqueados y son reclamables ahora |
| **Review axis** | Dimensión de revisión independiente: Standards o Spec |
| **Repair plan** | Comentario duradero en PR que convierte hallazgos en correcciones acotadas y validadas |
| **Ship state** | Revisión limpia, validación conocida, trabajo vinculado listo para merge |
| **Agent Canvas** | Workspace/session control skill (`agent-canvas`) para persistencia multi-agente y continuidad cross-device |
| **Context Engine** | Dynamic context retrieval (`context-engine`) via RAG desde issues, docs y traces |
| **Subagent Swarm** | Coordinated sub-agent roles (`subagent-swarm`) con handoff contracts explícitos |
| **Work Item Router** | Routing script (`work-item-router.mjs`) que mapea descripciones a skills apropiadas |

---

## Números clave

| Métrica | Valor |
|---|---|
| **Skills canónicas** | 189 |
| **Categorías principales** | 20+ (backend, frontend, DevOps, AI/ML, ciberseguridad, física, matemáticas, finanzas, cuantitativo, Web3, UX, etc.) |
| **Skills estables** | Mayoría del bundle (ver `docs/agents/skill-inventory.md`) |
| **Skills experimentales** | Sandbox de nuevas skills bajo evaluación |
| **Escenarios de validación** | 8 fixtures de escenario |
| **Fixtures de comportamiento** | 4 fixtures de comportamiento |
| **Checks de gate local** | `check-all.mjs` cubre estructura, semántica, escenarios, fixtures, sintaxis |
| **Trust tiers** | 1-4 (básico a crítico) |
| **Niveles de riesgo** | low / medium / high |

### Skills por trust tier

| Tier | Nivel de confianza | Descripción |
|---|---|---|
| **1** | Básico | Skills de lectura, bajo riesgo |
| **2** | Estándar | Skills con side-effects moderados |
| **3** | Alto | Skills que mutan estado (implement, plan-review-fixes, etc.) |
| **4** | Crítico | Skills que envían y cierran trabajo (`ship-subissue`) |

---

## Arquitectura del bundle

El bundle se organiza en **capas**:

```mermaid
flowchart TD
    A[Usuario / Agente] --> B[Work Item Router]
    B --> C{¿Flujo de trabajo?}
    C -->|feature| D[ask-to]
    C -->|bug| E[diagnosing-bugs]
    C -->|ops| F[release-management]
    D --> G[grill-with-docs]
    G --> H[to-spec]
    H --> I[to-tickets]
    I --> J[implement]
    J --> K[publish-open-pr]
    K --> L[review-pr]
    L --> M{findings?}
    M -->|sí| N[plan-review-fixes]
    N --> O[implement-review-fixes]
    O --> L
    M -->|no| P[ship-subissue]
    E --> Q[tdd]
    Q --> J
    F --> R[deployment]
    R --> S[observability]
    S --> T[monitoring-alerting]
```

### Capas del sistema

| Capa | Componentes | Propósito |
|---|---|---|
| **Skills** | `.agents/skills/`, `.claude/skills/`, `skills-lock.json` | Definiciones canónicas y vista de compatibilidad |
| **Método** | `CONTEXT.md`, `docs/agents/` | Vocabulario local, ADRs, guías de adopción |
| **Ejecución** | `check-all.mjs`, `sync-bundle.mjs`, `work-item-router.mjs` | Validación, sincronización y routing |
| **Calidad** | `quality-scorer.mjs`, `security-scanner.mjs`, `dependency-graph.mjs` | Scoring, seguridad y análisis de dependencias |
| **Registry** | `registry.yaml`, `.claude-plugin/marketplace.json`, `CATALOG.md` | Distribución y descubrimiento |
| **Runtime** | `mcp-skills-server.mjs`, `otel-skill-instrumentation.mjs` | Ejecución como MCP tools y traces |
| **Governance** | `skill-evolver.mjs`, `audit-trail.mjs` | Evolución gated por evidencia y auditoría |
| **Plataforma** | `bin/skills-quirk.js`, `site/`, `.claude-plugin/` | CLI NPX, sitio de descubrimiento y plugins |

### Diagrama de arquitectura de skills

```mermaid
flowchart LR
    A[Canonical skill] --> B[SKILL.md]
    A --> C[skills-lock.json]
    D[Compatibility view] --> E[.claude/skills/ symlinks]
    E --> A
    F[skills.json] --> G[npx skills compatibility]
    H[registry.yaml] --> I[marketplace.json]
    I --> J[Claude Code discovery]
    K[CONTEXT.md] --> L[Vocabulario local]
    M[work-item-router.mjs] --> N[Routing governance]
```

---

## Instalación rápida

### Opción 1: Instalador one-liner

```bash
curl -fsSL https://raw.githubusercontent.com/quantumquirkxyz/skills-quirk/main/scripts/install-quirk-skills.sh | bash
```

### Opción 2: Desde un checkout local

```bash
git clone https://github.com/quantumquirkxyz/skills-quirk.git
cd skills-quirk
bash scripts/install-quirk-skills.sh
```

### Opción 3: Copia manual

```bash
# Desde un repo existente con el bundle
cp -r .agents/skills /path/to/target-repo/.agents/skills
cp -r .claude/skills /path/to/target-repo/.claude/skills
cp skills-lock.json /path/to/target-repo/skills-lock.json
cp CONTEXT.md /path/to/target-repo/CONTEXT.md
cp -r docs/agents /path/to/target-repo/docs/agents
```

### Validación

```bash
node .agents/skills/platform/check-all.mjs
```

Resultado esperado: `status: "pass"`.

### Sincronización con dry-run

```bash
node .agents/skills/platform/sync-bundle.mjs /path/to/target-repo
```

### Sincronización con aplicación

```bash
node .agents/skills/platform/sync-bundle.mjs /path/to/target-repo --write
```

---

## Primeros pasos después de la instalación

1. **Ejecuta `setup-quirk-skills`** en el repo objetivo.
2. **Configura `docs/agents/issue-tracker.md`**, `docs/agents/triage-labels.md` y `docs/agents/domain.md` para el tracker y dominio reales del proyecto.
3. **Actualiza `CONTEXT.md`** con el vocabulario específico del repositorio. No copies vocabulario de dominio de otro repo.
4. **Ejecuta `work-item-router`** antes de cualquier skill de flujo de trabajo cuando pueda haber cambiado la configuración del tracker.
5. **Empieza el flujo estándar** con `ask-to` para routing ambiguo o directamente con el flujo de feature canónico.

### Flujo estándar de feature

```mermaid
flowchart LR
    A[ask-to] --> B[grill-with-docs]
    B --> C[to-spec]
    C --> D[to-tickets]
    D --> E[implement]
    E --> F[publish-open-pr]
    F --> G[review-pr]
    G --> H{limpio?}
    H -->|no| I[review-fix-loop]
    I --> G
    H -->|sí| J[ship-subissue]
```

### Flujo de bug fix

```mermaid
flowchart LR
    A[ask-to] --> B[diagnosing-bugs]
    B --> C[tdd]
    C --> D[implement]
    D --> E[publish-open-pr]
    E --> F[review-pr]
```

### Flujo de operaciones

```mermaid
flowchart LR
    A[release-management] --> B[deployment]
    B --> C[observability]
    C --> D[monitoring-alerting]
```

---

## Stack soportado

| Stack | Skills principales |
|---|---|
| **React** | `react`, `frontend-design`, `testing`, `tdd` |
| **Next.js** | `nextjs`, `vercel`, `api-design`, `observability` |
| **Astro** | `astro`, `frontend-design`, `seo` |
| **Remix** | `remix`, `api-design`, `deployment` |
| **PostgreSQL** | `postgres`, `db-query-optimization`, `db-relational-design`, `db-migrations` |
| **Kubernetes** | `devops-k8s-orchestration`, `observability`, `secret-management` |
| **Terraform** | `devops-terraform-iac`, `cost-optimization` |
| **Python / ML** | `ai-ml-pipeline`, `ai-model-evaluation`, `mlops`, `rag-pipeline` |
| **Seguridad** | `sec-threat-modeling`, `sec-security-audit`, `sec-privacy-engineering`, `zero-trust` |
| **Web3** | `web3-smart-contracts`, `web3-tokenomics`, `web3-l2-scaling`, `web3-governance` |

---

## Quality bar

Un artefacto quirk es aceptable cuando responde:

| Pregunta | Por qué importa |
|---|---|
| ¿Cuál es la fuente de verdad? | Previene deriva y duplicación |
| ¿Qué está en alcance? | Mantiene los slices estrechos y reclamables |
| ¿Qué está explícitamente fuera de alcance? | Visibiliza riesgo temprano |
| ¿Quién o qué consume este artefacto después? | Hace los handoffs duraderos |
| ¿Qué evidencia prueba que está hecho? | Permite revisión y envío limpios |
| ¿Qué riesgo permanece? | Preserva la incertidumbre para el siguiente paso |

Si un artefacto no puede responder esas preguntas, mejora el artefacto antes de enrutarlo río abajo.

---

## Recursos adicionales

| Recurso | Ubicación |
|---|---|
| **Método completo** | [docs/wiki/Method.md](Method.md) |
| **Catálogo de skills** | [docs/agents/skill-inventory.md](../agents/skill-inventory.md) |
| **Mapa de skills** | [docs/agents/skills-map.md](../agents/skills-map.md) |
| **Guía de adopción** | [docs/agents/adoption-guide.md](../agents/adoption-guide.md) |
| **Issue tracker** | [docs/agents/issue-tracker.md](../agents/issue-tracker.md) |
| **Triage labels** | [docs/agents/triage-labels.md](../agents/triage-labels.md) |
| **Dominio** | [docs/agents/domain.md](../agents/domain.md) |
| **Provenance** | [docs/agents/provenance.md](../agents/provenance.md) |
| **README del repo** | [../README.md](../README.md) |

---

## Contribuir

Este wiki forma parte del bundle `quirk Skills`. Para contribuir:

1. Sigue el [guía de estilo de skills](../agents/skill-style-guide.md).
2. Ejecuta `node .agents/skills/platform/check-all.mjs` después de cada cambio.
3. Actualiza `docs/wiki/Home.md` si agregas una nueva página al wiki.
4. Registra cambios de diseño en `docs/adr/`.

---

<p align="center">
  <img alt="status" src="https://img.shields.io/badge/status-ready-22c55e?style=for-the-badge&labelColor=0f172a" />
  <img alt="skills" src="https://img.shields.io/badge/skills-189-facc15?style=for-the-badge&labelColor=0f172a" />
  <img alt="method" src="https://img.shields.io/badge/method-quirk-38bdf8?style=for-the-badge&labelColor=0f172a" />
</p>

<p align="center">
  <a href="Method.md">Method</a> ·
  <a href="../agents/skill-inventory.md">Skills</a> ·
  <a href="../README.md">Repo</a>
</p>

# Arquitectura del Repositorio

> Documento de referencia para la arquitectura de `quirk Skills`. Incluye el diagrama de capas, el desglose por capa, la estructura de directorios, los archivos clave y la anatomía de un skill canónico.

```text
[ ARCH  ] ARQUITECTURA
```

## Diagrama de arquitectura de alto nivel

```mermaid
flowchart TD
    A[Capa de skills] --> A1[SKILL.md]
    A --> A2[skills-lock.json]
    A --> A3[skills.json]

    B[Capa de método] --> B1[CONTEXT.md]
    B --> B2[docs/agents/]
    B --> B3[docs/adr/]

    C[Capa de ejecución] --> C1[scripts/work-item-router.mjs]
    C --> C2[scripts/setup-quirk-skills.sh]
    C --> C3[scripts/sync-registry.mjs]

    D[Capa de calidad] --> D1[quality-scorer.mjs]
    D --> D2[security-scanner.mjs]
    D --> D3[dependency-graph.mjs]
    D --> D4[evaluate-fixtures.mjs]

    E[Capa de registry y distribución] --> E1[registry.yaml]
    E --> E2[marketplace.json]
    E --> E3[CATALOG.md]
    E --> E4[llms.txt]
    E --> E5[plugins/]

    F[Capa de runtime] --> F1[mcp-server]
    F --> F2[otel-skill-instrumentation.mjs]
    F --> F3[record-execution.mjs]

    G[Capa de governance] --> G1[skill-evolver.mjs]
    G --> G2[audit-trail.mjs]
    G --> G3[versioning]

    H[Capa de plataforma] --> H1[NPX CLI]
    H --> H2[discovery site]
    H --> H3[plugin system]

    A --> B
    B --> C
    C --> D
    D --> E
    E --> F
    F --> G
    G --> H
```

---

## 1. Capa de skills

Es la capa de dominio. Contiene el catálogo canónico de skills, el lockfile de integridad, el manifiesto portable y la vista de compatibilidad por symlinks.

| Ruta | Rol |
|---|---|
| `.agents/skills/` | Skills canónicos. Cada skill es una carpeta con `SKILL.md` como entrypoint. |
| `.claude/skills/` | Vista de compatibilidad. Symlinks que exponen los skills canónicos a consumidores que esperan este layout. |
| `skills-lock.json` | Hash canónico de integridad para cada skill. |
| `skills.json` | Manifiesto portable del bundle. Usado por `npx skills` y la discovery site. |
| `registry.yaml` | Source-of-truth del bundle. Incluye schema JSON, metadatos, categorías y configuración de distribución. |

### Detalle

- `.agents/skills/` contiene 189 skills organizados en categorías como `ai`, `backend`, `frontend`, `devops`, `sec`, `platform`, `routing`, etc.
- Skills de foundation como `agent-canvas` proveen workspace/session control para persistencia multi-agente.
- `.claude/skills/` contiene symlinks que apuntan a `.agents/skills/`, manteniendo paridad con herramientas que leen skills desde `.claude/skills/`.
- `skills-lock.json` es un JSON de ~41 KB que registra el hash de cada skill para detectar modificaciones no autorizadas.
- `skills.json` es el manifiesto portable (~1.8 KB) con nombre, versión, autor, categorías y configuración de calidad.
- `registry.yaml` es la fuente de verdad (~1.9 KB) con schema JSON, metadatos y configuración de lifecycle.

---

## 2. Capa de método

Define el vocabulario local, las convenciones, las ADRs y la documentación de método que gobierna cómo se comportan los skills.

| Ruta | Rol |
|---|---|
| `CONTEXT.md` | Vocabulario local, boundaries y naming conventions del repositorio. |
| `docs/agents/` | Documentación de método, provenance, adoption guide, skill templates, stack matrix, etc. |
| `docs/adr/` | Architecture Decision Records. |
| `AUTHORSHIP.md` | Authorship e integrity del bundle. |

### Detalle

- `CONTEXT.md` es requerido. Debe nombrar el vocabulario local del dominio, los límites del proyecto y las convenciones de nomenclatura. Las skills deben referenciar este contexto y evitar vocabulario de repositorios no relacionados.

> **Maintenance Rule:** Este archivo es requerido. Debe nombrar el vocabulario local del dominio, los límites del proyecto y las convenciones de nomenclatura. Las skills deben referenciar este contexto y evitar vocabulario de repositorios no relacionados.
- `docs/agents/` contiene:
  - `quirk-method.md`: vocabulario y quality bar del método.
  - `context-engine`: dynamic context retrieval via RAG desde issues, docs y traces.
  - `provenance.md`: origen y estado de redesign de skills.
  - `adoption-guide.md`: guía de instalación y sync.
  - `skill-templates.md`: mapa de artifact templates.
  - `stack-matrix.md`: skills por stack tecnológico.
  - `skill-style-guide.md`: reglas de edición y authoring.
  - `skill-lab.md`: referencia del skill lab toolkit.
  - `release-checklist.md`: gates pre/post release.
  - `multi-agent-protocol.md`: reglas de handoff multi-sesión.
  - `skill-inventory.md`: tabla generada de estado por skill.
  - `skills-map.md`: inventario completo de skills.
  - `conflict-matrix.md`: matriz de conflictos entre skills.
  - `issue-tracker.md`: configuración del issue tracker.
  - `work-item-format.md`: forma de metadata para specs, tickets y PRs.
  - `triage-labels.md`: vocabulario de labels de triage.
  - `slash-command-map.md`: mapa plano de alias.
  - `provenance-inventory.md`: registros de provenance.
- `docs/adr/` contiene ADRs que documentan decisiones arquitectónicas.

---

## 3. Capa de ejecución

Scripts que sincronizan, instalan, configuran y rutan el trabajo a través del bundle.

| Ruta | Rol |
|---|---|
| `scripts/work-item-router.mjs` | Router por keyword que mapea descripciones a skills. |
| `scripts/setup-quirk-skills.sh` | Instala el bundle en un repositorio objetivo. |
| `scripts/sync-registry.mjs` | Sincroniza `registry.yaml` a `marketplace.json`, `CATALOG.md` y otros artefactos. |
| `scripts/generate-site-data.mjs` | Genera datos para la discovery site. |
| `scripts/install-quirk-skills.sh` | One-line installer desde upstream. |
| `scripts/skill-creator/` | Scripts auxiliares para la creación de skills. |

### Detalle

- **Work Item Router** (`work-item-router.mjs`) es el router principal. Lee `docs/agents/index.md` antes de rutar cualquier flujo de spec, ticket, board o publicación.
- `setup-quirk-skills.sh` ejecuta la configuración inicial en el repositorio objetivo.
- `sync-registry.mjs` regenera artefactos de distribución desde `registry.yaml`.
- `generate-site-data.mjs` produce `site/src/skills.json` y otros datos para la site de descubrimiento.

---

## 4. Capa de calidad

Scripts que puntúan, escanean, grafican y evalúan skills para mantener la salud del bundle.

| Ruta | Rol |
|---|---|
| `.agents/skills/platform/quality-scorer.mjs` | Puntuación 0-100 con grade A-F y tier BASIC/STANDARD/POWERFUL. |
| `.agents/skills/platform/security-scanner.mjs` | Detección de credential leakage, command injection, prompt injection, approval gates y typosquatting. |
| `.agents/skills/platform/dependency-graph.mjs` | DAG de dependencias, detección de ciclos, skills centrales. |
| `.agents/skills/platform/evaluate-fixtures.mjs` | Ejecuta fixtures behavioral, regression y security con thresholds configurables. |
| `.agents/skills/platform/evaluate-scenarios.mjs` | Escenarios estructurales y semánticos. |
| `.agents/skills/platform/evaluate-behavioral-fixtures.mjs` | Fixtures de comportamiento específicos. |
| `.agents/skills/platform/validate-skills.mjs` | Validación estructural y de lockfile. |
| `.agents/skills/platform/audit-semantics.mjs` | Auditoría semántica y naming conventions. |

### Detalle

- `quality-scorer.mjs` evalúa 6 dimensiones: frontmatter completeness, body depth, required sections, assets, behavioral spec y safety.
- `security-scanner.mjs` retorna `blocked` / `review-required` / `pass`.
- `dependency-graph.mjs` soporta salida `mermaid` y `json`.
- `evaluate-fixtures.mjs` combina scenario fixtures, behavioral fixtures y security fixtures.

---

## 5. Capa de registry y distribución

Gestiona el manifiesto, el catálogo, el marketplace, los plugins y los entrypoints de descubrimiento.

| Ruta | Rol |
|---|---|
| `registry.yaml` | Source-of-truth del bundle. Incluye schema JSON, metadatos, categorías y configuración. |
| `.claude-plugin/marketplace.json` | Marketplace manifest para Claude Code. Generado automáticamente. |
| `CATALOG.md` | Catálogo auto-generado de skills (~43 KB). |
| `llms.txt` | Entrypoint para descubrimiento por agentes. |
| `plugins/` | Bundles namespaceados por dominio: `fullstack/`, `devops/`, `ai-ml/`. |
| `schema/registry.schema.json` | JSON Schema que valida `registry.yaml`. |

### Detalle

- `registry.yaml` define `bundleVersion`, `skillsDir`, `installCommand`, `pluginName`, `categories`, `supportsAgents`, `agents_compatible`, `standards`, `session_memory`, `mcp_support`, `quality`, `distribution` y `lifecycle`.
- `plugins/` contiene bundles namespaceados con su propio `.claude-plugin/` para distribución por dominio.
- `CATALOG.md` es regenerado por `sync-registry.mjs` y sirve como catálogo legible.
- `llms.txt` es el entrypoint para que agentes descubran el bundle.
- `schema/registry.schema.json` valida la estructura de `registry.yaml`.

---

## 6. Capa de runtime

Instrumenta la ejecución de skills, expone el registry como MCP server y registra métricas estructuradas.

| Ruta | Rol |
|---|---|
| `.agents/skills/platform/mcp-server/` | MCP server que expone skills como tools (`list_skills`, `get_skill`, `search_skills`, `resolve_skill_for_task`, `validate_skill`, `score_skill`). |
| `.agents/skills/platform/otel-skill-instrumentation.mjs` | Instrumentación OTEL para traces de skill execution. |
| `.agents/skills/platform/record-execution.mjs` | Registra métricas estructuradas de invocación. |
| `.agents/skills/platform/traces/` | Traces generados. |
| `.agents/skills/platform/runs/` | Runs generados (~106 KB). |
| `.agents/skills/platform/audit/` | Audit trail JSONL. |

### Detalle

- `mcp-server/mcp-skills-server.mjs` soporta `--stdio` y HTTP. Expone 6 tools principales.
- `otel-skill-instrumentation.mjs` captura spans y métricas de ejecución de skills.
- `record-execution.mjs` produce métricas estructuradas por invocación.
- `runs/` almacena ejecuciones históricas.
- `traces/` almacena traces de ejecución.

---

## 7. Capa de governance

Gobierna el ciclo de vida de skills con updates gateados por evidencia, audit trail inmutable y versionamiento por canales.

| Ruta | Rol |
|---|---|
| `.agents/skills/platform/skill-evolver.mjs` | Evolución de skills gateada por evidencia. Requiere evidence types según change category. |
| `.agents/skills/platform/audit-trail.mjs` | JSONL inmutable append-only de lifecycle events. |
| `VERSION` | Versión actual del bundle. |
| `CHANGELOG.md` | Cambios por versión. |

### Detalle

- `skill-evolver.mjs` aplica evidence-gated updates. Las categorías de cambio determinan qué evidencia se requiere:
- `subagent-swarm`: coordina roles de sub-agente con handoff contracts explícitos.
  - `metadata` → quality-score
  - `operational-spec` → behavioral-fixture + quality-score
  - `behavioral-constraint` → behavioral-fixture + security-scan
  - `knowledge` → quality-score
  - `compatibility` → dependency-check + regression-test
- `audit-trail.mjs` registra eventos en `.agents/skills/platform/audit/` como JSONL inmutable.
- `VERSION` contiene la versión actual del bundle.
- `CHANGELOG.md` documenta cambios por release.

---

## 8. Capa de plataforma

Provee la CLI NPX, la site de descubrimiento y el sistema de plugins para distribución y consumo.

| Ruta | Rol |
|---|---|
| `bin/skills-quirk.js` | CLI NPX. Comandos: `list`, `search`, `validate`, `audit`, `score`, `security`, `graph`, `test`, `mcp`, `evolve`, `audit-trail`, `metrics`, `sync`, `catalog`, `install`. |
| `site/` | Discovery site. Vite + React app para exploración visual de skills. |
| `.claude-plugin/plugin.json` | Plugin manifest para Claude Code. Define `skillsDir`, owner y metadata. |
| `package.json` | Metadatos NPM del bundle. |
| `.github/workflows/` | CI: `validate.yml` y `skills-ci.yml`. |

### Detalle

- `bin/skills-quirk.js` es la CLI principal. Delega a scripts de `.agents/skills/platform/` y `scripts/`.
- `site/` contiene una app React con `App.jsx`, `Filters.jsx`, `SkillCard.jsx`, `main.jsx` y `data.json`.
- `.claude-plugin/plugin.json` define el plugin para Claude Code con `skillsDir: ".agents/skills"`.
- `package.json` define el paquete NPM.
- `.github/workflows/validate.yml` ejecuta la validación completa del bundle en CI.

---

## Estructura de directorios

```text
skills-quirk/
├── .agents/
│   ├── adr/                          # ADRs del bundle
│   └── skills/                       # Skills canónicos (189 skills)
│       ├── <category>/               # Categorías: ai, backend, frontend, etc.
│       │   └── <skill-name>/
│       │       └── SKILL.md          # Entrypoint del skill
│       └── platform/                 # Skills de plataforma y tooling
│           ├── mcp-server/           # MCP server
│           ├── audit/                # Audit trail JSONL
│           ├── traces/               # Traces OTEL
│           ├── runs/                 # Ejecuciones históricas
│           ├── fixtures/             # Fixtures de evaluación
│           ├── quality-scorer.mjs    # Quality scoring
│           ├── security-scanner.mjs  # Security scanning
│           ├── dependency-graph.mjs  # Dependency graph
│           ├── evaluate-fixtures.mjs # Evaluación de fixtures
│           ├── skill-evolver.mjs     # Evidence-gated evolution
│           ├── audit-trail.mjs       # Audit trail CLI
│           ├── otel-skill-instrumentation.mjs  # OTEL instrumentation
│           ├── record-execution.mjs  # Execution metrics
│           ├── check-all.mjs         # Validación completa
│           ├── sync-bundle.mjs       # Sync bundle a target repo
│           ├── validate-skills.mjs   # Validación estructural
│           ├── audit-semantics.mjs   # Auditoría semántica
│           └── skill-lab.mjs         # Skill lab toolkit
├── .claude/
│   └── skills/                       # Vista de compatibilidad (symlinks)
├── .claude-plugin/
│   └── plugin.json                   # Plugin manifest para Claude Code
├── .github/
│   └── workflows/
│       ├── validate.yml              # CI: validación completa
│       └── skills-ci.yml             # CI: legacy
├── bin/
│   └── skills-quirk.js               # CLI NPX
├── docs/
│   ├── adr/                          # ADRs del proyecto
│   ├── agents/                       # Documentación de método
│   │   ├── quirk-method.md
│   │   ├── provenance.md
│   │   ├── adoption-guide.md
│   │   ├── skill-templates.md
│   │   ├── skills-map.md
│   │   ├── skill-inventory.md
│   │   ├── stack-matrix.md
│   │   ├── skill-style-guide.md
│   │   ├── release-checklist.md
│   │   ├── multi-agent-protocol.md
│   │   ├── conflict-matrix.md
│   │   ├── issue-tracker.md
│   │   ├── work-item-format.md
│   │   ├── triage-labels.md
│   │   ├── slash-command-map.md
│   │   ├── provenance-inventory.md
│   │   ├── domain.md
│   │   ├── index.md
│   │   └── examples/
│   └── proposals/                    # Propuestas
├── plugins/
│   ├── fullstack/                    # Plugin namespace fullstack
│   │   └── .claude-plugin/
│   ├── devops/                       # Plugin namespace devops
│   │   └── .claude-plugin/
│   └── ai-ml/                        # Plugin namespace ai-ml
│       └── .claude-plugin/
├── schema/
│   └── registry.schema.json          # JSON Schema para registry.yaml
├── scripts/
│   ├── work-item-router.mjs          # Router de work items
│   ├── setup-quirk-skills.sh         # Setup en target repo
│   ├── sync-registry.mjs             # Sync registry a artefactos
│   ├── generate-site-data.mjs        # Datos para discovery site
│   ├── install-quirk-skills.sh       # One-line installer
│   └── skill-creator/                # Scripts auxiliares
├── site/
│   ├── src/                          # React + Vite source
│   │   ├── App.jsx
│   │   ├── Filters.jsx
│   │   ├── SkillCard.jsx
│   │   ├── main.jsx
│   │   └── data.json
│   └── public/                       # Assets estáticos
├── tooling/
│   ├── assets/                       # Assets (banners, SVGs)
│   ├── case-studies/                 # Case studies
│   ├── examples/                     # Ejemplos
│   ├── references/                   # Referencias
│   ├── seed/                         # Seed bundle
│   │   ├── integration-playground/
│   │   └── testing-framework/
│   ├── templates/                    # Templates
│   └── videos/                       # Video tutorials
├── CONTEXT.md                        # Vocabulario local
├── README.md                         # Documentación principal
├── AUTHORSHIP.md                     # Authorship e integrity
├── CHANGELOG.md                      # Cambios por versión
├── VERSION                           # Versión actual
├── registry.yaml                     # Source-of-truth del bundle
├── skills.json                       # Manifiesto portable
├── skills-lock.json                  # Hash canónico de skills
├── package.json                      # Metadatos NPM
├── .env.template                     # Template de variables de entorno
├── .gitignore                        # Git ignore
└── LICENSE                           # MIT License
```

---

## Archivos clave

| Archivo | Propósito |
|---|---|
| `CONTEXT.md` | Vocabulario local, boundaries y naming conventions. |
| `README.md` | Documentación principal, quick start, prompts AI-agnostic, arquitectura, método, validación, governance y distribución. |
| `registry.yaml` | Source-of-truth del bundle. Metadata, categorías, configuración de calidad, distribución y lifecycle. |
| `skills.json` | Manifiesto portable para consumo por agents y NPM. |
| `skills-lock.json` | Hash canónico de cada skill para integridad. |
| `VERSION` | Versión actual del bundle. |
| `CHANGELOG.md` | Cambios por release. |
| `AUTHORSHIP.md` | Authorship e integrity. |
| `bin/skills-quirk.js` | CLI NPX que delega a scripts de platform. |
| `scripts/work-item-router.mjs` | Router de work items por keyword. |
| `scripts/setup-quirk-skills.sh` | Instala el bundle en un repositorio objetivo. |
| `scripts/sync-registry.mjs` | Sincroniza `registry.yaml` a `marketplace.json`, `CATALOG.md` y otros artefactos. |
| `docs/agents/index.md` | Operating map del bundle. Primer stop después de `work-item-router`. |
| `docs/agents/quirk-method.md` | Vocabulario y quality bar del método. |
| `docs/agents/provenance.md` | Origen y estado de redesign de skills. |
| `docs/agents/adoption-guide.md` | Guía de instalación y sync. |
| `.claude-plugin/plugin.json` | Plugin manifest para Claude Code. |
| `schema/registry.schema.json` | JSON Schema que valida `registry.yaml`. |
| `package.json` | Metadatos NPM del bundle. |
| `.github/workflows/validate.yml` | CI: validación completa del bundle. |

---

## Anatomía de un skill canónico

Un skill canónico es una carpeta bajo `.agents/skills/` con la siguiente estructura mínima:

```text
.agents/skills/<category>/<skill-name>/
├── SKILL.md          # Entrypoint (markdown con frontmatter YAML)
├── <skill-name>.md   # Documentación detallada (opcional)
├── scripts/          # Scripts auxiliares del skill
├── assets/           # Assets (imágenes, diagramas)
├── references/       # Referencias externas
├── adrs/             # ADRs específicas del skill
├── scenarios/        # Scenario fixtures
├── behavioral-fixtures/ # Behavioral fixtures
└── skill-creator-interview.json # Entrevista de diseño (opcional)
```

### Entrypoint: SKILL.md

Cada skill tiene un `SKILL.md` que sirve como entrypoint. Contiene:

- **Frontmatter YAML** con `name`, `description`, `version`, `author`, y opcionalmente `inputs`, `outputs`, `sideEffects`, `trustTier`.
- **Cuerpo markdown** con instrucciones paso a paso, flujos, contratos y ejemplos.
- **Secciones requeridas** según el skill type (e.g., behavioral spec para skills de delivery).

### Lockfile: skills-lock.json

`skills-lock.json` registra el hash canónico de cada skill. Se usa para:

- Detectar modificaciones no autorizadas.
- Sincronizar el bundle manteniendo integridad.
- Validar que la vista de compatibilidad coincide con los canónicos.

### Vista de compatibilidad: .claude/skills/

`.claude/skills/` contiene symlinks que apuntan a `.agents/skills/`. Esto permite que herramientas que esperan skills en `.claude/skills/` consuman el bundle sin modificar el layout canónico.

```mermaid
flowchart LR
    A[Canonical skill] --> B[SKILL.md]
    A --> C[skills-lock.json]
    D[Compatibility view] --> E[.claude/skills/ symlinks]
    E --> A
```

### Ejemplo: skill-creator

El skill `skill-creator` en `.agents/skills/skill-dev/skill-creator/` ilustra la anatomía completa:

- `SKILL.md`: entrypoint con frontmatter y cuerpo detallado.
- `adrs/`: ADRs de diseño del skill.
- `assets/`: recursos visuales.
- `behavioral-fixtures/`: fixtures de comportamiento.
- `references/`: referencias externas.
- `scenarios/`: scenario fixtures.
- `scripts/`: scripts auxiliares.
- `skill-creator-interview.json`: entrevista de diseño.

---

## Capas de interacción

El flujo estándar de trabajo (`quirk Method`) cruza las capas de la siguiente manera:

1. **setup-quirk-skills** (plataforma) instala el bundle en el repositorio objetivo.
2. **Work Item Router** (ejecución) lee `docs/agents/index.md` (método) y rut a **ask-to** (skill).
3. **ask-to** (skill) rutea a **grill-with-docs** (skill) para refinar el plan.
4. **to-spec** y **to-tickets** (skills) producen specs y tickets usando el formato documentado en `docs/agents/work-item-format.md`.
5. **implement** (skill) ejecuta el trabajo.
6. **publish-open-pr** (skill) abre el PR.
7. **review-pr** (skill) revisa contra Standards y Spec.
8. **plan-review-fixes** (skill) produce un plan de remediación si hay findings.
9. **implement-review-fixes** (skill) aplica las correcciones.
10. **ship-subissue** (skill) mergea y cierra el issue.
11. **quality-scorer**, **security-scanner**, **dependency-graph** y **evaluate-fixtures** (calidad) validan la salud del bundle.
12. **skill-evolver** (governance) actualiza skills con evidencia gateada.
13. **audit-trail** (governance) registra el ciclo de vida.
14. **mcp-server** (runtime) expone el registry a agents externos.
15. **bin/skills-quirk.js** (plataforma) provee CLI unificada.
16. **site/** (plataforma) provee descubrimiento visual.
17. **plugins/** (registry y distribución) proveen bundles namespaceados.

---

## Notas de diseño

- **Separación de concerns**: Cada capa tiene una responsabilidad clara. La capa de skills contiene el dominio; la capa de método contiene el conocimiento; la capa de ejecución contiene los scripts; la capa de calidad contiene las validaciones; la capa de registry contiene la distribución; la capa de runtime contiene la instrumentación; la capa de governance contiene el ciclo de vida; la capa de plataforma contiene la CLI y la site.
- **Progressive disclosure**: Los skills usan progressive disclosure. El `SKILL.md` es el entrypoint corto; el cuerpo contiene detalles y referencias a documentos externos.
- **Integrity by default**: `skills-lock.json` y el audit trail JSONL garantizan integridad y trazabilidad.
- **AI-agnostic**: El bundle está diseñado para ser consumido por cualquier agent IDE (Claude Code, Codex, Cursor, OpenAI, Gemini) sin dependencia de vendor lock-in.
- **Evidence-gated governance**: Las actualizaciones de skills requieren evidencia explícita según la categoría de cambio, documentada en `skill-evolver.mjs`.

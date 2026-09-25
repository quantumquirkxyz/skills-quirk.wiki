# Skills — Documentación del repositorio quirk Skills

Este documento describe el sistema de **quirk Skills**: qué es un skill, cómo está estructurado el bundle, cómo se organizan las 189 habilidades canónicas, cómo se diferencian de la vista de compatibilidad, y cómo evolucionan desde el sandbox hasta la rama principal.

> **Nota:** Los nombres de skills y fragmentos de código se mantienen en inglés. Todo el texto explicativo está en español.

---

## 1. Visión general del bundle

El repositorio `skills-quirk` contiene el **canonical quirk Skills bundle** ubicado en `.agents/skills/`. Cada skill es una carpeta autocontenida con un archivo `SKILL.md` como entrada principal y, cuando aplica, referencias auxiliares, plantillas y fixtures.

**Datos clave:**
- **189 skills canónicos** organizados en dominios y categorías.
- Cada skill canónico cuenta con un **flat alias** en `.claude/skills/` para compatibilidad con consumidores que esperan esa disposición.
- El inventario se valida mediante `check-all.mjs`, `validate-skills.mjs`, `audit-semantics.mjs` y `evaluate-scenarios.mjs`.
- El método que gobierna el flujo se denomina **quirk Method** y prioriza contexto antes de acción, preguntas antes de compromisos y artefactos duraderos sobre “buenas vibras”.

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
    I -->|yes| J[review-fix-loop]
    J --> H
    I -->|no| K[ship-subissue]
```

---

## 2. Mapa de skills por categoría

El bundle se distribuye en dominios funcionales. A continuación se presenta un **mapa mental** de alto nivel, seguido de tablas detalladas por categoría.

### 2.1 Mapa mental

```mermaid
mindmap
    root((quirk skills))
        Core flow
            ask-to
            grill
            project-development
            context-pack
            work-item-router
            to-spec
            to-tickets
            implement
            publish-open-pr
            issue-operations
            pr-operations
            review-pr
            review-fix-loop
            ship-subissue
        Quality and governance
            authorship
            quirk-method
            provenance
            skill-audit
            evaluate-skill
            lockfile-maintenance
            skill-quality-gate
            workflow-fixture-author
            side-effect-auditor
            knowledge-curator
            writing-great-skills
            execution-policy
            docs-management
            project-viability
            triage
            make-project
            setup-quirk-skills
        Platform
            frontend-design
            design-system
            webapp-testing
            api-design
            api-contracts
            auth
            deployment
            release-management
            observability
            testing
            performance
            system-design
            db-migrations
        Stack specializations
            nextjs
            react
            vercel
            postgres
            search
            backend-queues
            mobile
            payments
        Support
            artifact-handoff
            handoff
            prototype
            research
            tdd
            diagnosing-bugs
            resolving-merge-conflicts
            capability-router
            code-review
            wayfinder
            writing-great-skills
        AI/ML
            ai-ml-pipeline
            ai-prompt-engineering
            ai-model-evaluation
            ai-time-series-forecasting
        Security
            sec-security-audit
            sec-threat-modeling
            sec-privacy-engineering
            sec-cryptography-applied
        DevOps
            devops-k8s-orchestration
            devops-ci-cd-pipeline
            devops-terraform-iac
            devops-feature-flags
        Data Engineering
            data-etl-pipeline
            data-warehouse-modeling
            data-streaming
        Product
            prod-prd-writing
            prod-ab-testing
            prod-okr-planning
        Math
            math-pure-proofs
            math-computational
            math-optimization
            math-linear-algebra
            math-probability-models
            math-cryptography
            math-literature-track
            math-formal-proof
            math-computation-reproducible
            math-teaching-problem-set
            math-grant-structure
            math-presentation-beamer
            math-paper-collaboration
        Physics
            physics-quantum
            physics-classical
            physics-thermo
            physics-astro
            physics-literature-search
            physics-experimental-notebook
            physics-simulation-setup
            physics-data-analysis-root
            physics-writing-revtex
            physics-talk-design
            physics-career-postdoc
            physics-reproducibility-archive
        Quant Finance
            quant-factors
            quant-backtest
            quant-derivatives-pricing
            quant-portfolio-opt
            quant-credit-risk
            quant-market-micro
            quant-risk-modeling
        General Finance
            finance-corporate-val
            finance-dcf
            finance-portfolio-theory
        Web3
            web3-smart-contracts
            web3-tokenomics
            web3-consensus
            web3-l2-scaling
            web3-defi
            web3-governance
        Database
            db-relational-design
            db-nosql-modeling
            db-query-optimization
        CS
            cs-algorithms
            cs-complexity-analysis
            cs-computability
            cs-data-structures
        Documentation
            docs-adrs
            docs-knowledge-base
            docs-technical-writing
        Research
            research-literature-review
            research-data-archiving
            scientific-hypothesis
        Professional Research
            pro-market-analysis
```

### 2.2 Tabla por categorías

#### Core flow

| Skill | Propósito |
|---|---|
| `ask-to` | Enrutar al siguiente paso adecuado |
| `grill` / `grilling` / `grill-me` / `grill-with-docs` | Afinar planes mediante entrevista |
| `project-development` | Evaluar la forma del proyecto y su punto de partida |
| `context-pack` | Construir un context pack mínimo y fresco |
| `work-item-router` | Forzar la lectura del índice de gobernanza antes de enrutar |
| `domain-modeling` | Construir y afinar el modelo de dominio |
| `codebase-design` | Diseñar módulos profundos y seams |
| `to-spec` | Convertir una conversación en una spec publicada |
| `to-tickets` | Descomponer un plan en tickets tracer-bullet |
| `implement` | Implementar trabajo desde una spec o tickets |
| `publish-open-pr` | Abrir un PR desde una rama de issue |
| `issue-operations` | Crear, actualizar, comentar, etiquetar, asignar o cerrar items del issue tracker con evidencia |
| `pr-operations` | Crear o actualizar PRs, comentarios, etiquetas y solicitudes de revisión con evidencia de validación |
| `review-pr` | Revisar un PR contra los ejes Standards y Spec |
| `review-fix-loop` | Orquestar el ciclo de reparación de revisión |
| `plan-review-fixes` | Convertir hallazgos de revisión en un plan de remediación |
| `implement-review-fixes` | Aplicar las correcciones planificadas de la revisión |
| `ship-subissue` | Fusionar un PR limpio y cerrar el issue vinculado |

#### Quality and governance

| Skill | Propósito |
|---|---|
| `skill-audit` | Auditar bundle, lockfile y paridad de symlinks |
| `evaluate-skill` | Evaluar un skill contra escenarios fijos |
| `lockfile-maintenance` | Reconciliar `skills-lock.json` con los archivos de skills canónicos |
| `skill-quality-gate` | Ejecutar e interpretar compuertas de schema, semántica, ruteo, placeholder y side-effects |
| `workflow-fixture-author` | Autorar fixtures deterministas de escenario y comportamiento |
| `side-effect-auditor` | Auditar declaraciones de side-effect, riesgo, trust tier y dependencias |
| `knowledge-curator` | Mantener coherentes el contexto y los ADRs |
| `writing-great-skills` | Vocabulario y principios para escribir skills |
| `execution-policy` | Decidir si una acción de skill está permitida |
| `docs-management` | Mantener la documentación alineada con la forma del proyecto |
| `project-viability` | Evaluar viabilidad, funcionalidad y escalabilidad contra `CONTEXT.md` y ADRs |
| `triage` | Clasificar issues y PRs en estados duraderos |
| `make-project` | Crear y configurar GitHub Projects |
| `setup-quirk-skills` | Configurar el repo para flujos quirk |

#### Platform

| Skill | Propósito |
|---|---|
| `frontend-design` | Interfaces frontend de grado producción |
| `design-system` | Tokens UI reutilizables y componentes |
| `webapp-testing` | Estrategia de prueba para aplicaciones web |
| `api-design` | Seam API pequeña y durable |
| `api-contracts` | Contratos de request/response y versionado |
| `auth` | Seam de autenticación y autorización |
| `deployment` | Seam de build, release y rollback |
| `release-management` | Tren de release y handoff de CI |
| `observability` | Logs, métricas, traces, SLIs, SLOs, dashboards, alertas, runbooks |
| `performance` | Latencia, throughput, cuellos de botella, planificación de capacidad |
| `system-design` | Arquitectura end-to-end, escalado, fiabilidad |
| `testing` | Estrategia de pruebas y seams |
| `db-migrations` | Secuenciación segura de cambios de schema |

#### Stack specializations

| Skill | Superficie |
|---|---|
| `nextjs` | Rutas Next.js, seams server/client |
| `react` | Estructura de componentes React y estado |
| `vercel` | Deployment y runtime en Vercel |
| `postgres` | Schema y queries PostgreSQL |
| `search` | Indexación y relevancia en búsquedas |
| `backend-queues` | Jobs en background, colas, reintentos, idempotencia |
| `mobile` | Restricciones de dispositivo, comportamiento offline |
| `payments` | Flujos de pago, reconciliación, rollback |

#### Support

| Skill | Propósito |
|---|---|
| `artifact-handoff` | Transferir artefactos estructurados entre skills |
| `handoff` | Compactar una conversación en un documento de handoff |
| `prototype` | Construir un prototype desechable para responder una pregunta de diseño |
| `research` | Investigar una pregunta contra fuentes primarias |
| `tdd` | Desarrollo guiado por pruebas |
| `diagnosing-bugs` | Loop de diagnóstico para bugs difíciles |
| `resolving-merge-conflicts` | Resolver estado de rama bloqueado o en conflicto |
| `capability-router` | Enrutar trabajo por capacidades declaradas |
| `code-review` | Revisar cambios contra Standards y Spec |
| `wayfinder` | Planificar trabajo grande como un mapa de tickets de decisión |
| `writing-great-skills` | Referencia para escribir y editar skills |

#### AI/ML

| Skill | Subcampo |
|---|---|
| `ai-ml-pipeline` | Diseño de pipeline ML (datos, modelo, eval, deploy) |
| `ai-prompt-engineering` | Diseño de prompts para LLM y evaluación |
| `ai-model-evaluation` | Métricas, equidad, robustez, explicabilidad |
| `ai-time-series-forecasting` | Forecasting (ARIMA, Prophet, LSTM, Transformer) |

#### Security

| Skill | Subcampo |
|---|---|
| `sec-security-audit` | Auditoría de código, dependencias y secretos |
| `sec-threat-modeling` | Threat modeling STRIDE / ATT&CK |
| `sec-privacy-engineering` | Diseño de cumplimiento GDPR / CCPA / HIPAA |
| `sec-cryptography-applied` | Cifrado, firmas, gestión de claves, TLS |

#### DevOps

| Skill | Subcampo |
|---|---|
| `devops-k8s-orchestration` | Arquitectura y políticas Kubernetes |
| `devops-ci-cd-pipeline` | Diseño de pipeline CI/CD y rollback |
| `devops-terraform-iac` | Infraestructura como Código |
| `devops-feature-flags` | Feature flags, rollouts graduales, kill switches |

#### Data Engineering

| Skill | Subcampo |
|---|---|
| `data-etl-pipeline` | Diseño ETL / ELT |
| `data-warehouse-modeling` | Esquemas star / snowflake / OBT |
| `data-streaming` | Streaming con Kafka / Kinesis / Flink |

#### Product

| Skill | Subcampo |
|---|---|
| `prod-prd-writing` | PRD, historias de usuario, criterios de aceptación |
| `prod-ab-testing` | Diseño de tests A/B (potencia, métricas, rollback) |
| `prod-okr-planning` | Ciclos OKR (objetivos, key results, iniciativas) |

#### Math

| Skill | Subcampo |
|---|---|
| `math-pure-proofs` | Pruebas de matemática pura (teoría de números, álgebra, análisis) |
| `math-computational` | Computación numérica / simbólica |
| `math-optimization` | Optimización (LP, convexa, MIP, combinatoria) |
| `math-linear-algebra` | Descomposiciones (SVD, eigendecomposición, mínimos cuadrados) |
| `math-probability-models` | Distribuciones de probabilidad, procesos estocásticos |
| `math-cryptography` | Primitivas criptográficas y supuestos de dureza |
| `math-literature-track` | arXiv, MathSciNet, alertas de citación |
| `math-formal-proof` | Desarrollo de pruebas en Lean / Coq / Isabelle / Agda |
| `math-computation-reproducible` | SymPy / Mathematica / Magma / Sage / Julia + contenedor |
| `math-teaching-problem-set` | Diseño de problem sets / exámenes + rúbrica |
| `math-grant-structure` | Borrado de propuestas NSF / ERC / Simons |
| `math-presentation-beamer` | Beamer / TikZ / notas del speaker |
| `math-paper-collaboration` | Colaboración Overleaf / GitHub + paquete arXiv |

#### Physics

| Skill | Subcampo |
|---|---|
| `physics-quantum` | Mecánica cuántica, notación de Dirac, medición |
| `physics-classical` | Mecánica Newton / Lagrangiana / Hamiltoniana |
| `physics-thermo` | Termodinámica, ciclos, entropía, transiciones de fase |
| `physics-astro` | Astrofísica, dinámica estelar, cosmología |
| `physics-literature-search` | arXiv hep-th/cond-mat/astro-ph + INSPIRE + ADS |
| `physics-experimental-notebook` | Cuaderno de lab / datos FAIR / calibración |
| `physics-simulation-setup` | GEANT4, LAMMPS, VASP, QuTiP en contenedor |
| `physics-data-analysis-root` | ROOT / pandas / uproot + calibración / errores |
| `physics-writing-revtex` | Formato RevTeX / APS / IOP / AIP |
| `physics-talk-design` | Seminario / póster / charla pública |
| `physics-career-postdoc` | Postdoc / facultad / solicitudes de grant |
| `physics-reproducibility-archive` | Zenodo DOI + GitHub release + checklist FAIR |

#### Quant Finance

| Skill | Subcampo |
|---|---|
| `quant-factors` | Construcción de factores cuantitativos (momentum, value, carry) |
| `quant-backtest` | Auditoría de backtest (sesgos, costos, out-of-sample) |
| `quant-derivatives-pricing` | Pricing de opciones / exóticos, Greeks, calibración |
| `quant-portfolio-opt` | Optimización de portafolio (mean-variance, risk-parity, factor) |
| `quant-credit-risk` | PD/LGD/EAD, distribución de pérdidas de portafolio, estrés |
| `quant-market-micro` | Microestructura, costos de ejecución, ejecución óptima |
| `quant-risk-modeling` | VaR / CVaR / drawdown / stress testing |

#### General Finance

| Skill | Subcampo |
|---|---|
| `finance-corporate-val` | Valoración corporativa (DCF, múltiplos, sum-of-parts) |
| `finance-dcf` | Flujo de caja descontado (forecast, WACC, sensibilidad) |
| `finance-portfolio-theory` | MPT, CAPM, APT, atribución de desempeño |

#### Web3

| Skill | Subcampo |
|---|---|
| `web3-smart-contracts` | Diseño de contratos, auditoría de seguridad, gas, upgrade |
| `web3-tokenomics` | Economía de tokens, emisión, incentivos, gobernanza |
| `web3-consensus` | Análisis de consenso (PoW, PoS, BFT, finalidad) |
| `web3-l2-scaling` | Rollups, validiums, DA, throughput / costo |
| `web3-defi` | AMM, lending, stablecoins, riesgo de composabilidad |
| `web3-governance` | Gobernanza on-chain / off-chain, votación, ataques |

#### Database

| Skill | Subcampo |
|---|---|
| `db-relational-design` | Schema, claves, índices, normalización, migraciones |
| `db-nosql-modeling` | Document / key-value / wide-column / graph / time-series |
| `db-query-optimization` | Optimización de queries, índices, planes de ejecución |

#### CS

| Skill | Subcampo |
|---|---|
| `cs-algorithms` | Diseño de algoritmos, corrección, análisis de complejidad |
| `cs-complexity-analysis` | Análisis de complejidad algorítmica |
| `cs-computability` | Decidibilidad, reducciones, reconocibilidad |
| `cs-data-structures` | Diseño y análisis de estructuras de datos |

#### Documentation

| Skill | Subcampo |
|---|---|
| `docs-adrs` | Architecture Decision Records |
| `docs-knowledge-base` | Base de conocimiento del repositorio |
| `docs-technical-writing` | Redacción técnica clara y mantenible |

#### Research

| Skill | Subcampo |
|---|---|
| `research-literature-review` | Revisión sistemática de literatura |
| `research-data-archiving` | Archivado de datos de investigación |
| `scientific-hypothesis` | Formulación de hipótesis científicas |

#### Professional Research

| Skill | Subcampo |
|---|---|
| `pro-market-analysis` | Análisis de mercado profesional (TAM / SAM / SOM) |

---

## 3. Anatomía de un skill canónico

Un **canonical skill** es una carpeta bajo `.agents/skills/` que cumple con una estructura mínima y un contrato de metadata. A continuación se desglosan sus partes.

### 3.1 Estructura de archivos

```text
.agents/skills/<domain>/<skill-name>/
├── SKILL.md              # Entry point obligatorio
├── skills-contract.json  # Contrato de capabilities, inputs, outputs, sideEffects, risk, trustTier, Boundary
└── references/           # (Opcional) Artefactos auxiliares: plantillas, fixtures, ejemplos
```

### 3.2 Frontmatter de `SKILL.md`

Todo `SKILL.md` comienza con un bloque YAML frontmatter:

```yaml
---
name: <skill-name>
description: <qué hace y cuándo usarlo>
capabilities:
  - <capacidad 1>
  - <capacidad 2>
inputs:
  - <entrada 1>
outputs:
  - <salida 1>
sideEffects:
  - <efecto secundario>
stopCondition:
  - <condición de parada>
risk: low | medium | high
trustTier: 1 | 2 | 3 | 4
maxIterations: <número o null>
---
```

**Reglas clave:**
- `name` debe coincidir exactamente con el nombre de la carpeta.
- `description` debe declarar qué hace el skill y cuándo debe invocarse.
- `risk` no puede ser `low` si el skill escribe código, estado de tracker, ramas, PRs o docs fuera de un ámbito puramente local y explícitamente harmless.
- `trustTier` debe alinearse con `risk`:
  - **Tier 1:** solo metadata / ruteo (`ask-to`, `capability-router`).
  - **Tier 2:** análisis de solo lectura o documentación (`review-pr`, `research`, `domain-modeling`).
  - **Tier 3:** escritura local supervisada (`implement`, `tdd`, `to-spec`, `plan-review-fixes`).
  - **Tier 4:** escritura remota autónoma (`publish-open-pr`, `ship-subissue`, `review-fix-loop`).
- `maxIterations` es obligatorio en cualquier skill cuyo cuerpo contenga un bucle explícito o implícito.

### 3.3 Cuerpo del documento

El cuerpo de `SKILL.md` debe seguir esta forma:

1. **Propósito y límite:** qué hace el skill y qué no hace.
2. **Contrato (Contract):** sección para skills no triviales que describe inputs, outputs y criterios de completitud verificables.
3. **Pasos ordenados:** solo cuando la secuencia importa.
4. **Criterios de finalización:** condiciones comprobables que indican que el skill ha terminado.
5. **Referencias:** detalles específicos de modo o plantillas se empujan a archivos en `references/` para no inflar `SKILL.md`.

### 3.4 Plantillas y artefactos

- Las plantillas propiedad de un skill se almacenan dentro del propio skill (generalmente en `references/`).
- El índice del repositorio actúa como mapa, no como contrato.
- Los artefactos publicados no deben contener placeholders.
- Los ejemplos solo se permiten cuando son genéricos o están claramente marcados como ejemplos.

---

## 4. Vista canónica vs. vista de compatibilidad

El bundle se almacena en una **ubicación canónica** y se expone a consumidores externos mediante una **vista de compatibilidad**.

```mermaid
flowchart LR
    A[Canonical skill] --> B[SKILL.md]
    A --> C[skills-lock.json]
    D[Compatibility view] --> E[.claude/skills/ symlinks]
    E --> A
```

### 4.1 Vista canónica

- **Ruta:** `.agents/skills/<domain>/<skill-name>/SKILL.md`
- **Propósito:** Es la fuente de verdad real. Contiene el `SKILL.md`, el `skills-contract.json` y cualquier referencia auxiliar.
- **Inventario:** Se registra en `skills-lock.json`, que incluye el hash de cada `SKILL.md` canónico.
- **Validación:** El script `check-all.mjs` valida paridad, cobertura de lockfile y semántica.

### 4.2 Vista de compatibilidad

- **Ruta:** `.claude/skills/<skill-name>` (symlink)
- **Propósito:** Exponer los skills canónicos a herramientas o agentes que esperan la disposición plana `.claude/skills/`.
- **Mantenimiento:** Cada symlink apunta directamente a su skill canónico. Cuando un skill se renombra, mueve o elimina, el symlink debe actualizarse en consecuencia.

### 4.3 Reglas de sincronización

1. Nunca editar un skill a través de `.claude/skills/`. Editar siempre en `.agents/skills/`.
2. Después de cualquier cambio, ejecutar `check-all.mjs` para confirmar que los symlinks y el lockfile están al día.
3. Si un skill se elimina del bundle, su symlink de compatibilidad también debe eliminarse.

---

## 5. Inventario de skills

A continuación se presenta el inventario completo de los 189 skills canónicos. La tabla incluye nombre, ruta canónica, categoría, madurez y estado.

> **Nota:** La tabla completa se genera a partir de `.agents/skills/` y se valida contra `skills-lock.json`.

| Skill | Ruta canónica | Categoría | Riesgo | Trust Tier | Madurez | Estado |
|---|---|---|---|---|---|---|
| `accessibility` | `.agents/skills/accessibility/accessibility/SKILL.md` | `accessibility` | `low` | `1` | `stable` | `ok` |
| `accessibility-design` | `.agents/skills/accessibility/accessibility-design/SKILL.md` | `accessibility` | `low` | `1` | `stable` | `ok` |
| `accessibility-testing` | `.agents/skills/accessibility/accessibility-testing/SKILL.md` | `accessibility` | `low` | `1` | `stable` | `ok` |
| `execution-policy` | `.agents/skills/auxiliary/execution-policy/SKILL.md` | `auxiliary` | `low` | `1` | `experimental` | `ok` |
| `integration-playground` | `.agents/skills/auxiliary/integration-playground/SKILL.md` | `auxiliary` | `low` | `2` | `experimental` | `ok` |
| `interactive-tutorial-builder` | `.agents/skills/auxiliary/interactive-tutorial-builder/SKILL.md` | `auxiliary` | `low` | `2` | `experimental` | `ok` |
| `setup-quirk-skills` | `.agents/skills/auxiliary/setup-quirk-skills/SKILL.md` | `auxiliary` | `medium` | `3` | `stable` | `ok` |
| `backend-architecture` | `.agents/skills/backend/backend-architecture/SKILL.md` | `backend` | `low` | `1` | `stable` | `ok` |
| `backend-caching` | `.agents/skills/backend/backend-caching/SKILL.md` | `backend` | `low` | `1` | `stable` | `ok` |
| `backend-queues` | `.agents/skills/backend/backend-queues/SKILL.md` | `backend` | `low` | `1` | `stable` | `ok` |
| `microservices` | `.agents/skills/backend/microservices/SKILL.md` | `backend` | `low` | `1` | `stable` | `ok` |
| `cms-access-control` | `.agents/skills/cms/cms-access-control/SKILL.md` | `cms` | `low` | `1` | `stable` | `ok` |
| `cms-architecture` | `.agents/skills/cms/cms-architecture/SKILL.md` | `cms` | `low` | `1` | `stable` | `ok` |
| `cms-content-strategy` | `.agents/skills/cms/cms-content-strategy/SKILL.md` | `cms` | `low` | `1` | `stable` | `ok` |
| `localization` | `.agents/skills/cms/localization/SKILL.md` | `cms` | `low` | `1` | `stable` | `ok` |
| `compiler-design` | `.agents/skills/compilers/compiler-design/SKILL.md` | `compilers` | `low` | `1` | `stable` | `ok` |
| `compiler-testing` | `.agents/skills/compilers/compiler-testing/SKILL.md` | `compilers` | `low` | `1` | `stable` | `ok` |
| `compilers` | `.agents/skills/compilers/compilers/SKILL.md` | `compilers` | `low` | `1` | `stable` | `ok` |
| `cs-complexity-analysis` | `.agents/skills/cs/cs-complexity-analysis/SKILL.md` | `cs` | `low` | `1` | `stable` | `ok` |
| `cs-computability` | `.agents/skills/cs/cs-computability/SKILL.md` | `cs` | `low` | `1` | `stable` | `ok` |
| `cs-data-structures` | `.agents/skills/cs/cs-data-structures/SKILL.md` | `cs` | `low` | `1` | `stable` | `ok` |
| `db-migrations` | `.agents/skills/db/db-migrations/SKILL.md` | `db` | `low` | `1` | `stable` | `ok` |
| `db-query-optimization` | `.agents/skills/db/db-query-optimization/SKILL.md` | `db` | `low` | `1` | `stable` | `ok` |
| `code-review` | `.agents/skills/delivery/code-review/SKILL.md` | `delivery` | `low` | `1` | `stable` | `ok` |
| `contribution-workflow-optimizer` | `.agents/skills/delivery/contribution-workflow-optimizer/SKILL.md` | `delivery` | `low` | `1` | `experimental` | `ok` |
| `diagnosing-bugs` | `.agents/skills/delivery/diagnosing-bugs/SKILL.md` | `delivery` | `low` | `1` | `stable` | `ok` |
| `implement` | `.agents/skills/delivery/implement/SKILL.md` | `delivery` | `medium` | `3` | `stable` | `ok` |
| `implement-review-fixes` | `.agents/skills/delivery/implement-review-fixes/SKILL.md` | `delivery` | `medium` | `3` | `stable` | `ok` |
| `plan-review-fixes` | `.agents/skills/delivery/plan-review-fixes/SKILL.md` | `delivery` | `medium` | `3` | `stable` | `ok` |
| `prototype` | `.agents/skills/delivery/prototype/SKILL.md` | `delivery` | `low` | `1` | `stable` | `ok` |
| `research` | `.agents/skills/delivery/research/SKILL.md` | `delivery` | `low` | `2` | `stable` | `ok` |
| `resolving-merge-conflicts` | `.agents/skills/delivery/resolving-merge-conflicts/SKILL.md` | `delivery` | `medium` | `3` | `stable` | `ok` |
| `review-fix-loop` | `.agents/skills/delivery/review-fix-loop/SKILL.md` | `delivery` | `medium` | `3` | `stable` | `ok` |
| `review-pr` | `.agents/skills/delivery/review-pr/SKILL.md` | `delivery` | `low` | `1` | `stable` | `ok` |
| `tdd` | `.agents/skills/delivery/tdd/SKILL.md` | `delivery` | `low` | `1` | `stable` | `ok` |
| `testing` | `.agents/skills/delivery/testing/SKILL.md` | `delivery` | `low` | `1` | `stable` | `ok` |
| `webapp-testing` | `.agents/skills/delivery/webapp-testing/SKILL.md` | `delivery` | `low` | `1` | `stable` | `ok` |
| `docs-knowledge-base` | `.agents/skills/docs/docs-knowledge-base/SKILL.md` | `docs` | `low` | `1` | `stable` | `ok` |
| `docs-technical-writing` | `.agents/skills/docs/docs-technical-writing/SKILL.md` | `docs` | `low` | `1` | `stable` | `ok` |
| `improve-codebase-architecture` | `.agents/skills/engineering/improve-codebase-architecture/SKILL.md` | `engineering` | `low` | `2` | `experimental` | `ok` |
| `agent-canvas` | `.agents/skills/foundation/agent-canvas/SKILL.md` | `foundation` | `low` | `2` | `experimental` | `ok` |
| `agent-observability` | `.agents/skills/foundation/agent-observability/SKILL.md` | `foundation` | `low` | `2` | `experimental` | `ok` |
| `api-design` | `.agents/skills/foundation/api-design/SKILL.md` | `foundation` | `low` | `1` | `stable` | `ok` |
| `codebase-design` | `.agents/skills/foundation/codebase-design/SKILL.md` | `foundation` | `low` | `1` | `stable` | `ok` |
| `context-engine` | `.agents/skills/foundation/context-engine/SKILL.md` | `foundation` | `low` | `2` | `experimental` | `ok` |
| `domain-modeling` | `.agents/skills/foundation/domain-modeling/SKILL.md` | `foundation` | `low` | `1` | `stable` | `ok` |
| `mcp-server` | `.agents/skills/foundation/mcp-server/SKILL.md` | `foundation` | `medium` | `3` | `experimental` | `ok` |
| `observability` | `.agents/skills/foundation/observability/SKILL.md` | `foundation` | `low` | `1` | `stable` | `ok` |
| `subagent-swarm` | `.agents/skills/foundation/subagent-swarm/SKILL.md` | `foundation` | `medium` | `3` | `experimental` | `ok` |
| `design-system` | `.agents/skills/frontend/design-system/SKILL.md` | `frontend` | `low` | `1` | `stable` | `ok` |
| `frontend-design` | `.agents/skills/frontend/frontend-design/SKILL.md` | `frontend` | `low` | `1` | `stable` | `ok` |
| `mobile` | `.agents/skills/frontend/mobile/SKILL.md` | `frontend` | `low` | `1` | `stable` | `ok` |
| `nextjs` | `.agents/skills/frontend/nextjs/SKILL.md` | `frontend` | `low` | `1` | `experimental` | `ok` |
| `react` | `.agents/skills/frontend/react/SKILL.md` | `frontend` | `low` | `1` | `stable` | `ok` |
| `api-contracts` | `.agents/skills/integrations/api-contracts/SKILL.md` | `integrations` | `low` | `1` | `stable` | `ok` |
| `auth` | `.agents/skills/integrations/auth/SKILL.md` | `integrations` | `low` | `1` | `stable` | `ok` |
| `issue-operations` | `.agents/skills/integrations/issue-operations/SKILL.md` | `integrations` | `medium` | `3` | `stable` | `ok` |
| `payments` | `.agents/skills/integrations/payments/SKILL.md` | `integrations` | `low` | `1` | `stable` | `ok` |
| `pr-operations` | `.agents/skills/integrations/pr-operations/SKILL.md` | `integrations` | `medium` | `3` | `stable` | `ok` |
| `search` | `.agents/skills/integrations/search/SKILL.md` | `integrations` | `low` | `1` | `stable` | `ok` |
| `iot-embedded` | `.agents/skills/iot/iot-embedded/SKILL.md` | `iot` | `low` | `1` | `stable` | `ok` |
| `networking` | `.agents/skills/networking/networking/SKILL.md` | `networking` | `low` | `1` | `stable` | `ok` |
| `networking-protocols` | `.agents/skills/networking/networking-protocols/SKILL.md` | `networking` | `low` | `1` | `stable` | `ok` |
| `networking-security` | `.agents/skills/networking/networking-security/SKILL.md` | `networking` | `low` | `1` | `stable` | `ok` |
| `os-kernel` | `.agents/skills/os/os-kernel/SKILL.md` | `os` | `low` | `1` | `stable` | `ok` |
| `os-memory` | `.agents/skills/os/os-memory/SKILL.md` | `os` | `low` | `1` | `stable` | `ok` |
| `os-processes` | `.agents/skills/os/os-processes/SKILL.md` | `os` | `low` | `1` | `stable` | `ok` |
| `professional-communication` | `.agents/skills/professional/professional-communication/SKILL.md` | `professional` | `low` | `1` | `stable` | `ok` |
| `professional-project-management` | `.agents/skills/professional/professional-project-management/SKILL.md` | `professional` | `low` | `1` | `stable` | `ok` |
| `docs-management` | `.agents/skills/project/docs-management/SKILL.md` | `project` | `low` | `1` | `stable` | `ok` |
| `make-project` | `.agents/skills/project/make-project/SKILL.md` | `project` | `medium` | `3` | `stable` | `ok` |
| `project-development` | `.agents/skills/project/project-development/SKILL.md` | `project` | `low` | `1` | `stable` | `ok` |
| `project-viability` | `.agents/skills/project/project-viability/SKILL.md` | `project` | `low` | `1` | `stable` | `ok` |
| `to-spec` | `.agents/skills/project/to-spec/SKILL.md` | `project` | `medium` | `3` | `stable` | `ok` |
| `to-tickets` | `.agents/skills/project/to-tickets/SKILL.md` | `project` | `medium` | `3` | `stable` | `ok` |
| `performance-testing` | `.agents/skills/qa/performance-testing/SKILL.md` | `qa` | `low` | `1` | `stable` | `ok` |
| `qa-automation` | `.agents/skills/qa/qa-automation/SKILL.md` | `qa` | `low` | `1` | `stable` | `ok` |
| `qa-manual-testing` | `.agents/skills/qa/qa-manual-testing/SKILL.md` | `qa` | `low` | `1` | `stable` | `ok` |
| `qa-security-testing` | `.agents/skills/qa/qa-security-testing/SKILL.md` | `qa` | `low` | `1` | `stable` | `ok` |
| `research-data-archiving` | `.agents/skills/research/research-data-archiving/SKILL.md` | `research` | `low` | `1` | `stable` | `ok` |
| `research-literature-review` | `.agents/skills/research/research-literature-review/SKILL.md` | `research` | `low` | `1` | `stable` | `ok` |
| `artifact-handoff` | `.agents/skills/routing/artifact-handoff/SKILL.md` | `routing` | `low` | `1` | `stable` | `ok` |
| `ask-to` | `.agents/skills/routing/ask-to/SKILL.md` | `routing` | `low` | `1` | `stable` | `ok` |
| `capability-router` | `.agents/skills/routing/capability-router/SKILL.md` | `routing` | `low` | `1` | `experimental` | `ok` |
| `context-pack` | `.agents/skills/routing/context-pack/SKILL.md` | `routing` | `low` | `1` | `experimental` | `ok` |
| `grill` | `.agents/skills/routing/grill/SKILL.md` | `routing` | `low` | `1` | `stable` | `ok` |
| `grill-me` | `.agents/skills/routing/grill-me/SKILL.md` | `routing` | `low` | `1` | `experimental` | `ok` |
| `grill-with-docs` | `.agents/skills/routing/grill-with-docs/SKILL.md` | `routing` | `low` | `2` | `experimental` | `ok` |
| `grilling` | `.agents/skills/routing/grilling/SKILL.md` | `routing` | `low` | `1` | `stable` | `ok` |
| `handoff` | `.agents/skills/routing/handoff/SKILL.md` | `routing` | `low` | `2` | `stable` | `ok` |
| `knowledge-curator` | `.agents/skills/routing/knowledge-curator/SKILL.md` | `routing` | `low` | `2` | `experimental` | `ok` |
| `publish-open-pr` | `.agents/skills/routing/publish-open-pr/SKILL.md` | `routing` | `medium` | `3` | `stable` | `ok` |
| `ship-subissue` | `.agents/skills/routing/ship-subissue/SKILL.md` | `routing` | `high` | `4` | `stable` | `ok` |
| `triage` | `.agents/skills/routing/triage/SKILL.md` | `routing` | `medium` | `3` | `experimental` | `ok` |
| `wayfinder` | `.agents/skills/routing/wayfinder/SKILL.md` | `routing` | `low` | `1` | `experimental` | `ok` |
| `work-item-router` | `.agents/skills/routing/work-item-router/SKILL.md` | `routing` | `low` | `1` | `experimental` | `ok` |
| `performance` | `.agents/skills/platform/performance/performance/SKILL.md` | `platform` | `low` | `1` | `stable` | `ok` |
| `system-design` | `.agents/skills/platform/system-design/system-design/SKILL.md` | `platform` | `low` | `1` | `stable` | `ok` |
| `evaluate-skill` | `.agents/skills/skill-dev/evaluate-skill/SKILL.md` | `skill-dev` | `low` | `1` | `experimental` | `ok` |
| `lockfile-maintenance` | `.agents/skills/skill-dev/lockfile-maintenance/SKILL.md` | `skill-dev` | `low` | `2` | `stable` | `ok` |
| `rule-cataloger` | `.agents/skills/skill-dev/rule-cataloger/SKILL.md` | `skill-dev` | `low` | `2` | `experimental` | `ok` |
| `side-effect-auditor` | `.agents/skills/skill-dev/side-effect-auditor/SKILL.md` | `skill-dev` | `low` | `1` | `stable` | `ok` |
| `skill-audit` | `.agents/skills/skill-dev/skill-audit/SKILL.md` | `skill-dev` | `low` | `1` | `experimental` | `ok` |
| `skill-creator` | `.agents/skills/skill-dev/skill-creator/SKILL.md` | `skill-dev` | `medium` | `3` | `stable` | `ok` |
| `skill-dependency-graph` | `.agents/skills/skill-dev/skill-dependency-graph/SKILL.md` | `skill-dev` | `low` | `1` | `experimental` | `ok` |
| `skill-diff-analyzer` | `.agents/skills/skill-dev/skill-diff-analyzer/SKILL.md` | `skill-dev` | `low` | `1` | `experimental` | `ok` |
| `skill-performance-metrics` | `.agents/skills/skill-dev/skill-performance-metrics/SKILL.md` | `skill-dev` | `low` | `1` | `experimental` | `ok` |
| `skill-promoter` | `.agents/skills/skill-dev/skill-promoter/SKILL.md` | `skill-dev` | `medium` | `3` | `stable` | `ok` |
| `skill-quality-gate` | `.agents/skills/skill-dev/skill-quality-gate/SKILL.md` | `skill-dev` | `low` | `1` | `stable` | `ok` |
| `skill-sandbox` | `.agents/skills/skill-dev/skill-sandbox/SKILL.md` | `skill-dev` | `low` | `1` | `stable` | `ok` |
| `skill-template-generator` | `.agents/skills/skill-dev/skill-template-generator/SKILL.md` | `skill-dev` | `low` | `2` | `experimental` | `ok` |
| `skill-testing-framework` | `.agents/skills/skill-dev/skill-testing-framework/SKILL.md` | `skill-dev` | `low` | `1` | `stable` | `ok` |
| `skill-tutor` | `.agents/skills/skill-dev/skill-tutor/SKILL.md` | `skill-dev` | `low` | `2` | `stable` | `ok` |
| `workflow-fixture-author` | `.agents/skills/skill-dev/workflow-fixture-author/SKILL.md` | `skill-dev` | `low` | `2` | `stable` | `ok` |
| `writing-great-skills` | `.agents/skills/skill-dev/writing-great-skills/SKILL.md` | `skill-dev` | `low` | `1` | `experimental` | `ok` |
| `ai-ml-pipeline` | `.agents/skills/ai/ai-ml-pipeline/SKILL.md` | `ai` | `medium` | `3` | `experimental` | `ok` |
| `ai-model-evaluation` | `.agents/skills/ai/ai-model-evaluation/SKILL.md` | `ai` | `medium` | `3` | `experimental` | `ok` |
| `ai-prompt-engineering` | `.agents/skills/ai/ai-prompt-engineering/SKILL.md` | `ai` | `medium` | `3` | `experimental` | `ok` |
| `ai-time-series-forecasting` | `.agents/skills/ai/ai-time-series-forecasting/SKILL.md` | `ai` | `medium` | `3` | `experimental` | `ok` |
| `cs-algorithms` | `.agents/skills/cs/cs-algorithms/SKILL.md` | `cs` | `low` | `1` | `experimental` | `ok` |
| `data-etl-pipeline` | `.agents/skills/data/data-etl-pipeline/SKILL.md` | `data` | `medium` | `3` | `experimental` | `ok` |
| `data-streaming` | `.agents/skills/data/data-streaming/SKILL.md` | `data` | `medium` | `3` | `experimental` | `ok` |
| `data-warehouse-modeling` | `.agents/skills/data/data-warehouse-modeling/SKILL.md` | `data` | `low` | `1` | `experimental` | `ok` |
| `db-nosql-modeling` | `.agents/skills/db/db-nosql-modeling/SKILL.md` | `db` | `low` | `1` | `experimental` | `ok` |
| `db-relational-design` | `.agents/skills/db/db-relational-design/SKILL.md` | `db` | `low` | `1` | `experimental` | `ok` |
| `devops-ci-cd-pipeline` | `.agents/skills/devops/devops-ci-cd-pipeline/SKILL.md` | `devops` | `medium` | `3` | `experimental` | `ok` |
| `devops-feature-flags` | `.agents/skills/devops/devops-feature-flags/SKILL.md` | `devops` | `medium` | `3` | `experimental` | `ok` |
| `devops-k8s-orchestration` | `.agents/skills/devops/devops-k8s-orchestration/SKILL.md` | `devops` | `medium` | `3` | `experimental` | `ok` |
| `devops-terraform-iac` | `.agents/skills/devops/devops-terraform-iac/SKILL.md` | `devops` | `medium` | `3` | `experimental` | `ok` |
| `docs-adrs` | `.agents/skills/docs/docs-adrs/SKILL.md` | `docs` | `low` | `1` | `experimental` | `ok` |
| `finance-corporate-val` | `.agents/skills/finance/finance-corporate-val/SKILL.md` | `finance` | `low` | `1` | `experimental` | `ok` |
| `finance-dcf` | `.agents/skills/finance/finance-dcf/SKILL.md` | `finance` | `low` | `1` | `experimental` | `ok` |
| `finance-portfolio-theory` | `.agents/skills/finance/finance-portfolio-theory/SKILL.md` | `finance` | `low` | `1` | `experimental` | `ok` |
| `math-computation-reproducible` | `.agents/skills/math/math-computation-reproducible/SKILL.md` | `math` | `low` | `1` | `experimental` | `ok` |
| `math-computational` | `.agents/skills/math/math-computational/SKILL.md` | `math` | `low` | `1` | `experimental` | `ok` |
| `math-cryptography` | `.agents/skills/math/math-cryptography/SKILL.md` | `math` | `low` | `1` | `experimental` | `ok` |
| `math-formal-proof` | `.agents/skills/math/math-formal-proof/SKILL.md` | `math` | `low` | `1` | `experimental` | `ok` |
| `math-grant-structure` | `.agents/skills/math/math-grant-structure/SKILL.md` | `math` | `low` | `1` | `experimental` | `ok` |
| `math-linear-algebra` | `.agents/skills/math/math-linear-algebra/SKILL.md` | `math` | `low` | `1` | `experimental` | `ok` |
| `math-literature-track` | `.agents/skills/math/math-literature-track/SKILL.md` | `math` | `low` | `1` | `experimental` | `ok` |
| `math-optimization` | `.agents/skills/math/math-optimization/SKILL.md` | `math` | `low` | `1` | `experimental` | `ok` |
| `math-paper-collaboration` | `.agents/skills/math/math-paper-collaboration/SKILL.md` | `math` | `low` | `1` | `experimental` | `ok` |
| `math-presentation-beamer` | `.agents/skills/math/math-presentation-beamer/SKILL.md` | `math` | `low` | `1` | `experimental` | `ok` |
| `math-probability-models` | `.agents/skills/math/math-probability-models/SKILL.md` | `math` | `low` | `1` | `experimental` | `ok` |
| `math-pure-proofs` | `.agents/skills/math/math-pure-proofs/SKILL.md` | `math` | `low` | `1` | `experimental` | `ok` |
| `math-teaching-problem-set` | `.agents/skills/math/math-teaching-problem-set/SKILL.md` | `math` | `low` | `1` | `experimental` | `ok` |
| `physics-astro` | `.agents/skills/physics/physics-astro/SKILL.md` | `physics` | `low` | `1` | `experimental` | `ok` |
| `physics-career-postdoc` | `.agents/skills/physics/physics-career-postdoc/SKILL.md` | `physics` | `low` | `1` | `experimental` | `ok` |
| `physics-classical` | `.agents/skills/physics/physics-classical/SKILL.md` | `physics` | `low` | `1` | `experimental` | `ok` |
| `physics-data-analysis-root` | `.agents/skills/physics/physics-data-analysis-root/SKILL.md` | `physics` | `low` | `1` | `experimental` | `ok` |
| `physics-experimental-notebook` | `.agents/skills/physics/physics-experimental-notebook/SKILL.md` | `physics` | `low` | `1` | `experimental` | `ok` |
| `physics-literature-search` | `.agents/skills/physics/physics-literature-search/SKILL.md` | `physics` | `low` | `1` | `experimental` | `ok` |
| `physics-quantum` | `.agents/skills/physics/physics-quantum/SKILL.md` | `physics` | `low` | `1` | `experimental` | `ok` |
| `physics-reproducibility-archive` | `.agents/skills/physics/physics-reproducibility-archive/SKILL.md` | `physics` | `low` | `1` | `experimental` | `ok` |
| `physics-simulation-setup` | `.agents/skills/physics/physics-simulation-setup/SKILL.md` | `physics` | `low` | `1` | `experimental` | `ok` |
| `physics-talk-design` | `.agents/skills/physics/physics-talk-design/SKILL.md` | `physics` | `low` | `1` | `experimental` | `ok` |
| `physics-thermo` | `.agents/skills/physics/physics-thermo/SKILL.md` | `physics` | `low` | `1` | `experimental` | `ok` |
| `physics-writing-revtex` | `.agents/skills/physics/physics-writing-revtex/SKILL.md` | `physics` | `low` | `1` | `experimental` | `ok` |
| `pro-market-analysis` | `.agents/skills/professional/pro-market-analysis/SKILL.md` | `professional` | `low` | `1` | `experimental` | `ok` |
| `prod-ab-testing` | `.agents/skills/product/prod-ab-testing/SKILL.md` | `product` | `medium` | `3` | `experimental` | `ok` |
| `prod-okr-planning` | `.agents/skills/product/prod-okr-planning/SKILL.md` | `product` | `low` | `1` | `experimental` | `ok` |
| `prod-prd-writing` | `.agents/skills/product/prod-prd-writing/SKILL.md` | `product` | `low` | `1` | `experimental` | `ok` |
| `quant-backtest` | `.agents/skills/quant/quant-backtest/SKILL.md` | `quant` | `low` | `1` | `experimental` | `ok` |
| `quant-credit-risk` | `.agents/skills/quant/quant-credit-risk/SKILL.md` | `quant` | `low` | `1` | `experimental` | `ok` |
| `quant-derivatives-pricing` | `.agents/skills/quant/quant-derivatives-pricing/SKILL.md` | `quant` | `low` | `1` | `experimental` | `ok` |
| `quant-factors` | `.agents/skills/quant/quant-factors/SKILL.md` | `quant` | `low` | `1` | `experimental` | `ok` |
| `quant-market-micro` | `.agents/skills/quant/quant-market-micro/SKILL.md` | `quant` | `low` | `1` | `experimental` | `ok` |
| `quant-portfolio-opt` | `.agents/skills/quant/quant-portfolio-opt/SKILL.md` | `quant` | `low` | `1` | `experimental` | `ok` |
| `quant-risk-modeling` | `.agents/skills/quant/quant-risk-modeling/SKILL.md` | `quant` | `low` | `1` | `experimental` | `ok` |
| `scientific-hypothesis` | `.agents/skills/research/scientific-hypothesis/SKILL.md` | `research` | `low` | `1` | `experimental` | `ok` |
| `sec-cryptography-applied` | `.agents/skills/sec/sec-cryptography-applied/SKILL.md` | `sec` | `medium` | `3` | `experimental` | `ok` |
| `sec-privacy-engineering` | `.agents/skills/sec/sec-privacy-engineering/SKILL.md` | `sec` | `medium` | `3` | `experimental` | `ok` |
| `sec-security-audit` | `.agents/skills/sec/sec-security-audit/SKILL.md` | `sec` | `medium` | `3` | `experimental` | `ok` |
| `sec-threat-modeling` | `.agents/skills/sec/sec-threat-modeling/SKILL.md` | `sec` | `low` | `1` | `experimental` | `ok` |
| `web3-consensus` | `.agents/skills/web3/web3-consensus/SKILL.md` | `web3` | `low` | `1` | `experimental` | `ok` |
| `web3-defi` | `.agents/skills/web3/web3-defi/SKILL.md` | `web3` | `low` | `1` | `experimental` | `ok` |
| `web3-governance` | `.agents/skills/web3/web3-governance/SKILL.md` | `web3` | `low` | `1` | `experimental` | `ok` |
| `web3-l2-scaling` | `.agents/skills/web3/web3-l2-scaling/SKILL.md` | `web3` | `low` | `1` | `experimental` | `ok` |
| `web3-smart-contracts` | `.agents/skills/web3/web3-smart-contracts/SKILL.md` | `web3` | `medium` | `3` | `experimental` | `ok` |
| `web3-tokenomics` | `.agents/skills/web3/web3-tokenomics/SKILL.md` | `web3` | `low` | `1` | `experimental` | `ok` |
| `interaction-design` | `.agents/skills/ux/interaction-design/SKILL.md` | `ux` | `low` | `1` | `stable` | `ok` |
| `ux-accessibility` | `.agents/skills/ux/ux-accessibility/SKILL.md` | `ux` | `low` | `1` | `stable` | `ok` |
| `ux-prototyping` | `.agents/skills/ux/ux-prototyping/SKILL.md` | `ux` | `low` | `1` | `stable` | `ok` |
| `ux-research` | `.agents/skills/ux/ux-research/SKILL.md` | `ux` | `low` | `1` | `stable` | `ok` |
| `xr-development` | `.agents/skills/xr/xr-development/SKILL.md` | `xr` | `low` | `1` | `stable` | `ok` |
| `xr-interaction-design` | `.agents/skills/xr/xr-interaction-design/SKILL.md` | `xr` | `low` | `1` | `stable` | `ok` |
| `xr-performance` | `.agents/skills/xr/xr-performance/SKILL.md` | `xr` | `low` | `1` | `stable` | `ok` |

**Leyenda de estado:**
- `ok` = el skill canónico y su flat alias se resuelven limpios y la metadata requerida está presente.
- `metadata sparse` = el skill se resuelve pero tiene metadata intencionalmente antigua o transicional.
- `needs review` = existen problemas estructurales, de symlink o de metadata.

---

## 6. Skill Lab toolkit

El **Skill Lab** es el conjunto de herramientas compartido para crear, validar, explorar y medir skills. Se accede mediante el script `.agents/skills/platform/skill-lab.mjs` y es independiente de dependencias externas.

### 6.1 Comandos disponibles

```bash
node .agents/skills/platform/skill-lab.mjs template my-skill --domain testing
node .agents/skills/platform/skill-lab.mjs validate --json
node .agents/skills/platform/skill-lab.mjs graph --format mermaid
node .agents/skills/platform/skill-lab.mjs rules --json
node .agents/skills/platform/skill-lab.mjs diff old/SKILL.md new/SKILL.md
node .agents/skills/platform/skill-lab.mjs tutorial skill-tutor
node .agents/skills/platform/skill-lab.mjs metrics
node .agents/skills/platform/skill-lab.mjs playground
node .agents/skills/platform/skill-lab.mjs pr-check --base main
```

### 6.2 Skills del toolkit

| Skill | Propósito |
|---|---|
| `skill-creator` | Guía para crear skills efectivos |
| `skill-template-generator` | Generar un skill template interactivo y completo en el sandbox |
| `skill-testing-framework` | Validar estructura, contratos, dependencias, anti-patrones y ejecución aislada |
| `skill-dependency-graph` | Construir un grafo de dependencias entre skills |
| `rule-cataloger` | Extraer y clasificar reglas entre skills por tipo, frecuencia y área de aplicación |
| `skill-diff-analyzer` | Comparar versiones de skills y explicar impacto en contrato, dependencias y comportamiento |
| `lockfile-maintenance` | Detectar entradas faltantes, obsoletas, extrañas o con hash incorrecto en `skills-lock.json` |
| `skill-quality-gate` | Ejecutar e interpretar la compuerta de calidad del bundle |
| `workflow-fixture-author` | Autorar fixtures deterministas de escenario y comportamiento para skills |
| `side-effect-auditor` | Auditar side-effects, riesgo, trust tier y dependencias declaradas |
| `interactive-tutorial-builder` | Generar tutoriales interactivos con objetivos, ejercicios y checkpoints |
| `skill-performance-metrics` | Resumir duración de ejecución, tasa de éxito y evidencia de ejecución |
| `integration-playground` | Crear un entorno de fixtures desechable para ejercitar skills contra APIs locales |
| `contribution-workflow-optimizer` | Inspeccionar skills cambiadas y recomendar mejoras en estándares, docs, tests y ejemplos |

### 6.3 Flujo de trabajo típico

```mermaid
flowchart LR
    A[skill-creator] --> B[.skill-sandbox/]
    B --> C[skill-testing-framework]
    C --> D[skill-quality-gate]
    D --> E{¿aprueba?}
    E -->|no| B
    E -->|sí| F[.agents/skills/]
    F --> G[.claude/skills/ symlink]
```

---

## 7. Evolución y promoción de skills

Los skills no se agregan directamente al bundle canónico. Pasan por un ciclo de maduración que comienza en el **sandbox** y puede culminar en la **rama canónica**.

### 7.1 Ciclo de vida

```mermaid
flowchart LR
    A[.skill-sandbox/ skill-name] --> B[skill-lab.mjs validate]
    B --> C{¿pasa validación?}
    C -->|no| D[Corregir contract y metadata]
    D --> B
    C -->|sí| E[Promoción a .agents/skills/]
    E --> F[Crear .claude/skills/ symlink]
    F --> G[Actualizar skills-lock.json]
    G --> H[Actualizar provenance.md]
    H --> I[Actualizar skills-map.md]
    I --> J[Ejecutar check-all.mjs]
```

### 7.2 Promociones históricas

#### Primera promoción — 2026-09 (33 skills)

- **Origen:** `.skill-sandbox/` (experimental)
- **Resultado:** 33 skills promovidos a `.agents/skills/` con symlinks en `.claude/skills/`.
- **Validación:** Los 33 pasaron `skill-lab.mjs validate --json`; 2 skills de prueba preexistentes (`test-skill`, `test-workflow-improvements`) fallaron y fueron excluidos.
- **Categorías cubiertas:** Math (pura, aplicada, numérica, optimización, álgebra lineal, probabilidad, criptografía), Physics (cuántica, clásica, termo, astro), Quant Finance (factores, backtest, derivados, portfolio optimization, credit risk, market microstructure, risk, volatility), General Finance (DCF, corporate valuation, portfolio theory), Web3 (smart contracts, tokenomics, consensus, L2, DeFi, governance, privacy, DAOs), DB (relational, NoSQL, design, optimization, migration), SE (architecture, patterns, testing, DevOps, observability, security), CS (algorithms, complexity, distributed, formal methods), Documentation (ADR, audit, glossary, tech writing), Research (scientific hypothesis, experiment design, statistics, reproducibility), Professional Research (market analysis, competitive intel, user/product research).
- **Método:** Se agregaron contratos (capabilities, outputs, stopCondition, risk, trustTier, Boundary), se validó lote por lote y se promovió vía copia + symlink.

#### Segunda promoción — 2026-09 (15 skills: Math + Physics)

- **Origen:** `.skill-sandbox/` (experimental)
- **Resultado:** 15 skills promovidos.
- **Validación:** Los 15 pasaron `skill-lab.mjs validate --json`; 0 fallos.
- **Categorías:** Math (7: literature-track, formal-proof, computation-reproducible, teaching-problem-set, grant-structure, presentation-beamer, paper-collaboration); Physics (8: literature-search, experimental-notebook, simulation-setup, data-analysis-root, writing-revtex, talk-design, career-postdoc, reproducibility-archive).
- **Método:** Contratos completados, validados lote por lote, promovidos vía copia + symlink.

#### Tercera promoción — 2026-09 (19 skills: AI/ML, Security, DevOps, Data Eng, Product)

- **Origen:** `.skill-sandbox/` (experimental)
- **Resultado:** 19 skills promovidos.
- **Validación:** Los 19 pasaron `skill-lab.mjs validate --json`; 0 fallos.
- **Categorías:** AI/ML (4: ml-pipeline, prompt-engineering, model-evaluation, time-series-forecasting); Security (4: security-audit, threat-modeling, privacy-engineering, cryptography-applied); DevOps (5: k8s-orchestration, ci-cd-pipeline, sre-observability, terraform-iac, feature-flags); Data Eng (3: etl-pipeline, warehouse-modeling, streaming); Product (3: prd-writing, ab-testing, okr-planning).
- **Método:** Contratos completados, `trustTier` corregido (medium → 3), validados en lote, promovidos vía copia + symlink.

#### Expansión de operaciones y compuertas de calidad — 2026-09 (6 skills)

- **Origen:** endurecimiento canónico directo después de una auditoría de bundle.
- **Resultado:** 6 skills estables agregados: `issue-operations`, `pr-operations`, `lockfile-maintenance`, `skill-quality-gate`, `workflow-fixture-author`, `side-effect-auditor`.
- **Validación:** `check-all.mjs` pasó con 10/10 checks; cobertura de escenarios expandida de 5 a 8 fixtures.
- **Categorías:** Integrations (issue y PR operations) y Skill Dev (lockfile maintenance, quality gate interpretation, workflow fixture authoring, side-effect auditing).
- **Método:** preocupaciones operacionales repetidas fueron extraídas en skills explícitas con contrato, reglas, metadata de side-effect, requisitos de evidencia y cobertura de release-gate.

### 7.3 Reglas de mantenimiento

Cuando se agrega, renombra o retira un skill:

1. Actualizar `docs/agents/provenance.md`.
2. Actualizar `docs/agents/skills-map.md`.
3. Actualizar o agregar scenario fixtures bajo `.agents/skills/skill-dev/evaluate-skill/scenarios/` y behavioral fixtures bajo `.agents/skills/skill-dev/evaluate-skill/behavioral-fixtures/` cuando el skill cambia rutas o formas de artefactos.
4. Ejecutar `validate-skills.mjs`, `audit-semantics.mjs` y `evaluate-scenarios.mjs`.

---

## 8. Vocabulario del método

El **quirk Method** define términos precisos que se usan throughout el bundle. Se registran en `CONTEXT.md` y `docs/agents/quirk-method.md`.

| Término | Significado |
|---|---|
| **quirk Skills** | El bundle de skills propiedad del autor en este repositorio |
| **quirk Method** | La filosofía de flujo de trabajo que gobierna cómo las skills enrutan trabajo, preservan contexto, producen artefactos, revisan cambios, reparan hallazgos y publican |
| **Canonical skill** | Una carpeta de skill bajo `.agents/skills/` con un `SKILL.md` de entrada y una entrada coincidente en el lockfile |
| **Compatibility view** | El árbol de symlinks `.claude/skills/` que expone skills canónicos a consumidores que esperan esa disposición |
| **Provenance** | El origen y estado de rediseño registrado de un skill, nombre o flujo |
| **Agent Canvas** | Skill de control de workspace/sesión (`agent-canvas`) para persistencia multi-agente |
| **Context Engine** | Recuperación dinámica de contexto (`context-engine`) vía RAG desde issues, docs y traces |
| **MCP Server** | Conexión de datos externa (`mcp-server`) para issues, PRs, traces |
| **Subagent Swarm** | Roles de sub-agente coordinados (`subagent-swarm`) con contratos de handoff |
| **Work Item Router** | Script de ruteo (`work-item-router.mjs`) que mapea descripciones a skills |

---

## 9. Referencias

- `CONTEXT.md` — Vocabulario local y reglas de mantenimiento.
- `docs/agents/skills-map.md` — Mapa de skills por categoría.
- `docs/agents/provenance.md` — Origen y estado de rediseño de skills.
- `docs/agents/quirk-method.md` — Principios, flujo canónico y barra de calidad del método.
- `docs/agents/skill-inventory.md` — Inventario generado automáticamente de skills canónicos.
- `docs/agents/skill-lab.md` — Documentación del Skill Lab y sus comandos.
- `docs/agents/skill-style-guide.md` — Guía de estilo para editar y agregar skills.

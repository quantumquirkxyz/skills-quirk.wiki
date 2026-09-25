# Writing Skills

> Guía completa para authoring de skills en el quirk Skills bundle.

```mermaid
flowchart LR
    A[Concepto] --> B[skill-creator / skill-template-generator]
    B --> C[.skill-sandbox/<name>/]
    C --> D[skill-testing-framework]
    D --> E{¿Pasa validación?}
    E -->|no| C
    E -->|sí| F[.agents/skills/<name>/]
    F --> G[validate-skills.mjs]
    G --> H[check-all.mjs]
    H --> I[Publicación]
```

---

## 1. Authoring Overview

Un **skill** en quirk es una unidad de workflow autocontenida que le dice a un agente cómo ejecutar una tarea reproducible. A diferencia de un documento genérico, un skill declara su contrato de forma explícita: qué consume, qué produce, qué efectos secundarios tiene y cuándo termina.

El objetivo del authoring no es escribir mucho, sino escribir de forma **predecible**: el agente debe seguir el mismo proceso en cada ejecución, no producir el mismo output.

### Principios rectores

| Principio | Explicación |
|---|---|
| **Contexto antes de acción** | Construir un context pack fresco antes de ejecutar trabajo amplio. Preferir docs del repo, ADRs, estado del tracker y evidencia de código sobre memoria. |
| **Artefactos sobre vibes** | Specs, tickets, PR bodies, review plans, implementation notes, ADRs y handoffs deben ser duraderos. Cada forma de artefacto pertenece al skill que lo emite. |
| **Vertical slices** | Los tickets deben ser caminos estrechos y completos a través de comportamiento, validación y entrega. |
| **Medición antes de reparación** | `review-pr` mide, `plan-review-fixes` planifica, `implement-review-fixes` ejecuta, `ship-subissue` publica. No mezclar medición con reparación. |
| **Repo-local specialization** | Cada proyecto define su propio lenguaje de dominio, configuración de tracker, comandos y fronteras de riesgo. |
| **Fail closed** | Falta de puntos fijos, planes obsoletos, trazabilidad poco clara y validaciones omitidas deben ser expuestas, no ignoradas. |

### Vocabulario esencial

| Término | Significado |
|---|---|
| **Context pack** | Conjunto acotado de lecturas frescas y provenance para el siguiente skill. |
| **Seam** | Límite público donde diseño, implementación, testing u operaciones se hacen explícitos. |
| **Tracer bullet** | Ticket que hace funcionar un comportamiento end-to-end estrecho. |
| **Leading word** | Concepto compacto que el modelo lleva mientras ejecuta el skill (ej: `relentless`, `tight`, `fog of war`). |
| **Frontier** | Tickets desbloqueados y reclamables ahora. |
| **Review axis** | Una de las dos dimensiones de revisión: `Standards` o `Spec`. |
| **Repair plan** | Comentario duradero en PR que convierte hallazgos en fixes escopeados y validados. |
| **Ship state** | Review limpia, validación conocida y trabajo vinculado listo para merge o cierre. |

---

## 2. Skill Anatomy

### 2.1 Estructura de directorios

Un skill maduro sigue esta estructura:

```text
<skill-name>/
├── SKILL.md                    # Entrypoint obligatorio
├── scripts/                    # Opcional: helpers ejecutables
│   └── main.py
├── references/                 # Opcional: reglas, plantillas, definiciones
│   └── domain.md
├── assets/                     # Opcional: archivos estáticos
│   └── README.md
├── adrs/                       # Opcional: ADRs del skill
│   └── 0001-initial-design.md
├── scenarios/                  # Opcional: fixtures para evaluate-skill
│   └── basic-routing.json
└── behavioral-fixtures/        # Opcional: salidas representativas
    └── generated-skill-output.md
```

> **Regla:** Un skill debe ser autocontenido. Si produce artefactos duraderos, sus plantillas pertenecen al propio skill, no a un repositorio-wide template.

### 2.2 Frontmatter

El frontmatter de `SKILL.md` usa YAML entre delimitadores `---`. Los campos obligatorios y sus reglas:

| Campo | Tipo | Obligatorio | Regla |
|---|---|---|---|
| `name` | string | Sí | Coincide con el nombre de la carpeta. lowercase-kebab-case. |
| `description` | string | Sí | Declara qué hace el skill y cuándo usarlo. Front-load el leading word. |
| `category` | string | Sí | Categoría funcional (ej: `delivery`, `skill-dev`, `routing`). |
| `maturity` | string | Sí | `stable`, `experimental`, o `deprecated`. |
| `version` | number | Sí | Versión semántica del skill. |
| `capabilities` | array | Sí | Lista de capacidades específicas que el skill proporciona. |
| `inputs` | array | No | Qué consume el skill. |
| `outputs` | array | No | Qué produce el skill. |
| `dependencies` | array | No | Skills de los que depende. Deben existir en el bundle. |
| `sideEffects` | array | No | Modificaciones de estado que el skill produce. |
| `stopCondition` | string | Sí | Criterio de finalización verificable. |
| `risk` | enum | Sí | `low`, `medium`, o `high`. |
| `trustTier` | enum | Sí | `1`, `2`, `3`, o `4`. Debe alinearse con `risk`. |
| `maxIterations` | number | Condicional | Requerido si el body contiene un loop explícito o implícito. |
| `disable-model-invocation` | boolean | No | Si es `true`, el skill no puede ser invocado por el modelo. |

#### Alineación risk / trustTier

| risk | trustTier | Ejemplo de skills |
|---|---|---|
| `low` | `1` o `2` | `ask-to`, `review-pr`, `research` |
| `medium` | `3` | `implement`, `tdd`, `to-spec`, `plan-review-fixes` |
| `high` | `4` | `publish-open-pr`, `ship-subissue`, `review-fix-loop` |

> **Regla:** Un skill que escribe código, estado del tracker, ramas, PRs o docs no puede ser `risk: low` a menos que la escritura sea puramente local y explícitamente inocua.

### 2.3 Cuerpo del SKILL.md

El cuerpo debe seguir esta forma:

```markdown
---
name: my-skill
description: Leading-word-rich description stating what it does and when to use it.
version: 1
category: skill-dev
maturity: stable
capabilities:
  - specific-capability
inputs:
  - clear-input
outputs:
  - clear-output
dependencies:
  - only-what-you-need
sideEffects:
  - honest-modifications
stopCondition: Clear, checkable completion criteria.
risk: medium
trustTier: 3
maxIterations: 6
---

## Operational Contract

- **Input:** ...
- **Output:** ...
- **Side effects:** ...
- **Dependencies:** ...
- **Stop condition:** ...
- **Risk:** ...
- **Boundary:** ...

# Skill Name

Start with purpose and boundary.

## Contract

Explicitly state:
- Input: what the skill consumes
- Output: what the skill produces
- Scope: what the skill does and does not do
- Rules: specific constraints that govern the skill's behavior

[Optional sections specific to the skill's purpose]

## Completion Criteria

Clear, observable criteria that tell when the skill is done.
Each criterion should be checkable by the agent.
```

#### Secciones recomendadas

| Sección | Propósito |
|---|---|
| **Purpose and boundary** | Declara qué hace el skill y qué no hace. |
| **Contract** | Entrada, salida, alcance y reglas explícitas. |
| **Steps** (opcional) | Solo cuando la secuencia importa. Usar pasos ordenados con completion criteria por paso. |
| **Rules** | Reglas específicas del skill. |
| **Completion Criteria** | Criterios verificables de finalización. |
| **How This Skill Was Created** | Registro de trazabilidad: entrevista, worksheet, o diseño manual. |

> **Regla:** Los detalles específicos de modo deben empujarse a `references/` en lugar de inflar `SKILL.md`.

---

## 3. Skill Style Guide

### 3.1 Frontmatter rules

1. `name` debe coincidir exactamente con el nombre de la carpeta.
2. `description` debe declarar qué hace el skill y cuándo usarlo. Front-load el leading word.
3. `capabilities`, `inputs`, `outputs`, `sideEffects`, `stopCondition`, y `risk` deben coincidir con el comportamiento real.
4. Un skill que escribe código, estado del tracker, ramas, PRs o docs no puede ser `risk: low` a menos que la escritura sea puramente local y explícitamente inocua.
5. `trustTier` debe estar declarado y alineado con `risk`:
   - Tier 1 — solo metadata y routing (`ask-to`, `capability-router`)
   - Tier 2 — análisis read-only o documentación (`review-pr`, `research`, `domain-modeling`)
   - Tier 3 — escritura local supervisada (`implement`, `tdd`, `to-spec`, `plan-review-fixes`)
   - Tier 4 — escritura remota autónoma (`publish-open-pr`, `ship-subissue`, `review-fix-loop`)
6. `maxIterations` es requerido en cualquier skill cuyo body contenga un loop explícito o implícito. Omitirlo solo cuando el skill tiene `disable-model-invocation: true` o el body no contiene ningún loop.

### 3.2 Body shape

1. Empezar con propósito y boundary.
2. Incluir una sección `Contract` para skills no triviales.
3. Incluir pasos ordenados solo cuando la secuencia importa.
4. Incluir completion criteria que sean verificables.
5. Empujar detalles específicos de modo a `references/` en lugar de inflar `SKILL.md`.

### 3.3 Language rules

1. Usar el vocabulario quirk desde `CONTEXT.md` y `docs/agents/quirk-method.md`.
2. Evitar nombres personalizados y ejemplos específicos del repositorio.
3. Preferir "source of truth", "scope", "validation", "owner", y "next consumer" sobre lenguaje de estado vago.
4. El contenido del skill debe estar en inglés. La documentación de authoring (como este archivo) puede estar en español.
5. Los nombres de skills y código deben permanecer en inglés.

### 3.4 Validation rules

Después de cada edición de skill, ejecutar:

```bash
node .agents/skills/platform/check-all.mjs
```

Este comando ejecuta:

| Check | Propósito |
|---|---|
| `validate-skills.mjs` | Paridad del bundle y cobertura de lockfile |
| `audit-semantics.mjs` | Deriva semántica, nombres retirados, templates débiles, links, señales de riesgo |
| `evaluate-scenarios.mjs` | Expectativas de rutas de workflow |
| `evaluate-behavioral-fixtures.mjs` | Forma de artefactos representativos |
| `sync-bundle.mjs` | Sincronización del bundle |

```mermaid
flowchart LR
    A[Editar skill] --> B[Verificar frontmatter]
    B --> C[Verificar forma del body]
    C --> D[Verificar lenguaje]
    D --> E[Verificar templates]
    E --> F[Ejecutar check-all.mjs]
    F --> G[Publicar]
```

---

## 4. Template Ownership

Cada skill es dueño de su propia plantilla, ejemplos y referencias de apoyo para el artefacto que produce. No existe una plantilla universal que deba copiarse en cada skill.

### 4.1 Cómo leer el mapa de ownership

- Si un skill escribe un artefacto duradero, la plantilla pertenece al lado de ese skill.
- Si un skill tiene múltiples formas de artefacto, debe mantener un archivo de referencia por forma.
- Los principios de calidad compartidos viven en `docs/agents/quirk-method.md` y `docs/agents/work-item-format.md`.
- `evaluate-skill` es dueño de `scenarios/` y `behavioral-fixtures/`; los scenarios cubren comportamiento de ruta y contrato, mientras que los behavioral fixtures cubren forma de artefacto representativa.
- `skill-creator` y `skill-sandbox` deben reflejar el mismo split al generar skills experimentales.

```mermaid
flowchart TD
    A[Nueva forma de artefacto] --> B{¿Pertenece a un skill?}
    B -->|sí| C[Agregar archivo de referencia en la carpeta del skill]
    B -->|no| D[Agregar solo al índice repo-level]
    C --> E[El skill define el contrato]
    D --> F[El índice queda como mapa, no como contrato]
```

### 4.2 Work items y review templates

| Skill | Artefacto | Propósito | Next consumer |
|---|---|---|---|
| `triage` | `AGENT-BRIEF.md`, `OUT-OF-SCOPE.md`, needs-info template | Estado de triage estable y handoff durable | `implement`, `plan-review-fixes`, o cierre `wontfix` |
| `to-spec` | `references/spec-template.md` | Publicar una spec issue buildable | `to-tickets` |
| `to-tickets` | `references/issue-template.md` | Dividir spec en tickets tracer-bullet | `implement` |
| `plan-review-fixes` | `references/review-fix-plan.md` | Convertir hallazgos de review en plan de reparación | `implement-review-fixes` |
| `implement-review-fixes` | `references/implementation-note.md` | Aplicar el plan de review escopeado y reportar completitud | `review-pr` nuevamente |
| `review-fix-loop` | handoff entre review-pr, plan-review-fixes, implement-review-fixes | Cerrar el loop de review-reparación | `ship-subissue` cuando esté limpio |
| `publish-open-pr` | `references/pr-body.md`, `references/validation.md`, `references/failure-modes.md` | Empaquetar una rama terminada en una PR revisable | `review-pr` |

### 4.3 Setup y structure templates

| Skill | Artefacto | Propósito | Next consumer |
|---|---|---|---|
| `setup-quirk-skills` | seed tracker/domain templates | Configurar un repo para workflows quirk | `ask-to`, `triage`, `to-spec` |
| `make-project` | `references/graphql.md` | Crear y configurar un GitHub Projects board | usuarios de project y skills de work-item |
| `domain-modeling` | `ADR-FORMAT.md`, `CONTEXT-FORMAT.md` | Registrar y mantener vocabulario de dominio | `grill-with-docs`, `triage`, `make-project` |
| `grill-with-docs` | context y ADR updates creados durante la entrevista | Afinar el plan y escribir contexto durable | `to-spec`, `implement` |

### 4.4 Routing y learning templates

| Skill | Artefacto | Propósito | Next consumer |
|---|---|---|---|
| `ask-to` | routing guidance en `SKILL.md` | Elegir el próximo skill path | el usuario y el skill downstream |
| `evaluate-skill` | `scenarios/` y `behavioral-fixtures/` | Probar comportamiento de ruta y forma de artefacto representativa | `audit-semantics`, `check-all` |
| `writing-great-skills` | glossary y authoring guidance files | Mantener el estilo y vocabulario del bundle | autores y revisores de skills |
| `skill-creator` | entrevista results, generated skill skeletons, scenarios, behavioral fixtures | Scaffold nuevos skills con el artifact split correcto desde entrevista guiada, script mode, o worksheets | `skill-sandbox`, `skill-testing-framework` |

### 4.5 Operating rule para nuevas formas de artefacto

> **Cuando un skill necesite una nueva forma de artefacto, crear un nuevo archivo de referencia para ese skill en lugar de expandir un documento de template repo-wide.** Mantener los nombres de sección que hacen el artefacto escaneable y testeable, pero dejar que el skill dueño defina el resto.

---

## 5. Skill Creation Workflow

### 5.1 skill-creator

`skill-creator` es la herramienta interactiva de diseño y generación de skills. Soporta cuatro modos:

| Modo | Cuándo usarlo |
|---|---|
| **Interactive interview** | Cuando el usuario quiere descubrimiento guiado y diseño colaborativo. |
| **Traditional worksheet flow** | Cuando el usuario ya tiene notas estructuradas o prefiere un proceso de diseño escrito. |
| **Non-interactive script mode** | Para automatización, checks de CI, o smoke tests deterministas. |
| **Validation-only mode** | Cuando el skill ya existe y la tarea es verificar estructura, trazabilidad y quality gates. |

#### Flujo de entrevista interactiva

La entrevista tiene cinco fases:

1. **Discovery** — Aclarar el problema, escenarios de usuario, dominio, inputs, outputs, skills relacionadas y expertise requerida.
2. **Collaborative design** — Proponer arquitectura, recursos de apoyo y workflow. Capturar feedback del usuario antes de generar.
3. **Assisted research** — Recolectar señales de best-practice ligeras y comparar patrones de skills cercanos cuando sea útil.
4. **Naming** — Sugerir 3-5 nombres de skill desde keywords y categoría, luego validar el nombre seleccionado.
5. **Generation** — Crear `SKILL.md`, `scripts/`, `references/`, `assets/`, `adrs/` y un interview trace.

#### Scripts incluidos

```bash
# Entrevista guiada (interactive o non-interactive)
python scripts/interview_skill.py
python scripts/interview_skill.py --non-interactive --output-dir ./skills
python scripts/interview_skill.py --demo --output-dir ./tmp/demo-skills

# Inicializar skill desde cero o desde resultados de entrevista
python scripts/init_skill.py my-new-skill
python scripts/init_skill.py my-new-skill --output-dir ./skills
python scripts/init_skill.py my-new-skill --from-interview ./my-new-skill-interview.json

# Validar estructura y quality checks
python scripts/package_skill.py ./skills/my-new-skill
python scripts/package_skill.py ./skills/my-new-skill --verbose
python scripts/package_skill.py ./skills/my-new-skill --no-interview-check --no-adr-check

# Helpers de research
python scripts/research_helpers.py suggest-name api versioning --category integrations
python scripts/research_helpers.py analyze-skills .agents/skills
python scripts/research_helpers.py validate-name api-versioning
```

#### Estructura generada

```text
<skill-name>/
├── SKILL.md
├── scripts/
│   └── main.py
├── references/
│   └── domain.md
├── assets/
│   └── README.md
├── adrs/
│   └── 0001-initial-design.md
└── <skill-name>-interview.json
```

#### Quality gate antes de handoff

1. Ejecutar `python scripts/package_skill.py <skill-dir>`.
2. Confirmar que el nombre es lowercase-kebab-case y no duplica un skill existente.
3. Confirmar que los archivos generados están en inglés y no contienen placeholder text.
4. Confirmar que `sideEffects`, `risk` y `trustTier` coinciden con el comportamiento real.
5. Confirmar que `scripts/`, `references/`, `assets/` y `adrs/` están presentes cuando el contrato del skill los referencia.
6. Preservar una traza desde requerimientos hasta archivos generados a través del interview JSON o la sección `How This Skill Was Created`.

### 5.2 skill-template-generator

`skill-template-generator` genera un template inicial interactivo y contract-complete en el sandbox.

```bash
# Generar template en sandbox
node .agents/skills/platform/skill-lab.mjs template <name> --domain <domain>
```

#### Reglas

1. Generar solo bajo `.skill-sandbox/`.
2. Preguntar por problema, usuarios, capacidades, outputs, dependencias, side effects y riesgo antes de scaffolding.
3. Incluir un stop condition concreto y al menos un path de validación en el template.
4. Nunca sobrescribir un sandbox Skill existente sin dirección explícita del usuario.

#### Completion criteria

- El path de sandbox es creado o identificado de forma segura.
- El frontmatter generado está completo suficiente para validación.
- Se provee el comando de validación y el checklist de promoción.

### 5.3 skill-sandbox

`skill-sandbox` permite experimentar con skills en un entorno aislado sin afectar el bundle canónico.

#### Estructura del sandbox

```text
.skill-sandbox/
├── <skill-name>/
│   ├── SKILL.md
│   ├── references/          # Opcional: templates de artefactos del skill
│   └── scripts/             # Opcional: helpers específicos del skill
├── validations/             # Copias de scripts de validación configurados para sandbox
├── scenarios/               # Escenarios de test para evaluar el skill
└── behavioral-fixtures/     # Formatos de salida esperados para el skill
```

#### Proceso

1. **Inicializar sandbox** — Crear `.skill-sandbox/<skill-name>/` y configurar la estructura básica.
2. **Desarrollar skill experimental** — Iterar usando `skill-creator` y `writing-great-skills` principles.
3. **Test en aislamiento** — Ejecutar `evaluate-skill` contra el skill experimental usando fixtures de scenario sandboxed.
4. **Validar contra estándares** — Comparar contra skills canónicos similares, verificar vocabulario quirk, y confirmar que las dependencias están correctamente declaradas.
5. **Decisión de promoción** — Promover solo si el skill aborda un comportamiento útil no cubierto, tiene fronteras claras y pasa todos los checks.

#### Guardrails

- Nunca modificar `.agents/skills/` o `.claude/skills/` directamente desde este skill.
- Siempre usar scripts de validación aislados al testear skills experimentales.
- Limpiar el directorio sandbox después de promoción o abandono.
- No promover skills que dupliquen funcionalidad existente sin mejora clara.

---

## 6. Skill Testing

`skill-testing-framework` valida estructura, contratos, dependencias, anti-patrones y ejecución aislada antes de promoción.

### Workflow

1. **Validación estructural** — Ejecutar `node .agents/skills/platform/skill-lab.mjs validate <path> --json`.
2. **Validación de fixtures** — Ejecutar validadores de sandbox y behavioral fixtures para evidencia de ejecución.
3. **Evaluación de escenarios** — Ejecutar `node .agents/skills/platform/evaluate-scenarios.mjs`.
4. **Evaluación de behavioral fixtures** — Ejecutar `node .agents/skills/platform/evaluate-behavioral-fixtures.mjs`.

### Reglas

| Regla | Explicación |
|---|---|
| Estructural antes que comportamental | Ejecutar validación estructural antes de behavioral o sandbox validation. |
| Placeholder bodies como riesgo | Tratar bodies con placeholders y outputs genéricos como riesgos de calidad incluso cuando los schemas pasan. |
| Preservar output del validador | Preservar el output del validador como evidencia, pero agregar interpretación humana para impacto. |
| No promover con ambigüedad | No promover un skill cuando dependencias, side effects o stop condition son ambiguos. |

### Completion criteria

- El resultado del validador estructural es capturado.
- La evidencia behavioral o de sandbox es capturada cuando aplica.
- La recomendación de promoción nombra blockers y warnings por separado.

---

## 7. Skill Validation

### 7.1 check-all.mjs

`check-all.mjs` es el gate local completo. Ejecuta:

```bash
node .agents/skills/platform/check-all.mjs
```

Checks ejecutados:

| # | Comando | Propósito |
|---|---|---|
| 1 | `validate-skills.mjs` | Paridad del bundle y cobertura de lock |
| 2 | `audit-semantics.mjs` | Deriva semántica, nombres retirados, templates débiles |
| 3 | `evaluate-scenarios.mjs` | Rutas de workflow esperadas |
| 4 | `evaluate-behavioral-fixtures.mjs` | Forma de artefactos representativa |
| 5 | `audit-semantics.mjs --check` | Check mode de auditoría semántica |
| 6 | `evaluate-scenarios.mjs --check` | Check mode de escenarios |
| 7 | `evaluate-behavioral-fixtures.mjs --check` | Check mode de behavioral fixtures |
| 8 | `sync-bundle.mjs --check` | Check mode de sincronización del bundle |
| 9 | `bash -n` en hitl-loop.template.sh | Syntax check de bash |
| 10 | `node --test` en tests/*.test.mjs | Tests unitarios de plataforma |

El output es un reporte JSON con `status`, `checks` individuales y `summary` con `totalChecks`, `passed`, `failed`, `skillsEvaluated`, `totalWarnings` y `totalErrors`.

### 7.2 validate-skills.mjs

`validate-skills.mjs` valida cada skill canónico contra reglas estructurales:

- `SKILL.md` existe.
- `name` en frontmatter coincide con el nombre de la carpeta.
- `risk` es `low`, `medium` o `high`.
- `trustTier` es `1`, `2`, `3` o `4`.
- Alineación `risk`/`trustTier`: `low` → tier 1-2, `medium` → tier 3, `high` → tier 4.
- `maxIterations` es un entero positivo cuando hay loops en el body.
- Dependencias declaradas existen en el bundle.
- El link plano `.claude/skills/<name>` existe y es un symlink.
- El hash en `skills-lock.json` no está obsoleto.

```bash
node .agents/skills/platform/validate-skills.mjs
```

---

## 8. Learning Path

### Level 1: quirk Method Fundamentals

Objetivo: internalizar los principios, no memorizarlos.

#### Principios del quirk Method

1. **Context before action** — Construir un context pack fresco antes de trabajo amplio.
2. **Questions before commitments** — Usar `grill` o `grill-with-docs` cuando el trabajo es ambiguo.
3. **Artifacts over vibes** — Los artefactos deben ser duraderos y consumibles por otro agente o humano.
4. **Vertical slices over horizontal dumps** — Tickets estrechos, completos, independientes.
5. **Measurement before repair** — Medir, planificar, ejecutar, publicar. No mezclar.
6. **Branch-state before repair** — Resolver conflictos de rama antes de review y reparación.
7. **Repo-local specialization** — Cada proyecto define su propio dominio.
8. **Fail closed on uncertainty** — Superficie incertidumbre, no hagas suposiciones.

#### Flujo canónico

```
setup-quirk-skills
→ ask-to
→ grill-with-docs
→ to-spec
→ to-tickets
→ implement
→ publish-open-pr
→ review-pr
→ review-fix-loop (cuando hay findings)
→ ship-subissue (después de review limpia)
```

#### Quality bar

Un artefacto quirk es aceptable cuando responde:

| Pregunta | Por qué importa |
|---|---|
| What is the source of truth? | Previene drift y duplicación |
| What is in scope? | Mantiene slices estrechos y reclamables |
| What is explicitly out of scope? | Expone riesgo temprano |
| Who or what consumes this artifact next? | Hace los handoffs duraderos |
| What evidence proves it is done? | Habilita review limpia y ship |
| What risk remains? | Preserva incertidumbre para el próximo paso |

### Level 2: Writing Effective Skills

Objetivo: skills deben ser confiables, no verbosas.

#### El Predictability Principle

La previsibilidad significa que el agente sigue el mismo proceso en cada ejecución, no que produce el mismo output. Cada lever sirve a ese objetivo.

#### Core authoring principles

1. **Front-Load the Leading Word** — El leading word es el concepto compacto que el modelo lleva mientras ejecuta el skill. Ponerlo temprano en la description. Repetirlo solo donde cambia comportamiento.

2. **Embrace Progressive Disclosure** — Mantener `SKILL.md` lean empujando detalles detrás de context pointers:
   - **In-skill step** — Tier primaria: qué hace el agente, en orden.
   - **In-skill reference** — Consultado on-demand: definiciones, reglas, hechos.
   - **External reference** — Cargado solo cuando el pointer firea: ejemplos detallados, schemas.

3. **Ruthless Pruning** — Mantener cada significado en un único source of truth. Eliminar oraciones que no cambian comportamiento.

4. **Master Information Hierarchy** — Usar la escalera de necesidad inmediata:
   1. In-skill step — acciones ordenadas.
   2. In-skill reference — definiciones, reglas, hechos.
   3. External reference — archivos separados cargados on-demand.

#### Contract design avanzado

- **Inputs and Outputs Semantics** — Diseñar inputs y outputs para composición significativa. Diseñar para el next consumer del artefacto.
- **Dependencies as Trust Boundaries** — Las dependencias declaran en qué otros skills confías. Mantenerlas mínimas e intencionales. Dependencias circulares indican problemas de diseño.
- **Side Effects as Honesty Contracts** — Los side effects declaran qué estado del repo modifica el skill. Ser exhaustivo y honesto. Categorizar con el framework de execution-policy.

#### Designing for Evaluation

Pensar en cómo el skill será evaluado desde el inicio:

- **Scenario testing** — ¿Qué rutas esperadas hay? ¿Qué aserciones estáticas validan comportamiento? ¿Qué constituiría una regresión?
- **Behavioral testing** — ¿Qué formatos de artefacto debe producir consistentemente? ¿Qué secciones son requeridas? ¿Qué placeholder text debe ser prohibido?

#### Anti-patterns comunes

| Anti-pattern | Problema | Solución |
|---|---|---|
| **Kitchen Sink Skill** | Intentar hacer demasiado en un skill. | Split por invocation o por sequence. |
| **Vague Stop Condition** | El agente no puede decir cuándo terminó. | Hacer completion criteria verificables. |
| **Hidden Dependency** | El skill confía en algo no declarado. | Hacer todas las dependencias explícitas en el frontmatter. |
| **Narrative Trap** | Escribir prosa que no cambia comportamiento. | Aplicar el no-op test y eliminar líneas que no cambian comportamiento. |

---

## 9. Common Patterns and Anti-Patterns

### 9.1 Patrones recomendados

| Patrón | Cuándo usarlo | Ejemplo |
|---|---|---|
| **Leading word anchoring** | Cuando el skill necesita un concepto ancla. | `relentless` en `review-pr`, `tight` en `diagnosing-bugs`. |
| **Progressive disclosure** | Cuando el body crece más de ~200 líneas. | Mover reglas detalladas a `references/`. |
| **Contract section** | En skills no triviales. | `implement`, `review-pr`, `to-spec`. |
| **Completion criteria** | En cualquier skill con steps o criterios de salida. | Lista verificable al final del body. |
| **Template ownership** | Cuando el skill produce un artefacto duradero. | `triage` es dueño de `AGENT-BRIEF.md`. |
| **How This Skill Was Created** | Para trazabilidad y regeneración. | Registro de entrevista, worksheet, o diseño manual. |
| **Scenario fixtures** | Para `evaluate-skill`. | `scenarios/basic-routing.json`. |
| **Behavioral fixtures** | Para formas de artefacto representativas. | `behavioral-fixtures/generated-skill-output.md`. |

### 9.2 Anti-patterns a evitar

| Anti-pattern | Síntoma | Remedio |
|---|---|---|
| **No-op sentences** | Líneas que no cambian comportamiento versus el default del modelo. | Aplicar no-op test: si la oración no cambia comportamiento, eliminarla. |
| **Sediment** | Capas obsoletas que se acumulan. | Podar cada línea por relevancia. |
| **Sprawl** | Skill demasiado largo. | Usar la escalera de información: disclosure detrás de pointers. |
| **Duplication** | Mismo significado en múltiples lugares. | Single source of truth. |
| **Negation** | "Don't think of an elephant". | Promover el comportamiento positivo, no la prohibición. |
| **Premature completion** | El agente termina antes de tiempo. | Afinar completion criteria; si es irreductibemente fuzzy, split por sequence. |
| **Vague stopCondition** | Criterio de salida no verificable. | Hacerlo observable y binario. |
| **Mismatched risk/trustTier** | `risk: low` con `trustTier: 4`. | Alinear con la tabla de tiers. |
| **Missing maxIterations** | Loop sin límite declarado. | Agregar `maxIterations` positivo. |
| **Placeholder artifacts** | Artefactos publicados con `TODO` o `FIXME`. | Eliminar placeholders antes de publicar. |

### 9.3 Checklist de pre-publicación

```markdown
- [ ] `name` coincide con la carpeta (lowercase-kebab-case).
- [ ] `description` front-loads el leading word.
- [ ] `risk` y `trustTier` están alineados.
- [ ] `maxIterations` presente si hay loops.
- [ ] `stopCondition` es verificable.
- [ ] `sideEffects` enumera todas las modificaciones de estado.
- [ ] `dependencies` solo incluye skills existentes.
- [ ] Body empieza con propósito y boundary.
- [ ] Sección `Contract` presente para skills no triviales.
- [ ] Completion criteria son observables.
- [ ] No hay placeholder text en artefactos.
- [ ] Vocabulario quirk usado consistentemente.
- [ ] `node .agents/skills/platform/check-all.mjs` pasa.
```

### 9.4 Ejemplo de skill bien estructurado

```markdown
---
name: code-review
description: Review the changes since a fixed point (commit, branch, tag, or merge-base) along two axes - Standards and Spec - and publish findings only.
category: delivery
maturity: stable
version: 1
capabilities:
  - review changes against a fixed point
  - separate Standards and Spec findings
  - publish findings only
inputs:
  - fixed point (commit, branch, tag, or merge-base)
outputs:
  - review findings structured by axis
dependencies: []
sideEffects:
  - write-comments
stopCondition: Findings are published and no further action is taken.
risk: low
trustTier: 1
---

## Operational Contract

- **Input:** fixed point and optional scope constraints.
- **Output:** structured review findings.
- **Side effects:** comments on the PR or issue.
- **Dependencies:** none.
- **Stop condition:** findings published; no fixes applied.
- **Risk:** low; read-only analysis with comment writes.
- **Boundary:** stay within the declared fixed point and axes.

# Code Review

Review changes along two axes: **Standards** (style, patterns, naming) and **Spec** (requirements, behavior, acceptance criteria).

## Contract

- Input: a fixed point (commit, branch, tag, or merge-base).
- Output: findings separated into Standards and Spec.
- Scope: review only; do not apply fixes.
- Rules: publish findings, do not modify code.

## Steps

1. Identify the fixed point and diff range.
2. Review against Standards axis.
3. Review against Spec axis.
4. Publish findings only.

## Completion Criteria

- All changed files are reviewed.
- Findings are separated by axis.
- No fixes are applied.
```

---

## Referencias

- `docs/agents/skill-style-guide.md` — Guía de estilo de skills.
- `docs/agents/skill-templates.md` — Ownership de templates.
- `docs/agents/quirk-method.md` — Principios del quirk Method.
- `docs/agents/work-item-format.md` — Formato de work items.
- `docs/agents/learning-path/01-fundamentals.md` — Fundamentos del quirk Method.
- `docs/agents/learning-path/02-writing-effective-skills.md` — Authoring de skills efectivos.
- `.agents/skills/skill-dev/skill-creator/SKILL.md` — Skill de creación interactiva.
- `.agents/skills/skill-dev/skill-template-generator/SKILL.md` — Generador de templates.
- `.agents/skills/skill-dev/skill-sandbox/SKILL.md` — Sandbox de experimentación.
- `.agents/skills/skill-dev/skill-testing-framework/SKILL.md` — Framework de testing.
- `.agents/skills/platform/check-all.mjs` — Gate local completo.
- `.agents/skills/platform/validate-skills.mjs` — Validador estructural.

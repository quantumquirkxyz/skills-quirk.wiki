# quirk Method

El `quirk` method es un flujo de trabajo para el desarrollo de proyectos asistido por agentes. Está diseñado para repositorios donde el trabajo debe pasar de una intención ambigua a una entrega revisada sin perder contexto, ampliar el alcance ni ocultar riesgos.

## Principios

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
- **Artefactos sobre vibes.** Las especificaciones, tickets, cuerpos de PR, planes de revisión, notas de implementación, ADRs y handoffs deben ser lo suficientemente duraderos como para que otro agente los consuma después, y la forma de cada artefacto debe pertenecer al skill que lo emite.
- **Slices verticales sobre dumps horizontales.** Los tickets deben ser rutas estrechas y completas a través de comportamiento, validación y entrega.
- **Medición antes de reparación.** `review-pr` mide Standards y Spec por separado. `plan-review-fixes` planifica. `implement-review-fixes` ejecuta. `ship-subissue` envía.
- **Estado de rama antes de reparación.** Si una rama de PR está en conflicto, resuelve ese problema de estado de rama primero con `resolving-merge-conflicts`, luego vuelve a la revisión y reparación.
- **Especialización local del repo.** Cada proyecto posee su propio lenguaje de dominio, configuración del tracker, comandos y límites de riesgo.
- **Fallar cerrado ante incertidumbre.** Puntos fijos faltantes, planes obsoletos, trazabilidad de issues poco clara, bloqueadores sin resolver y validaciones omitidas deben ser visibilizados.

## Vocabulario

| Término | Significado |
|---|---|
| **Context pack** | Un conjunto acotado de lecturas frescas y procedencia para el siguiente skill |
| **Lenguaje de dominio** | Los términos elegidos por el proyecto, registrados en `CONTEXT.md` y ADRs |
| **Seam** | El límite público donde el diseño, la implementación, las pruebas o las operaciones se vuelven explícitas |
| **Tracer bullet** | Un ticket que hace funcionar un comportamiento end-to-end estrecho |
| **Frontier** | Tickets que están desbloqueados y son reclamables ahora |
| **Review axis** | Una de dos dimensiones de revisión independientes: Standards o Spec |
| **Repair plan** | Un comentario duradero en PR que convierte hallazgos en correcciones acotadas y validadas |
| **Ship state** | La revisión está limpia, la validación es conocida, y el trabajo vinculado puede ser mergeado o completado |
| **Agent Canvas** | Workspace/session control skill (`agent-canvas`) para persistencia multi-agente y continuidad cross-device |
| **Context Engine** | Dynamic context retrieval (`context-engine`) via RAG desde issues, docs y traces |
| **Subagent Swarm** | Coordinated sub-agent roles (`subagent-swarm`) con handoff contracts explícitos |
| **Work Item Router** | Routing script (`work-item-router.mjs`) que mapea descripciones a skills apropiadas |

## Flujo Canónico

```mermaid
flowchart TD
    A[setup-quirk-skills] --> B[ask-to]
    B --> C[grill-with-docs]
    C --> D[to-spec]
    D --> E[to-tickets]
    E --> F[implement]
    F --> G[publish-open-pr]
    G --> H[review-pr]
    H --> I{hallazgos?}
    I -->|sí| J[review-fix-loop]
    J --> H
    I -->|no| K[ship-subissue]
```

## Puntos de Entrada Alternativos

| Skill | Cuándo usarlo |
|---|---|
| `project-development` | La forma o stack del proyecto aún no está clara |
| `project-viability` | Se necesita una evaluación estructurada de la salud, arquitectura y escalabilidad del proyecto antes de seguir comprometiéndose |
| `wayfinder` | El esfuerzo es demasiado grande para una sola sesión |
| `triage` | Issues sin procesar o PRs externos necesitan clasificación |
| `diagnosing-bugs` | Un fallo necesita un ciclo de reproducción ajustado |
| `nextjs` | La superficie de una app Next.js necesita restricciones más claras |
| `react` | La estructura de componentes React necesita restricciones más claras |
| `postgres` | El esquema de PostgreSQL necesita restricciones más claras |
| `auth` | El límite de autenticación necesita restricciones más claras |
| `deployment` | El despliegue necesita restricciones más claras |
| `monitoring-alerting` | El monitoreo necesita restricciones más claras |

## Barra de Calidad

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

## Chequeos Operativos

El método se mantiene mediante checks ejecutables:

| Check | Propósito |
|---|---|
| `validate-skills.mjs` | Paridad del bundle y cobertura del lockfile |
| `audit-semantics.mjs` | Deriva semántica, nombres retirados, templates débiles, enlaces, señales de riesgo |
| `evaluate-scenarios.mjs` | Expectativas de rutas de flujo de trabajo |
| `evaluate-behavioral-fixtures.mjs` | Forma de artefacto representativa |
| `check-all.mjs` | Gate local completo |

## Clases de Provenance

- **Original quirk:** authored en este repositorio para el flujo de trabajo quirk.
- **Rediseño quirk:** basado en una forma de flujo pública o previa existente, luego reescrita, renombrada, rerouteada o re-scopeada al sistema quirk.
- **Nombre de compatibilidad retenido:** un nombre de comando estable mantenido porque es útil para los usuarios, mientras el comportamiento circundante pertenece a este bundle.
- **Alias legacy retirado:** un nombre antiguo removido intencionalmente del enrutamiento activo.

## Regla de Mantenimiento

Al agregar, renombrar o retirar un skill:

1. Actualiza este archivo de procedencia.
2. Actualiza `docs/agents/skills-map.md`.
3. Actualiza o agrega scenario fixtures bajo `.agents/skills/skill-dev/evaluate-skill/scenarios/` y behavioral fixtures bajo `.agents/skills/skill-dev/evaluate-skill/behavioral-fixtures/` cuando el skill cambie rutas o formas de artefacto.
4. Ejecuta `validate-skills.mjs`, `audit-semantics.mjs` y `evaluate-scenarios.mjs`.

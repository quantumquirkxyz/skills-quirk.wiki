# Gobernanza de Work-Items

> Documento de referencia para la gobernanza de work-items en el repositorio **quirk Skills** (`quantumquirkxyz/skills-quirk`).  
> Este documento consolida la configuración del issue tracker, el formato de work-items, las etiquetas de triage, la disposición de documentación de dominio, el índice de gobernanza y el protocolo multi-agente.

---

## 1. Visión General de la Gobernanza de Work-Items

La gobernanza de work-items en quirk Skills define cómo se crean, enrutan, trian, implementan, revisan y publican los elementos de trabajo a lo largo de su ciclo de vida. El sistema se apoya en tres pilares:

1. **Issue tracker como fuente de verdad**: GitHub Issues es el registro canónico para specs, tickets y PRs vinculados.
2. **Formato de metadatos canónico**: Cada work-item (spec, ticket, PR) sigue una estructura de metadatos uniforme.
3. **Protocolo multi-agente**: Reglas explícitas de handoff, límites de sesión y registro de evidencia cuando múltiples agentes colaboran en el mismo proyecto.

El flujo general de gobernanza sigue este diagrama:

```mermaid
flowchart TD
    A[Work Item Router] --> B[triage]
    B --> C[to-spec]
    B --> D[to-tickets]
    B --> E[review-pr]
    B --> F[plan-review-fixes]
    B --> G[implement-review-fixes]
    B --> H[publish-open-pr]
    B --> I[ship-subissue]
    B --> J[ask-to]
    C --> K{¿Conflicto?}
    K -->|sí| L[resolving-merge-conflicts]
    L --> E
    K -->|no| M[flujo normal]
    E -->|hallazgos| F
    F --> G
    G --> E
    E -->|limpio| I
```

---

## 2. Configuración del Issue Tracker

El issue tracker para este repositorio es **GitHub Issues** en `quantumquirkxyz/skills-quirk`.

### 2.1 Herramientas

- **Creación y actualización de issues**: se usa el comando `gh issue`.
- **Publicación de PRs y metadatos de revisión**: se usa el comando `gh pr`.

### 2.2 Flujo de trabajo

- Los issues se crean y actualizan mediante `gh issue`.
- Los work-items vinculados se publican en orden de issue cuando una skill requiere un handoff respaldado por el tracker.
- Los PRs se gestionan con `gh pr` para publicación y metadatos de revisión cuando una skill entrega el trabajo a code review o envío.

### 2.3 Valores por defecto

| Tipo de work-item | Labels por defecto |
|---|---|
| Specs | `spec`, `ready-for-agent` |
| Tickets | `ready-for-agent` + labels justificadas heredadas del spec o issue padre |

Las milestones, project items y campos personalizados deben alinearse con el formato de work-item canónico.

### 2.4 Operaciones de wayfinding

| Skill | Operación |
|---|---|
| `to-spec` | Publica una spec issue. |
| `to-tickets` | Publica tickets tracer-bullet con bloqueos explícitos. |
| `publish-open-pr` | Publica una branch preparada como PR. |
| `ship-subissue` | Fusiona un PR limpio de subissue y cierra el issue vinculado cuando sea necesario. |

> **Nota**: Los PRs no se tratan como una superficie general de solicitud a menos que una skill lo indique explícitamente.

---

## 3. Formato de Work-Item

Forma de metadatos canónica para specs, tickets y PRs vinculados.

### 3.1 Campos de metadatos

| Campo | Descripción |
|---|---|
| `labels` | Etiquetas del issue tracker. |
| `milestone` | Milestone asociada. |
| `project` | Project item asociado. |
| `fields.work_type` | Tipo de trabajo (ej. `Epic`, `Feature`, `Bug`). |
| `fields.repo_scope` | Alcance del repositorio afectado. |
| `fields.phase` | Fase actual del work-item. |
| `fields.priority` | Prioridad. |
| `fields.risk` | Nivel de riesgo. |
| `fields.sprint` | Sprint asociado. |
| `fields.release_train` | Tren de releases. |
| `todo` | Lista de tareas pendientes. |

### 3.2 Reglas

- Las **specs** por defecto usan `spec` y `ready-for-agent` con `fields.work_type = Epic`.
- Los **tickets** por defecto usan `ready-for-agent` más labels justificadas heredadas del spec o issue padre.
- Se preservan los metadatos del issue o PR vinculado como fuente de verdad.
- No se inventan metadatos conflictivos del tracker en comentarios downstream o notas de handoff.

### 3.3 Acoplamiento con el tracker

| Skill | Rol en el formato |
|---|---|
| `to-spec` | Escribe la spec usando esta forma. |
| `to-tickets` | Preserva esta forma en cada ticket. |
| `plan-review-fixes` | Mantiene los mismos metadatos alineados con el loop de revisión. |
| `implement-review-fixes` | Mantiene los mismos metadatos alineados con el loop de revisión. |

---

## 4. Etiquetas de Triage

Las etiquetas de triage canónicas representan roles estables en el flujo de trabajo. Se debe usar el mapeo de strings reales del tracker para estos roles, manteniéndolo estable en este repositorio.

| Rol canónico | Propósito |
|---|---|
| `bug` | Defecto confirmado. |
| `enhancement` | Mejora o nueva funcionalidad. |
| `needs-triage` | Pendiente de clasificación inicial. |
| `needs-info` | Requiere información adicional del solicitante. |
| `ready-for-agent` | Listo para que un agente lo procese. |
| `ready-for-human` | Listo para revisión o acción humana. |
| `wontfix` | No se implementará. |

---

## 5. Disposición de Documentación de Dominio

La documentación de dominio durable se organiza en tres ubicaciones canónicas:

```mermaid
flowchart TD
    A[Repo root] --> B[CONTEXT.md]
    A --> C[docs/adr/]
    C --> D[ADR files]
    B --> E[Primary durable context]
    D --> F[Architectural decisions]
    E --> G[Domain vocabulary]
    F --> G
```

### 5.1 `CONTEXT.md` en la raíz

`CONTEXT.md` es el archivo de contexto durable primario. Debe permanecer en la raíz del repositorio y contener:

- Vocabulario de dominio local.
- Límites del proyecto.
- Convenciones de nombrado.
- Reglas de mantenimiento.

> **Maintenance Rule:** Este archivo es requerido. Debe nombrar el vocabulario local del dominio, los límites del proyecto y las convenciones de nomenclatura. Las skills deben referenciar este contexto y evitar vocabulario de repositorios no relacionados.

### 5.2 `docs/adr/` para ADRs

Los Architecture Decision Records (ADRs) se almacenan bajo `docs/adr/` cuando el repositorio adopta decisiones arquitectónicas formales. Cada ADR documenta:

- Contexto de la decisión.
- Alternativas consideradas.
- Consecuencias de la decisión adoptada.

### 5.3 `docs/agents/` para documentación del método

La documentación del método quirk (configuración del tracker, formato de work-items, etiquetas de triage, protocolo multi-agente, etc.) reside en `docs/agents/`. Esta es la documentación de referencia que las skills de flujo de trabajo consultan antes de actuar.

### 5.4 Reglas de consumo

- Leer documentos durables antes de detalles tácticos de tickets o implementación cuando una skill depende del vocabulario del proyecto.
- Mantener `CONTEXT.md` como fuente de verdad primaria para el contexto del proyecto.
- Este repositorio actualmente usa un contexto único en lugar de múltiples particiones de contexto.

---

## 6. Índice de Gobernanza

El archivo `docs/agents/index.md` es el mapa operativo del bundle de skills y la primera parada después de `work-item-router` para cualquier flujo de work-item o revisión.

### 6.1 Flujo de work-items

| Skill | Rol |
|---|---|
| `work-item-router` | Lee este índice primero antes de cualquier flujo de spec, ticket, project board o publicación. |
| `triage` | Usa este índice al clasificar issues y PRs en estados durables. |
| `to-spec` | Usa la configuración del tracker y el formato canónico de work-item. |
| `to-tickets` | Preserva la misma forma de metadatos en cada ticket. |
| `review-pr` | Evalúa contra el punto fijo del usuario, separando hallazgos de Standards y Spec. |
| `plan-review-fixes` | Convierte hallazgos de revisión en un plan de remediación concreto. |
| `implement-review-fixes` | Aplica las correcciones planificadas. |
| `publish-open-pr` | Publica una branch terminada como PR abierto. |
| `ship-subissue` | Fusiona un PR limpio y cierra el issue vinculado. |
| `ask-to` | Selector de ruta orientado al usuario después del preflight de gobernanza. |

Si una PR tiene conflictos durante la revisión o reparación, la resolución de estado de branch pertenece a `resolving-merge-conflicts` antes de que la revisión o el envío se reanuden.

### 6.2 Documentos de configuración

| Documento | Propósito |
|---|---|
| [quirk Method](quirk-method.md) | Vocabulario del método y barra de calidad |
| [Provenance](provenance.md) | Origen, rediseño, nombres retirados |
| [Issue tracker](issue-tracker.md) | Configuración del tracker |
| [Work item format](work-item-format.md) | Forma de metadatos para specs, tickets, PRs |
| [Domain docs](domain.md) | Disposición de vocabulario de dominio |
| [Triage labels](triage-labels.md) | Vocabulario de etiquetas de triage |
| [Skills map](skills-map.md) | Inventario completo de skills |
| [Skill inventory](skill-inventory.md) | Tabla de estado por skill |
| [Slash command map](slash-command-map.md) | Mapa plano de alias |
| [Skill templates](skill-templates.md) | Mapa de plantillas de artefactos |
| [Adoption guide](adoption-guide.md) | Instalación y sincronización |
| [Stack matrix](stack-matrix.md) | Skills específicas por stack |
| [Skill style guide](skill-style-guide.md) | Reglas de edición y autoría |
| [Release checklist](release-checklist.md) | Gates pre/post release |
| [Multi-agent protocol](multi-agent-protocol.md) | Reglas de handoff multi-sesión |
| [Provenance inventory](provenance-inventory.md) | Registros de procedencia |

---

## 7. Protocolo Multi-Agente

Use este protocolo cuando más de un agente o sesión trabaje en el mismo proyecto.

```mermaid
flowchart TD
    A[Agent A posee work item] --> B[Handoff a Agent B]
    B --> C{¿Nombra artefacto fuente?}
    C -->|no| D[Stop: handoff incompleto]
    C -->|sí| E{¿Nombra siguiente consumidor?}
    E -->|no| D
    E -->|sí| F{¿Nombra estado?}
    F -->|no| D
    F -->|sí| G{¿Nombra evidencia de validación?}
    G -->|no| D
    G -->|sí| H{¿Nombra bloqueos sin resolver?}
    H -->|no| D
    H -->|sí| I[Continuar]
    I --> J{¿Branch/ticket en conflicto?}
    J -->|sí| K[Stop y reconciliar propiedad]
    J -->|no| L[Proceder]
    L --> M{¿Plan obsoleto?}
    M -->|sí| N[Reejecutar paso de medición]
    M -->|no| O[Ejecutar plan]
```

### 7.1 Reglas de handoff

- Un agente **posee un work item a la vez**.
- Todo handoff debe nombrar: artefacto fuente, siguiente consumidor, estado actual, evidencia de validación y bloqueos sin resolver.
- No duplicar trabajo ya reclamado en el tracker.
- No fusionar las responsabilidades de revisión, reparación y envío en una acción opaca.
- Un subagente puede investigar o revisar, pero el agente principal posee la síntesis final y el estado orientado al usuario.
- Un work item no es reclamable hasta que su propietario, alcance y siguiente consumidor estén registrados en el tracker o en el artefacto de handoff.
- Si dos sesiones descubren una nueva superposición no cubierta por la matriz, pausar la mutación, registrar la superposición en `docs/agents/conflict-matrix.md` y reanudar solo después de que exista una regla primaria explícita.
- Si un handoff está incompleto, mantener el trabajo con el propietario actual en lugar de permitir que otro agente infiera la intención a partir del nombre de la branch o el título del issue.

### 7.2 Handoffs estándar

| Productor | Consumidor | Artefacto |
|---|---|---|
| `grill-with-docs` | `to-spec` | Decisiones aclaradas, actualizaciones de glosario/ADR |
| `to-spec` | `to-tickets` | Issue de spec |
| `to-tickets` | `implement` | Ticket reclamable |
| `implement` | `publish-open-pr` | Branch de issue validada |
| `review-pr` | `plan-review-fixes` | Hallazgos de Standards y Spec |
| `plan-review-fixes` | `implement-review-fixes` | Comentario de PR del Review Fix Plan |
| `implement-review-fixes` | `review-pr` | Nota de implementación y validación |
| `review-pr` | `ship-subissue` | Estado de revisión limpio |

### 7.3 Límites de sesión

- Cada sesión de agente debe terminar con un handoff explícito o un estado claimable registrado.
- Si una sesión finaliza sin handoff, el work-item permanece con el último propietario conocido.
- No se debe asumir continuidad de estado entre sesiones sin un artefacto de handoff válido.

### 7.4 Registro de evidencia

- Cada handoff debe incluir evidencia de validación (logs, resultados de prueba, checks pasados).
- Los hallazgos de revisión (`review-pr`) se registran como comentarios de PR con etiquetas `Standards` y `Spec` separadas.
- Los planes de remediación (`plan-review-fixes`) se registran como comentarios de PR estructurados.
- Las correcciones implementadas (`implement-review-fixes`) se registran como notas de implementación con validación adjunta.

### 7.5 Manejo de conflictos

| Situación | Regla |
|---|---|
| Dos agentes tocan la misma branch o ticket | Detenerse y reconciliar propiedad |
| El plan está obsoleto | Reejecutar el paso de medición antes de editar |
| La validación falla después de la reparación | Mantener el PR en `review-fix-loop`, no enviar |
| Aparece una nueva superposición y no existe una regla primaria | Detener el enrutamiento, actualizar la matriz de conflictos, luego reanudar con una regla primaria explícita |

---

## 8. Reglas de Enrutamiento de Work-Items

El enrutamiento de work-items en quirk Skills sigue estas reglas:

1. **Preflight de gobernanza**: Antes de cualquier acción, el `work-item-router` lee el índice de gobernanza (`docs/agents/index.md`) para determinar la skill apropiada.
2. **Triage como puerta de entrada**: Todo issue o PR nuevo pasa por `triage`, que clasifica el elemento en un estado durable usando las etiquetas canónicas.
3. **Especificación primero**: Si el trabajo no tiene una spec clara, el flujo dirige a `to-spec` para crear una.
4. **Tickets derivados**: Una spec aprobada se descompone en tickets mediante `to-tickets`, cada uno con bloqueos explícitos.
5. **Implementación y revisión**: Los tickets se implementan, revisan y reparan siguiendo el loop `review-pr` → `plan-review-fixes` → `implement-review-fixes` hasta obtener una revisión limpia.
6. **Publicación y envío**: Un work-item limpio se publica como PR (`publish-open-pr`) y se envía (`ship-subissue`) tras la fusión.
7. **Resolución de conflictos**: Si surgen conflictos de branch durante el flujo, `resolving-merge-conflicts` interviene antes de continuar.
8. **Selector de ruta**: `ask-to` es la interfaz orientada al usuario para elegir la skill o flujo adecuado cuando el siguiente paso no es obvio.

> **Regla de acoplamiento con el tracker**: Todos los work-items creados o modificados por las skills deben mantener los metadatos del tracker como fuente de verdad. No se deben inventar metadatos conflictivos en comentarios o notas de handoff.

---

## 9. Relación con el Bundle de Skills

El bundle canónico de skills reside en `.agents/skills/`. La vista de compatibilidad en `.claude/skills/` expone los mismos skills como symlinks para consumidores que esperan esa disposición.

```mermaid
flowchart LR
    A[Canonical skill] --> B[SKILL.md]
    A --> C[skills-lock.json]
    D[Compatibility view] --> E[.claude/skills/ symlinks]
    E --> A
```

Las skills de flujo de trabajo (workflow skills) son aquellas que modifican estado en el issue tracker o en el repositorio. Su autoridad operativa se declara en sus metadatos y se audita mediante el protocolo descrito en este documento.

---

*Última actualización: este documento consolida la gobernanza de work-items a partir de `docs/agents/issue-tracker.md`, `docs/agents/work-item-format.md`, `docs/agents/triage-labels.md`, `docs/agents/domain.md`, `docs/agents/index.md` y `docs/agents/multi-agent-protocol.md`.*

# Workflows — Guía de flujos de trabajo

> Documentación completa de los flujos de trabajo en el repositorio quirk Skills.  
> Los nombres de skills y código se presentan en inglés. Todo el contenido explicativo está en español.

---

## Índice

1. [Visión general](#visión-general)
2. [Flujo estándar de características](#flujo-estándar-de-características)
3. [Flujo de corrección de errores](#flujo-de-corrección-de-errores)
4. [Flujo de operaciones](#flujo-de-operaciones)
5. [Preflight de gobernanza de work-items](#preflight-de-gobernanza-de-work-items)
6. [Enrutamiento y clarificación](#enrutamiento-y-clarificación)
7. [Especificación y tickets](#especificación-y-tickets)
8. [Implementación](#implementación)
9. [Revisión y reparación](#revisión-y-reparación)
10. [Entrega (shipping)](#entrega-shipping)
11. [Puntos de entrada alternativos](#puntos-de-entrada-alternativos)
12. [Resolución de conflictos de rama](#resolución-de-conflictos-de-rama)

---

## Visión general

El método `quirk` prescribe: **clarificar antes de construir**, **preservar contexto**, **dividir el trabajo en slices reclamables**, **revisar contra los ejes Standards y Spec por separado**, **reparar con un plan explícito**, y **hacer merge solo con evidencia limpia**.

Los flujos de trabajo están diseñados para mover el trabajo desde la intención ambigua hasta la entrega validada sin perder contexto, ampliar el alcance, ni ocultar riesgos.

### Principios rectores

| Principio | Descripción |
|---|---|
| **Contexto antes de acción** | Construir un context pack fresco antes de trabajo amplio. Preferir docs del repo, ADRs, estado del issue tracker y evidencia directa del código sobre la memoria. |
| **Preguntas antes de compromisos** | Usar `grill` o `grill-with-docs` cuando el trabajo es ambiguo. Las decisiones se toman con el usuario, no se adivinan. |
| **Artefactos sobre vibraciones** | Specs, tickets, cuerpos de PR, planes de revisión, notas de implementación, ADRs y handoffs deben ser duraderos para que otro agente los consuma después. |
| **Slices verticales sobre dumps horizontales** | Los tickets deben ser caminos estrechos y completos a través de comportamiento, validación y entrega. |
| **Medición antes de reparación** | `review-pr` mide Standards y Spec por separado. `plan-review-fixes` planifica. `implement-review-fixes` ejecuta. `ship-subissue` envía. |
| **Estado de rama antes de reparación** | Si una rama de PR está en conflicto, resolver ese problema de estado de rama primero con `resolving-merge-conflicts`, luego volver a revisión y reparación. |
| **Especialización repo-local** | Cada proyecto es dueño de su propio lenguaje de dominio, configuración del tracker, comandos y límites de riesgo. |
| **Cerrar ante la incertidumbre** | Puntos fijos faltantes, planes obsoletos, trazabilidad de issues poco clara, bloqueadores no resueltos y validación omitida deben ser expuestos. |

---

## Flujo estándar de características

Este es el flujo canónico para trabajo de características nuevas. Sigue el método quirk desde la clarificación inicial hasta la entrega validada.

### Diagrama de flujo

```mermaid
flowchart TD
    A[ask-to] --> B[grill-with-docs]
    B --> C[to-spec]
    C --> D[to-tickets]
    D --> E[implement]
    E --> F[publish-open-pr]
    F --> G[review-pr]
    G --> H{findings?}
    H -->|yes| I[review-fix-loop]
    I --> G
    H -->|no| J[ship-subissue]
```

### Diagrama de secuencia

```mermaid
sequenceDiagram
    participant U as User or AI agent
    participant A as ask-to
    participant G as grill-with-docs
    participant S as to-spec
    participant T as to-tickets
    participant I as implement
    participant P as publish-open-pr
    participant R as review-pr
    participant F as review-fix-loop
    participant M as ship-subissue

    U->>A: Preguntar qué hacer a continuación
    A->>G: Enrutar a plan sharpening
    G->>S: Publicar spec
    S->>T: Dividir en tickets
    T->>I: Implementar cada ticket
    I->>P: Abrir PR
    P->>R: Revisar PR
    R-->>F: Si se necesitan correcciones
    F->>R: Re-revisar hasta estar limpio
    R-->>M: Cuando está limpio
```

### Pasos del flujo

| Paso | Skill | Propósito | Cuándo usarlo | Qué produce | Qué sigue |
|---|---|---|---|---|---|
| 1 | `ask-to` | Enrutar al siguiente paso correcto | Cuando el enrutamiento es ambiguo o el request no es un work item reclamado | Decisión de enrutamiento | `grill-with-docs` |
| 2 | `grill-with-docs` | Afilar planes mediante entrevista | Cuando el trabajo es ambiguo y existe codebase | Documentación actualizada + plan afilado | `to-spec` |
| 3 | `to-spec` | Convertir conversación en spec publicada | Después de clarificación | Especificación publicada en el issue tracker | `to-tickets` |
| 4 | `to-tickets` | Dividir plan en tickets tracer-bullet | Después de la spec | Tickets claimables y bloqueados | `implement` |
| 5 | `implement` | Implementar trabajo desde spec o tickets | Cuando se tiene un plan claro | Código implementado + tests | `publish-open-pr` |
| 6 | `publish-open-pr` | Abrir PR desde rama de issue | Después de implementación | Pull request abierto | `review-pr` |
| 7 | `review-pr` | Revisar PR contra ejes Standards y Spec | Siempre después de abrir PR | Hallazgos de revisión o señal limpio | `review-fix-loop` o `ship-subissue` |
| 8 | `review-fix-loop` | Orquestar ciclo de reparación | Cuando la revisión tiene hallazgos | Ciclo de plan-reparación-ejecución | `review-pr` |
| 9 | `ship-subissue` | Merge de PR limpio y cierre de issue vinculado | Cuando la revisión está limpia | Merge + cierre de issue | Fin del flujo |

### Ciclo de revisión y reparación

Si `review-pr` encuentra hallazgos, el flujo entra en el ciclo de reparación:

```mermaid
flowchart LR
    A[review-pr] -->|findings| B[plan-review-fixes]
    B --> C[implement-review-fixes]
    C --> D[review-pr]
    D -->|clean| E[ship-subissue]
    D -->|findings| B
```

| Paso | Skill | Propósito | Qué produce |
|---|---|---|---|
| Planificar | `plan-review-fixes` | Convertir hallazgos de revisión en plan de remediación | Plan de correcciones publicado como comentario de PR |
| Implementar | `implement-review-fixes` | Aplicar las correcciones planificadas | Código corregido |
| Re-verificar | `review-pr` | Revisar PR nuevamente | Hallazgos limpios o nuevas correcciones |

---

## Flujo de corrección de errores

Este flujo se enfoca en diagnosticar y corregir errores de forma iterativa, ideal para fallos difíciles de reproducir o intermitentes.

### Diagrama de flujo

```mermaid
flowchart LR
    A[ask-to] --> B[diagnosing-bugs]
    B --> C[tdd]
    C --> D[implement]
    D --> E[publish-open-pr]
    E --> F[review-pr]
```

### Pasos del flujo

| Paso | Skill | Propósito | Cuándo usarlo | Qué produce | Qué sigue |
|---|---|---|---|---|---|
| 1 | `ask-to` | Enrutar al flujo de corrección | Cuando se reporta un error | Decisión de enrutamiento | `diagnosing-bugs` |
| 2 | `diagnosing-bugs` | Bucle de diagnóstico para errores difíciles | Cuando el error es intermitente, ambiguo o difícil de reproducir | Diagnóstico con reproducción | `tdd` |
| 3 | `tdd` | Desarrollo guiado por pruebas | Cuando se tiene un diagnóstico | Pruebas que fallan + diseño de solución | `implement` |
| 4 | `implement` | Implementar la corrección | Cuando se tienen pruebas de fallo | Corrección implementada | `publish-open-pr` |
| 5 | `publish-open-pr` | Abrir PR | Después de implementar | Pull request | `review-pr` |
| 6 | `review-pr` | Revisar PR | Siempre | Hallazgos o señal limpio | `review-fix-loop` o `ship-subissue` |

> **Nota**: Después de `review-pr`, si hay hallazgos, usar `review-fix-loop` antes de `ship-subissue`.

---

## Flujo de operaciones

Este flujo cubre las actividades de release, deployment y monitoreo. Es un flujo continuo en lugar de un flujo con inicio y fin definidos.

### Diagrama de flujo

```mermaid
flowchart LR
    A[release-management] --> B[deployment]
    B --> C[observability]
    C --> D[monitoring-alerting]
    D --> C
```

### Pasos del flujo

| Paso | Skill | Propósito | Cuándo usarlo | Qué produce |
|---|---|---|---|---|
| 1 | `release-management` | Planificar el tren de releases y handoff de CI | Antes de cada release | Plan de release, gates de deployment |
| 2 | `deployment` | Definir cómo se construye, libera y revierte el proyecto | Durante setup o cambios de infraestructura | Seam de deployment operativa |
| 3 | `observability` | Definir logs, métricas, traces y alertas | Durante diseño de sistema | SLIs, SLOs, dashboards, reglas de alerta |
| 4 | `monitoring-alerting` | Monitorear sistema en producción | Continuamente | Alertas, runbooks, dashboards |

> **Nota**: Este flujo es cíclico. `observability` alimenta `monitoring-alerting`, que a su vez puede detectar la necesidad de un nuevo `deployment` o `release-management`.

---

## Preflight de gobernanza de work-items

Antes de cualquier flujo de work-item o revisión, `work-item-router` actúa como el preflight de gobernanza.

### ¿Qué es `work-item-router`?

`work-item-router` fuerza la lectura del índice de gobernanza antes de rutar specs, tickets, project boards o flujos de publicación.

### Propósito

- Verificar que el tracker de issues y la propiedad hayan sido configurados correctamente
- Leer el índice de governance (`docs/agents/index.md`) antes de cualquier flujo de work-item
- Asegurar que las etiquetas de triage, formato de work-item y configuración del tracker estén actualizados

### Cuándo usarlo

- Antes de cualquier flujo de work-item (`to-spec`, `to-tickets`, `review-pr`, etc.)
- Cuando la gobernanza del tracker o la propiedad puedan haber cambiado
- Al inicio de una nueva sesión de trabajo

### Qué produce

- Lectura confirmada del índice de governance
- Validación de configuración del tracker
- Contexto fresco para el siguiente skill

### Qué sigue

Después de `work-item-router`, el flujo continúa con `ask-to` para enrutamiento ambiguo o directamente con el skill específico del flujo.

---

## Enrutamiento y clarificación

### `ask-to`

**Propósito**: Enrutar al siguiente paso correcto cuando el enrutamiento es ambiguo o el request no es un work item reclamado.

**Cuándo usarlo**:
- Cuando el usuario pregunta "¿qué hago ahora?"
- Cuando el request no se ajusta a un flujo de work-item conocido
- Después de `work-item-router` cuando el siguiente paso no está claro

**Qué produce**: Decisión de enrutamiento hacia el skill apropiado.

**Qué sigue**: El skill enrutado (típicamente `grill-with-docs` para trabajo de características).

### `grill-with-docs`

**Propósito**: Afilar planes mediante entrevista y actualizar documentación durable cuando existe una codebase.

**Cuándo usarlo**:
- Cuando el trabajo es ambiguo y necesita aclaración
- Cuando existe codebase y se deben actualizar docs duraderos
- Antes de crear una spec o plan

**Qué produce**:
- Documentación actualizada (ADRs, docs de dominio)
- Plan afilado con decisiones explícitas
- Contexto preservado para el siguiente paso

**Qué sigue**: `to-spec` para convertir el plan afilado en una especificación publicada.

> **Nota**: `grill-with-docs` es la versión orientada a codebase de `grill`. Usa `grill` cuando no hay codebase existente o cuando se quiere un enfoque más ligero.

---

## Especificación y tickets

### `to-spec`

**Propósito**: Convertir la conversación actual en una especificación publicada en el issue tracker.

**Cuándo usarlo**:
- Después de `grill-with-docs` cuando el plan está afilado
- Cuando se necesita una especificación durable antes de dividir el trabajo

**Qué produce**: Especificación publicada en el issue tracker con:
- Contexto y objetivo
- Alcance explícito (dentro y fuera)
- Criterios de aceptación
- Huellas de handoff para el siguiente consumidor

**Qué sigue**: `to-tickets` para dividir la especificación en tickets trazables.

### `to-tickets`

**Propósito**: Dividir un plan, spec o conversación en un conjunto de tickets tracer-bullet, cada uno declarando sus bordes bloqueantes.

**Cuándo usarlo**:
- Después de `to-spec` cuando se tiene una especificación
- Cuando se necesita dividir trabajo en slices reclamables

**Qué produce**: Tickets tracer-bullet con:
- Alcance narrow y end-to-end
- Dependencias explícitas
- Criterios de "hecho"
- Estados bloqueado/desbloqueado

**Qué sigue**: `implement` para implementar cada ticket de forma individual.

---

## Implementación

### `implement`

**Propósito**: Implementar trabajo desde una spec o conjunto de tickets.

**Cuándo usarlo**:
- Cuando se tiene un plan claro (spec o tickets)
- Para cada ticket individual del flujo

**Qué produce**:
- Código implementado
- Tests asociados
- Validación local

**Qué sigue**: `publish-open-pr` para abrir un pull request.

### `publish-open-pr`

**Propósito**: Publicar un pull request desde una rama de issue ya preparada.

**Cuándo usarlo**:
- Después de `implement` cuando el trabajo está listo para revisión
- Cuando se tiene una rama de issue limpia

**Qué produce**: Pull request abierto con:
- Descripción del cambio
- Evidencia de validación
- Referencias a issues/tickets vinculados

**Qué sigue**: `review-pr` para revisar el PR.

---

## Revisión y reparación

### `review-pr`

**Propósito**: Revisar cambios desde un punto fijo contra dos ejes separados: Standards y Spec.

**Cuándo usarlo**:
- Siempre después de `publish-open-pr`
- Después de `implement-review-fixes` en el ciclo de reparación

**Qué produce**: Hallazgos de revisión clasificados en:
- **Standards**: Convenciones de código, estilo, seguridad, performance
- **Spec**: Cumplimiento de la especificación, criterios de aceptación

**Qué sigue**:
- Si hay hallazgos → `review-fix-loop`
- Si está limpio → `ship-subissue`

### `plan-review-fixes`

**Propósito**: Convertir los hallazgos de `review-pr` en un plan de remediación concreto y publicarlo como comentario de PR.

**Cuándo usarlo**:
- Cuando `review-pr` encuentra hallazgos
- Dentro del ciclo `review-fix-loop`

**Qué produce**: Plan de correcciones publicado como comentario de PR con:
- Lista de hallazgos
- Correcciones planificadas
- Esfuerzo estimado

**Qué sigue**: `implement-review-fixes` para ejecutar el plan.

### `implement-review-fixes`

**Propósito**: Aplicar las correcciones planificadas por `plan-review-fixes`.

**Cuándo usarlo**:
- Después de `plan-review-fixes`
- Dentro del ciclo `review-fix-loop`

**Qué produce**: Código corregido según el plan.

**Qué sigue**: `review-pr` para volver a revisar el PR.

### `review-fix-loop`

**Propósito**: Orquestar el ciclo de reparación del PR hasta que esté limpio o bloqueado.

**Cuándo usarlo**:
- Cuando `review-pr` encuentra hallazgos
- Coordina `plan-review-fixes` y `implement-review-fixes`

**Qué produce**: Ciclo de plan-reparación-ejecución-revisión hasta:
- PR limpio → `ship-subissue`
- Bloqueo irresoluble → detener con evidencia

**Diagrama del ciclo**:

```mermaid
flowchart LR
    A[review-pr] -->|findings| B[plan-review-fixes]
    B --> C[implement-review-fixes]
    C --> A
    A -->|clean| D[ship-subissue]
```

---

## Entrega (shipping)

### `ship-subissue`

**Propósito**: Merge de PR limpio, marcar como completado y cerrar el issue vinculado — con disciplina de release.

**Cuándo usarlo**:
- Solo después de `review-pr` limpio
- Solo cuando la validación es conocida y verde

**Qué produce**:
- Merge del PR
- Cierre del issue vinculado
- Actualización del tracker de project
- Notas de release si aplica

**Qué sigue**: Fin del flujo, o nuevo flujo para el siguiente work item.

> **Importante**: `ship-subissue` es el único skill que puede mergear y cerrar issues. No se debe saltar la revisión.

---

## Puntos de entrada alternativos

Además del flujo estándar de características, existen puntos de entrada alternativos para situaciones específicas:

| Skill | Cuándo usarlo | Propósito |
|---|---|---|
| `project-development` | La forma del proyecto o stack no está clara | Evaluar forma del proyecto, ajuste de agente y punto de partida arquitectónico |
| `project-viability` | Se necesita una evaluación estructurada de salud, arquitectura y escalabilidad | Analizar codebase contra `CONTEXT.md` y ADRs antes de comprometer más trabajo |
| `wayfinder` | El esfuerzo es demasiado grande para una sesión | Planificar chunk grande de trabajo como mapa de decision tickets en el issue tracker |
| `triage` | Issues o PRs externos necesitan clasificación | Mover issues y PRs externos a través de state machine de roles de triage |
| `diagnosing-bugs` | Un fallo necesita un bucle de reproducción ajustado | Diagnosis loop para errores difíciles y regresiones de performance |
| `nextjs` | Next.js app surface necesita restricciones más claras | Shape Next.js projects around routes, server/client seams, data flow |
| `react` | React component structure necesita restricciones más claras | Diseñar estructura de componentes React y seams de estado |
| `postgres` | PostgreSQL schema necesita restricciones más claras | Shape PostgreSQL schema and query decisions |
| `auth` | Auth boundary necesita restricciones más claras | Diseñar authentication/authorization como seam explícita |
| `deployment` | Deployment necesita restricciones más claras | Definir cómo se construye, libera y revierte el proyecto |
| `monitoring-alerting` | Monitoring necesita restricciones más claras | Monitoreo en producción con alertas y runbooks |

### Diagrama de puntos de entrada

```mermaid
flowchart TD
    A[ask-to] --> B{¿Qué tipo de trabajo?}
    B -->|Característica estándar| C[grill-with-docs]
    B -->|Proyecto nuevo| D[project-development]
    B -->|Viabilidad| E[project-viability]
    B -->|Esfuerzo grande| F[wayfinder]
    B -->|Issues/PRs externos| G[triage]
    B -->|Error difícil| H[diagnosing-bugs]
    B -->|Stack específico| I[nextjs/react/postgres/auth/deployment]
```

---

## Resolución de conflictos de rama

### `resolving-merge-conflicts`

**Propósito**: Resolver estado de rama bloqueado o conflictivo — conflictos de merge/rebase en progreso, correcciones de rama de PR, u otros bloqueadores de estado de rama que necesitan resolución deliberada.

**Cuándo usarlo**:
- Cuando una rama de PR está en conflicto durante revisión o reparación
- Cuando el merge/rebase está bloqueado
- Cuando se necesita resolver conflictos antes de continuar con revisión o envío

**Qué produce**:
- Estado de rama resuelto
- Conflicto de merge/rebase solucionado
- Rama lista para continuar con revisión o envío

**Qué sigue**:
- Volver a `review-pr` para continuar la revisión
- Luego `review-fix-loop` si hay hallazgos
- Finalmente `ship-subissue` cuando esté limpio

### Regla de estado de rama

> **Regla crítica**: Si una rama de PR está en conflicto mientras la revisión o reparación está en progreso, la resolución de estado de rama pertenece a `resolving-merge-conflicts` antes de que la revisión o el envío continúen.

### Diagrama de flujo con conflicto

```mermaid
flowchart TD
    A[review-pr] --> B{¿Conflicto?}
    B -->|yes| C[resolving-merge-conflicts]
    C --> A
    B -->|no| D{findings?}
    D -->|yes| E[review-fix-loop]
    E --> A
    D -->|no| F[ship-subissue]
```

---

## Tabla de referencia rápida

| Flujo | Entrada | Salida |
|---|---|---|
| **Estándar** | `ask-to` → `grill-with-docs` → `to-spec` → `to-tickets` → `implement` → `publish-open-pr` → `review-pr` → `ship-subissue` | Feature merged y entregada |
| **Bug fix** | `ask-to` → `diagnosing-bugs` → `tdd` → `implement` → `publish-open-pr` → `review-pr` → `ship-subissue` | Bug corregido y entregado |
| **Operaciones** | `release-management` → `deployment` → `observability` → `monitoring-alerting` | Sistema operativo y monitoreado |
| **Reparación** | `review-pr` → `plan-review-fixes` → `implement-review-fixes` → `review-pr` | PR limpio para envío |
| **Conflicto** | Cualquier flujo → `resolving-merge-conflicts` → continuar flujo | Rama resuelta |

---

## Calidad bar

Un artefacto quirk es aceptable cuando responde:

| Pregunta | Por qué importa |
|---|---|
| ¿Cuál es la fuente de verdad? | Previene drift y duplicación |
| ¿Qué está en scope? | Mantiene slices narrow y reclamables |
| ¿Qué está explícitamente fuera de scope? | Expone riesgo temprano |
| ¿Quién o qué consume este artefacto después? | Hace los handoffs duraderos |
| ¿Qué evidencia prueba que está hecho? | Permite revisión limpia y envío |
| ¿Qué riesgo permanece? | Preserva incertidumbre para el próximo paso |

Si un artefacto no puede responder estas preguntas, mejorar el artefacto antes de enrutarlo downstream.

---

## Navegación

- [Volver al índice de documentación](../README.md)
- [quirk Method](quirk-method.md)
- [Skills Map](../agents/skills-map.md)
- [Agent Skills Index](../agents/index.md)
- [Adoption Guide](../agents/adoption-guide.md)

# Core Flow

Las skills de **Core Flow** encadenan el trabajo desde una idea inicial hasta un merge limpio. Esta es la columna vertebral del método qquirk.

## Diagrama del Flujo

```mermaid
flowchart TD
    A[setup-qquirk-skills] --> B[ask-to]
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

## Skills del Core Flow

### `setup-qquirk-skills`

Configura un repositorio para trabajar con flujos qquirk. Se ejecuta **una sola vez por repo**.

- Inicializa `.agents/skills/`, `.claude/skills/`, `CONTEXT.md`
- Conecta el issue tracker
- Define comandos de validación

### `ask-to`

Enrutador conversacional. Cuando no sepas qué skill usar, `ask-to` decide el siguiente paso.

- Lee la solicitud del usuario
- Consulta el `context-pack` actual
- Devuelve: skill a invocar + razón + artefactos esperados

### `grill-with-docs` / `grill-me` / `grilling`

Skills de entrevista. Filtran la idea inicial mediante preguntas duras hasta que el plan es defendible.

- **`grill-me`**: sesión de entrevista libre
- **`grill-with-docs`**: entrevista con documentos de referencia adjuntos
- **`grilling`**: vocabulario y principios de grilling

Producto: un plan ajustado, sin ambigüedades explotables.

### `to-spec`

Convierte la conversación (incluyendo el resultado del grill) en un **spec publicado**.

- Estructura: goals, non-goals, API surface, data model, UX, risks
- Vive en `docs/specs/` o equivalente
- Versionado por PR

### `to-tickets`

Divide el spec en **tickets tracer-bullet**: cada uno entrega un corte vertical observable, no una capa horizontal.

- Cada ticket es reclamable de forma independiente
- Mantiene dependencias explícitas
- Formato definido en `docs/agents/work-item-format.md`

### `implement`

Implementa el trabajo a partir de un spec o de tickets. Sigue el flujo:

1. Crear rama desde el issue
2. Implementar de forma incremental
3. Validar localmente (`check-all`)
4. Preparar para PR

### `publish-open-pr`

Abre un PR en GitHub desde la rama del issue ya implementada.

- Título, descripción y labels según el spec
- Enlaza el issue origen
- Si GitHub rechaza el path non-draft, usa fallback a draft

### `review-pr`

Revisa un PR contra dos ejes separados:

- **Standards**: ¿El código sigue los estándares del repo?
- **Spec**: ¿El código cumple lo que pidió el issue/PRD?

Publica los hallazgos con referencias a archivo/línea exactas.

### `review-fix-loop`

Orquesta el ciclo de reparación cuando `review-pr` encuentra issues:

```
review-pr (dirty) → plan-review-fixes → implement-review-fixes
    → review-pr (clean) → ship-subissue
```

Si la rama entra en conflicto, redirige a `resolving-merge-conflicts` antes de continuar.

### `plan-review-fixes`

Convierte los hallazgos de `review-pr` en un **plan de remediación concreto** y lo publica como comentario en el PR.

- Cada hallazgo → acción específica → archivo/línea
- Ordena por impacto y dependencias

### `implement-review-fixes`

Aplica el plan de remediación a través del flujo `implement`. Valida localmente y reporta.

### `ship-subissue`

Fusiona un PR limpio y cierra el issue asociado.

- Solo se ejecuta tras un `review-pr` limpio
- Marca el issue como completado
- Cierra el link en el tracker

## Secuencia Estándar (Feature Work)

```mermaid
sequenceDiagram
    participant U as User
    participant A as ask-to
    participant G as grill-with-docs
    participant S as to-spec
    participant T as to-tickets
    participant I as implement
    participant P as publish-open-pr
    participant R as review-pr
    participant F as review-fix-loop
    participant M as ship-subissue

    U->>A: ¿Qué hago?
    A->>G: Ruta hacia grill
    G->>S: Plan ajustado
    S->>T: Spec publicado
    T->>I: Tickets
    I->>P: PR abierto
    P->>R: Revisión
    R-->>F: Si hay hallazgos
    F->>R: Re-revisión
    R-->>M: Limpio → merge
```

## Soporte Contextual

| Skill Auxiliar | Uso |
|---|---|
| `project-development` | Evaluar forma del proyecto antes de empezar |
| `context-pack` | Construir un pack de contexto fresco y mínimo |
| `work-item-router` | Forzar lectura del índice de gobernanza antes de enrutar |
| `domain-modeling` | Fijar vocabulario y modelo de dominio |
| `codebase-design` | Diseñar módulos profundos y seams |

## Anti-patrones

- Saltarse `grill-with-docs` y saltar directo a `implement`
- Crear tickets horizontales (por capa) en vez de verticales (tracer-bullet)
- Mezclar Standards y Spec en una sola revisión
- Hacer `ship-subissue` sin un `review-pr` limpio
- Saltarse `setup-qquirk-skills` en repos nuevos

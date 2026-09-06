# Skills: Support

Skills de **soporte** para cuando necesitas utilidades específicas: prototipos, investigación, diagnóstico, o transferencia de trabajo.

## Skills Disponibles

| Skill | Propósito |
|---|---|
| `artifact-handoff` | Transferir artefactos estructurados entre skills |
| `handoff` | Compactar conversación en documento de transferencia |
| `prototype` | Construir prototipo desechable para responder pregunta de diseño |
| `research` | Investigar pregunta contra fuentes primarias |
| `tdd` | Desarrollo guiado por tests |
| `diagnosing-bugs` | Loop de diagnóstico para bugs difíciles |
| `resolving-merge-conflicts` | Resolver estado de rama en conflicto |
| `capability-router` | Enrutar trabajo por capacidades declaradas |
| `code-review` | Revisar cambios contra Standards y Spec |

## Casos de Uso

### Prototyping (`prototype`)

Cuando necesitas validar una idea antes de comprometerte:

```mermaid
flowchart TD
    P[Pregunta de diseño] --> R[Prototype]
    R --> T[Test de concepto]
    T -->|Valida| I[Implementación real]
    T -->|No valida| A[Abandonar o pivote]
```

**No es producción.** Es para responder preguntas como:
- "¿Este state model se siente bien?"
- "¿Este UI es lo que queremos?"
- "¿Esta library funciona para nuestro caso?"

### Research (`research`)

Cuando necesitas investigar un tema antes de implementar:

1. Define la pregunta
2. Busca fuentes primarias (no tutoriales de nivel 2+)
3. Captura hallazgos en archivo `.md`
4. Incluye pros, cons, y uncertainty areas

### Diagnosing Bugs (`diagnosing-bugs`)

Loop estructurado:

```mermaid
flowchart LR
    B[Bug] --> H[Hypothesis]
    H --> T[Test hypothesis]
    T -->|Confirm| F[Fix]
    T -->|Reject| H2[New hypothesis]
    F --> V[Verify]
```

Usa cuando:
- El bug es no determinístico
- La causa raíz no es obvia
- Hay regresión de performance

### Resolving Merge Conflicts (`resolving-merge-conflicts`)

Cuando una rama está bloqueada por conflictos:

1. Identificar conflicto más reciente
2. Decidir resolución (ours vs theirs vs merge)
3. Aplicar y verificar
4. Retornar a `review-fix-loop`

### TDD (`tdd`)

Red → Green → Refactor

```
1. Escribir test que falla (RED)
2. Implementar mínimo para pasar (GREEN)
3. Refactorizar código y test (REFACTOR)
4. Repetir
```

## Handoff (`handoff`)

Cuando necesitas transferir trabajo entre sesiones o agentes:

**Formato mínimo:**
```markdown
# Handoff: [ticket/title]

## Estado actual
[Where we are]

## Lo que queda
[Remaining work]

## Decisiones tomadas
[Key decisions]

## Siguiente paso
[Immediate next action]
```

## Capability Router (`capability-router`)

Enruta trabajo basándose en lo que cada skill puede hacer:

1. Declarar capabilities de cada skill
2. Matchear request contra capabilities
3. Devolver skill + reason + expected artifacts

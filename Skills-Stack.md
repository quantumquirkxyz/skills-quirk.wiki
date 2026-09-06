# Skills: Stack Specializations

Skills especializadas por **stack tecnológico**. Cada una codifica los seams específicos de esa tecnología.

## Especializaciones Disponibles

| Skill | Stack | Propósito |
|---|---|---|
| `nextjs` | Next.js | Routes, server/client seams, data flow |
| `react` | React | Component structure, state seams |
| `vercel` | Vercel | Deployment y runtime |
| `postgres` | PostgreSQL | Schema y query decisions |
| `search` | Search | Indexing y relevance |
| `queueing` | Queueing | Background processing, message flow |
| `mobile` | Mobile | Device constraints, offline, platform seams |
| `payments` | Payments | Flows de pago, reconciliación, rollback |

## Next.js (`nextjs`)

```mermaid
flowchart LR
    subgraph Routes
        R1[app/]
        R2[pages/]
    end
    subgraph Seams
        S1[Server Component]
        S2[Client Component]
        S3[API Route]
    end
    R1 --> S1
    R2 --> S2
    S2 --> S3
```

### Reglas clave

- Server Components como default
- Client Components solo cuando se necesita interactivity
- API Routes para seams con lógica de servidor

## React (`react`)

> "Estructura de componentes y state seams que mantienen el UI composable y testeable"

### Principios

1. **Separar state local de global**: Local para UI, global para dominio
2. **Componentes puros primero**: Solo añadir state cuando sea necesario
3. **Tests en seams de props**: No testear implementación interna

## PostgreSQL (`postgres`)

> "Schema y query decisions que mantienen el data model durable y reviewable"

### Reglas

- Siempre usar migrations (no ALTER manual)
- Foreign keys y constraints como contracts
- Indexes después de queries (no pre-optimizar)
- JSONB solo para datos verdaderamente schemaless

## Payments (`payments`)

> "Alta confianza: seam con postura explícita de failure, reconciliación y rollback"

### Estados de un pago

```
PENDING → AUTHORIZED → CAPTURED → SETTLED
                 ↘ DECLINED
                 ↘ REFUNDED
```

### Reglas

- Nunca conflitar captura con refund en la misma transacción
- Idempotency keys en toda operación
- Webhook deduplication por event ID
- Reconciliation diaria obligatoria

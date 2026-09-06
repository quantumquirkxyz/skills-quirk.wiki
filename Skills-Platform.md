# Skills: Platform

Skills de **plataforma** definen los seams técnicos fundamentales: APIs, auth, deploy, testing, observabilidad y datos.

## Skills Disponibles

| Skill | Propósito |
|---|---|
| `frontend-design` | Interfaces de frontend de producción |
| `design-system` | Tokens y componentes UI reutilizables |
| `webapp-testing` | Estrategia de testing para web apps |
| `api-design` | Seam de API pequeño y duradero |
| `api-contracts` | Contratos de request/response y versionado |
| `auth` | Seam de autenticación y autorización |
| `deployment` | Seam de build, release y rollback |
| `release-management` | Tren de release y handoff de CI |
| `monitoring-alerting` | Alerts, dashboards y señales de runtime |
| `observability` | Logs, metrics, traces y alerts |
| `testing` | Estrategia de testing y seams |
| `database-migrations` | Secuenciación segura de cambios de schema |

## Principios de Diseño

### API Design (`api-design`)

> "Mantén el backend profundo y el contrato del caller explícito"

- El llamador define qué necesita
- El backend define cómo lo entrega
- La frontera es la seam, no la implementación

### Auth (`auth`)

> "Pequeña y explícita, con responsabilidades claras de caller y operator"

- Seam de auth fuera del dominio
- Decisiones de autorización explícitas
- Nunca almacenar credenciales en dominio

### Deployment (`deployment`)

> "Build, release y rollback como seam operacional seguro"

- Reproducibilidad del build
- Release idempotente
- Rollback como path first-class

### Database Migrations (`database-migrations`)

> "Schema changes que pueden shippear sin romper callers"

- Migration forward-only cuando sea posible
- Backward compatibility en columnas
- Zero-downtime patterns para tablas hot

## Stack Specializations

| Stack | Skills |
|---|---|
| Next.js | `nextjs`, `vercel` |
| React | `react` |
| Databases | `postgres` |
| Search | `search` |
| Background | `queueing` |
| Mobile | `mobile` |
| Payments | `payments` |

Ver [Stack](Skills-Stack) para detalle completo.

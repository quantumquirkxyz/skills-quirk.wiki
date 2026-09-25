# Instalación de quirk Skills

> Guía completa para instalar y sincronizar el bundle `quirk Skills` en cualquier repositorio. Incluye métodos de instalación, flujo de adopción, primeros pasos, reglas de especialización, checklist de readiness y mantenimiento.

```text
[ PORT  ] INSTALACIÓN
```

## 1. Visión general

`quirk Skills` es un sistema de workflow portable diseñado para instalarse en cualquier repositorio y especializarse a través del `CONTEXT.md`, las ADRs, la configuración del issue tracker y skills específicas del stack. El bundle se entrega como un conjunto de archivos que se copian o sincronizan en el repositorio objetivo.

La instalación coloca tres elementos fundamentales en el repositorio objetivo:

| Elemento | Descripción |
|---|---|
| **Skills canónicas** | 189 skills empaquetadas como `SKILL.md` con lockfile de hashes SHA-256 |
| **Vista de compatibilidad** | Symlinks en `.claude/skills/` para consumidores que esperan ese layout |
| **Documentación de método** | `CONTEXT.md`, `docs/agents/`, `AUTHORSHIP.md` y ADRs para especializar el bundle |

Después de la instalación, el repositorio queda listo para ejecutar el flujo canónico: `ask-to` → `grill-with-docs` → `to-spec` → `to-tickets` → `implement` → `publish-open-pr` → `review-pr` → `ship-subissue`.

## 2. Prerrequisitos

Antes de instalar el bundle, verifica que el repositorio objetivo cumpla con lo siguiente:

- **Git** disponible en el PATH (`git --version` debe funcionar).
- **Node.js** 18+ instalado (necesario para ejecutar `check-all.mjs` y otros scripts de platform).
- **Bash** como shell disponible (los scripts de instalación usan `bash`).
- Permisos de escritura en el directorio raíz del repositorio objetivo.
- El repositorio objetivo debe ser un repositorio Git válido (`git rev-parse --git-dir` debe funcionar).

> **Nota:** No es necesario tener `gh` (GitHub CLI) instalado para la instalación del bundle, pero sí lo es para ejecutar skills de publicación y operaciones como `publish-open-pr` y `ship-subissue`.

## 3. Métodos de instalación

El bundle ofrece tres métodos de instalación según el punto de partida:

### 3.1 Instalador one-liner (curl)

Ideal para instalar el bundle desde el repositorio upstream sin necesidad de clonar previamente:

```bash
curl -fsSL https://raw.githubusercontent.com/quantumquirkxyz/skills-quirk/main/scripts/install-quirk-skills.sh | bash
```

Este método descarga y ejecuta `scripts/install-quirk-skills.sh` directamente desde GitHub, copiando el bundle al repositorio actual.

### 3.2 Desde un checkout local existente

Si ya tienes una copia local del repositorio `skills-quirk`:

```bash
bash scripts/install-quirk-skills.sh
```

Por defecto, el script usa el directorio que lo contiene como fuente y copia los archivos al repositorio actual.

### 3.3 Desde un clone fresco

Para instalaciones limpias desde cero:

```bash
git clone https://github.com/quantumquirkxyz/skills-quirk.git
cd skills-quirk
bash scripts/install-quirk-skills.sh
```

### 3.4 Uso avanzado del instalador

El script `install-quirk-skills.sh` acepta argumentos opcionales:

```bash
bash scripts/install-quirk-skills.sh <ruta-repo-destino> [ruta-repo-fuente]
```

| Parámetro | Descripción |
|---|---|
| `<ruta-repo-destino>` | Ruta del repositorio donde se instalará el bundle. |
| `[ruta-repo-fuente]` | Ruta del repositorio fuente. Si se omite, se usa el directorio del script. |

Ejemplo:

```bash
bash scripts/install-quirk-skills.sh /home/usuario/mi-proyecto /home/usuario/skills-quirk
```

## 4. Archivos instalados

El instalador copia los siguientes archivos y directorios al repositorio objetivo:

| Archivo / Directorio | Propósito |
|---|---|
| `.agents/skills/` | Skills canónicas con `SKILL.md` y lockfile. Contiene 189 skills organizadas por categoría. |
| `.claude/skills/` | Vista de compatibilidad. Symlinks que exponen las skills canónicas a consumidores que esperan ese layout. |
| `docs/agents/` | Documentación de método, provenance, adoption guide, skill templates, stack matrix, etc. |
| `docs/adr/README.md` | Entry point de ADRs (obligatorio para documentar decisiones arquitectónicas). |
| `CONTEXT.md` | Vocabulario local del repositorio: boundaries, naming conventions y dominio. |
| `skills-lock.json` | Hash canónico SHA-256 de cada skill para integridad. |

### Capas del bundle instalado

El bundle se organiza en capas que interactúan entre sí:

```mermaid
flowchart LR
    A[Canonical skill] --> B[SKILL.md]
    A --> C[skills-lock.json]
    D[Compatibility view] --> E[.claude/skills/ symlinks]
    E --> A
    F[skills.json] --> G[npx skills compatibility]
    H[registry.yaml] --> I[marketplace.json]
    I --> J[Claude Code discovery]
    K[CONTEXT.md] --> L[Vocabulario local]
    M[work-item-router.mjs] --> N[Routing governance]
```

| Capa | Componentes | Propósito |
|---|---|---|
| **Skills** | `.agents/skills/`, `.claude/skills/`, `skills-lock.json` | Definiciones canónicas y vista de compatibilidad |
| **Método** | `CONTEXT.md`, `docs/agents/` | Vocabulario local, ADRs, guías de adopción |
| **Ejecución** | `check-all.mjs`, `sync-bundle.mjs`, `work-item-router.mjs` | Validación, sincronización y routing |
| **Calidad** | `quality-scorer.mjs`, `security-scanner.mjs`, `dependency-graph.mjs` | Scoring, seguridad y análisis de dependencias |
| **Registry** | `registry.yaml`, `.claude-plugin/marketplace.json`, `CATALOG.md` | Distribución y descubrimiento |
| **Runtime** | `mcp-skills-server.mjs`, `otel-skill-instrumentation.mjs` | Ejecución como MCP tools y traces |
| **Governance** | `skill-evolver.mjs`, `audit-trail.mjs` | Evolución gated por evidencia y auditoría |
| **Plataforma** | `bin/skills-quirk.js`, `site/`, `.claude-plugin/` | CLI NPX, sitio de descubrimiento y plugins |

## 5. Flujo de adopción

Después de copiar los archivos, el repositorio objetivo debe pasar por el flujo de adopción:

```mermaid
flowchart TD
    A[Copy or sync bundle files] --> B[Run setup-quirk-skills]
    B --> C[Configure tracker and domain docs]
    C --> D[Update CONTEXT.md]
    D --> E[Run validation]
    E --> F[Start normal work]
```

Pasos del flujo:

1. **Copiar o sincronizar** los archivos del bundle (`.agents/skills/`, `.claude/skills/`, `docs/agents/`, `.agents/adr/README.md`, `CONTEXT.md`, `skills-lock.json`, `skills.json`, `.env.template`) en el repositorio objetivo.
2. **Ejecutar `setup-quirk-skills`** una vez en el repositorio objetivo.
3. **Configurar** `docs/agents/issue-tracker.md`, `docs/agents/triage-labels.md` y `docs/agents/domain.md` con el tracker y dominio reales del proyecto.
4. **Actualizar `CONTEXT.md`** con vocabulario específico del repositorio. No copiar vocabulario de dominio de otro repositorio.
5. **Ejecutar validación** para confirmar que el bundle está correctamente instalado.
6. **Iniciar el trabajo normal** a través de `ask-to` para routing ambiguo o el flujo canónico para un work-item reclamado.

## 6. Primera ejecución en el proyecto

Una vez completada la adopción, el repositorio está listo para ejecutar flujos de trabajo. El flujo depende del tipo de tarea:

### 6.1 Flujo estándar de feature

```mermaid
flowchart LR
    A[ask-to] --> B[grill-with-docs]
    B --> C[to-spec]
    C --> D[to-tickets]
    D --> E[implement]
    E --> F[publish-open-pr]
    F --> G[review-pr]
    G --> H{clean?}
    H -->|no| I[review-fix-loop]
    I --> G
    H -->|yes| J[ship-subissue]
```

Este flujo aplica para nuevas funcionalidades. El trabajo pasa por planificación, especificación, división en tickets, implementación, apertura de PR, revisión y eventual envío.

### 6.2 Flujo de bug fix

```mermaid
flowchart LR
    A[ask-to] --> B[diagnosing-bugs]
    B --> C[tdd]
    C --> D[implement]
    D --> E[publish-open-pr]
    E --> F[review-pr]
```

Para corrección de errores, se incorpora `diagnosing-bugs` para aislamiento del problema y `tdd` para desarrollo guiado por pruebas.

### 6.3 Flujo de operaciones

```mermaid
flowchart LR
    A[release-management] --> B[deployment]
    B --> C[observability]
    C --> D[monitoring-alerting]
```

Para actividades de release, despliegue y monitoreo, se usa el flujo de operaciones con foco en release management, deployment y observabilidad.

## 7. Reglas de especialización

La especialización del bundle para un repositorio específico se rige por las siguientes reglas:

- **Mantener los nombres de skills estables** a menos que el repositorio objetivo tenga una razón fuerte para bifurcarlos.
- **Especializar a través de `CONTEXT.md`**, ADRs, documentación del issue tracker, comandos de validación y skills específicas del stack.
- **No incrustar** términos de dominio, nombres de rama, números de issue o ejemplos de otro repositorio.
- **Preservar** `AUTHORSHIP.md`, `docs/agents/quirk-method.md` y `docs/agents/provenance.md` a menos que se esté bifurcando el método intencionalmente.
- **Agregar skills nuevas** solo cuando el comportamiento sea repetidamente útil y no pueda expresarse limpiamente a través de skills existentes.
- **Preferir scenario fixtures** bajo `evaluate-skill/scenarios/` antes de cambiar skills de flujo de trabajo centrales.
- **Tratar las skills `compatibility only`** como transicionales. Mantenerlas solo cuando el alias todavía se usa externamente, y agregar una nota de migración o retiro concreta en provenance antes del próximo release que toque el área circundante.

## 8. Checklist de readiness

Antes de considerar completada la instalación, verifica lo siguiente:

- [ ] `setup-quirk-skills` ha ejecutado o existen documentos equivalentes.
- [ ] `.agents/adr/` existe con al menos una ADR que registre una decisión de diseño.
- [ ] `CONTEXT.md` existe, nombra solo el dominio de este repositorio y referencia `.agents/adr/`.
- [ ] `docs/agents/issue-tracker.md` refleja el tracker real del proyecto.
- [ ] `docs/agents/triage-labels.md` coincide con las cadenas de labels reales.
- [ ] `skills-lock.json` coincide con todos los hashes de `SKILL.md` locales.
- [ ] `.claude/skills/` tiene un symlink por cada skill canónica.
- [ ] La evaluación de escenarios pasa.
- [ ] La auditoría semántica pasa.
- [ ] Los fixtures de comportamiento pasan.
- [ ] Cualquier uso real del bundle queda capturado bajo `tooling/case-studies/` cuando cambia el método.

## 9. Cadencia de mantenimiento

El bundle requiere validaciones periódicas para mantener su integridad:

| Verificación | Cuándo ejecutar |
|---|---|
| `check-all.mjs` | Después de cada edición de skill |
| `audit-semantics.mjs` | Antes de publicar el bundle |
| `evaluate-scenarios.mjs` | Después de cambiar routing, templates o skills de flujo de trabajo |

### Validación completa

Ejecuta desde el directorio raíz del repositorio:

```bash
node .agents/skills/platform/check-all.mjs
```

Resultado esperado: `status: "pass"`.

El gate completo cubre estructura, salud semántica, 8 fixtures de escenario, 4 fixtures de comportamiento, checks de sintaxis, checks de shell templates y tests de plataforma.

## 10. Pasos post-instalación

Después de copiar los archivos del bundle, completa los siguientes pasos para preparar el repositorio para el trabajo normal:

### 10.1 Ejecutar setup-quirk-skills

```bash
bash scripts/setup-quirk-skills.sh
```

Este script configura la estructura inicial del bundle en el repositorio objetivo.

### 10.2 Configurar el tracker de issues

Edita los siguientes archivos para reflejar la configuración real del proyecto:

```bash
docs/agents/issue-tracker.md
docs/agents/triage-labels.md
docs/agents/domain.md
```

- `issue-tracker.md`: define la herramienta de tracking (GitHub Issues, Jira, etc.) y las convenciones de navegación.
- `triage-labels.md`: documenta las etiquetas de triage usadas por el equipo.
- `domain.md`: describe la estructura de documentación de dominio del proyecto.

### 10.3 Actualizar CONTEXT.md

Edita `CONTEXT.md` para incluir el vocabulario específico del repositorio:

- Términos de dominio del proyecto.
- Boundaries y convenciones de naming.
- Referencias a `.agents/adr/`.
- Cualquier regla local que deba ser visible para los skills.

No copies vocabulario de dominio de otro repositorio. Cada proyecto debe tener su propio `CONTEXT.md`.

### 10.4 Ejecutar validación

```bash
node .agents/skills/platform/check-all.mjs
```

Confirma que el resultado es `status: "pass"`.

### 10.5 Verificar el flujo de routing

Ejecuta el router de work items antes de cualquier skill de flujo de trabajo cuando pueda haber cambiado la configuración del tracker:

```bash
node scripts/work-item-router.mjs
```

Esto garantiza que el routing use la configuración de tracker actualizada.

### 10.6 Comenzar el flujo estándar

Usa `ask-to` para routing ambiguo o el flujo canónico para un work-item reclamado:

1. **`ask-to`** — determina qué skill usar.
2. **`grill-with-docs`** — refina el plan con preguntas y documentación.
3. **`to-spec`** — publica la especificación.
4. **`to-tickets`** — divide en tickets trazables.
5. **`implement`** — implementa cada ticket.
6. **`publish-open-pr`** — abre el PR.
7. **`review-pr`** — revisa contra Standards y Spec.
8. **`review-fix-loop`** — aplica correcciones si hay findings.
9. **`ship-subissue`** — mergea y cierra el issue cuando la revisión está limpia.

## 11. Notas adicionales

### Repositorios existentes con ADRs

Si el repositorio objetivo ya tiene ADRs y un `CONTEXT.md` establecido, usa el flujo de sincronización en lugar de instalación limpia:

```bash
node .agents/skills/platform/sync-bundle.mjs /path/to/target-repo
```

Para aplicar cambios:

```bash
node .agents/skills/platform/sync-bundle.mjs /path/to/target-repo --write
```

### Sincronización con dry-run

Antes de aplicar cambios, ejecuta un dry-run para previsualizar el impacto:

```bash
node .agents/skills/platform/sync-bundle.mjs /path/to/target-repo
```

Esto muestra qué archivos cambiarían sin modificarlos.

## 12. Recursos

| Recurso | Ubicación |
|---|---|
| **Guía de adopción** | `docs/agents/adoption-guide.md` |
| **Arquitectura del bundle** | `docs/wiki/Architecture.md` |
| **Método quirk** | `docs/wiki/Method.md` |
| **Gobernanza** | `docs/wiki/Governance.md` |
| **Catálogo de skills** | `docs/agents/skill-inventory.md` |
| **Mapa de skills** | `docs/agents/skills-map.md` |
| **Provenance** | `docs/agents/provenance.md` |
| **Issue tracker** | `docs/agents/issue-tracker.md` |
| **Triage labels** | `docs/agents/triage-labels.md` |
| **Dominio** | `docs/agents/domain.md` |

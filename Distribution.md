# Distribución de quirk Skills

> Documento de referencia para los mecanismos de distribución del bundle `quirk Skills`. Incluye la CLI NPX, el registry, el marketplace, el MCP server, el proceso de sync y el sistema de plugins.

```text
[ DIST ] DISTRIBUCIÓN
```

## 1. Visión general

`quirk Skills` se distribuye a través de múltiples canales diseñados para diferentes consumidores: humanos vía CLI, IDEs vía plugins, agentes de IA vía MCP y discovery sites, y repositorios destino vía sync.

```mermaid
flowchart TD
    A[registry.yaml] --> B[CLI NPX]
    A --> C[.claude-plugin/marketplace.json]
    A --> D[CATALOG.md]
    A --> E[llms.txt]
    A --> F[plugins/]
    A --> G[mcp-skills-server.mjs]
    G --> H[Agentes externos]
    B --> I[Desarrolladores]
    C --> J[Claude Code]
    F --> K[Namespaces por dominio]
```

### Capas de distribución

| Capa | Componente | Consumidor |
|---|---|---|
| **CLI** | `bin/skills-quirk.js` | Desarrolladores humanos |
| **Registry** | `registry.yaml` | Source-of-truth del bundle |
| **Marketplace** | `.claude-plugin/marketplace.json` | Claude Code |
| **Catálogo** | `CATALOG.md` | Lectura humana |
| **Agent discovery** | `llms.txt` | Agentes de IA |
| **Plugins** | `plugins/*/.claude-plugin/plugin.json` | IDEs por namespace |
| **MCP** | `mcp-skills-server.mjs` | Agentes externos via MCP |

---

## 2. NPX CLI

La CLI `skills-quirk` es el punto de entrada principal para interactuar con el bundle desde la línea de comandos. Se distribuye como paquete NPM bajo el nombre `@quirk/skills` y se invoca vía `npx skills-quirk`.

### Comandos disponibles

| Comando | Script subyacente | Descripción |
|---|---|---|
| `list` | `skill-lab.mjs list` | Lista todas las skills del bundle |
| `search <query>` | `skill-lab.mjs search` | Busca skills por nombre, descripción o capability |
| `validate` | `validate-skills.mjs` | Valida estructura y lockfile |
| `audit` | `audit-semantics.mjs` | Audita semántica y naming conventions |
| `score <skill>` | `quality-scorer.mjs` | Calcula puntuación 0-100 con grade A-F |
| `security <skill>` | `security-scanner.mjs` | Escanea riesgos de seguridad |
| `graph` | `dependency-graph.mjs` | Genera grafo de dependencias |
| `test` | `evaluate-fixtures.mjs` | Ejecuta fixtures behavioral, regression y security |
| `mcp` | `mcp-skills-server.mjs` | Inicia el MCP server |
| `evolve <skill>` | `skill-evolver.mjs` | Evolución gateada por evidencia |
| `audit-trail` | `audit-trail.mjs` | Consulta el audit trail |
| `metrics` | `skill-lab.mjs metrics` | Genera métricas del bundle |
| `sync [--write]` | `sync-registry.mjs` | Sincroniza registry a artefactos |
| `catalog [--write]` | `generate-site-data.mjs` | Genera `site/src/skills.json` |
| `install` | `install-quirk-skills.sh` | Instala el bundle en un repo destino |

### Uso de la CLI

```bash
# Mostrar ayuda
npx skills-quirk help

# Listar skills
npx skills-quirk list

# Buscar skills
npx skills-quirk search "react testing"

# Puntuar una skill
npx skills-quirk score skill-creator

# Escanear seguridad
npx skills-quirk security implement

# Sincronizar registry (dry-run)
npx skills-quirk sync

# Sincronizar registry (aplicar cambios)
npx skills-quirk sync --write

# Iniciar MCP server en modo stdio
npx skills-quirk mcp --stdio

# Iniciar MCP server en modo HTTP
npx skills-quirk mcp --port 3000
```

### Implementación

`bin/skills-quirk.js` es un wrapper Node.js que parsea argumentos, resuelve el comando a un script de `.agents/skills/platform/` o `scripts/`, y lo ejecuta heredando stdio.

```javascript
// Ejemplo de resolución de comandos
const scripts = {
  'list': '.agents/skills/platform/skill-lab.mjs list',
  'search': '.agents/skills/platform/skill-lab.mjs search',
  'score': '.agents/skills/platform/quality-scorer.mjs',
  'security': '.agents/skills/platform/security-scanner.mjs',
  'sync': 'scripts/sync-registry.mjs',
  'mcp': '.agents/skills/platform/mcp-server/mcp-skills-server.mjs',
  // ...
};
```

---

## 3. Registry y marketplace

El registry es la capa de distribución que genera y mantiene los artefactos de descubrimiento desde una única fuente de verdad.

### 3.1 registry.yaml — Source of truth

`registry.yaml` es el archivo canónico que define los metadatos del bundle. Incluye:

- **Identidad**: `name`, `displayName`, `description`, `version`, `bundleVersion`, `author`, `repository`, `license`
- **Estructura**: `skillsDir`, `installCommand`, `pluginName`
- **Categorías**: lista de categorías de skills
- **Compatibilidad**: `supportsAgents`, `agents_compatible`, `standards`
- **Configuración de calidad**: `quality.scoringEnabled`, `minScore`, `tiers`, `securityScanEnabled`
- **Distribución**: `distribution.npmPackage`, `distribution.npxCommand`, `distribution.marketplaces`
- **Lifecycle**: `lifecycle.channels` (`stable`, `beta`, `canary`), `lifecycle.defaultChannel`, `lifecycle.evidenceGatedUpdates`

```yaml
{
  "$schema": "./schema/registry.schema.json",
  "name": "quirk-skills",
  "displayName": "Quirk Skills",
  "description": "A portable, validated skills bundle...",
  "version": "1.0.0",
  "bundleVersion": "1.0.0",
  "author": "quantumquirkxyz",
  "repository": "https://github.com/quantumquirkxyz/skills-quirk",
  "license": "MIT",
  "skillsDir": ".agents/skills",
  "installCommand": "bash scripts/setup-quirk-skills.sh .",
  "pluginName": "quirk-skills",
  "categories": ["accessibility", "ai", "backend", ...],
  "supportsAgents": ["claude-code", "codex", "cursor", "openai", "gemini"],
  "agents_compatible": ["claude-code", "codex", "opencode", "gemini", "openhands", "warp"],
  "standards": ["quirk", "agentskills.io"],
  "session_memory": ".agents/skills/session/",
  "mcp_support": true,
  "quality": {
    "scoringEnabled": true,
    "minScore": 60,
    "tiers": ["BASIC", "STANDARD", "POWERFUL"],
    "securityScanEnabled": true,
    "mutationTesting": false
  },
  "distribution": {
    "npmPackage": "@quirk/skills",
    "npxCommand": "npx skills-quirk",
    "marketplaces": {
      "claudeCode": true,
      "opencode": true,
      "codex": true
    }
  },
  "lifecycle": {
    "channels": ["stable", "beta", "canary"],
    "defaultChannel": "stable",
    "evidenceGatedUpdates": true
  }
}
```

El archivo es validado contra `schema/registry.schema.json` antes de cada sync.

### 3.2 .claude-plugin/marketplace.json — Claude Code marketplace manifest

`marketplace.json` es generado automáticamente por `scripts/sync-registry.mjs`. Es el manifiesto que Claude Code usa para descubrir e instalar el bundle como plugin.

```json
{
  "name": "quirk-skills",
  "owner": {
    "name": "quantumquirkxyz",
    "url": "https://github.com/quantumquirkxyz/skills-quirk"
  },
  "metadata": {
    "description": "A portable, validated skills bundle...",
    "version": "1.0.0",
    "license": "MIT",
    "repository": "https://github.com/quantumquirkxyz/skills-quirk"
  },
  "plugins": [
    {
      "name": "quirk-ai",
      "description": "Quirk AI skills",
      "version": "1.0.0",
      "skillsDir": ".agents/skills/ai",
      "skills": [
        {
          "name": "llmops",
          "description": "LLMOps...",
          "category": "ai",
          "version": "1",
          "maturity": "stable",
          "risk": "medium",
          "trustTier": "3",
          "capabilities": [...],
          "sideEffects": [...],
          "path": ".agents/skills/ai/llmops"
        }
      ]
    }
  ],
  "skillsDir": ".agents/skills"
}
```

Cada categoría se convierte en un plugin namespace dentro del marketplace.

### 3.3 CATALOG.md — Catálogo auto-generado

`CATALOG.md` es un documento Markdown generado por `scripts/sync-registry.mjs` que lista todas las skills organizadas por categoría en formato tabla.

```markdown
# Quirk Skills Catalog

> Generated from quirk-skills v1.0.0
> 229 skills across 31 categories

## Skills by Category

### ai

| Skill | Version | Maturity | Risk | Trust Tier | Description |
|-------|---------|----------|------|------------|-------------|
| [llmops](.agents/skills/ai/llmops) | 1 | stable | medium | 3 | LLMOps (deployment, monitoring, A/B testing...) |
| [mlops](.agents/skills/ai/mlops) | 1 | stable | medium | 3 | MLOps (feature stores, model registry...) |
```

El catálogo se regenera con `npx skills-quirk sync --write` o `npx skills-quirk catalog --write`.

### 3.4 llms.txt — Agent-discovery entrypoint

`llms.txt` es un archivo de texto plano generado por `scripts/sync-registry.mjs` diseñado para que agentes de IA descubran el bundle sin necesidad de parsear Markdown complejo.

```text
# Quirk Skills - Agent Discovery Entrypoint

> 229 skills for AI coding agents. Source: https://github.com/quantumquirkxyz/skills-quirk

## Quick Install

```bash
npx skills-quirk add quirk-skills
```

## Skills Index

- [accessibility](./agents/skills/accessibility/accessibility/SKILL.md) — Design inclusive products...
- [agent-canvas](./agents/skills/foundation/agent-canvas/SKILL.md) — Reference skill for agent workspace control...
- ...

## Categories

- accessibility: 3 skills
- ai: 5 skills
- backend: 12 skills
```

El archivo incluye instalación rápida, índice alfabético de skills y conteo por categoría.

### 3.5 plugins/ — Namespace plugin bundles

El directorio `plugins/` contiene bundles de skills organizadas por dominio tecnológico. Cada plugin es un directorio autocontenido con su propio `.claude-plugin/plugin.json`.

| Plugin | Ruta | Skills incluidas |
|---|---|---|
| `quirk-fullstack` | `plugins/fullstack/` | react, nextjs, typescript, testing, accessibility, frontend-design, state-management, styling |
| `quirk-devops` | `plugins/devops/` | docker, kubernetes, terraform, ci-cd, monitoring, incident-response, chaos-engineering |
| `quirk-ai-ml` | `plugins/ai-ml/` | ai-prompt-engineering, rag-pipeline, llm-eval, llm-fine-tuning, mlops, ai-model-evaluation |

Cada plugin puede distribuirse independientemente y consume un subconjunto específico del bundle.

---

## 4. MCP server

El MCP server expone el registry de skills como herramientas MCP (Model Context Protocol), permitiendo que agentes externos descubran, buscan y validan skills de forma estandarizada.

### Ubicación

```
.agents/skills/platform/mcp-server/mcp-skills-server.mjs
```

### Herramientas expuestas

| Herramienta | Descripción | Parámetros |
|---|---|---|
| `list_skills` | Lista todas las skills, opcionalmente filtradas por categoría o agente | `category?`, `agent?` |
| `get_skill` | Obtiene el contenido completo de `SKILL.md` | `name` (requerido), `version?` |
| `search_skills` | Busca skills por query en nombre, descripción y capabilities | `query` (requerido), `limit?` |
| `resolve_skill_for_task` | Recomienda la mejor skill para una descripción de tarea | `task` (requerido) |
| `validate_skill` | Valida una skill contra los estándares quirk | `name` (requerido) |
| `score_skill` | Calcula puntuación 0-100 con grade y tier | `name` (requerido) |
| `get_registry_info` | Obtiene metadatos y estadísticas del registry | (sin parámetros) |

### Uso en modo stdio

El modo stdio es el estándar para integración con clientes MCP como Claude Desktop, Cursor o IDEs compatibles.

```bash
node .agents/skills/platform/mcp-server/mcp-skills-server.mjs --stdio
```

El servidor lee solicitudes JSON-RPC desde `stdin` y escribe respuestas a `stdout`.

**Ejemplo de solicitud:**

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "method": "tools/call",
  "params": {
    "name": "search_skills",
    "arguments": {
      "query": "react testing",
      "limit": 5
    }
  }
}
```

**Ejemplo de respuesta:**

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": {
    "content": [
      {
        "type": "text",
        "text": "{\n  \"query\": \"react testing\",\n  \"results\": [\n    {\n      \"name\": \"frontend-testing\",\n      \"category\": \"frontend\",\n      \"description\": \"Frontend testing (Vitest, Testing Library, Playwright...)\",\n      \"score\": 15\n    }\n  ],\n  \"total\": 1\n}"
      }
    ]
  }
}
```

### Uso en modo HTTP

El modo HTTP expone el servidor en un puerto TCP para consumo por servicios remotos o proxies.

```bash
node .agents/skills/platform/mcp-server/mcp-skills-server.mjs --port 3000
```

**Endpoints:**

| Método | Ruta | Descripción |
|---|---|---|
| `POST` | `/mcp` | Proxy JSON-RPC para herramientas MCP |
| `GET` | `/health` | Health check con conteo de skills |

**Ejemplo de solicitud HTTP:**

```bash
curl -X POST http://localhost:3000/mcp \
  -H "Content-Type: application/json" \
  -d '{
    "jsonrpc": "2.0",
    "id": 1,
    "method": "tools/call",
    "params": {
      "name": "resolve_skill_for_task",
      "arguments": {
        "task": "I need to design a REST API with authentication"
      }
    }
  }'
```

**Ejemplo de health check:**

```bash
curl http://localhost:3000/health
```

**Respuesta:**

```json
{
  "status": "ok",
  "skills": 229
}
```

### Inicialización MCP

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "method": "initialize",
  "params": {}
}
```

**Respuesta:**

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": {
    "protocolVersion": "2024-11-05",
    "capabilities": {
      "tools": {}
    },
    "serverInfo": {
      "name": "quirk-skills-mcp",
      "version": "1.0.0"
    }
  }
}
```

---

## 5. Proceso de sync

El proceso de sync copia el bundle desde el repositorio canónico a un repositorio destino, preservando symlinks, lockfiles y estructura.

### 5.1 sync-bundle.mjs — Sync de bundle completo

```
.agents/skills/platform/sync-bundle.mjs <target-repo> [--write] [--force]
```

### Modo dry-run (por defecto)

Ejecutar sin `--write` muestra qué archivos se copiarían y detecta conflictos sin modificar el destino.

```bash
node .agents/skills/platform/sync-bundle.mjs /path/to/target-repo
```

**Salida en caso de conflictos:**

```json
{
  "status": "blocked",
  "write": false,
  "target": "/path/to/target-repo",
  "conflicts": [
    ".agents/skills/foundation/agent-canvas/SKILL.md",
    "docs/agents/adoption-guide.md"
  ],
  "note": "Use --force with --write only after reviewing target-local changes."
}
```

**Salida en caso de éxito (dry-run):**

```json
{
  "status": "pass",
  "mode": "dry-run",
  "target": "/path/to/target-repo",
  "files": 1523,
  "note": "No files written. Add --write to apply."
}
```

### Modo apply (--write)

Ejecutar con `--write` copia los archivos al destino y regenera los symlinks de `.claude/skills/`.

```bash
node .agents/skills/platform/sync-bundle.mjs /path/to/target-repo --write
```

**Salida:**

```json
{
  "status": "pass",
  "mode": "write",
  "target": "/path/to/target-repo",
  "files": 1523,
  "note": "Bundle synced."
}
```

### Archivos sincronizados

| Archivo / Directorio | Descripción |
|---|---|
| `.agents/AGENTS.md` | Instrucciones del repository agent |
| `.agents/skills/` | Skills canónicas completas |
| `docs/agents/` | Documentación de método |
| `docs/adr/README.md` | Entry point de ADRs |
| `tooling/case-studies/README.md` | Template de case studies |
| `tooling/case-studies/template.md` | Template de case studies |
| `AUTHORSHIP.md` | Authorship e integrity |
| `CONTEXT.md` | Vocabulario local |
| `README.md` | Documentación principal |
| `LICENSE` | Licencia MIT |
| `VERSION` | Versión actual del bundle |
| `CHANGELOG.md` | Cambios por versión |
| `skills-lock.json` | Hash canónico de skills |

### Comportamiento de symlinks

El sync regenera `.claude/skills/` como symlinks relativos apuntando a `.agents/skills/`. Si un symlink existe pero el destino no es un symlink, el sync se bloquea a menos que se use `--force`.

```bash
# Ejemplo de symlink generado
.claude/skills/agent-canvas -> ../../.agents/skills/foundation/agent-canvas
```

### 5.2 sync-registry.mjs — Sync de registry a artefactos

`scripts/sync-registry.mjs` es el script que regenera los artefactos de distribución desde `registry.yaml` y el filesystem de skills.

```bash
# Dry-run
node scripts/sync-registry.mjs

# Apply
node scripts/sync-registry.mjs --write
```

**Artefactos generados:**

| Artefacto | Ruta | Descripción |
|---|---|---|
| Marketplace manifest | `.claude-plugin/marketplace.json` | Manifiesto para Claude Code |
| Catálogo | `CATALOG.md` | Catálogo legible de skills |
| Agent discovery | `llms.txt` | Entrypoint para agentes de IA |
| Symlinks | `.claude/skills/*` | Vista de compatibilidad |

---

## 6. Sistema de plugins

El sistema de plugins permite distribuir subconjuntos namespaceados del bundle para dominios específicos.

### 6.1 plugin.json — Estructura del manifiesto

Cada plugin se define en `.claude-plugin/plugin.json` dentro de su directorio.

#### Plugin raíz (quirk-skills)

**Ubicación:** `.claude-plugin/plugin.json`

```json
{
  "name": "quirk-skills",
  "owner": {
    "name": "quantumquirkxyz",
    "url": "https://github.com/quantumquirkxyz/skills-quirk"
  },
  "metadata": {
    "description": "A portable, validated skills bundle...",
    "version": "1.0.0",
    "license": "MIT",
    "repository": "https://github.com/quantumquirkxyz/skills-quirk"
  },
  "plugins": [],
  "skillsDir": ".agents/skills"
}
```

#### Plugin namespaceado (ejemplo: fullstack)

**Ubicación:** `plugins/fullstack/.claude-plugin/plugin.json`

```json
{
  "name": "quirk-fullstack",
  "version": "1.0.0",
  "description": "Fullstack development skills for Quirk: React, Next.js, TypeScript, testing, accessibility",
  "author": {
    "name": "quantumquirkxyz",
    "url": "https://github.com/quantumquirkxyz/skills-quirk"
  },
  "skills": [
    "react", "nextjs", "typescript", "testing", "accessibility",
    "frontend-design", "state-management", "styling"
  ],
  "agents": [],
  "commands": [
    "ship-subissue", "review-pr"
  ],
  "hooks": [],
  "mcpServers": []
}
```

### 6.2 Campos del manifiesto

| Campo | Tipo | Descripción |
|---|---|---|
| `name` | string | Nombre único del plugin |
| `version` | string | Versión del plugin |
| `description` | string | Descripción humana |
| `author` | object | Autor con `name` y `url` |
| `metadata` | object | Metadatos opcionales (description, version, license, repository) |
| `skills` | string[] | Lista de skills incluidas en el plugin |
| `agents` | string[] | Agentes incluidos (actualmente vacío en todos los plugins) |
| `commands` | string[] | Comandos de slash expuestos |
| `hooks` | array | Hooks de ciclo de vida (actualmente vacío en todos los plugins) |
| `mcpServers` | array | Servidores MCP incluidos (actualmente vacío en todos los plugins) |

### 6.3 Plugins disponibles

| Plugin | Ruta | Dominio | Skills | Comandos |
|---|---|---|---|---|
| `quirk-skills` | `.claude-plugin/plugin.json` | Completo | 229 | — |
| `quirk-fullstack` | `plugins/fullstack/.claude-plugin/plugin.json` | Fullstack | 8 | ship-subissue, review-pr |
| `quirk-devops` | `plugins/devops/.claude-plugin/plugin.json` | DevOps | 7 | wayfinder, to-tickets |
| `quirk-ai-ml` | `plugins/ai-ml/.claude-plugin/plugin.json` | AI/ML | 6 | — |

---

## 7. Flujo de distribución completo

El flujo completo desde el registry hasta el consumidor final:

```mermaid
flowchart TD
    A[registry.yaml] --> B{scripts/sync-registry.mjs}
    B -->|--write| C[.claude-plugin/marketplace.json]
    B -->|--write| D[CATALOG.md]
    B -->|--write| E[llms.txt]
    B -->|--write| F[.claude/skills/ symlinks]

    G[bin/skills-quirk.js] --> H[scripts/sync-registry.mjs]
    G --> I[.agents/skills/platform/mcp-server/mcp-skills-server.mjs]
    G --> J[.agents/skills/platform/quality-scorer.mjs]
    G --> K[scripts/install-quirk-skills.sh]

    L[npx skills-quirk sync --write] --> G

    M[Agente externo] -->|stdio / HTTP| I
    N[Claude Code] -->|lee| C
    O[Humano] -->|ejecuta| G
    P[Repo destino] -->|recibe| Q[sync-bundle.mjs --write]
```

---

## 8. Integración con IDEs

### Claude Code

Claude Code consume el bundle a través de `.claude-plugin/marketplace.json` y `.claude/skills/`. El marketplace se sincroniza con:

```bash
npx skills-quirk sync --write
```

### OpenCode

OpenCode consume skills desde `.opencode/` o `.claude/skills/`. El sync-registry puede generar el layout compatible.

### Cursor / Codex

Estos IDEs consumen skills desde `.claude/skills/` o el directorio configurado en su respectiva configuración de agent skills. Los symlinks garantizan paridad.

---

## 9. Canales de release

El bundle distribuye skills a través de canales de release definidos en `registry.yaml`:

| Canal | Propósito | Estabilidad |
|---|---|---|
| `stable` | Producción. Skills validadas y con score mínimo. | Alta |
| `beta` | Preview. Skills en validación avanzada. | Media |
| `canary` | Experimental. Skills en desarrollo activo. | Baja |

El canal por defecto es `stable`. Los updates gateados por evidencia (`evidenceGatedUpdates: true`) requieren evidencia explícita según la categoría de cambio antes de promover una skill entre canales.

---

## 10. Referencias cruzadas

| Documento | Propósito |
|---|---|
| `docs/wiki/Architecture.md` | Arquitectura completa del bundle |
| `docs/agents/adoption-guide.md` | Guía de instalación y sync |
| `docs/wiki/Installation.md` | Instalación paso a paso |
| `docs/wiki/Governance.md` | Lifecycle y evidencia gated updates |
| `registry.yaml` | Source of truth |
| `bin/skills-quirk.js` | CLI NPX |
| `.agents/skills/platform/mcp-server/mcp-skills-server.mjs` | MCP server |
| `.agents/skills/platform/sync-bundle.mjs` | Sync de bundle a repo destino |
| `scripts/sync-registry.mjs` | Sync de registry a artefactos |
| `schema/registry.schema.json` | JSON Schema para registry.yaml |

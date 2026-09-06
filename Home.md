# qquirk Skills Wiki

Bienvenido al wiki de **qquirk Skills**, un flujo de trabajo de ingeniería portable que lleva proyectos de software desde la intención inicial hasta una entrega revisada y validada.

## ¿Qué es qquirk Skills?

Es un bundle de **skills** (capacidades reutilizables) que puedes copiar o adaptar dentro de cualquier repositorio. Su método: aclarar antes de construir, preservar el contexto del proyecto, dividir el trabajo en entregables reclamables, revisar bajo dos ejes separados (Estándares y Spec), reparar mediante planes explícitos, y enviar solo cuando la evidencia está limpia.

## Estructura del Repositorio

| Carpeta | Rol |
|---|---|
| `.agents/skills/` | Definiciones canónicas de las skills |
| `.claude/skills/` | Vista de compatibilidad (symlinks) |
| `docs/agents/` | Gobernanza y documentación del método |
| `docs/adr/` | Architectural Decision Records |
| `scripts/` | Scripts de instalación y sincronización |
| `case-studies/` | Ejemplos de uso en proyectos reales |
| `examples/` | Artefactos de referencia (specs, tickets, PRs) |
| `wiki/` | Este wiki (documentación de uso) |

## Flujo Principal (Core Flow)

```
setup-qquirk-skills → ask-to → grill-with-docs → to-spec → to-tickets
    → implement → publish-open-pr → review-pr → (review-fix-loop) → ship-subissue
```

## Categorías de Skills

| Categoría | Propósito | Ver |
|---|---|---|
| **Core flow** | Encadenar trabajo desde idea hasta merge | [Core Flow](Skills/Core-Flow) |
| **Quality & Governance** | Auditar, gobernar y mantener la integridad del bundle | [Governance](Skills/Governance) |
| **Platform** | Diseño de API, auth, deploy, testing, observability | [Platform](Skills/Platform) |
| **Stack Specializations** | Guías específicas por stack (Next.js, React, Postgres, etc.) | [Stack](Skills/Stack) |
| **Support** | Utilidades de soporte: handoff, prototipo, TDD, diagnóstico | [Support](Skills/Support) |
| **Skill Lab** | Laboratorio para crear, probar y promover skills experimentales | [Skill Lab](Skills/Skill-Lab) |

## Inicio Rápido

1. **Instalar en tu repo**: `bash scripts/install-qquirk-skills.sh /path/to/target-repo`
2. **Configurar**: Ejecuta `setup-qquirk-skills` en el repo destino
3. **Empezar**: Usa `ask-to` para enrutar trabajo nuevo

Más detalles en la [Guía de Adopción](Guides/Adoption-Guide).

## Recursos Adicionales

- [Método qquirk](Method/Qquirk-Method) — Vocabulario y barra de calidad
- [Cómo escribir skills](Guides/Skill-Style-Guide) — Reglas de edición y autoría
- [Templates de skills](Method/Skill-Templates) — Mapa de artefactos
- [Release checklist](Method/Release-Checklist) — Gates pre/post release

## Mantenimiento

| Acción | Comando |
|---|---|
| Validar el bundle | `node .agents/skills/platform/check-all.mjs` |
| Sincronizar a otro repo (dry-run) | `node .agents/skills/platform/sync-bundle.mjs /path/to/target-repo` |
| Sincronizar y aplicar | `node .agents/skills/platform/sync-bundle.mjs /path/to/target-repo --write` |
| Ver versión actual | `cat VERSION` |

---

Copyright (c) 2026 Jhuomar Boskoll Quintero · MIT License

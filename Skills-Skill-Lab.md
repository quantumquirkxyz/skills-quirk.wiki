# Skills: Skill Lab

El **Skill Lab** es el toolkit para crear, probar y promover skills experimentales. Vive en `.skill-sandbox/` antes de promotion al bundle canónico.

## Skills del Lab

| Skill | Propósito |
|---|---|
| `skill-template-generator` | Generar template de skill completo en sandbox |
| `skill-testing-framework` | Validar estructura, contratos y ejecución aislada |
| `skill-dependency-graph` | Exponer skills centrales, ciclos y acoplamiento |
| `rule-cataloger` | Extraer y clasificar reglas por tipo y frecuencia |
| `skill-diff-analyzer` | Comparar versiones y explicar impacto |
| `interactive-tutorial-builder` | Generar tutorial con goals, ejercicios y checkpoints |
| `skill-performance-metrics` | Resumir duración y success rate de ejecuciones |
| `integration-playground` | Fixture environment para ejercitar skills contra APIs locales |
| `contribution-workflow-optimizer` | Recomendar mejoras en standards, docs, tests y examples |
| `skill-promoter` | Promover skills validados del sandbox al bundle |

## Flujo del Lab

```mermaid
flowchart TD
    subgraph Sandbox
        T[skill-template-generator] --> S[Skill en sandbox]
        S --> F[skill-testing-framework]
    end
    F -->|Pass| P[skill-promoter]
    F -->|Fail| E[Edit and retry]
    P --> B[Bundle canónico]
    
    subgraph Quality Gates
        G1[Estructura válida]
        G2[Contratos completos]
        G3[Tests aislables]
        G4[Sin anti-patrones]
    end
    S --> G1 & G2 & G3 & G4
```

## Estructura de una Skill

```
skill-name/
├── SKILL.md           # Contrato principal
├── README.md          # Documentación pública
├── examples/          # Ejemplos de uso
├── tests/             # Tests de validación
└── scripts/           # Utilidades internas
```

## SKILL.md: El Contrato

Todo skill debe tener un `SKILL.md` válido con:

```markdown
# [Nombre]

[Descripción de una línea]

## Trigger
[Cuándo usar esta skill]

## Input
[Qué espera recibir]

## Output
[Qué devuelve]

## Contrato
[Comportamiento esperado]

## Anti-patrones
[Errores comunes que evita]
```

## Promover una Skill

1. **Validar en sandbox**: `node .agents/skills/skill-lab.mjs validate skill-name`
2. **Tests pasan**: `node .agents/skills/skill-testing-framework.mjs skill-name`
3. **Dependency check**: Sin ciclos, dependencias declaradas
4. **Ejecutar promoción**: `skill-promoter` mueve al bundle
5. **Verificar lockfile**: `skills-lock.json` actualizado con nuevo hash

## Contribution Workflow Optimizer

Después de crear o editar una skill, usa este skill para:

- Detectar estándares faltantes
- Recomendar documentación adicional
- Sugerir tests necesarios
- Proponer ejemplos

## Anti-patrones del Lab

- Promover sin pasar `skill-testing-framework`
- Crear skills sin `SKILL.md` válido
- Depender de skills que no existen en el bundle
- Saltarse `skill-template-generator` para skills nuevas
- Olvidar actualizar `skills-lock.json` post-promotion

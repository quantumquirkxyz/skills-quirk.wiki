# Skills: Governance

Skills de **calidad y gobernanza** mantienen la integridad del bundle, auditan cambios, y definen políticas de ejecución.

## Skills Disponibles

| Skill | Propósito |
|---|---|
| `authorship` | Reglas de autoría e integridad |
| `qquirk-method` | Vocabulario del método y barra de calidad |
| `provenance` | Origen y estado de rediseño |
| `skill-audit` | Auditar bundle, lockfile y symlink parity |
| `evaluate-skill` | Evaluar skill contra escenarios fijos |
| `knowledge-curator` | Mantener context y ADRs coherentes |
| `writing-great-skills` | Vocabulario y principios para escribir skills |
| `execution-policy` | Decidir si una acción de skill está permitida |
| `docs-management` | Mantener docs alineadas con la forma del proyecto |
| `triage` | Clasificar issues y PRs en estados duraderos |
| `make-project` | Crear y configurar GitHub Projects |
| `setup-qquirk-skills` | Configurar repo para flujos qquirk |

## Propósito General

Estas skills no implementan features. Governan:

1. **Autoría**: Quién puede contribuir y bajo qué reglas
2. **Auditoría**: Verificar que el bundle esté intacto
3. **Políticas**: Qué acciones están permitidas en qué contexto
4. **Documentación**: Mantener ADRs y contexto actualizados

## Integridad del Bundle

El lockfile `skills-lock.json` contiene hashes canónicos de cada skill. Para verificar:

```bash
node .agents/skills/platform/check-all.mjs
```

Resultado esperado: `status: "pass"`

## Reglas de Contribución

1. Toda skill nueva debe tener un SKILL.md válido
2. Cambios a skills existentes deben incluir versión en CHANGELOG
3. Skills experimentales viven en `.skill-sandbox/` antes de promoción
4. La promoción requiere pasar `skill-testing-framework`

Ver [AUTHORSHIP.md](https://github.com/quantumquirkxyz/skills-quantumquirkxyz/blob/main/AUTHORSHIP.md) para reglas completas.

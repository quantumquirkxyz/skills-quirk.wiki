# FAQ

> Preguntas frecuentes sobre **quirk Skills**, el método quirk y el ecosistema del bundle.

---

## 1. ¿Qué es quirk Skills?

**quirk Skills** es un bundle de skills (conocimientos especializados y flujos de trabajo) diseñado para estandarizar la ingeniería de software mediante el **método quirk**. Se distribuye como documentación Markdown y scripts que pueden ser consumidos por agentes de IA (Claude, Kilo, Codex, etc.) o por equipos humanos que quieren aplicar el mismo vocabulario y disciplina operativa.

---

## 2. ¿Cuántas skills hay?

El número varía con cada versión. Puedes consultar el inventario actualizado en la página [Skills](Skills.md) o revisar el archivo `skills-lock.json` en la raíz del repositorio. Cada skill tiene una carpeta dedicada bajo `.agents/skills/` con su archivo `SKILL.md` de entrada.

---

## 3. ¿Qué es el método quirk?

El **método quirk** es la filosofía de workflow que gobierna cómo las skills enrutan el trabajo, preservan el contexto, producen artefactos, revisan cambios, reparan hallazgos y publican. Sus pilares principales son:

- **Vocabulario compartido**: términos normalizados (seam, work-item, tracer bullet, provenance…).
- **Separación de responsabilidades**: cada skill hace una cosa y la hace bien.
- **Calidad explícita**: ejes Standards y Spec para revisiones, validación automatizada y puertas de calidad.
- **Trazabilidad**: artefactos, locks y registros de ejecución.

---

## 4. ¿Cómo instalo el bundle?

Depende del caso:

- **Repositorio nuevo (greenfield)**: usa el prompt de greenfield descrito en [Installation](Installation.md).
- **Repositorio existente**: usa el prompt de existing-repo descrito en [Installation](Installation.md).

Ambos flujos copian los archivos canónicos y configuran la vista de compatibilidad (`.claude/skills/`) sin borrar el contexto local del proyecto.

---

## 5. ¿Cuál es la diferencia entre `.agents/skills/` y `.claude/skills/`?

| Ruta | Rol |
|------|-----|
| `.agents/skills/` | **Fuente canónica** del bundle. Contiene las carpetas reales de skills y `skills-lock.json`. |
| `.claude/skills/` | **Vista de compatibilidad**: symlinks que exponen las skills canónicas a herramientas que esperan esa estructura. |

Edita solo la carpeta canónica; los symlinks reflejan su contenido automáticamente.

---

## 6. ¿Qué es una canonical skill?

Una **canonical skill** es una skill “real” y autorizada dentro del bundle. Se reconoce porque:

- Tiene una carpeta propia bajo `.agents/skills/`.
- Incluye un archivo `SKILL.md` como punto de entrada.
- Está registrada en `skills-lock.json` con su hash.

No se considera canonical una copia, un symlink roto ni una skill comentada en el lockfile.

---

## 7. ¿Qué es `skills-lock.json`?

`skills-lock.json` es el **lockfile del bundle**. Registra:

- Las skills incluidas.
- Sus rutas canónicas.
- Hashes de contenido para detectar modificaciones no autorizadas.

Se actualiza mediante la skill `lockfile-maintenance` y debe sincronizarse cada vez que cambie un `SKILL.md`.

---

## 8. ¿Qué es `CONTEXT.md` y por qué es importante?

`CONTEXT.md` es el **documento de contexto local** de un proyecto. Allí se define:

- Vocabulario del dominio.
- Límites del proyecto.
- Convenciones de nombres.
- Reglas de mantenimiento.

Las skills deben consultarlo antes de actuar y no deben introducir vocabulario de otros repositorios. La **Maintenance Rule** exige que este archivo exista y esté vigente.

---

## 9. ¿Cómo creo una nueva skill?

Sigue la guía descrita en [Writing-Skills](Writing-Skills.md) y ejecuta la skill `skill-template-generator` para obtener un esqueleto con:

- Estructura de carpetas.
- `SKILL.md` con secciones obligatorias.
- Metadatos de side-effects y dependencias.

Luego itera en el **Skill Lab** hasta superar la puerta de calidad.

---

## 10. ¿Cuál es el flujo estándar para una feature?

El flujo típico combina varias skills:

1. **wayfinder / to-spec**: descompone el problema en work-items.
2. **to-tickets**: convierte el plan en tickets trazables (tracer bullets).
3. **implement**: desarrolla la solución en una rama dedicada.
4. **review-pr**: revisa el PR contra los ejes Standards y Spec.
5. **plan-review-fixes** (si hay hallazgos): define el plan de remediación.
6. **implement-review-fixes**: aplica las correcciones.
7. **ship-subissue / publish-open-pr**: publica y cierra el ciclo.

Consulta [Workflows](Workflows.md) para variantes por tipo de trabajo.

---

## 11. ¿Cómo reviso un PR?

Usa la skill **review-pr**:

1. Proporciona el PR y el punto fijo de comparación (commit, branch o tag).
2. La skill aplica el protocolo de **detección de hallazgos, no parches**.
3. Separa los hallazgos en dos ejes:
   - **Standards**: convenciones, arquitectura, seguridad, naming…
   - **Spec**: desviaciones contra la especificación o la intención del ticket.

Los resultados se publican como comentarios en el PR.

---

## 12. ¿Qué son los ejes de revisión (Standards vs Spec)?

| Eje | Pregunta que responde |
|-----|------------------------|
| **Standards** | ¿El código cumple las convenciones, patrones y reglas generales del proyecto? |
| **Spec** | ¿El código implementa exactamente lo que el ticket o la especificación exigen? |

No se mezclan correcciones menores con violaciones de contrato.

---

## 13. ¿Cómo corrijo los hallazgos de una revisión?

1. **plan-review-fixes**: lee los hallazgos y postea un plan de remediación como comentarios en el PR.
2. **implement-review-fixes**: aplica el plan commit por commit, con evidencia de validación.
3. Repite el ciclo **review-pr** hasta obtener un PR limpio o un bloqueo explícito.

---

## 14. ¿Qué es un tracer bullet ticket?

Un **tracer bullet ticket** es una unidad de trabajo pequeña, ejecutable y trazable que:

- Declara sus bordes de bloqueo explícitamente.
- Es lo bastante pequeña para ser claimeada por un solo agente o persona.
- Permite validar extremo a extremo el flujo completo del método.

Son la base del desglose en **to-tickets**.

---

## 15. ¿Qué es provenance?

**Provenance** es el registro del origen y estado de rediseño de una skill, nombre o flujo. Incluye:

- Autor original y referencias de influencia.
- Historial de renombrados o retiros de alias.
- Estado actual (experimental, canonical, deprecated).

Se usa para evitar duplicados y para justificar decisiones de adopción.

---

## 16. ¿Cómo valido el bundle?

Ejecuta la skill **skill-quality-gate**, que aplica verificaciones sobre:

- Esquema de skills.
- Lockfile y symlinks.
- Semántica y rutas.
- Detección de placeholders.
- Reglas compartidas.
- Metadatos y side-effects.

También puedes usar **skill-audit** para un diagnóstico más amplio.

---

## 17. ¿Qué es el quality score y cómo se calcula?

El **quality score** es la puntuación resultante de la puerta de validación. Se compone de:

- Porcentaje de skills con estructura válida.
- Cobertura de lockfile y paridad de symlinks.
- Ausencia de placeholders no resueltos.
- Cumplimiento de reglas de vocabulario.
- Declaración correcta de side-effects y dependencias.

No es un promedio simple: cada categoría puede tener peso distinto según el propósito de la evaluación.

---

## 18. ¿Cómo funciona el CLI NPX?

El paquete NPX expone comandos para:

- Instalar o sincronizar el bundle en otro repositorio.
- Ejecutar skills individuales desde la línea de comandos.
- Gestionar configuraciones locales y mappings de skills.

Consulta [Distribution](Distribution.md) para la lista completa de comandos y su uso.

---

## 19. ¿Qué es el servidor MCP?

El **servidor MCP** (Model Context Protocol) conecta contexto dinámico (issues, PRs, trazas, docs) al flujo quirk. Permite que los agentes accedan a fuentes externas de forma segura mediante herramientas y recursos estandarizados. Se configura en `kilo.json` o en el archivo de configuración del agente correspondiente.

---

## 20. ¿Cómo sincronizo el bundle a otro repositorio?

Usa el flujo de sincronización descrito en [Distribution](Distribution.md):

1. Identifica el destino y el modo (greenfield o existing-repo).
2. Ejecuta el comando de sincronización del CLI NPX.
3. Verifica que `.agents/skills/`, `skills-lock.json` y `.claude/skills/` sean consistentes.
4. Ajusta el `CONTEXT.md` del destino para incorporar el vocabulario local.

---

## 21. ¿Qué son los scenario y behavioral fixtures?

Son artefactos de prueba para skills:

- **Scenario fixtures**: escenarios deterministas que cubren rutas felices, errores y casos límite.
- **Behavioral fixtures**: pruebas de comportamiento que validan contratos, side-effects y límites de rechazo.

Se usan en la **Skill Lab** y antes de promover una skill a canonical.

---

## 22. ¿Qué es el Skill Lab?

El **Skill Lab** es el entorno de experimentación para skills. Aquí se:

- Prueban variantes de prompts y contratos.
- Ejecutan fixtures de escenario y comportamiento.
- Evalúa rendimiento y side-effects antes de la promoción.

Es un sandbox aislado que no afecta al bundle canónico.

---

## 23. ¿Cómo promociono una skill de sandbox a canonical?

Sigue el flujo de **skill-promoter**:

1. Valida la skill con **skill-testing-framework**.
2. Ejecuta **skill-quality-gate**.
3. Copia la skill validada a `.agents/skills/`.
4. Actualiza `skills-lock.json` con la nueva entrada y hash.
5. Regenera los symlinks de `.claude/skills/`.
6. Documenta provenance y estado.

---

## 24. ¿Qué es un context pack?

Un **context pack** es un conjunto mínimo y ordenado de lecturas con provenance para un handoff de alta señal. Lo genera **context-pack** e incluye:

- Documentos relevantes en orden de lectura.
- Issues y PRs vinculados.
- Notas de procedencia y ownership.

Sirve para arrancar una sesión o transferir trabajo entre agentes sin perder el rumbo.

---

## 25. ¿Qué es un seam en la terminología quirk?

Un **seam** (costura) es un límite explícito entre módulos o responsabilidades. En quirk se diseña para que:

- El acoplamiento sea mínimo y visible.
- Los contratos de llamada estén documentados.
- Los cambios internos no derramen efectos laterales fuera de la costura.

Profundiza en [Architecture](Architecture.md) y en la skill **codebase-design**.

---

## 26. ¿Cómo resuelvo conflictos de merge?

Usa la skill **resolving-merge-conflicts** cuando:

- Hay conflictos en un merge o rebase en progreso.
- Una rama de corrección de PR está bloqueada.
- Necesitas reconciliar cambios con intención deliberada.

La skill aplica un protocolo de resolución documentada en lugar de parcheos ciegos.

---

## 27. ¿Qué son los trust tiers?

Los **trust tiers** clasifican el nivel de confianza y riesgo de una skill o acción:

- **Bajo**: solo lectura, sin efectos secundarios.
- **Medio**: escritura controlada (documentación, comentarios) con validación.
- **Alto**: mutaciones sensibles (cierre de issues, merge, deploy) que requieren aprobación humana.

Se evalúan en la skill **execution-policy** y se declaran en los metadatos de cada skill.

---

## 28. ¿Cómo contribuyo al bundle?

1. Lee [Writing-Skills](Writing-Skills.md) y las convenciones de `CONTEXT.md`.
2. Desarrolla tu skill en el **Skill Lab**.
3. Ejecuta la puerta de calidad y corrige los hallazgos.
4. Abre un PR con la skill, el lockfile actualizado y la documentación de provenance.
5. Un revisor aplica **review-pr** antes de aprobar.

Consulta también **contribution-workflow-optimizer** para sugerencias automáticas.

---

## 29. ¿Cuál es la regla de mantenimiento para `CONTEXT.md`?

La **Maintenance Rule** exige que:

- `CONTEXT.md` exista en la raíz del repositorio.
- Defina el vocabulario local, los límites del proyecto y las convenciones de nombres.
- Se mantenga actualizado.
- Las skills lo consulten antes de actuar y no introduzcan vocabulario de repositorios externos.

---

## 30. ¿Dónde encuentro el changelog?

El **changelog** del bundle se encuentra en la carpeta `CHANGELOG.md` de la raíz del repositorio o en la página de **Releases** del proyecto. Allí se documentan versiones, skills agregadas o deprecadas, cambios de vocabulario y correcciones de seguridad.

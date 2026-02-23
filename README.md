# PRD Council Skill (Claude Code)

## ¿Qué hace esta skill?

`prd-council` orquesta un **equipo de PMs senior** para transformar un documento inicial (idea, especificación o PRD incompleto) en un **PRD de calidad de producción**, listo para descomposición en épicas.

La dinámica está basada en una ceremonia de 6 rondas (0 a 5), con debate entre agentes especializados, arbitraje humano cuando corresponde y trazabilidad estricta para evitar pérdida silenciosa de requisitos.

## Objetivo final de la skill

Entregar un PRD final que cumpla estas condiciones:

1. Cero ambigüedad en requisitos y criterios de aceptación.
2. Trazabilidad completa de features del documento original (preservadas, diferidas con costo o removidas con decisión explícita).
3. Cero bloqueadores abiertos al cierre.
4. Documento listo para **Epic Decomposition** sin “decisiones de producto implícitas” durante implementación.

Entregables finales esperados:

- `final/PRD-FINAL.md` (o `final/[prd-slug]-PRD.md` en modo multi-PRD)
- `final/ISSUES.md`
- `final/TRACEABILITY.md`
- `final/PRD-BUNDLE.md` (solo multi-PRD)

## Roles involucrados

### PM Lead (orquestador)

- Coordina ceremonias, decide qué debates abrir, consolida issues.
- Interactúa con el humano en rondas de arbitraje.
- Escribe y cierra el PRD final.

### Equipo de especialistas

1. **Strategist**: valor de negocio, enfoque de mercado, métricas de éxito.
2. **User Advocate**: experiencia de usuario, journeys, claridad y usabilidad.
3. **Scoper**: factibilidad de entrega, MVP real, dependencias y alcance.
4. **Edge-Case Hunter**: fallos, límites, concurrencia, escenarios no felices.
5. **Skeptic**: viabilidad técnica del requerimiento (sin decidir arquitectura).
6. **Archivist**: preservación de alcance original y control de diferimientos.

## Flujograma de ceremonias y participación de roles

```mermaid
flowchart TD
    A[Round 0\nIntake & Triage\nPM Lead] -->|AskUserQuestion: confirmación| B{Humano confirma}
    B -->|Sí| C[Round 1\nIndependent Deep Review\n6 agentes en paralelo]
    B -->|Ajustes/contexto| A

    C --> D[Issue Register consolidado\nPM Lead]
    D --> E[Round 2\nCross-Examination & Debate\nAgente vs Agente]
    E --> F{¿Quedan escalaciones?}
    F -->|Sí| G[Round 3\nHuman Arbitration\nPM Lead + Humano]
    F -->|No| H[Round 4\nFinal Draft & Stress Test\nPM Lead + 6 agentes]
    G --> H

    H --> I{¿Bloqueadores en stress test?}
    I -->|Sí| H
    I -->|No| J[Round 5\nSign-off & Output\nPM Lead]
    J --> K[PRD final + trazabilidad + auditoría\nReady for Epic Decomposition]
```

## Artefactos por ronda

> Todos los artefactos viven bajo `.prd-council/[slug]/`.

| Ronda | Ceremonia | Roles activos | Artefactos principales |
|---|---|---|---|
| 0 | Intake & Triage | PM Lead (+ humano para confirmación) | `input/original.md`, `round-0/intake-report.md`, `round-0/feature-inventory.md` |
| 1 | Independent Deep Review | 6 especialistas en paralelo | `round-1/review-*.md`, `round-1/feature-inventory-validated.md` (Archivist), `round-1/issue-register.md` |
| 2 | Cross-Examination & Debate | PM Lead + pares de especialistas | `round-2/debate-NN-[slug].md`, `round-2/decision-package.md` |
| 3 | Human Arbitration | PM Lead + humano | `round-3/human-decisions.md`, actualización de `round-1/issue-register.md` |
| 4 | Final Draft & Stress Test | PM Lead + 6 especialistas | `round-4/draft-prd.md`, `round-4/stress-*.md`, `round-4/traceability-matrix.md` |
| 5 | Sign-off & Output | PM Lead | `final/PRD-FINAL.md`, `final/ISSUES.md`, `final/TRACEABILITY.md` |

## Variación multi-PRD

Si se reciben 2 o más PRDs:

1. Se crea `input/combined-input.md` para revisión cruzada.
2. Se generan borradores por PRD: `round-4/draft-[prd-slug]-prd.md`.
3. Se genera bundle: `round-4/draft-prd-bundle.md` y `final/PRD-BUNDLE.md`.
4. El checklist de readiness se evalúa por PRD de forma independiente.

Modo de relación entre PRDs:

- `independent`: lote por eficiencia, sin dependencia cruzada obligatoria.
- `related`: se documentan dependencias entre PRDs.

## Ceremonias con intervención humana

- **Round 0**: confirmación de arranque y foco.
- **Round 3**: decisiones escaladas (especialmente diferimientos de features originales).
- **Round 4 (opcional)**: preguntas puntuales si hay bloqueos finales.

Regla clave: el consejo puede recomendar, pero las decisiones de deferir features originales del input las aprueba el humano.

## Estructura estándar del workspace

```text
.prd-council/[slug]/
├── input/
├── round-0/
├── round-1/
├── round-2/
├── round-3/
├── round-4/
├── round-5/
└── final/
```

## Criterio de éxito de la ceremonia

La skill se considera completada cuando:

1. El checklist de descomposición no tiene fallos críticos.
2. No hay `BLOCKER` abiertos en el Issue Register.
3. La matriz de trazabilidad no tiene features `UNACCOUNTED`.
4. El PRD final está explícitamente listo para descomposición en épicas.

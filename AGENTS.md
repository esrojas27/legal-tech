<!-- BEGIN:nextjs-agent-rules -->

## This is NOT the Next.js you know

This version has breaking changes — APIs, conventions, and file structure may all differ from your training data. Read the relevant guide in `node_modules/next/dist/docs/` (resolved from this file's directory; in monorepos the `next` package may not be visible from the repo root) before writing any code. Heed deprecation notices.

This block is written and re-added by `next dev` — verify at `node_modules/next/dist/server/lib/generate-agent-files.js`. Removing it from a diff only re-creates the uncommitted change; committing it with your work keeps the tree clean.

<!-- END:nextjs-agent-rules -->

## LegalTech — línea base aprobada v1.0

- Leer docs/product/product-baseline-v1.md, docs/plans/property-sale-roadmap.md, docs/plans/implementation-backlog.md y la SPEC de la tarea antes de actuar.
- La aprobación conjunta del 2026-11-29 fija los 18 puntos. No reabrir ideación ni sustituir decisiones por propuestas. Cambios de alcance requieren justificación, impacto y decisión explícita de los fundadores.
- Primer flujo: compraventa inmobiliaria en Colombia. Arquitectura: monolito modular Next.js/TypeScript/Tailwind; PostgreSQL, documentos privados y expedientes autenticados; diagnóstico inicial anónimo.
- Hay cuatro niveles comerciales y siete incrementos, descritos en la línea base. Los planes antiguos no amplían ni reemplazan el alcance actual.
- Distinguir APROBADO, DETALLE, JURÍDICO, IMPLEMENTACIÓN y VERIFICADO. La aprobación funcional no aprueba criterios legales, cláusulas ni un expediente para producción.
- Laura aprueba criterios, fuentes, severidades y textos sobre versiones exactas. Ingeniería implementa y prueba. No inventar reglas, vigencias, beneficios, cláusulas ni datos ausentes.
- Mantener los 22 IDs VAL-001–VAL-022 y trazabilidad. Los JSON v1 están deshabilitados para producción; no convertir null o criterios pendientes en resultados favorables.
- No incorporar documentos, transcripciones, capturas o datos de clientes al repositorio. Usar casos sintéticos sin tabla de correspondencias. No registrar PII en logs ni analítica.
- La aprobación corresponde a revisión y hashes exactos; cambios materiales la invalidan para nuevas versiones. Hallazgos críticos bloquean. Aprobación interna no equivale a notarial.
- Preservar src/app, componentes y módulos compatibles. Separar dominio (src/modules), presentación (src/components), rutas/composición (src/app) y adaptadores en servidor.
- Primera tarea: docs/specs/task-i1-001.md. No implementar funcionalidades de I2–I7 dentro de I1. Seguridad completa antes de carga real, independientemente del incremento.
- Ejecutar npm run lint, npm test, npm run typecheck y npm run build; revisar JSON, enlaces y preservación en cambios documentales. Informar fallos reales; no confundir reporte histórico con ejecución actual.
- Preservar legaltech_onepager.md, MVP_INCREMENTOS.md y TASK-001 como antecedentes. docs/product/context.md y docs/plans/architecture.md son históricos con aviso de precedencia.
- Mantener SPEC antes de implementación. Actualizar README, backlog y trazabilidad cuando una tarea cambie de estado. No afirmar que código futuro ya existe.

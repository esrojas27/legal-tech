# LegalTech

Plataforma de gestión inteligente de trámites jurídicos. Primer flujo integral: **compraventa inmobiliaria en Colombia**. Línea base v1.0 aprobada por ambos fundadores el **29 de noviembre de 2026**.

## Fuente de verdad

Comenzar por [línea base v1.0](docs/product/product-baseline-v1.md): trazabilidad de los 18 puntos, cuatro niveles de servicio, responsables, métricas y distinción entre decisión aprobada, detalle pendiente, validación jurídica e implementación.

| Documento | Propósito |
| --- | --- |
| [Caso anonimizado](docs/product/property-sale-case-study.md) | Patrones y escenarios sin datos de clientes |
| [Flujo](docs/specs/property-sale-workflow.md) | Diagnóstico, requisitos, estados y formalización |
| [Validaciones](docs/specs/legal-validation-engine.md) | Las 22 reglas y resolución de hallazgos |
| [Inteligencia documental](docs/specs/document-intelligence.md) | Clasificación, extracción y evidencia |
| [Revisión humana](docs/specs/human-in-the-loop.md) | Decisiones y aprobación versionada |
| [Modelo de datos](docs/specs/case-data-model.md) | Las 11 entidades del expediente |
| [Seguridad](docs/specs/security-and-privacy.md) | Acceso, privacidad y puerta para datos reales |
| [Motor documental](docs/specs/document-engine.md) | Cláusulas, DOCX/PDF y paquete |
| [Arquitectura](docs/architecture/system-architecture.md) | Monolito modular y registro de decisiones |
| [Roadmap](docs/plans/property-sale-roadmap.md) | Siete incrementos y aceptación |
| [Backlog](docs/plans/implementation-backlog.md) | Prioridades, dependencias y responsables |
| [Primera tarea LT-I1-001](docs/specs/task-i1-001.md) | Contrato y motor de diagnóstico/checklist |
| [Ejecución de I1](docs/plans/increment-01-execution.md) | Subtareas, encargos Codex, aceptación, DoD y paralelismo |
| [Ficha para Laura](docs/legal/i1-content-review.md) | Preguntas, requisitos y resultados por revisar |
| [Inspección de inicio I1](docs/plans/increment-01-inspection.md) | Estado actual y comprobaciones ejecutadas |
| [Reporte de formalización](docs/plans/baseline-v1-report.md) | Inspección, discrepancias y verificaciones |

Catálogos declarativos: [workflow](legal/workflows/property-sale/v1.json), [22 reglas](legal/rules/property-sale/v1.json), [17 familias de cláusulas](legal/clauses/property-sale/v1.json).
Su alcance funcional está aprobado. La ejecución de producción está deshabilitada; los criterios y textos jurídicos requieren aprobación profesional sobre su versión exacta.

## Estado real

TASK-001 aporta Next.js App Router, TypeScript, Tailwind, ESLint, Vitest, página «En preparación» y módulos reservados catalog, form-engine, document-engine y entitlements. Todavía no hay formularios funcionales, autenticación, persistencia, cargas, IA, validaciones, exportación ni pagos. La etapa de ejecución tiene tareas especificadas; aún no se ha implementado I1. Lint, typecheck y build pasan en la revisión actual; Vitest sigue bloqueado por el binding de Rolldown (LT-ENV-001).

La arquitectura aprobada incorpora PostgreSQL y archivos privados para expedientes autenticados; conserva diagnóstico inicial anónimo. La interfaz actual se preserva y se actualizará dentro de I1. No confundir capacidades futuras con código disponible.

## Desarrollo

Requiere Node.js 24 y npm según package.json. Ejecutar desde la raíz de este repositorio:

```powershell
npm ci
npm run dev
```

Abrir http://localhost:3000. Detener con Ctrl+C. El bootstrap no requiere credenciales ni variables de servicios externos.

```powershell
npm run lint
npm test
npm run typecheck
npm run build
```

Después de build, npm start sirve producción; npm run test:watch mantiene las pruebas activas. Consultar el reporte para resultados observados y limitaciones.

## Trabajo futuro

Leer AGENTS.md y la SPEC de la tarea antes de modificar código. Ingeniería construye; Laura define y aprueba criterios y contenido jurídico. El siguiente encargo es LT-ENV-001 y luego LT-I1-001-A, dentro de I1; Laura puede desarrollar LT-I1-002-A/B en paralelo. Usar el plan de ejecución y revisar cada entrega antes de avanzar a sus dependientes. No adelantar I2–I7 ni usar documentos personales como fixtures.

legaltech_onepager.md y MVP_INCREMENTOS.md se conservan como históricos. Sus verticales, niveles y secuencia no sustituyen la línea base v1.0. Los documentos de TASK-001 describen una entrega histórica. No volver a elegir primer flujo, stack, persistencia, niveles ni las 22 reglas.

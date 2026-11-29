# Arquitectura del sistema

Versión 1.0 · B08–B10, B13 · Monolito modular aprobado.

## Base preservada

Una aplicación Next.js App Router con TypeScript y Tailwind. El repositorio base declara
Next.js 16.4.5, React 19.3.0 y Node 24; esas son versiones locales observadas, no recomendaciones
de actualización. Se preservan rutas, página inicial, prueba, configuración y módulos.
La lógica de dominio no importa React, HTTP ni componentes; app compone y autoriza.

## Componentes y propiedad

| Módulo | Responsabilidad | Momento |
| --- | --- | --- |
| catalog (existente) | Definiciones/versiones de servicio, formulario y plantillas | I1 y evolución |
| form-engine (existente) | Preguntas, condiciones, validación y checklist | I1 |
| document-engine (existente) | Composición y exportación | I4 |
| entitlements (existente) | Alcance y derechos por servicio, separado de autorización a datos | I7; restricciones mínimas antes |
| case-management | Expediente, partes, inmuebles y persistencia | I2 |
| document-intake | Recepción privada y ciclo de documentos | I2 |
| document-intelligence | Clasificación, OCR, hechos y evidencias | I2 |
| legal-validation | Evaluación de criterios aprobados y hallazgos | I3 |
| legal-review | Decisiones, correcciones y aprobación | I5 |
| workflow-engine | Transiciones persistidas y guardas | Desde expediente I2; evolución I6 |
| notifications | Preparación de comunicaciones; sin envío automático inicial | I6 |

No crear todos los módulos vacíos por adelantado. Añadirlos al incremento que los utiliza.
Componentes cases/review se incorporan al necesitar sus pantallas. Los nombres aprobados
son límites de responsabilidad; no imponen procesos ni servicios independientes.

## Persistencia e integración

PostgreSQL almacena expediente estructurado, versiones, hallazgos, decisiones y auditoría.
Object storage privado conserva archivos. Adaptador IA recibe solo contenido necesario bajo
política aprobada y devuelve datos sometidos a validación de esquema.
Repositorios y adaptadores se invocan desde aplicación en servidor; claves y storageKey no
se entregan al cliente. La autorización por recurso precede a cualquier operación.

Una máquina de estados persistida es suficiente: **no introducir Temporal ni Camunda**.
Tampoco microservicios, colas distribuidas o infraestructura adicional sin necesidad medida.
Si el procesamiento supera el tiempo de una petición, diseñar trabajo recuperable y
reintentos con registro persistido; decidir mecanismo de ejecución como detalle de I2.

```mermaid
flowchart LR
  C[Portal cliente] --> A[Aplicación Next.js]
  L[Panel jurídico] --> A
  A --> F[Formularios y workflow]
  A --> D[Ingreso e inteligencia documental]
  D --> V[Validaciones y hallazgos]
  V --> R[Revisión]
  R --> G[Composición documental]
  F --> P[(PostgreSQL)]
  D --> P
  R --> P
  G --> S[(Almacenamiento privado)]
  D --> S
  D --> I[Adaptador IA]
```

## Registro de decisiones

| ADR | Decisión | Razón y consecuencias | Estado |
| --- | --- | --- | --- |
| ADR-001 | Mantener monolito modular y stack | Reutiliza TASK-001, reduce operación y mantiene límites de dominio | APROBADO B08 |
| ADR-002 | Expediente en PostgreSQL | Persistencia entre sesiones y aprobación versionada; supera almacenamiento temporal global | APROBADO B09/B13 |
| ADR-003 | Archivos privados separados de datos estructurados | Acceso restringido y trazabilidad por versión | APROBADO B08/B13 |
| ADR-004 | Diagnóstico anónimo; expediente autenticado | Mantiene captación sin sacrificar privacidad documental | APROBADO B13 |
| ADR-005 | Reglas/cláusulas/workflow versionados | Conocimiento controlado e independiente del proveedor IA | APROBADO B05/B16 |
| ADR-006 | Máquina de estados persistida | Suficiente para MVP, sin Temporal/Camunda | APROBADO B10 |
| ADR-007 | Revisión humana y auditoría de versión | Control profesional, no sustitución notarial | APROBADO B06/B13 |

Proveedores de hosting, autenticación, storage, IA y ORM no están seleccionados en la fuente.
Su selección es DETALLE, no incertidumbre sobre stack, persistencia o privacidad aprobados.
Pagos y nuevos trámites se planifican en I7, sin ampliar esta misión.

## Calidad y mantenimiento

Leer documentación local de Next.js antes de escribir código. Ejecutar lint, test, typecheck
y build. Versionar schemas y catálogos con cambios compatibles o migración explícita.
Pruebas jurídicas parten de resultados de Laura, no de expectativas generadas por el mismo
motor. No hay acceso a datos reales hasta cumplir la puerta de seguridad.

La arquitectura histórica de TASK-001 describe el bootstrap, no el alcance final actual.
El [modelo de datos](../specs/case-data-model.md) y el [backlog](../plans/implementation-backlog.md)
describen implementación progresiva y responsabilidades.

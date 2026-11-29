# Backlog de implementación priorizado

Versión 1.1 · 2026-11-29. Detalle operativo de I1; línea base de producto sin cambios. Prioridad por dependencias, no por nuevas propuestas.
E = ingeniería/producto; J = Laura/jurídica; A = ambos.
Estados: listo, detalle técnico, validación jurídica, implementación posterior.
P0 = siguiente entrega; P1 = dependencias siguientes; P2 = posterior al núcleo.

| ID | Prioridad / incremento | Trabajo concreto | Dueño | Depende de / salida verificable | Estado inicial |
| --- | --- | --- | --- | --- | --- |
| LT-ENV-001 | P0 / habilitante I1 | Restablecer ejecución local de Vitest por binding nativo de Rolldown ausente | E | Restaurar pruebas sin alterar decisiones del producto; preservar lockfile salvo justificación técnica | Listo; fallo reproducido en revisión de inicio I1; lint/typecheck/build pasan |
| LT-I1-001 | P0 / I1 | Contrato y motor puro de diagnóstico/checklist | E | Línea base; pruebas de ramas, unknown y limpieza; [SPEC](../specs/task-i1-001.md) | Especificado en 001-A/B/C; pendiente de implementación |
| LT-I1-002 | P0 / I1 | Completar redacción/opciones y matriz de requisitos sobre las 11 preguntas | J | Catálogo funcional existente; versión revisada con criterios de cada rama | 002-A/B listas para Laura; 002-C pendiente de sus entregas |
| LT-I1-003 | P0 / I1 | UI accesible de diagnóstico y resultado | E | 001; 002 para publicación; navegación teclado y mensajes claros | Especificado en 003-A/B/C; pendiente |
| LT-I1-004 | P0 / I1 | Aceptación del recorrido sintético | A | 001–003; resultados firmados y cero captura de PII | Especificado en 004-A/B; pendiente |
| LT-I2-001 | P1 / I2 | Expediente, revisiones y migraciones PostgreSQL | E | I1; modelo de datos y aislamiento entre casos | Detalle técnico |
| LT-I2-002 | P1 / I2 | Autenticación, roles y almacenamiento privado | E | 001; pruebas de acceso a archivos/expedientes ajenos | Implementación |
| LT-I2-003 | P1 / I2 | Política de tratamiento, proveedor, retención y consentimiento | J + E | Requisitos de seguridad; revisión y pruebas de eliminación/recuperación | Validación jurídica |
| LT-I2-004 | P1 / I2 | Ingreso seguro, clasificación y extracción inicial | E | 001–003 antes de reales; escritura/certificado y evidencia resoluble | Implementación |
| LT-I2-005 | P1 / I2 | Conjunto de referencia y medición de extracción | A | 004; esenciales etiquetados y reporte ≥95 % o brecha explícita | Validación jurídica + implementación |
| LT-I3-001 | P1 / I3 | Fichas jurídicas VAL-001–VAL-022 | J | Catálogo aprobado; criterios, fuentes, severidades y pruebas por regla | Validación jurídica |
| LT-I3-002 | P1 / I3 | Ejecutor, resultados y resolución de hallazgos | E | I2 y 001 por regla; no PASS por faltantes, reproducibilidad y bloqueos | Implementación |
| LT-I3-003 | P1 / I3 | Evaluación jurídica independiente y críticos | A | 002; 22 reglas cubiertas, 100 % críticos y 0 conclusiones sin evidencia | Implementación |
| LT-I4-001 | P1 / I4 | Redactar/aprobar familias y variantes de cláusulas | J | CLA-001–CLA-017; texto, variables, condición y aprobación de versión | Validación jurídica |
| LT-I4-002 | P1 / I4 | Compositor en document-engine y exportación DOCX/PDF | E | I3 y 001; paridad, completitud, manifiesto y versiones | Implementación |
| LT-I5-001 | P1 / I5 | Checklist y decisiones de revisión | J | I3–I4; alcance y requisitos de aprobación | Validación jurídica |
| LT-I5-002 | P1 / I5 | Panel, auditoría y control de concurrencia | E | 001; evidencia/corrección y aprobación exacta invalidable | Implementación |
| LT-I6-001 | P2 / I6 | Poder y comunicaciones por destinatario | J + E | I4–I5; textos aprobados y borradores sin envío | Implementación |
| LT-I6-002 | P2 / I6 | Paquete, observaciones y estados de formalización | E + J | 001; evidencia de radicación/firma/registro y cierre controlado | Implementación |
| LT-I7-001 | P2 / I7 | Entitlements y contratación de cuatro niveles | A | I1–I6; alcance/precio informado y ausencia de cobro por escalamiento | Detalle comercial |
| LT-I7-002 | P2 / I7 | Pagos, asignación e instrumentación | E | 001; idempotencia, autorización y métricas auditables | Implementación |
| LT-I7-003 | P2 / I7 | Segundo trámite sobre infraestructura común | A | 001–002; especificación propia y aceptación jurídica | Posterior; no implementarlo ahora |

## Orden de trabajo inmediato

Ingeniería resuelve el prerrequisito de pruebas locales LT-ENV-001 y comienza LT-I1-001. Laura desarrolla LT-I1-002 sobre preguntas y ramas ya aprobadas.
El motor puede probarse con fixtures sintéticos sin habilitar contenido jurídico no validado.
Luego se integra la UI y se acepta I1. No se convierte «elegir primer trámite», «elegir stack»,
«definir número de niveles» o «decidir persistencia» en tareas pendientes.

## Detalles pendientes reales

- I1: wording, opciones, obligatoriedad exacta y matriz de requisitos; no faltan las preguntas base.
- I2: schemas de extracción, lista de campos esenciales, DDL y proveedores; DB privada y autenticación
  ya están decididas.
- I3: fundamentos, severidades y criterios jurídicos de 22 reglas ya catalogadas.
- I4: texto y condiciones exactas de las 17 familias; no inventar minutas para llenar archivos.
- I5–I6: checklist de aprobación, observaciones y requisitos externos según caso.
- I7: precios y alcance contractual detallado, mecanismo de pago y selección de nuevo trámite.

## Definición de terminado

Implementación + pruebas pertinentes + revisión de alcance + documentación/versiones actualizadas.
Si la funcionalidad tiene contenido jurídico, agregar aprobación de Laura sobre artefacto exacto.
Registrar métricas con muestra y limitaciones. No interpretar «funciona en un caso» como validación
para producción ni una firma de catálogo como aprobación de todos los expedientes.

## Tablero operativo de I1

Desglose y SPEC operativa: [ejecución de I1](increment-01-execution.md).
Sufijos subordinados a los IDs existentes; no cambian prioridades ni alcance.
Estado a 2026-11-29: especificación preparada; ninguna implementación iniciada.

| ID | Dueño | Depende de | Estado actual |
| --- | --- | --- | --- |
| LT-ENV-001 | E | Ninguna | Listo; fallo de Vitest reproducido |
| LT-I1-001-A | E | ENV-001 para validar/cerrar | Listo para iniciar tras entorno |
| LT-I1-001-B | E | 001-A revisada | Pendiente de dependencia |
| LT-I1-001-C | E | 001-A/B revisadas | Pendiente de dependencia |
| LT-I1-002-A | J | Catálogo existente | Listo para revisión de Laura |
| LT-I1-002-B | J | Catálogo existente | Listo para revisión de Laura |
| LT-I1-002-C | J | 002-A/B; ratificación con 003-C | Pendiente de contenido |
| LT-I1-003-A | E | 001-A; 001-B para integración | Pendiente de contrato |
| LT-I1-003-B | E | 001-C y 003-A | Pendiente de dependencia |
| LT-I1-003-C | E + J | 003-B y 002-C; ratificación final | Pendiente de aprobación jurídica |
| LT-I1-004-A | E | 001 y 003-B; cierre sobre 003-C | Pendiente de recorrido |
| LT-I1-004-B | A | 002-C, 003-C y 004-A | Pendiente de aceptación conjunta |

Actualizar aquí estado, commit/reporte y bloqueos al entregar cada subtarea.
Terminar A/B/C cierra el padre solo cuando sus criterios y revisión estén completos.
La [inspección actual](increment-01-inspection.md) y la
[ficha jurídica](../legal/i1-content-review.md) sustentan el arranque.

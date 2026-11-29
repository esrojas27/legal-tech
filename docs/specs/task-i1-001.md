# LT-I1-001 — Contrato y motor de diagnóstico y checklist

Versión 1.0 · Primera tarea técnica recomendada · I1 — Digitalización del proceso.
Responsable: ingeniería. Colaboración jurídica: Laura, LT-I1-002.
Estado: especificada; implementación pendiente. Ejecutar las subtareas 001-A/B/C del
[plan de ejecución I1](../plans/increment-01-execution.md), que detalla contratos,
semántica, encargos y DoD sin sustituir AC01–AC12.

Prerrequisito de entorno: resolver LT-ENV-001, el binding nativo ausente de Vitest registrado
en el reporte del traslado al original. El build del original pasó; AC12 exige también pruebas satisfactorias.

## Resultado

Un motor TypeScript puro interpreta configuración versionada de preguntas y condiciones,
valida respuestas y produce checklist con trazabilidad de activación. Reutilizar
`src/modules/form-engine` y `catalog`. No necesita base de datos ni proveedor IA.
La integración visual corresponde a LT-I1-003.

## Entradas y salidas

Entrada: definición de flujo/formulario, versión, preguntas, requisitos y respuestas.
Usar el catálogo [v1.json](../../legal/workflows/property-sale/v1.json) como fuente semántica.
Sus condiciones técnicas iniciales no son certificación jurídica; producir esquema estricto
y fixtures que distingan configuración de ensayo de configuración apta para publicación.

Salida conceptual:
- preguntas visibles, errores por campo y respuestas vigentes;
- requisitos orientativos con requirementId, estado aplica/no aplica/por confirmar,
  motivo, campo y valor activadores;
- avisos de revisión y versiones utilizadas.

Operadores iniciales: equals, in, all, any. Semántica trivalente para respuestas desconocidas
o ausentes. No evaluar JavaScript o cadenas arbitrarias desde JSON. Validar referencias,
IDs duplicados, tipos, opciones y ciclos. Rechazar configuraciones inválidas con error útil.

La exclusión de un requisito no elimina historia de documentos porque I1 no administra
expedientes. En futuros incrementos, recalcular aplicabilidad no borra evidencia ya aportada.

## Casos de aceptación

| ID | Dado / cuando | Resultado esperado |
| --- | --- | --- |
| AC01 | Las 11 preguntas base están configuradas | IDs únicos, fuente/version y validación de opciones; no código específico por pregunta en el renderer futuro |
| AC02 | PH = sí | Reglamento/soporte PH y paz y salvo de administración aparecen como requisitos orientativos; régimen por confirmar con evidencia |
| AC03 | PH = no cambia a unknown | No afirma que documentos PH sean innecesarios; marca rama por confirmar |
| AC04 | Exterior = sí | Activar revisión de representación/poder; no declarar poder jurídicamente obligatorio o suficiente sin criterio aprobado |
| AC05 | Pago = parcial | Pregunta forma de pago visible y solicitud orientativa de soporte |
| AC06 | Pago cambia de parcial a pendiente | Ocultar forma de pago, eliminar respuesta huérfana y recalcular checklist |
| AC07 | Promesa = sí / accesorios = sí / único propietario = no | Solicitud de promesa / identificación de unidades / revisión de titulares y cuotas, con motivos separados |
| AC08 | Situación familiar = sí o desconocida | Revisión actual/histórica señalada sin inferir efecto jurídico |
| AC09 | Campo requerido ausente o opción inválida | Error localizado; no conclusión positiva ni marcado de expediente completo |
| AC10 | Configuración desconocida, referencia inexistente o ciclo | Rechazo determinista; no evaluación parcial silenciosa |
| AC11 | Repetir con misma versión/respuestas | Igual salida; sin red, almacenamiento, PII ni dependencias React/HTTP |
| AC12 | Todos los tests del motor + lint/typecheck/build | Pasan; página previa y módulos preservados; sin código de I2–I7 |

Matrices sintéticas deben cubrir yes/no/unknown y pago paid/partial/pending/unknown.
No incluir documentos, nombres, identificaciones ni valores del caso real.
Conservar etiquetas españolas y claves estables en la configuración.

## Alcance y límite

Implementar tipos, validador de configuración, intérprete de condiciones, normalización de
respuestas y generador de checklist con pruebas de comportamiento. Una biblioteca de
validación, si se necesita, debe justificarse frente a las dependencias ya instaladas.

No implementar uploads, autenticación, PostgreSQL, OCR, las 22 reglas, exportación,
panel jurídico, pagos ni envío de comunicaciones en esta tarea. El contrato prepara I1,
no adelanta esos incrementos.

Laura confirma wording y obligatoriedad antes de publicar LT-I1-003. Esta dependencia no
impide implementar y probar el motor con fixtures técnicos. Cierre: revisión de ingeniería
y evidencia de AC01–AC12; aceptación de I1 ocurre al integrar UI y contenido validado.

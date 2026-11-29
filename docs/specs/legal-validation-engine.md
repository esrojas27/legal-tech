# Motor de validaciones jurídicas

Versión 1.0 · B03, B04, B09, B13 · I3.
Catálogo funcional **aprobado**: 22 reglas. Criterios jurídicos y ejecución en producción:
**pendientes de aprobación de Laura**. No se han validado normas ni plazos en esta misión.

## Catálogo original

| ID | Nombre aprobado | Propósito |
| --- | --- | --- |
| VAL-001 | Coincidencia de identificación entre documentos | Evitar errores en las partes |
| VAL-002 | Coincidencia de matrícula inmobiliaria | Evitar documentos de otro inmueble |
| VAL-003 | Reconstrucción de titularidad y porcentajes | Determinar la participación que puede transferirse |
| VAL-004 | Detección de embargos | Identificar medidas cautelares |
| VAL-005 | Asociación de cancelaciones con anotaciones anteriores | No confundir un embargo cancelado con uno vigente |
| VAL-006 | Detección de hipotecas y otras limitaciones | Identificar restricciones |
| VAL-007 | Comparación de áreas | Diferencias entre catastro y registro |
| VAL-008 | Comparación de linderos | Verificar delimitación del inmueble |
| VAL-009 | Comparación de referencias catastrales | Detectar inconsistencias de identificación |
| VAL-010 | Comparación de coeficientes de copropiedad | Diferencias en propiedad horizontal |
| VAL-011 | Identificación de unidades independientes | Exclusión del parqueadero |
| VAL-012 | Validación de vigencia documental | Certificados y paz y salvos |
| VAL-013 | Verificación del resultado REDAM | Identificar situaciones que requieran revisión |
| VAL-014 | Diferenciación entre recibo y paz y salvo | Evitar documentos insuficientes |
| VAL-015 | Análisis de situación familiar actual e histórica | Afectación y posibles derechos pendientes |
| VAL-016 | Comparación del precio declarado y pagado | Evitar declaraciones inconsistentes |
| VAL-017 | Validación de abonos y saldo pendiente | Generar cláusulas de pago correctas |
| VAL-018 | Detección de comprador residente en el exterior | Activar flujo de representación |
| VAL-019 | Detección de condición VIS/VIP | Evaluar posibles beneficios |
| VAL-020 | Validación de coherencia entre cláusulas | Eliminar contradicciones documentales |
| VAL-021 | Detección de promesas previas firmadas | Identificar obligaciones contractuales |
| VAL-022 | Verificación de posibles poderes y facultades | Determinar suficiencia de representación |

El propósito de VAL-003 se generaliza a cualquier participación transferible para no conservar
identidades ni conclusiones del caso real. No se cambia su alcance funcional.

## Separación de responsabilidades

IA: clasificación/extracción y sugerencias con evidencia. Motor determinista: aplica criterios
versionados a hechos y produce resultados reproducibles. Profesional: aprueba criterios y
resuelve incertidumbre. Detección de un término no demuestra su efecto jurídico actual.

La cadena de tradición ordena acto y registro, enlaza personas, cuotas y cancelaciones.
VAL-005 debe relacionar cada cancelación con su anotación; no descartar todas las medidas por
encontrar una cancelación. Una relación ambigua requiere revisión.

## Contrato técnico derivado

Entrada: caseId/revision, hechos y su procedencia, reglas/versiones, fecha de evaluación y
contexto de aplicabilidad. Salida por regla:
ruleId/version, evaluationId, resultado, evidenceIds, missingInputs, explicación,
severidad aprobada, propuesta de acción y requiresLegalApproval.

Resultados distintos: PASS, FINDING, NOT_APPLICABLE, INSUFFICIENT_EVIDENCE,
ERROR y NOT_EVALUATED. La falta de evidencia nunca es PASS. Si el catálogo no tiene aprobación,
el sistema no lo ejecuta como validación jurídica de producción; solo ensayo explícito
con datos sintéticos. No se transforma una regla pendiente en aprobada por su presencia en JSON.

El catálogo [v1.json](../../legal/rules/property-sale/v1.json) registra nombres y propósitos,
versiones, origen y compuertas. `criteria`, `severity` y `legalBasis` permanecen sin contenido
jurídico inventado. Cada regla requiere criterios, aplicabilidad, entradas, casos de prueba,
fuentes verificadas, aprobador, fecha y hash exacto antes de habilitarse. Un valor vacío no
significa que no tenga fundamento: significa que la validación no ha sido aportada.

## Resolución de inconsistencias

| Hallazgo | Ruta aprobada |
| --- | --- |
| Error de digitación | Sugerir corrección con historial |
| Documento faltante | Solicitar al cliente |
| Documento vencido | Solicitar actualización según criterio aprobado |
| Contradicción | Mostrar ambas fuentes |
| Aclaración en otra fuente | Vincular evidencia aclaratoria, conservar originales |
| Duda jurídica | Escalar al abogado |
| Requisito particular de notaría | Solicitar confirmación externa |
| Declaración potencialmente falsa | Bloquear aprobación hasta aclarar |

Estados técnicos de hallazgo: OPEN, AWAITING_INFORMATION, UNDER_REVIEW,
RESOLVED, DISMISSED. RESOLVED y DISMISSED requieren motivo, actor y evidencia;
no borrar el hallazgo ni equiparar cierre manual con aprobación del expediente.
Una resolución que cambia hechos exige nueva evaluación de reglas dependientes.
La severidad no se fija por defecto a partir de un prototipo. Hallazgos críticos aprobados
como tales bloquean aprobación; severidad desconocida requiere revisión, nunca autoaprobación.

## Pruebas y aceptación

Cada criterio aprobado debe tener caso positivo, hallazgo, no aplicable, evidencia insuficiente
y contradicción cuando corresponda. Validar orden temporal, cancelaciones, suma de cuotas,
reemplazo documental y reejecución sin duplicados. El resultado debe citar la versión usada.
I3 exige 100 % de detección de críticos etiquetados del caso de prueba y cero conclusiones sin
evidencia; reportar cobertura por regla y no confundir conteo de 22 entradas con 22 reglas ejecutables.

JURÍDICO: fuentes actuales, excepciones, vigencias por documento, suficiencia de poderes,
situación familiar, REDAM, VIS/VIP y umbrales. IMPLEMENTACIÓN: ejecutor, historial, persistencia
y pruebas. Estos trabajos desarrollan las 22 reglas aprobadas; no vuelven a elegirlas.

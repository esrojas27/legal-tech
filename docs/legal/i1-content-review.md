# I1 — ficha de contenido para Laura

Fecha: 2026-11-29 · Estado: pendiente de revisión jurídica.
Implementa LT-I1-002-A/B/C del [plan de ejecución](../plans/increment-01-execution.md).
Es un formato de trabajo, no una aprobación ni un criterio jurídico nuevo.
Fuente: [workflow v1](../../legal/workflows/property-sale/v1.json).

## LT-I1-002-A — preguntas

Para cada fila completar: texto final, etiquetas españolas de opciones, claves conservadas,
ayuda, requerida sí/no, admite unknown, visible cuando, sujeto de la pregunta y estado.
La tabla solo precarga IDs y asunto existente; no decide las columnas pendientes.

| ID existente | Asunto a revisar | Decisión |
| --- | --- | --- |
| role | Comprador o vendedor | Pendiente |
| propertyType | Tipo de inmueble | Pendiente |
| horizontalProperty | Declaración sobre conjunto y confirmación del régimen PH | Pendiente |
| accessoryUnits | Parqueadero/depósito y unidades incluidas | Pendiente |
| soleOwner | Titularidad; redacción comprensible también para comprador | Pendiente |
| familySituation | A quién se refiere; revisión actual e histórica | Pendiente |
| partyAbroad | Comparecencia y representación | Pendiente |
| paymentStatus | Total/parcial/pendiente/desconocido | Pendiente |
| paymentMethod | Visible con pago total/parcial | Pendiente |
| priorPromise | Promesa firmada | Pendiente |
| targetSigningDate | Fecha deseada o desconocida, sin promesa de plazo | Pendiente |

## LT-I1-002-B — requisitos y avisos

Completar por fila: texto final, condición de activación, resultado para sí/no/unknown/ausencia,
motivo mostrado, alcance orientativo, excepciones relevantes y fuente verificada cuando
se formule una afirmación jurídica. No llenar vigencias ni obligatoriedad por intuición.
No es necesario definir reglas VAL de I3 para redactar orientación limitada de I1.

| ID/acción existente | Asunto | Decisión |
| --- | --- | --- |
| REQ-001 | Identificación de partes como preparación futura | Pendiente |
| REQ-002 | Certificado de tradición | Pendiente |
| REQ-003 | Títulos antecedentes/aclaraciones | Pendiente |
| REQ-004 | Soportes municipales/prediales | Pendiente |
| REQ-005 | Información REDAM | Pendiente |
| REQ-006 | Reglamento/soporte PH | Pendiente |
| REQ-007 | Paz y salvo de administración | Pendiente |
| REQ-008 | Unidades accesorias | Pendiente |
| REQ-009 | Promesa previa | Pendiente |
| REQ-010 | Soportes de pagos | Pendiente |
| REQ-011 | Representación/poder | Pendiente |
| review_ownership_shares | Titulares y cuotas | Pendiente |
| review_current_and_historical_family_situation | Familia actual/histórica | Pendiente |
| clarify_payment_status | Pago desconocido | Pendiente |

## LT-I1-002-C — escenarios de aceptación

Estos son escenarios mínimos para completar, no resultados jurídicos ya definidos.
Usar únicamente opciones abstractas y fechas sintéticas; sin nombres ni datos del caso real.

| ID | Entradas/variación que debe cubrir | Salida que Laura debe fijar |
| --- | --- | --- |
| J01 | comprador y vendedor, resto igual | Sujeto de preguntas y alcance del checklist |
| J02 | PH yes/no/unknown y respuesta ausente | REQ-006/007 y pendientes |
| J03 | accesorios yes/no/unknown | REQ-008 y alcance |
| J04 | único titular yes/no/unknown | Aviso de cuotas/titularidad |
| J05 | familia yes/no/unknown | Aviso actual/histórico |
| J06 | exterior yes/no/unknown | Revisión de representación sin automatizar obligación |
| J07 | pago paid/partial/pending/unknown | paymentMethod, REQ-010 y aviso |
| J08 | promesa yes/no/unknown | REQ-009 y alcance |
| J09 | fecha válida/unknown/ausente | Ayuda y obligatoriedad; sin garantizar plazo |
| J10 | parcial + forma de pago → pendiente → parcial | Limpieza y necesidad de nueva respuesta |
| J11 | PH + accesorios + cotitulares + exterior | Motivos independientes y límites |
| J12 | desconocidos y faltantes | Pendientes, sin conclusión favorable |

Para cada escenario registrar respuestas completas, preguntas visibles, requisitos y estado,
avisos, textos prohibidos por inducir a error y justificación del esperado.
Ingeniería agrega casos técnicos de configuración inválida, fecha inválida y cascadas.
Los resultados esperados no se generan copiando la salida del programa.

## Registro de decisión

| Campo | Valor |
| --- | --- |
| Alcance | Contenido orientativo del diagnóstico I1 |
| Estado | Pendiente |
| Archivos/versiones/SHA-256 revisados | Pendiente |
| Escenarios y resultados revisados | Pendiente |
| Aprobado por Laura / fecha | Pendiente; solo Laura puede decidir |
| Condiciones o bloqueos | Pendiente |
| Ratificación del JSON final de 003-C | Pendiente |

Guardar hashes en el registro separado del contenido hasheado. Un cambio material exige
nueva revisión. La aprobación de I1 no habilita reglas, cláusulas ni expedientes posteriores.

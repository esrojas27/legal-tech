# Flujo de compraventa inmobiliaria

Versión 1.0 · B02, B03, B07, B10, B13 · Colombia.
APROBADO: embudo integral y máquina de estados. IDs, guardas y contratos siguientes son
formalización técnica derivada; los predicados jurídicos requieren aprobación profesional.

## Embudo y actores

Captación → diagnóstico inicial anónimo → inicio autenticado del expediente →
carga documental → análisis/extracción y validaciones → borrador →
revisión profesional → paquete aprobado → formalización y seguimiento.

Cliente: declara y aporta. Sistema: estructura, identifica pendientes y propone.
Laura/abogado asignado: valida e interpreta. Notaría y registro: actuaciones externas
que no se sustituyen mediante una transición interna.

## Diagnóstico y ramas

Las 11 preguntas provienen del punto 3. Las opciones y claves son diseño técnico para I1;
Laura valida redacción y condiciones antes de exposición pública.

| Campo | Pregunta | Efecto funcional |
| --- | --- | --- |
| role | ¿Estás comprando o vendiendo? | Rol en el negocio |
| propertyType | ¿Qué tipo de inmueble es? | Naturaleza y eventual revisión especial |
| horizontalProperty | ¿Está ubicado en un conjunto residencial? | Preguntar/verificar régimen PH; solicitar soporte si aplica |
| accessoryUnits | ¿La venta incluye parqueadero o depósito? | Distinguir unidades independientes e inclusión/exclusión |
| soleOwner | ¿Eres el único propietario? | Revisar titulares y cuotas; no tomar la respuesta como prueba |
| familySituation | ¿Estás casado o tienes pareja permanente? | Activar revisión familiar actual e histórica |
| partyAbroad | ¿Alguna de las partes vive fuera del país? | Comparecencia y representación |
| paymentStatus | ¿Ya se pagó el inmueble? | Total, parcial, pendiente o desconocido |
| paymentMethod | ¿Cómo se realizó el pago? | Visible si pago total/parcial; trazabilidad |
| priorPromise | ¿Existe una promesa firmada? | Solicitar promesa y revisar obligaciones |
| targetSigningDate | ¿Cuándo necesitan firmar? | Planificación; fecha o «no sé» |

Conjunto residencial no demuestra por sí solo PH; registrar la respuesta como declaración
y confirmar el régimen con evidencia. «No sé» no se convierte en «no».
Si se cambia una respuesta, recalcular ramas y limpiar respuestas que quedan ocultas;
no conservar una forma de pago que ya no corresponde.

I1 pide información mínima, sin nombres, cédulas, direcciones exactas, matrículas ni adjuntos.
Sus salidas son checklist orientativo y siguientes pasos, no diagnóstico jurídico definitivo.

## Catálogo de documentos y requisitos

Base de revisión: identificación, certificado de tradición, títulos antecedentes, soportes
municipales/prediales y REDAM según criterios aplicables. Condicionales:
reglamento y paz y salvo PH; soportes de unidades accesorias; promesa previa; pagos;
poder y documentos de representación. Los criterios exactos de obligatoriedad, vigencia,
parte obligada y excepción corresponden a Laura. No se inventan plazos ni listas universales.

En I1 el checklist identifica requisito, motivo, respuesta que lo activó y condición
pendiente de confirmar. No se etiqueta como suficiente para notaría ni habilita carga.
En I2 cada requisito se relaciona con documentos y hallazgos, sin confundir archivo recibido
con requisito jurídicamente satisfecho.

Estados de documento aprobados: Pendiente, Recibido, En procesamiento, Procesado,
Requiere corrección, Validado. «Procesado» indica extracción; «Validado» exige criterio
y responsable verificables. Un documento incorrecto/incompleto/vencido se determina por
contenido y reglas, nunca solo por su nombre.

## Máquina de estados

Las etiquetas provienen del punto 10. «Información suficiente», «Decisión jurídica»
y «Observaciones» son puntos de decisión, no estados persistentes adicionales.

| ID técnico | Estado aprobado |
| --- | --- |
| DIAGNOSIS | Diagnóstico inicial |
| DOCUMENTS_PENDING | Documentación pendiente |
| DOCUMENT_PROCESSING | Procesamiento documental |
| LEGAL_VALIDATION | Validaciones jurídicas |
| DRAFT_GENERATION | Generación de borrador |
| LAWYER_REVIEW | Revisión del abogado |
| PERSONALIZED_ADVICE | Asesoría personalizada |
| APPROVED_PACKAGE | Paquete documental aprobado |
| NOTARIAL_FILING | Radicación notarial |
| DEED_SIGNING | Firma de escritura |
| REGISTRATION | Registro |
| COMPLETED | Trámite finalizado |

```mermaid
flowchart TD
  A[Diagnóstico inicial] --> B[Documentación pendiente]
  B --> C[Procesamiento documental]
  C --> D[Validaciones jurídicas]
  D --> E{¿Información suficiente?}
  E -- No --> B
  E -- Sí --> F[Generación de borrador]
  F --> G[Revisión del abogado]
  G --> H{Decisión jurídica}
  H -- Solicitar información --> B
  H -- Corregir documento --> F
  H -- Caso complejo --> I[Asesoría personalizada]
  H -- Aprobar --> J[Paquete documental aprobado]
  J --> K[Radicación notarial]
  K --> L{¿Observaciones?}
  L -- Sí --> F
  L -- No --> M[Firma de escritura]
  M --> N[Registro]
  N --> O[Trámite finalizado]
```

El retorno de asesoría a revisión se especifica técnicamente mediante resultado registrado;
no se supone que la asesoría termina con aprobación. Cancelación, abandono y excepciones
registrales requieren detalle posterior, sin simular cierre exitoso.

## Guardas y transiciones

El [catálogo del flujo](../../legal/workflows/property-sale/v1.json) guarda estados,
transiciones, preguntas y requisitos. Para formalizar un expediente:
autenticación/autorización y consentimiento antes de carga; evidencia suficiente antes de
preparar borrador; aprobación solo por revisor autorizado, sin críticos y sobre versión exacta;
radicación/firma/registro requieren evidencia externa.

La transición se valida en servidor y persiste junto con revisión y auditoría. Rechazar saltos,
repeticiones conflictivas y revisiones obsoletas. Reintentos con misma clave no duplican efectos.
Cambios materiales revierten la elegibilidad de la aprobación y abren nueva revisión.
Los hitos externos requieren fecha, soporte y actor que los registra.

## Aceptación por recorrido

- Ruta estándar termina con un paquete revisado y evidencia de formalización, no con descarga.
- Fuente insuficiente retorna a documentación pendiente con pregunta concreta.
- Corrección y observaciones preservan versiones; no editan el aprobado en sitio.
- Caso complejo escala con alcance/costo informados, sin contratación automática.
- Una parte en exterior activa revisión de representación; no decide autenticidad del poder.
- Ningún estado permite aprobación con crítico abierto o revisión obsoleta.

Los cortes por incremento están en el [roadmap](../plans/property-sale-roadmap.md).
La misión actual deja especificado el flujo completo; solo I1 se descompone como primera tarea.

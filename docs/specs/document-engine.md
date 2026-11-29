# Motor documental y paquete de formalización

Versión 1.0 · B05–B07, B11, B13 · Composición I4; paquete y seguimiento I6.

## Principio y entradas

Componer a partir de cláusulas jurídicas versionadas, previamente aprobadas por Laura.
No redactar toda la minuta libremente con IA. Entrada: snapshot del expediente, hechos
aplicables con evidencia, decisiones, plantilla/versión, cláusulas/versiones y reglas/versiones.
Salida: borrador DOCX y PDF con manifiesto de procedencia. Ningún formato es fuente primaria.

## Biblioteca inicial aprobada

| Familia | Comportamiento aprobado |
| --- | --- |
| Comparecientes | Dinámica según partes y representación |
| Objeto | Según inmueble y porcentaje transferido |
| Exclusión del parqueadero | Condicional |
| Cabida y linderos | Extraída de títulos antecedentes |
| Identificación catastral | Dinámica, con validaciones |
| Propiedad horizontal | Condicional |
| Tradición | Generada a partir de eventos registrales |
| Precio y forma de pago | Según condiciones comerciales; variantes total, parcial y pendiente |
| Declaración del precio real | Obligatoria según regla jurídica aplicable |
| Estado jurídico y saneamiento | Según situación del inmueble |
| Entrega material | Según fecha y condiciones acordadas |
| Impuestos y administración | Según responsabilidades pactadas |
| Gastos y tributos | Según distribución acordada |
| Afectación a vivienda familiar | Según situación de las partes |
| Origen de recursos | Según declaraciones requeridas |
| Aceptación | Estándar |
| Representación mediante poder | Condicional |

El catálogo [v1.json](../../legal/clauses/property-sale/v1.json) contiene 17 familias,
sin texto jurídico fabricado. Los IDs CLA-001–CLA-017 son identificadores técnicos derivados
del orden original. `text: null` significa texto pendiente de redacción/aprobación;
no se puede sustituir por una cadena vacía y generar una minuta aparentemente completa.
Las variantes de pago total/parcial/pendiente están catalogadas sin contenido habilitado.

## Contrato de composición

1. Fijar revisión del expediente y catálogo de plantillas/cláusulas.
2. Resolver aplicabilidad con condiciones declarativas aprobadas; desconocido no equivale a falso.
3. Exigir variables obligatorias con tipo, unidad, procedencia y valor confirmado.
4. Validar coherencia de identidad, objeto/unidades excluidas, precio, abonos, saldo y representación.
5. Generar borrador y manifiesto; validar ausencia de marcadores sin resolver y equivalencia
   de contenido entre DOCX y PDF.
6. Guardar ambas salidas privadas con hash y versión. Las regeneraciones crean nueva versión.
7. Permitir entrega aprobada solo cuando la decisión vigente corresponda a los hashes y
   revisión exactos y el alcance requiera/se haya realizado revisión.

Un borrador puede mostrar pendientes claramente para revisión, pero nunca presentarse como
documento final ni incluir valores inventados. No usar la plantilla técnica `example.v0.txt`
como plantilla legal. La salida del nivel 2 se identifica como sin revisión individual cuando
corresponda; no se promociona a paquete jurídico aprobado.

## Paquete I6

Contenido funcional: minuta, poder especial cuando aplique, comunicaciones por destinatario
y documentación pertinente para radicación. Formalización técnica del empaquetado:
manifest con caseRevision, IDs/hashes de documentos, versiones, aprobador y checklist.
Laura confirma anexos y contenido exigible por caso/notaría; ingeniería conserva el orden
y correspondencia. No adjuntar indiscriminadamente todos los documentos sensibles.

Generar borrador de correo de radicación y otras comunicaciones para cliente, abogado,
notaría, administración o entidad catastral. En la primera versión el abogado revisa y radica
manualmente. No enviar correos ni integrar notarías de forma automática.

Observaciones de notaría abren corrección/revisión y nueva versión. Firma y registro se
confirman con evidencia de actuaciones externas; la generación del paquete no los realiza.
El seguimiento hacia certificado de tradición actualizado pertenece a la evolución de I6
según su corte de entrega; no afirmar cierre registral sin soporte.

## Aceptación y pendientes

Escenarios: PH sí/no; accesorio incluido/excluido; pago total/parcial/pendiente;
representación; campos faltantes; cláusula no aprobada; aprobación obsoleta.
DOCX y PDF abren y conservan mismo contenido, sin campos obligatorios pendientes en finales.
I4 prueba con plantillas aprobadas y datos sintéticos; I5 habilita aprobación versionada;
I6 verifica paquete completo y coherencia del manifiesto.

JURÍDICO: redactar/firmar textos, variables y condiciones; facultades del poder; requisitos de
la notaría. DETALLE: biblioteca de exportación, maquetación y protocolo de conversión.
IMPLEMENTACIÓN: compositor en el módulo existente, exportadores, manifiesto y controles.

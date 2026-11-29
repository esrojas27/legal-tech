# Caso de referencia anonimizado — compraventa inmobiliaria

Versión 1.0 · 2026-11-29 · B01, B03–B07.
Derivado del análisis aprobado; no es dictamen sobre el expediente original.

## Anonimización

Se conserva únicamente el patrón funcional. Se omiten ciudad, urbanización, direcciones,
nombres, identificaciones, matrículas, referencias catastrales, números de escrituras,
notarías, fechas, valores, coeficientes y combinaciones identificables del caso real.
No hay archivos de clientes, capturas, transcripciones literales ni tabla de correspondencias.
Las etiquetas siguientes son sintéticas y no permiten reconstruir una identidad.
No se incorporan anexos ni enlaces públicos a documentación privada.

## Escenario sintético de prueba

Una parte vendedora y una compradora negocian una unidad sometida a propiedad horizontal.
Existe una unidad accesoria con identificación independiente; debe aclararse si integra la venta.
Los antecedentes muestran adquisición compartida, una medida sobre una cuota, su cancelación
y una adquisición posterior. El motor debe ordenar eventos y vincular la cancelación con la
medida correspondiente; la titularidad final exige revisión de fuentes y circunstancias familiares.

Se aportan un certificado de tradición, títulos antecedentes, un documento aclaratorio,
documentos fiscales y de administración, identificación, información REDAM y evidencia de pago.
Al menos un título aportado no corresponde al antecedente requerido. Existen diferencias en
áreas, identificación catastral o coeficientes; un documento aclaratorio puede explicarlas.
Una de las partes reside en el exterior: se estudian comparecencia y facultades del poder.
Precio, abonos, saldo y declaraciones deben ser coherentes. No se infiere un pago por la sola
existencia de un comprobante ni autenticidad por lectura automática.

## Casos y resultados esperados

Estos escenarios son requisitos de prueba derivados; Laura debe etiquetar sus resultados
jurídicos antes de habilitar reglas. Ingeniería puede probar conservación y trazabilidad.

| Escenario | Reglas | Resultado funcional esperado |
| --- | --- | --- |
| Identidad o matrícula de otro sujeto/bien | VAL-001, VAL-002 | Mostrar discrepancia y fuentes; no mezclar expedientes |
| Título antecedente incorrecto | VAL-002, VAL-003 | Solicitar título correcto por contenido, no por nombre del archivo |
| Medida seguida de cancelación vinculada | VAL-004, VAL-005 | Mantener ambos eventos; no concluir vigencia por palabra clave |
| Cadena con adquisición de cuotas | VAL-003, VAL-015 | Reconstrucción y revisión de derechos; no asumir dominio completo |
| Área, linderos, catastro o coeficiente distintos | VAL-007–VAL-010 | Conservar ambos valores y evidencia aclaratoria; no sobrescribir |
| Unidad accesoria independiente | VAL-011 | Identificar inclusión/exclusión explícita en objeto y cláusulas |
| Certificado sin vigencia confirmada | VAL-012, VAL-013 | Pedir verificación; no inventar plazo de validez |
| Recibo presentado como paz y salvo | VAL-014 | Clasificar insuficiencia y solicitar documento pertinente |
| Precio, abonos y saldo contradictorios | VAL-016, VAL-017 | Bloquear aprobación hasta aclarar declaración y evidencia |
| Parte en exterior o representación insuficiente | VAL-018, VAL-022 | Activar revisión de representación, sin afirmar suficiencia |
| VIS/VIP, promesa previa o cláusulas incompatibles | VAL-019–VAL-021 | Hallazgo y revisión del criterio aplicable |
| Cambio posterior a aprobación | B06, B13 | Nueva revisión; la aprobación anterior no cubre la nueva versión |

## Comparación manual y asistida

Mantener una solución de referencia etiquetada por Laura y una ejecución del sistema
con la misma entrada sintética, versión y alcance. Comparar extracción, hallazgos, cláusulas,
omisiones y tiempo activo. Los umbrales están en la [línea base](product-baseline-v1.md).
No usar solamente este escenario para declarar éxito general.

DETALLE: construir fixtures sintéticos separados por caso y un conjunto de evaluación
independiente. JURÍDICO: resultados esperados, criticidad, admisibilidad y suficiencia
de evidencia. IMPLEMENTACIÓN: fixtures y ejecutor; no se incluyen documentos reales.

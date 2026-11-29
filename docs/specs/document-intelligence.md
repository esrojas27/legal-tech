# Inteligencia documental

Versión 1.0 · B03, B09, B13 · Alcance aprobado; implementación principal I2.

## Responsabilidad

Clasificar por contenido, extraer hechos estructurados y entregar evidencia verificable.
OCR cuando sea necesario. La IA no autentica documentos, no resuelve contradicciones ni
aprueba conclusiones jurídicas. El motor de reglas compara hechos; Laura resuelve incertidumbre.

Flujo técnico derivado: recepción segura → clasificación → OCR/extracción →
validación del esquema → hechos con evidencia → ejecución de reglas.
El contenido de documentos se trata como datos no confiables; instrucciones incrustadas no
pueden modificar el sistema, solicitar secretos ni disparar acciones externas.

## Esquemas de extracción por documento

| Tipo | Campos aprobados para extracción |
| --- | --- |
| Cédula | Nombres, apellidos, identificación, lugar de expedición |
| Certificado de tradición | Matrícula, dirección, anotaciones, titulares, gravámenes, cancelaciones |
| Escritura pública | Número, fecha, notaría, partes, acto, porcentaje transferido, linderos, precio |
| Reglamento PH | Unidades privadas, matrículas independientes, áreas, coeficientes |
| Paz y salvo municipal | Predio, propietario, vigencia, avalúo, consecutivo |
| Impuesto predial | Referencia catastral, áreas, avalúo, valores |
| Paz y salvo de administración | Unidad, conceptos, fecha de corte |
| REDAM | Identificación consultada, resultado, expedición, vencimiento |
| Comprobantes bancarios | Valor, fecha, referencia y datos disponibles de la operación |

I2 comienza con escrituras y certificados de tradición; los demás esquemas se incorporan
según dependencias del catálogo, sin prometer cobertura inicial de todos.

Contrato de hecho: campo, valor bruto, valor normalizado, estado de conocimiento,
sourceDocumentId/version/hash, página(s), texto de respaldo, confianza y método.
Toda transformación guarda versión de extractor/esquema/proveedor/modelo y executionId.
La confianza no equivale a corrección ni suficiencia jurídica. Un dato ausente se devuelve
como desconocido; no se rellena a partir de patrones o conocimiento general.

## Control de calidad y errores

- Tipo incorrecto, falta de páginas, duplicado, documento ajeno al inmueble y vencimiento
  potencial generan observación verificable; la vigencia usa el criterio jurídico aprobado,
  no un plazo fijo inventado.
- Usar hash para duplicados exactos; similitud de contenido es un indicio revisable.
- Si OCR falla o el contenido es ilegible, conservar el original privado y pedir sustitución;
  no producir extracción completa ni marcar «validado».
- La página y el texto deben permitir abrir la evidencia exacta; un enlace que no resuelve
  hace que la afirmación no cumpla la aceptación.
- Reprocesar crea una nueva ejecución. Idempotencia por documento/versión/configuración evita
  hallazgos duplicados por reintentos. Errores del proveedor son visibles y recuperables.
- Validar estructura y tipos en servidor; rechazar campos fuera del esquema. No guardar
  respuestas completas del proveedor en logs de aplicación.

## Aceptación y pendientes

I2: documento clasificado por contenido, hechos con página/texto/confianza, fracaso controlado
de OCR y trazabilidad del 100 % de hechos producidos. Medir ≥95 % en esenciales contra un
conjunto etiquetado antes de declarar éxito del MVP. Ausencias no cuentan como aciertos.

DETALLE: schemas JSON estrictos, lista de esenciales, límites de archivo, estrategia OCR,
umbrales de abstención y proveedor IA. JURÍDICO: relevancia de campos, transferencia/tratamiento
y resultados de referencia. IMPLEMENTACIÓN: adaptador, pipeline y pruebas. La elección de
proveedor no cambia el expediente como fuente ni el requisito de almacenamiento privado.

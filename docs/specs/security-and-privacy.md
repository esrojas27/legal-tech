# Seguridad y privacidad

Versión 1.0 · B08, B13 · Condición transversal de todos los incrementos.
Requisitos de diseño; no certificación de cumplimiento normativo.

## Frontera de acceso

Diagnóstico inicial sin registro y sin documentos personales. En I1 conservar respuestas
mínimas en memoria, sin localStorage, cookies de respuestas ni backend de expedientes.
Antes de iniciar expediente documental: autenticar, informar alcance y registrar las
autorizaciones correspondientes. PostgreSQL conserva datos estructurados; almacenamiento
privado guarda originales y salidas. No publicar documentos en public/, Git ni URLs permanentes.

## Roles y acceso por expediente

| Actor | Acciones permitidas dentro de su alcance |
| --- | --- |
| Anónimo | Diagnóstico y checklist orientativo; ningún acceso a expedientes |
| Cliente autenticado | Crear/consultar su expediente, aportar y corregir lo solicitado; sin aprobación jurídica |
| Abogado asignado | Revisar fuentes, registrar decisiones y aprobar dentro de su facultad profesional |
| Administrador | Gestión operativa y asignación; acceso a contenido sensible solo si una política explícita lo justifica |

Autorización en cada lectura, descarga, carga, modificación y transición del servidor.
Denegar por defecto; comprobar pertenencia y rol sin confiar en un caseId del navegador.
No basta ocultar controles. La asignación de un profesional debe ser auditada.
Credenciales, sesiones y enlaces de descarga tienen revocación y vencimiento; evitar que
un enlace firmado sobreviva al período autorizado. DETALLE: duración exacta y proveedor.

## Controles antes de datos reales

| Control | Evidencia de aceptación | Responsable |
| --- | --- | --- |
| Autenticación/autorización | Cliente A y profesional no asignado no pueden acceder al expediente B, incluidos archivos y versiones | Ingeniería |
| Transporte y reposo | Configuración de cifrado de DB/storage y transporte; secretos fuera de Git | Ingeniería |
| Carga segura | Lista permitida de formatos, límites, inspección de contenido, cuarentena y rechazo de archivos peligrosos; no ejecutar macros | Ingeniería |
| Privacidad | Avisos, finalidad, datos mínimos, base/autorización aplicable y versión aceptada asociada al caso | Laura + ingeniería |
| Proveedor IA | Evaluación documentada de acceso, conservación, entrenamiento, ubicación y subencargados; autorización compatible | Laura + ingeniería |
| Retención/eliminación | Política por categoría, ejecución verificable sobre originales, derivados y copias; excepciones justificadas | Laura define; ingeniería implementa |
| Auditoría | Actor, fecha, operación, versión y motivo para cambios/decisiones; protección frente a edición ordinaria | Ingeniería |
| Recuperación | Restauración probada de DB y objetos con integridad y control de acceso | Ingeniería |
| Logs/analítica | Sin nombres, identificaciones, textos fuente, archivos ni respuestas sensibles; incidentes registrados sin volcar datos | Ingeniería |

La prohibición de borrar silenciosamente evidencia de negocio no impide cumplir una eliminación
de datos autorizada: la política determina qué puede conservarse y por cuánto tiempo. Evitar
historiales inmutables con datos personales ilimitados.

Ningún proveedor, plazo de retención, transferencia internacional ni fundamento jurídico se
declara aprobado por omisión. Laura valida fuentes vigentes y política antes de clientes reales.
No se fija un número arbitrario de días de conservación o de validez documental.

## Garantías jurídicas de diseño aprobadas

- Ningún dato inventado entra en una escritura.
- Lectura por IA no prueba autenticidad.
- Toda conclusión relevante conserva evidencia trazable.
- Hallazgos críticos bloquean aprobación.
- La aprobación corresponde a una versión concreta.
- Aprobación interna no equivale a autorización de la notaría.

## Entrega por incrementos

I1 no recolecta adjuntos ni identificaciones y prueba ausencia de persistencia de respuestas.
I2 incluye autenticación, autorización, persistencia, almacenamiento privado y las garantías
anteriores **antes** de habilitar carga real. I3–I6 amplían pruebas a reglas, generación,
revisión y paquete. I7 incorpora pagos sin almacenar datos de tarjeta en la plataforma.
No aplazar seguridad a I7.

Riesgos prioritarios: acceso a expedientes ajenos, URLs públicas, exposición al proveedor,
documentos maliciosos/instrucciones incrustadas, logs con PII, aprobación obsoleta y falsa
sensación de certeza jurídica. Su mitigación forma parte de aceptación, no de una fase opcional.

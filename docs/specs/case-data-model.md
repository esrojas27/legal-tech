# Modelo del expediente jurídico

Versión 1.0 · B09, B10, B13 · Decisión aprobada; modelo lógico derivado, sin migraciones todavía.

El expediente estructurado es la fuente principal; un DOCX o PDF es una salida versionada.
Persistencia aprobada: PostgreSQL. Los binarios se guardan en almacenamiento privado.

## Entidades fundamentales

Los nombres y responsabilidades provienen del punto 9. Campos y restricciones siguientes
son formalización técnica para implementar progresivamente.

| Entidad | Datos y relaciones mínimas |
| --- | --- |
| LegalCase | id, ownerUserId, assignedReviewerId, workflowId/version, state, revision, serviceLevel, createdAt/updatedAt; agrupa las demás entidades |
| Party | id, caseId, roles, tipo de persona, identidad y situación familiar pertinente; valores declarados separados de verificados |
| Property | id, caseId, tipo de unidad, identificación y parentPropertyId opcional; inclusión en negocio y cuota transferida explícitas |
| SourceDocument | id, caseId, version, tipo declarado/clasificado, storageKey privada, hash, MIME/tamaño, estado, fechas extraídas y supersedesId |
| ExtractedFact | id, caseId, sourceDocumentId/version, campo, valor bruto/normalizado, página, texto de respaldo, confianza, ejecución y estado de revisión |
| RegistryEvent | id, caseId, propertyId, tipo, fechas de acto/registro separadas, anotación, partes/cuotas, cancelsEventId y factIds de respaldo |
| ValidationRule | ruleId, version, definición, aprobación y hash del catálogo; versión inmutable usada por la ejecución |
| Finding | id, caseId, ruleId/version, caseRevision, tipo, severidad, estado, factIds, suggestedAction y requiresLegalApproval |
| ReviewDecision | id, caseId, reviewerId, caseRevision, documentVersionIds, decisión, motivación, evidenceIds y timestamp |
| GeneratedDocument | id, caseId, version, caseRevision, templateVersion, clauseVersions, ruleSetVersion, hash, formato, estado y storageKey |
| AuditEvent | id, caseId opcional, actorId/rol, acción, recurso/versión, timestamp, correlationId y referencia al cambio |

Una persona que interviene en el negocio no equivale necesariamente a un usuario con acceso.
Los vínculos de usuario, asignación y autorización se controlan por expediente, no por nombre.

## Invariantes

- Todas las referencias de hechos, eventos, hallazgos y documentos deben pertenecer al mismo
  expediente. Aplicar restricciones de integridad y autorización en servidor.
- Una versión de documento fuente y su hash son inmutables. Un reemplazo crea una nueva versión.
- Una corrección crea un registro de corrección/decisión; conserva valor original, evidencia,
  autor y motivo. No cambiar silenciosamente el certificado.
- Precisión monetaria y cuotas con decimales exactos; unidades de área explícitas. No usar
  coma flotante para conciliar dinero. Moneda y porcentaje no pueden inferirse.
- Desconocido, no aportado, no aplicable y contradictorio son estados distintos de un campo.
- Fechas del acto, registro, expedición, vencimiento y revisión son campos distintos.
  Almacenar instantes en UTC y mostrar calendario al usuario en America/Bogota.
- La aprobación referencia revisión exacta del expediente y hashes/versiones de salida.
  Toda modificación material incrementa revision e invalida su vigencia para nueva entrega.
- Transición, nueva revisión y evento de auditoría se confirman atómicamente. Una revisión
  concurrente obsoleta debe rechazarse, sin sobrescribir la más reciente.
- Fijar versiones de workflow, reglas, extracción, plantillas y cláusulas para reproducir una
  ejecución. Cambiar catálogo no reescribe resultados históricos.

## Hallazgos con evidencia contradictoria

Ejemplo sintético: VAL-010 encuentra valores 0.25 y 0.30 en dos fuentes ficticias.
El hallazgo conserva ambos factIds y propone revisar el documento aclaratorio.
La decisión puede seleccionar el valor aplicable y explicar por qué, manteniendo ambas fuentes.
Una severidad MEDIUM en un ejemplo no constituye aprobación de esa severidad para todos los casos.

DETALLE antes de I2: DDL, índices, proveedor de autenticación, relaciones de consentimiento,
trabajos de procesamiento y política de conservación. Son entidades auxiliares del monolito;
no sustituyen las 11 fundamentales ni requieren microservicios. JURÍDICO: minimización de
campos personales y conservación. IMPLEMENTACIÓN: migraciones progresivas y pruebas de integridad.

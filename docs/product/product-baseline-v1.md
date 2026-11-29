# LegalTech — Línea base de producto v1.0

Fecha de aprobación: **29 de noviembre de 2026**, America/Bogota.
Responsables: fundador de ingeniería y producto; **Laura**, fundadora jurídica.
Estado: **decisiones de producto aprobadas; implementación incremental pendiente**.
La aprobación de esta línea base no es aprobación jurídica de reglas, cláusulas ni expedientes.

## Fuente de verdad y procedencia

La fuente primaria es la respuesta de 18 puntos en «Certificado REDAM Vendedor», mensaje
`c28b83de-a19c-4aff-9767-5d0d65308b24`, seguida de la aprobación conjunta
`37fe54eb-6bcc-488a-bb7d-4cdf73d61975` y la instrucción actual de formalización.
Los puntos 1–8 y el inicio del 9 fueron consultados mediante el historial; los puntos 9–18
fueron aportados íntegramente por el fundador en esta sesión. No se almacena la transcripción
original porque contiene datos del caso real. Las referencias técnicas a mensajes no son
autorización para publicar conversaciones ni documentos privados.

Precedencia: instrucciones posteriores explícitas de los fundadores → esta línea base →
especificaciones y catálogos v1 → documentos históricos. Una especificación técnica desarrolla
una decisión; no puede cambiarla silenciosamente. Cualquier cambio de alcance requiere registrar
motivo, evidencia, impacto, versión y decisión de los fundadores. Una limitación técnica se
documenta como tal, nunca como una reapertura implícita de la ideación.

## Clases de estado

| Marca | Significado |
| --- | --- |
| APROBADO | Decisión funcional, técnica o estratégica ya tomada |
| DETALLE | Especificación operativa necesaria para ejecutar la decisión; no reabre su alcance |
| JURÍDICO | Criterio, fundamento, severidad, plazo o texto que requiere validación profesional |
| IMPLEMENTACIÓN | Trabajo técnico todavía no construido |
| VERIFICADO | Resultado observado con evidencia; no confundir con una meta |

En los JSON se separan `functionalStatus`, `legalApproval.status` y
`execution.enabled`. Ninguno de los catálogos entregados está habilitado para producción.
Los contratos técnicos desarrollados en estas especificaciones se identifican como
formalización técnica derivada; no se atribuyen literalmente a la respuesta original.

## Matriz de los 18 puntos aprobados

| ID | Punto original y decisión preservada | Documento rector / entrega |
| --- | --- | --- |
| B01 | Caso real como referencia de automatización reutilizable, completamente anonimizado | [Caso](property-sale-case-study.md) |
| B02 | Gestión inteligente de trámites y embudo de atención; expediente estructurado para el abogado | [Flujo](../specs/property-sale-workflow.md) |
| B03 | Diagnóstico dinámico, expediente, inteligencia documental y catálogo inicial de 22 validaciones | [Flujo](../specs/property-sale-workflow.md), [inteligencia](../specs/document-intelligence.md), [reglas](../specs/legal-validation-engine.md) |
| B04 | Detección, evidencia y ruta de resolución de inconsistencias | [Reglas](../specs/legal-validation-engine.md) |
| B05 | Biblioteca de cláusulas versionadas y composición DOCX/PDF | [Motor documental](../specs/document-engine.md) |
| B06 | Panel humano, correcciones y aprobación de versión concreta | [Revisión](../specs/human-in-the-loop.md) |
| B07 | Paquete de formalización, comunicaciones por destinatario y radicación manual inicial | [Motor documental](../specs/document-engine.md), [flujo](../specs/property-sale-workflow.md) |
| B08 | Monolito modular Next.js/TypeScript/Tailwind; PostgreSQL, archivos privados y proveedor IA desacoplado | [Arquitectura](../architecture/system-architecture.md) |
| B09 | Expediente estructurado como fuente principal; 11 entidades fundamentales | [Datos](../specs/case-data-model.md) |
| B10 | Máquina de estados persistida con transiciones controladas; sin Temporal ni Camunda inicialmente | [Flujo](../specs/property-sale-workflow.md) |
| B11 | Cuatro niveles comerciales; nivel 3 como producto principal de este caso | Modelo comercial en esta página |
| B12 | Hipótesis operativa de 6 h a 1,5 h; ahorro objetivo del 75 %, por validar | Métricas en esta página |
| B13 | Diagnóstico anónimo; expediente autenticado; privacidad, auditoría y garantías jurídicas | [Seguridad](../specs/security-and-privacy.md) |
| B14 | Siete incrementos verticales, con seguridad antes de documentos reales | [Roadmap](../plans/property-sale-roadmap.md) |
| B15 | Ingeniería implementa; Laura define y aprueba contenido jurídico; aceptación conjunta | Responsabilidades y [backlog](../plans/implementation-backlog.md) |
| B16 | Conocimiento, especificaciones y configuraciones versionados dentro del repositorio | Índice documental y catálogos enlazados |
| B17 | Ocho metas objetivas de aceptación; diversidad de escenarios | Métricas y [roadmap](../plans/property-sale-roadmap.md) |
| B18 | Activo central: conocimiento jurídico reutilizable para otros trámites | Alcance y extensibilidad |

La lista de la misión contiene 21 viñetas porque desglosa decisiones de estos 18 puntos;
no representa 21 puntos originales ni elimina ninguno de los 18.

## Producto y alcance

APROBADO: plataforma de gestión inteligente de trámites jurídicos en Colombia.
Primer flujo integral: compraventa inmobiliaria. El expediente reúne hechos, fuentes,
inconsistencias, preguntas y propuestas antes de la revisión. El producto acompaña el trámite;
la descarga de un documento no significa su finalización.

Se conservan catálogo, formularios, motor documental y niveles de acceso ya previstos.
El diagnóstico inicial continúa anónimo. Al iniciar expediente documental se requiere
autenticación, persistencia y autorizaciones. El antiguo piloto de compraventa de bien mueble,
la ausencia global de base de datos y el acceso anónimo global quedan superados.

Otros trámites son extensiones futuras sobre preguntas, documentos, reglas, cláusulas y estados:
arrendamiento, poderes, sociedades, peticiones y tutelas, acuerdos de pago, insolvencia y
contratos comerciales. Su mención no autoriza implementarlos ahora.

## Cuatro niveles de servicio

| Nivel | Servicio aprobado | Intervención y límite |
| --- | --- | --- |
| 1 | Información y diagnóstico gratuito | Requisitos, preguntas y orientación inicial; captación y clasificación |
| 2 | Automatización documental | Minuta con información suministrada y plantillas aprobadas; intervención humana mínima o inexistente por expediente; informar límites |
| 3 | Revisión jurídica documental | Producto principal: análisis del expediente y revisión profesional dentro de alcance definido; no garantiza aprobación notarial ni resuelve todos los problemas |
| 4 | Asesoría jurídica personalizada | Estudio especializado, negociación, conflictos, correcciones o representación; mayor intervención y cotización independiente |

El sistema puede recomendar escalamiento; debe explicar alcance y costo antes de contratar
un servicio adicional. No hay cobro ni contratación automáticos por cambiar una clasificación.
Precios concretos, SLA y detalle de derechos de acceso son DETALLE del incremento 7.
Los precios y niveles 5/6 del one-pager histórico no son tarifas ni niveles vigentes.

La aprobación profesional del catálogo de plantillas del nivel 2 se distingue de la revisión
de un expediente del nivel 3. La salida de nivel 2 no lleva la etiqueta «revisado por abogado»,
no obtiene automáticamente estado de paquete aprobado y no elude bloqueos críticos.

## Métricas y aceptación

Son metas aprobadas, **no resultados demostrados**. Ingeniería instrumenta; Laura valida
el conjunto de referencia y los resultados jurídicos; ambos aceptan el incremento.

| Indicador | Meta inicial | Medición verificable |
| --- | --- | --- |
| Exactitud de campos esenciales | ≥ 95 % | Valores correctos / campos esenciales esperados del conjunto etiquetado; ausentes y abstenciones cuentan como no correctos; lista y normalización fijadas antes de evaluar |
| Inconsistencias críticas detectadas | 100 % del caso de prueba | Críticos detectados / críticos etiquetados por Laura; informar falsos positivos aparte |
| Afirmaciones jurídicas sin evidencia | 0 | Revisar conclusiones y sus referencias resolubles; una declaración del cliente se etiqueta como tal |
| Documentos finales completos | 100 % | Documentos entregables sin obligatorios pendientes / documentos finales generados |
| Intervención humana en caso estándar | ≤ 45 min | Minutos de trabajo humano activo por expediente estándar; incluye correcciones y revisión |
| Reducción operativa total | ≥ 60 % | (Tiempo manual comparable − tiempo asistido) / tiempo manual; mismo alcance de actividades |
| Expedientes con trazabilidad de fuentes | 100 % | Expedientes con todos los hechos/conclusiones rastreables / expedientes evaluados |
| Aprobaciones sin revisión cuando corresponde | 0 | Paquetes que requieren revisión sin decisión profesional vigente sobre su versión exacta |

Si el denominador es cero, reportar «sin muestra», nunca 100 %. Registrar tamaño de muestra,
versión de reglas, origen del conjunto, complejidad y casos excluidos; separar desarrollo
y evaluación para evitar medir solamente el caso conocido. Agregar copropietarios,
hipotecas, poderes, sucesiones, inconsistencias y documentación incompleta. No presuponer
que esos casos son admisibles al servicio estándar: Laura determina derivación.

Hipótesis B12 (minutos, manual → asistido): diagnóstico 30→5; organización 40→10;
lectura/extracción 90→15; cruce 60→15; revisión 60→30; redacción 60→10;
radicación 20→5. Total 360→90: 75 % de ahorro. A 20 casos/mes: 120→30 h,
90 h liberadas teóricas. Excluye espera de entidades y trámites correctivos.
El 75 % es una hipótesis de diseño más ambiciosa que el umbral de aceptación del 60 %.

## Responsabilidades entre fundadores

| Componente | Ingeniería / producto | Laura / jurídica |
| --- | --- | --- |
| Formulario y requisitos | Motor y condiciones, UX y accesibilidad | Preguntas, obligatoriedad y ramas jurídicas |
| Extracción | Modelos JSON, OCR, trazabilidad y pruebas | Información relevante y conjunto de referencia |
| Validaciones y riesgo | Ejecutor determinista y clasificación | Criterios, fuentes, severidades y excepciones |
| Cláusulas y documentos | Compositor, versiones y exportación | Redacción y aprobación de variantes |
| Revisión | Panel, control de acceso y auditoría | Criterios de aprobación y decisiones |
| Pruebas | Automatización y medición | Resultados esperados y aceptación jurídica |
| Seguridad | Controles y verificación técnica | Tratamiento, consentimiento y responsabilidades |
| Modelo comercial | Capacidad, costos e instrumentación | Alcance profesional y límites |

Ambos aceptan entregas y cambios de línea base. No se delega una decisión jurídica a ingeniería,
a una puntuación de confianza ni al proveedor de IA.

## Estado y siguiente tarea

El commit base `e0f950b` contiene TASK-001: página «En preparación», configuración y módulos
reservados. No hay motor funcional, base de datos, autenticación ni generación documental.
La misión actual formaliza documentación y catálogos; no habilita funciones de incrementos futuros.
Primera tarea: [LT-I1-001 — diagnóstico y checklist dinámicos](../specs/task-i1-001.md).

Históricos preservados: `legaltech_onepager.md`, `MVP_INCREMENTOS.md`, TASK-001 y su reporte.
Consultar [reconciliación e inspección](../plans/baseline-v1-report.md) para rutas,
inconsistencias y verificaciones de esta formalización.

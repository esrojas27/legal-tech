# Incremento 01 — ejecución

Fecha: 2026-11-29 · Estado: especificado; implementación pendiente.
Deriva de B02, B03, B08, B13–B16 y de [I1 del roadmap](property-sale-roadmap.md).
Conserva LT-ENV-001 y LT-I1-001–004; los sufijos son subtareas, no nuevos incrementos.
La [línea base](../product/product-baseline-v1.md) conserva precedencia.

## Entrega funcional

Una persona abre el diagnóstico de compraventa sin registro, responde las 11 preguntas
según sus condiciones, corrige respuestas y obtiene un checklist orientativo con motivos,
pendientes y avisos de revisión. Todo permanece en memoria de la página.
La demo técnica usa escenarios sintéticos; publicar el contenido exige aprobación de Laura.

I1 termina aquí. Expedientes, PostgreSQL, autenticación, adjuntos, OCR, reglas VAL,
cláusulas, documentos descargables, revisión de expedientes, pagos y comunicaciones
pertenecen a I2–I7. No añadir infraestructura ni elegir proveedores para construir I1.

## Estado observado

GitHub main y HEAD local coinciden en ad35583b42e5650ca9d3b02c5a0bd4c45d24659b.
Existen página inicial, prueba de presentación y módulos reservados. No existe motor.
Lint, typecheck y build pasan; Vitest no inicia por binding Rolldown ausente.
Ver [inspección actual](increment-01-inspection.md); no confundirla con pruebas de I1.

## Instrucción común para cada tarea Codex

Copiar este bloque y el encargo de la subtarea elegida. Cada subtarea es una entrega
revisable; no ejecutar automáticamente las dependientes antes de revisar sus resultados.

> Trabaja en D:/Documentos/Esteban/LegalTech. Comprueba rama, HEAD, remoto y cambios
> locales; conserva trabajo ajeno. Lee AGENTS.md, product-baseline-v1.md, el roadmap,
> el backlog, este plan y la SPEC padre cuando exista. Usa exclusivamente el alcance
> de la subtarea indicada. Lee las guías locales de Next.js pertinentes antes de código
> de aplicación. No reconstruyas desde el bootstrap ni uses la copia preparatoria.
> Implementa y prueba la tarea; no te limites a proponerla. No inventes decisiones jurídicas
> ni habilites catálogos pendientes. Entrega diff, pruebas y evidencia por criterio,
> limitaciones y pasos de demostración. Actualiza estado y trazabilidad en el backlog
> y README sin declarar completado el padre hasta cerrar todas sus subtareas.
> Ejecuta lint, test, typecheck y build; registra comandos, resultados y versión.
> No marques terminado si fallan comprobaciones requeridas. No avances de incremento
> ni publiques funcionalidad hasta la aceptación correspondiente.

Rutas abreviadas de lectura en el bloque: docs/product/product-baseline-v1.md,
docs/plans/property-sale-roadmap.md y docs/plans/implementation-backlog.md.

## Definition of Done común

**DoD-E (ingeniería):** criterios de la fila demostrados; pruebas de comportamiento pertinentes
y cuatro comprobaciones satisfactorias; diff revisado por el fundador de ingeniería;
sin ampliación a I2–I7, datos reales ni aprobaciones ficticias; documentación y estado
actualizados; referencia a commit y reporte en docs/plans/reports/<ID>.md.
Las rutas de entrega siguientes son objetivos a crear, no archivos ya implementados.
Una tarea local de entorno puede cerrar con reporte sin cambios de dependencias.

**DoD-J (Laura):** campos y escenarios de su entrega resueltos o declarados pendientes;
fuentes verificadas por Laura para afirmaciones jurídicas; decisión explícita de Laura
sobre archivos/versiones/hashes exactos, con fecha y alcance, registrada sin datos de clientes.
Codex puede transcribir y calcular hashes, pero no aprobar por Laura.
Un pendiente que afecte una salida pública bloquea esa salida.

**DoD-A (conjunta):** DoD-E y DoD-J aplicables, demostración del recorrido,
cero defectos críticos abiertos, evidencia por criterio y decisión conjunta registrada.
Estados: listo → en curso → en revisión → terminado; bloqueado identifica causa y dueño.
“Especificado”, “pruebas técnicas pasan” y “aprobado jurídicamente” son estados distintos.

## Tareas técnicas para Codex

### LT-ENV-001 — Recuperar la ejecución de pruebas

Responsable: ingeniería. Dependencias: ninguna. Estado: listo; incidencia reproducida.
Entregable: instalación local reproducible y reporte de causa/solución.

Encargo: “Reproduce el fallo de Vitest; inspecciona plataforma/arquitectura de Node,
dependencias opcionales y lockfile. Repara la instalación con el cambio mínimo, intentando
primero reinstalación desde el lockfile. No borres ni regeneres package-lock.json como
primera solución, no actualices el stack ni omitas pruebas. Si hay un cambio de dependencia
necesario, explica causa y reproducibilidad. Ejecuta las cuatro comprobaciones”.

Aceptación: npm test ejecuta la prueba existente, no solo arranca; lint/typecheck/build pasan;
la solución funciona en el repositorio vigente y queda documentada.
DoD: DoD-E, con evidencia antes/después. No cierra por el build ya satisfactorio.

### LT-I1-001-A — Contratos y validación de configuración

Responsable: ingeniería. Depende: LT-ENV-001 para validación y cierre.
Entregable: tipos/esquema e interfaz pública en src/modules/form-engine; fixtures
sintéticos en sus pruebas; [SPEC padre](../specs/task-i1-001.md), AC01/AC10.

Encargo: “Define contratos para flujo, preguntas, condiciones, respuestas, requisitos,
avisos y resultado. Valida unknown de entrada sin coerciones silenciosas. Soporta enum y
date_or_unknown, equals/in/all/any; rechaza IDs duplicados, operadores/tipos/opciones
incompatibles, referencias inexistentes y ciclos. Documenta interfaz y tabla trivalente
para que motor y UI puedan trabajar con el mismo contrato. Conserva los 11 IDs del catálogo”.

Aceptación: configuraciones inválidas fallan con ruta/ID útil; fecha calendario válida o
unknown se distingue de ausencia y fecha inválida; entrada/salida versionadas; no imports
React/HTTP. Los null de detalle jurídico no se convierten en false ni en aprobación.
DoD: DoD-E y revisión del contrato antes de iniciar tareas consumidoras.

### LT-I1-001-B — Evaluación y normalización de respuestas

Responsable: ingeniería. Depende: 001-A revisada.
Entregable: funciones puras de evaluación, visibilidad, limpieza y errores.

Encargo: “Implementa el contrato sin casos especiales por ID. Una comparación con dato
ausente/desconocido produce indeterminado; all es falso si algún operando es falso,
verdadero si todos son verdaderos e indeterminado en el resto; any es verdadero si alguno
es verdadero, falso si todos son falsos e indeterminado en el resto. Visibilidad
condicionada solo con resultado verdadero; conserva el pendiente en la evaluación.
Elimina respuestas ocultas hasta estabilizar las dependencias acíclicas. Valida después
las respuestas visibles y los requeridos explícitos del fixture”.

Aceptación: pago paid/partial muestra paymentMethod; pending/unknown lo oculta y limpia;
cascadas y volver a una rama no recuperan valores eliminados; enum inválido genera error;
unknown nunca se interpreta como no; misma entrada/versión produce igual salida sin mutar
la entrada. Cubre AC03/AC05/AC06/AC09/AC11.
DoD: DoD-E, incluyendo tabla de verdad y transiciones con resultados esperados independientes.

### LT-I1-001-C — Checklist y avisos con trazabilidad

Responsable: ingeniería. Depende: 001-A y 001-B revisadas.
Entregable: generador de checklist/avisos en form-engine y adaptación del catálogo en catalog.

Encargo: “Genera aplica/no aplica/por confirmar, requirementId, motivo, condiciones y
respuestas activadoras y versión de fuente. Implementa reviewSignals para titularidad,
situación familiar y pago desconocido; no los omitas porque no sean requisitos documentales.
Distingue una condición base sin filtro de un criterio jurídico pendiente.
No atribuyas valor jurídico favorable a null. Usa configuración de ensayo explícita,
separada del catálogo de producción pendiente; documenta su origen y diferencias”.

Aceptación: REQ-001–011 trazados; PH activa REQ-006/007, accesorios 008, promesa 009,
pagos 010 y exterior 011; unknown deja por confirmar; motivos independientes cuando
coinciden ramas; avisos de cuotas/familia/pago presentes; no declara poder obligatorio,
expediente completo ni suficiencia notarial. Cubre AC02–AC08 y AC11.
DoD: DoD-E; al cerrar A–C verificar también AC01–AC12 del padre con matriz de evidencia.

### LT-I1-003-A — Formulario accesible basado en configuración

Responsable: ingeniería. Depende: contrato 001-A revisado; integración final requiere 001-B.
Puede iniciar con fixture del contrato mientras se implementa el motor.
Entregable: componentes en src/components/forms y pruebas de interacción pertinentes.

Encargo: “Renderiza preguntas por tipo desde configuración, con etiquetas/opciones en español,
ayuda, requerido explícito y error asociado al campo. Soporta teclado, foco visible,
selección unknown y fecha. Permite corregir y reiniciar respuestas; integra las salidas
del motor para visibilidad y limpieza. Mantén respuestas solo en memoria de React.
No dupliques condiciones jurídicas dentro de componentes”.

Aceptación: recorrido con teclado; etiquetas y errores accesibles; unknown explícito
donde esté configurado; fecha inválida localiza error; cambios no dejan campos huérfanos;
reiniciar borra todas las respuestas; diseño usable en móvil y escritorio.
DoD: DoD-E con evidencia visual y de interacción. El contenido sigue como ensayo interno.

### LT-I1-003-B — Resultado y recorrido integrado

Responsable: ingeniería. Depende: 001-C y 003-A revisadas.
Entregable: resultado accesible y composición en src/app/diagnostico/page.tsx.

Encargo: “Conecta formulario, motor y checklist. Muestra motivos, por confirmar y avisos;
permite volver a editar. Incorpora acceso desde la portada preservando su estructura
compatible y corrige su prueba para el alcance real de I1. Hasta aprobación jurídica,
el diagnóstico de ensayo solo funciona en desarrollo/pruebas: en build de producción
mantén la portada en preparación y no sirvas el formulario ni sus resultados.
Prueba el bloqueo por acceso directo, no solo la ausencia de enlace”.

Aceptación: recorrido completo con escenarios sintéticos; no captura nombres, cédulas,
direcciones, matrículas, importes ni adjuntos; no almacena respuestas en URL, cookies,
localStorage, sessionStorage, servidor, logs ni analítica; recargar inicia vacío;
ningún CTA promete carga o descarga disponible. Criterios del roadmap I1 demostrados.
DoD: DoD-E y bloqueo de contenido pendiente en producción verificado.

### LT-I1-003-C — Integrar contenido aprobado y preparar publicación

Responsable: ingeniería. Depende: 003-B y LT-I1-002-C aprobada por Laura.
Entregable: configuración de diagnóstico limitada a I1 y manifest de aprobación.

Encargo: “Traduce fielmente la matriz de Laura a configuración y coteja cada campo,
condición y texto con sus resultados esperados. Presenta a Laura los bytes finales
para ratificación antes de habilitarlos. Registra archivo, versión y SHA-256 en un
manifiesto separado para evitar hash autorreferencial. La habilitación requiere
aprobación verificable del contenido exacto y revisión técnica; un cambio de contenido
o hash invalida la habilitación. No actives execution del workflow integral ni catálogos
VAL/CLA. Prepara el candidato de publicación; no lo despliegues antes de 004-B”.

Aceptación: rechazo de aprobación ausente, pendiente o con hash distinto; contenido final
coincide con 002; pruebas de regresión pasan; las ramas no aprobadas no se publican.
Si una de las ramas requeridas por I1 sigue pendiente, no declarar I1 completo.
DoD: DoD-E + ratificación jurídica del artefacto final. La habilitación es de diagnóstico I1.

## Actividades jurídicas de Laura — LT-I1-002

Usar la [ficha de trabajo](../legal/i1-content-review.md). Ingeniería prepara formatos,
transcribe decisiones y ejecuta fixtures; Laura decide y aprueba el contenido.

### LT-I1-002-A — Preguntas, opciones y obligatoriedad

Depende: catálogo actual; puede comenzar inmediatamente junto con LT-ENV-001.
Entrega: tabla completa de los 11 IDs con redacción final, opciones españolas y claves,
ayuda, obligatoriedad de respuesta, unknown y condición de visibilidad.
Revisar expresamente la perspectiva comprador/vendedor de soleOwner/familySituation,
conjunto residencial frente a PH, pago y fecha. Mantener alcance; registrar cualquier
cambio que realmente requiera decisión de fundadores.

Aceptación: 11/11 preguntas trazadas; ninguna obligatoriedad decidida por omisión;
comprador y vendedor pueden responder sin atribuir hechos a la persona equivocada;
no se solicitan datos identificables. DoD: DoD-J para la matriz de preguntas.

### LT-I1-002-B — Requisitos orientativos y avisos

Depende: catálogo actual; puede avanzar en paralelo con 002-A y el motor.
Entrega: matriz REQ-001–011 y tres reviewSignals con condición, mensaje, motivo,
tratamiento de no/unknown/ausencia, alcance de orientación y fundamento cuando corresponda.

Aceptación: PH, accesorios, titulares/cuotas, familia actual/histórica, exterior,
pago y promesa cubiertos; distingue revisar de exigir; sin vigencias o suficiencia
inferidas. Identificación aparece como preparación futura, sin solicitarla en I1.
DoD: DoD-J; pendientes de publicación tienen dueño y efecto explícito.

### LT-I1-002-C — Resultados esperados y aprobación de contenido

Depende: 002-A y 002-B; cierre coordinado con 003-C.
Entrega: casos sintéticos con salidas esperadas, textos de alcance/siguientes pasos y
decisión por versión. Laura fija expectativas antes de consultar la salida del motor.

Aceptación: comprador/vendedor, PH sí/no/desconocido, accesorios, cotitulares, familia,
exterior, promesa, pago total/parcial/pendiente/desconocido y cambio de respuesta cubiertos;
incluye combinaciones. Checklist no promete concepto definitivo ni aceptación notarial.
DoD: DoD-J. Ratificar los archivos finales de 003-C; aprobar una matriz preliminar no
aprueba automáticamente su traducción posterior a JSON.

## Aceptación — LT-I1-004

### LT-I1-004-A — Verificación técnica del recorrido

Responsable: ingeniería. Depende: 001 y 003-B; repetir los escenarios afectados al integrar 003-C.
Encargo: “Ejecuta pruebas automatizadas y recorrido en navegador, incluyendo teclado,
móvil, errores, cambios y reinicio. Inspecciona red y almacenamiento para comprobar que
no salen ni persisten respuestas. Verifica el bloqueo de configuración pendiente.
Entrega una tabla criterio → escenario → resultado → evidencia → defecto/estado”.

Aceptación: todos los criterios del roadmap I1 y AC01–AC12 trazados; cuatro comandos pasan;
resultados técnicos y jurídicos se distinguen; no hay defectos críticos abiertos.
DoD: DoD-E. Puede preparar y ejecutar demo sintética antes de la aprobación jurídica;
el cierre final referencia el candidato con contenido aprobado.

### LT-I1-004-B — Aceptación conjunta del incremento

Responsables: ingeniería y Laura. Depende: 002-C, 003-C y 004-A sobre el mismo candidato.
Encargo Codex: “Prepara acta con commit, versiones/hashes, resultados por criterio,
defectos, límites y campos de decisión de ambos fundadores. No rellenes sus aprobaciones”.
Actividad Laura: revisar resultados contra expectativas y alcance; registrar decisión jurídica.
Actividad fundador de ingeniería: revisar diff, demostración y evidencia; registrar decisión técnica.

Aceptación: ambas decisiones explícitas sobre candidato exacto, sin pendientes bloqueantes;
I1 usable y checklist orientativo correcto dentro de lo revisado.
DoD: DoD-A. Solo entonces marcar I1 aceptado y autorizar publicación/avance a I2.
Las ocho metas globales del MVP no se declaran alcanzadas por completar I1.

## Orden y paralelismo

| Momento | Ingeniería | Laura | Puerta de revisión |
| --- | --- | --- | --- |
| Ahora | LT-ENV-001 y luego 001-A | 002-A y 002-B | Pruebas locales recuperadas y contrato revisado |
| Contrato estable | 001-B; 003-A puede avanzar con fixture | Completar matrices y preparar 002-C | Revisar cada entrega antes de integrar |
| Motor listo | 001-C; integrar 003-A y construir 003-B | Fijar salidas esperadas y textos | Demo sintética; 004-A preliminar |
| Contenido listo | 003-C y verificación final 004-A | Ratificar contenido final/hash | Sin pendientes de publicación |
| Cierre | 004-B conjunto | 004-B conjunto | Aceptar I1; registrar siguiente incremento |

001-B y 003-A son técnicamente paralelizables tras acordar el contrato; sus carpetas de
trabajo son distintas. 001-C usa 001-B y 003-B usa ambas capas: no dividirlos ignorando
esas dependencias. Si trabajan varias sesiones Codex, usar ramas/worktrees separados,
un integrador y revalidación del contrato; no editar el mismo archivo simultáneamente.
Esta tabla identifica oportunidades; no significa que se hayan lanzado agentes o tareas.

## Primer encargo listo para ejecutar

Usar el bloque común y LT-ENV-001. Resultado esperado inmediato: la prueba existente pasa
y queda el entorno listo para 001-A. Laura puede comenzar 002-A/002-B desde la ficha.
Cada retorno a este chat debe incluir ID, commit/diff, criterios, pruebas, defectos y
próxima dependencia; el backlog versionado conserva el estado entre sesiones.

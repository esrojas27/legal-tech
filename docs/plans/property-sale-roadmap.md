# Roadmap de compraventa inmobiliaria

Versión 1.0 · B14–B17 · Siete incrementos aprobados, en el orden original.
La misión documental actual precede a I1; no se renumera como un octavo incremento.

## Puertas comunes

Cada entrega tiene responsable técnico (ingeniería), responsable jurídico (Laura) y
aceptación conjunta. Registrar versión, pruebas, escenarios, resultados y límites.
No presentar métricas objetivo como alcanzadas. Usar datos sintéticos hasta completar
la puerta de [seguridad](../specs/security-and-privacy.md). La aprobación de producto
ya existe; las aprobaciones de contenido jurídico siguen siendo necesarias.

| Incremento aprobado | Entregable y dependencias | Criterios verificables de aceptación |
| --- | --- | --- |
| I1 — Digitalización del proceso | Formulario de compraventa, preguntas condicionales y checklist. Depende de la línea base y del detalle de preguntas/requisitos | Las 11 preguntas base están trazadas; ramas PH, accesorios, titularidad, familia, exterior, pago y promesa funcionan; «no sé» produce pendiente; cambio de respuesta recalcula y limpia ocultos; no registro ni adjuntos ni persistencia de respuestas; checklist explica origen y no promete suficiencia jurídica |
| I2 — Inteligencia documental | Carga, clasificación y extracción estructurada de escrituras y certificados. Depende I1, expediente PostgreSQL y puerta de seguridad | Acceso aislado por caso probado; archivos privados y recepción segura; clasificación por contenido; hechos con fuente/página/texto/confianza; error/duplicado/ilegible controlado; ejecución reproducible; evaluación de esenciales con conjunto de Laura y reporte de exactitud |
| I3 — Validaciones jurídicas | Identidad, titularidad, gravámenes, áreas, catastro, vigencias, precio y catálogo completo de 22 reglas. Depende I2 y criterios jurídicos aprobados por regla | Catálogo de 22 IDs íntegro; cobertura reportada por regla; criterios habilitados con aprobación; cancelaciones vinculadas correctamente; resultados insuficientes no son PASS; 100 % de críticos etiquetados detectados y 0 conclusiones sin evidencia; crítico bloquea aprobación |
| I4 — Automatización documental | Biblioteca, composición de minuta y DOCX/PDF. Depende I2–I3 y textos/variantes aprobados | Escenarios de pago total/parcial/pendiente y ramas jurídicas producen contenido esperado; DOCX/PDF equivalentes y legibles; ningún final con obligatorios sin resolver; cada salida fija fuentes/versiones; cláusula sin aprobar bloquea generación final |
| I5 — Revisión humana | Panel, evidencias, correcciones y aprobación versionada. Depende I3–I4 y checklist profesional | Abogado abre página fuente; conserva corrección original; solicita información o escala; cliente/no asignado no aprueban; crítico o versión obsoleta bloquea; aprobación válida registra actor/versión/hash; cambio posterior exige revisión |
| I6 — Formalización | Paquete, poder especial, correo de radicación y seguimiento. Depende I4–I5 y requisitos del caso/notaría | Paquete y manifiesto coinciden con aprobación vigente; poder solo si aplica y está aprobado; correo queda borrador; radicación manual registrada; observaciones generan nueva versión; firma y registro requieren evidencias; cierre no se dispara por descarga |
| I7 — Escalabilidad comercial | Pagos, niveles, asignación, métricas y nuevos trámites. Depende I1–I6 y alcance profesional/comercial | Cuatro niveles coinciden con línea base; escalamiento muestra alcance/costo antes de contratación; pago verificado en servidor con idempotencia y prueba de duplicados/fallos; asignación auditable; métricas con denominadores; nuevo trámite reutiliza contratos y tiene especificación/aprobación propia |

I2 mide el objetivo ≥95 % y registra brechas. No declarar éxito del MVP sin cumplir las
ocho metas B17 sobre un conjunto representativo. I3 puede desarrollarse por subconjuntos
de reglas con aprobación individual, pero no se declara completo mientras se omitan las
22 ni se confunde catálogo con ejecución. No activar criterios sin validar para cerrar
artificialmente un incremento.

## Responsables y entregas jurídicas

| Incremento | Ingeniería | Laura |
| --- | --- | --- |
| I1 | Contrato/motor, UI y pruebas de ramas | Ajustar redacción, obligatoriedad y condiciones; aprobar fixtures de checklist |
| I2 | Persistencia, acceso, storage y extracción | Campos esenciales, etiquetas, privacidad y autorización de tratamiento |
| I3 | Evaluador, evidencia e inconsistencias | Criterios, fuentes, severidad y resultados esperados de las 22 reglas |
| I4 | Compositor y exportadores | Textos, variantes, variables y condiciones de las 17 familias |
| I5 | Panel y auditoría | Checklist, facultades y decisiones de revisión |
| I6 | Paquete y seguimiento | Poder, anexos, comunicaciones y evidencia suficiente de hitos |
| I7 | Pagos, asignación, métricas y extensibilidad | Alcance profesional, límites, costos informados y nuevos flujos |

## Dependencias y riesgos

| Riesgo/dependencia | Mitigación y dueño | Puerta |
| --- | --- | --- |
| Reglas o cláusulas sin criterio profesional | Mantener ejecución deshabilitada; Laura aporta revisión por versión | I3/I4, antes de producción |
| Documentos reales expuestos o proveedor sin política | Completar controles y prueba de acceso cruzado; ambos | Antes de carga real I2 |
| OCR incorrecto o documento ajeno | Evidencias, abstención y revisión; ingeniería | I2 |
| Cancelación/porcentajes mal interpretados | Escenarios cronológicos etiquetados; ambos | I3 |
| Aprobación obsoleta por cambios concurrentes | Revisiones/hashes y guardas atómicas; ingeniería | I5 |
| Requisitos de notaría variables | Confirmación externa registrada; Laura | I6 |
| Sobreajuste al caso conocido | Conjunto independiente y diversidad; ambos | Evaluación MVP |
| Alcance comercial mayor que lo contratado | Límites visibles y contratación informada; ambos | I7 |
| Duplicación entre copia preliminar y repositorio real | Usar la copia Git documentada en el reporte | Inmediata |

## Evidencia de cierre y métricas

Para cada incremento: commit/versión, casos ejecutados, resultados, aprobaciones jurídicas
necesarias, defectos pendientes y decisión conjunta de aceptación. Ningún defecto crítico
abierto puede ocultarse bajo un promedio. Las cifras 6 h→1,5 h y 75 % son hipótesis;
los umbrales operativos son ≤45 min humanos y ≥60 % de reducción, medidos con igual alcance.

Desglose operativo: [ejecución de I1](increment-01-execution.md), con LT-ENV-001 como
prerrequisito de pruebas y LT-I1-001-A/B/C como primeras entregas del motor.
Primera tarea de producto: [LT-I1-001](../specs/task-i1-001.md). No reabrir elección del flujo,
stack, entidades, reglas, niveles ni secuencia; completar detalle y construir.

# Revisión humana y aprobación profesional

Versión 1.0 · B04, B06, B11, B13 · Panel en I5; aprobaciones jurídicas previas desde I1.

## Experiencia aprobada

El abogado recibe resumen del expediente, hechos relevantes, fuentes, inconsistencias,
preguntas pendientes y borrador. Puede abrir la página fuente, aprobar o rechazar una
interpretación, corregir datos, solicitar documentos, ajustar una cláusula, escalar a
asesoría personalizada y aprobar una versión definitiva. Todas las actuaciones tienen historial.

El cliente consulta su expediente y responde solicitudes; no puede aprobarlo profesionalmente.
Un administrador gestiona operación y asignaciones, pero su rol no le concede por sí mismo
facultad de emitir aprobación jurídica. El abogado requiere asignación y autorización.

## Contrato de decisión (formalización técnica)

Registrar decisionId, actor autenticado, rol, timestamp, caseId/revision,
documentIds/versiones/hashes, hallazgos revisados, evidencias, decisión y motivación.
Resultados: solicitar información; solicitar corrección documental; escalar caso complejo;
aprobar; rechazar una interpretación. Rechazar una interpretación no elimina la evidencia.

Una corrección conserva valor previo y nuevo. Una cláusula ajustada por el revisor crea
versión de salida y justificación; no promueve automáticamente ese texto a biblioteca global.
La aprobación de una variante reutilizable requiere su propia revisión jurídica.

## Condiciones de aprobación

1. Revisor autorizado y expediente en revisión.
2. Identificación de versión exacta; rechazar si cambió desde que abrió el panel.
3. Ningún hallazgo crítico abierto ni declaración potencialmente falsa sin aclarar.
4. Obligatorios completos y fuentes accesibles; incertidumbres pendientes resueltas o
   formalmente escaladas conforme al criterio jurídico aprobado.
5. Documento sin marcadores pendientes y con cláusulas aprobadas aplicables.
6. Decisión y auditoría persistidas junto con transición de estado.

Un cambio material de hechos, documentos, cláusulas o hallazgos invalida la aprobación para
las versiones nuevas. La aprobación anterior permanece histórica. La descarga final verifica
nuevamente la vigencia en servidor. La aprobación interna nunca se comunica como autorización notarial.

## Servicio y alcance

Nivel 3 exige revisión profesional del expediente; nivel 4 añade estudio/gestión especializada
y contratación informada. Nivel 2 puede generar sin revisión individual cuando su alcance lo
permita, usando catálogo aprobado y rotulado sin revisión; no se le atribuye el visto bueno
del nivel 3 ni se le aplica automáticamente el flujo de paquete aprobado.

## Aceptación

Con un hallazgo crítico, la API rechaza la aprobación aunque el botón se habilite por error.
Un cliente y un abogado no asignado reciben denegación. Un revisor asignado puede aprobar una
versión sin bloqueos; cambiar un hecho la deja sin aprobación vigente. Dos decisiones
concurrentes no pisan versiones. Historial permite reconstruir fuente, corrección y decisión.

JURÍDICO: checklist de revisión, severidades, alcance de cada decisión y evidencia suficiente.
DETALLE: presentación del panel, filtros, control de concurrencia y motivos normalizados.
IMPLEMENTACIÓN: I5; antes del panel se permiten evaluaciones con datos sintéticos y revisión
jurídica registrada de los artefactos, sin simular una aprobación de expediente en producción.

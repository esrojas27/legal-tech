# Reporte de formalización de la línea base v1.0

Fecha: 2026-11-29 · America/Bogota.
Alcance: documentación y catálogos; ninguna funcionalidad de producto implementada.
Fuentes: respuesta original de 18 puntos, aprobación conjunta y puntos 9–18 aportados
por el fundador en la sesión. La limitación inicial de lectura quedó resuelta con ese aporte.

## Aprobación documental y autorización de publicación

El 2026-11-29, el fundador aprobó expresamente estos documentos como reflejo de lo acordado
en el chat principal y autorizó su commit y push en el repositorio original.
Esta aprobación documental no sustituye la validación profesional de criterios, severidades,
textos jurídicos ni expedientes. Los catálogos mantienen sus compuertas de producción.
Las comprobaciones del traslado y la incidencia local de Vitest siguen registradas abajo.

## Traslado al repositorio original para revisión

El 2026-11-29, por instrucción del fundador, los 22 archivos documentales preparados
se aplicaron a `D:/Documentos/Esteban/LegalTech`. Este es el repositorio de trabajo vigente.
Antes del traslado se verificó que estaba limpio en `e0f950b`; el parche se comprobó
sin conflictos. Durante esa etapa los cambios se dejaron locales, sin staging, commit ni push,
para revisión y aprobación del fundador. El código y las dependencias se preservaron.

La rama `docs/product-baseline-v1` y el commit `86400f5` corresponden a la copia preparatoria
en el workspace; no se incorporaron al historial del repositorio original. Las secciones
siguientes documentan esa preparación y sus resultados, no un commit realizado en el original.

## Verificación del traslado en el repositorio original

- Durante la revisión, los 22 archivos estaban presentes: 17 nuevos y 5 modificados, sin staging ni commit.
- JSON válido y 53 enlaces relativos correctos. Código, dependencias y planes originales sin cambios.
- `npm run lint`: PASS.
- `npm run typecheck`: PASS.
- `npm run build`: PASS; compilación y prerenderizado completados en el original.
- `npm test`: FAIL al arrancar Vitest por binding nativo de Rolldown ausente; reporta
  `@rolldown/binding-wasm32-wasi` y `rolldown-binding.wasi.cjs` no encontrados.

El fallo de build de la copia preparatoria no se reprodujo aquí. LT-ENV-001 se actualiza
para atender la instalación local de pruebas del original antes de implementar I1.
No se reinstalaron dependencias ni se cambió código en esta misión de traslado documental.

## Inspección y preservación durante la preparación inicial

El workspace abierto contenía `legaltech-bootstrap/` y `prepare-task001.cjs`.
Esa carpeta preliminar carecía de Git, omitía documentos originales y tenía diferencias
de herramientas; no era el repositorio completo. Su prueba falló por ausencia de Vitest.

Se localizó el repositorio real en `D:/Documentos/Esteban/LegalTech`, con remoto declarado
`https://github.com/esrojas27/legal-tech.git` y commit
`e0f950b` — `chore: initialize LegalTech MVP (TASK-001)`.
Se verificó que no tenía cambios locales pendientes. Se creó una copia local con historial
en `D:/Documentos/ChatGPT/LegalTech/legal-tech`, rama `docs/product-baseline-v1`.
Durante la preparación inicial, el original y la copia preliminar no recibieron cambios de contenido.
El origin de esta copia apunta al repositorio local del que se clonó; no se ejecutó push.

La copia real conserva Next.js, TypeScript, Tailwind, Vitest, módulos, componentes y página.
No hay formulario funcional, PostgreSQL, autenticación, carga privada, IA, reglas ejecutables,
generación DOCX/PDF, panel jurídico ni pagos. Las carpetas de módulos existentes son reservas
con README, no motores implementados. La documentación nueva no los declara terminados.

## Inconsistencias detectadas y resolución

| Hallazgo | Resolución |
| --- | --- |
| Carpeta inicial era bootstrap preliminar, sin Git ni Vitest instalado/declarado | Trabajar sobre copia del repositorio real, que sí contiene Vitest y lockfile; preservar ambas ubicaciones |
| README apuntaba a ruta antigua y documentos ausentes en bootstrap | README portable desde raíz de repo; originales presentes en la copia Git |
| Contexto antiguo priorizaba bien mueble | Línea base fija compraventa inmobiliaria y marca antecedente como histórico |
| Ausencia global de DB/autenticación en MVP antiguo | Ahora diagnóstico anónimo; expediente autenticado, PostgreSQL y archivos privados |
| One-pager incluía más niveles y precios estimados | Mantener histórico intacto; modelo vigente de cuatro niveles sin reutilizar tarifas antiguas |
| Plan histórico tenía incremento 0 y otra secuencia | Mantener histórico; roadmap nuevo conserva exactamente siete incrementos aprobados |
| Misión enumera 21 viñetas pero referencia 18 puntos | Matriz B01–B18 vincula cada apartado original; viñetas son desglose, no nueva numeración |
| Hipótesis de ahorro 75 % frente a meta mínima 60 % | Registrar ambas con su significado; ninguna es medición real |
| Nivel 2 sin revisión individual frente a flujo principal con abogado | Distinguir plantilla aprobada, salida sin revisión y paquete del nivel 3 aprobado por versión |
| Reglas/cláusulas funcionalmente aprobadas pero sin criterios/textos profesionales | 22 reglas y 17 familias catalogadas; ejecución deshabilitada; aprobación jurídica explícita pendiente |
| La fuente usa prototipos con datos del caso | No copiar identidades, números, importes, fechas ni documentación; escenario sintético |
| Aprobación de decisiones confundible con implementación | Estado y responsabilidades separados en cada documento y catálogo |

No se detectó necesidad de sustituir el stack ni los módulos existentes.
Los detalles técnicos agregados (IDs de estados, contratos, guardas, opciones y relaciones)
se identifican como derivados; no se presentan como citas literales de los fundadores.

## Archivos creados en el repositorio

Los 15 solicitados:

1. `docs/product/product-baseline-v1.md`
2. `docs/product/property-sale-case-study.md`
3. `docs/specs/property-sale-workflow.md`
4. `docs/specs/legal-validation-engine.md`
5. `docs/specs/document-intelligence.md`
6. `docs/specs/human-in-the-loop.md`
7. `docs/specs/case-data-model.md`
8. `docs/specs/security-and-privacy.md`
9. `docs/specs/document-engine.md`
10. `docs/architecture/system-architecture.md`
11. `docs/plans/property-sale-roadmap.md`
12. `docs/plans/implementation-backlog.md`
13. `legal/workflows/property-sale/v1.json`
14. `legal/rules/property-sale/v1.json`
15. `legal/clauses/property-sale/v1.json`

Adicionales: `docs/specs/task-i1-001.md` y este reporte.

## Archivos modificados

- `README.md`: estado real, índice y comandos.
- `AGENTS.md`: precedencia, alcance, privacidad, aprobaciones y verificaciones; bloque Next.js preservado.
- `docs/product/context.md`: aviso histórico, texto anterior conservado.
- `docs/plans/architecture.md`: aviso histórico y enlaces al alcance vigente.
- `docs/specs/task-001.md`: aviso de alcance histórico.

Se crearon además README.md y AGENTS.md en la raíz del workspace como indicadores hacia
`legal-tech/`; están fuera del repositorio Git y no forman parte del commit documental.

## Verificación de la copia durante la preparación inicial

| Verificación | Resultado |
| --- | --- |
| Instalación según lockfile | npm ci completó; manifiesto/lockfile sin modificaciones |
| npm run lint | PASS |
| npm test | PASS: 1 archivo, 1 prueba existente |
| npm run typecheck | PASS |
| npm run build | FAIL: Turbopack no conecta con el proceso Node auxiliar de CSS, que termina con código 0 |
| Reintento de build fuera del sandbox | Mismo fallo; no se atribuye exclusivamente al sandbox |
| JSON y referencias | PASS: 3 catálogos, 22 reglas, 17 familias, 11 preguntas; IDs únicos, referencias válidas, 12 estados alcanzables y 16 transiciones |
| Bloqueo de producción | PASS: catálogos/reglas/cláusulas sin habilitar ni aprobación jurídica ficticia |
| Enlaces Markdown | PASS: 53 referencias relativas resuelven |
| git diff --check | PASS |
| Código y planes originales | Sin cambios en src/, public/, configuración, dependencias, plantillas previas, one-pager y plan de incrementos histórico |

El build no quedó verificado satisfactoriamente. Error observado:
`Failed to write app endpoint /page`, causado por
`src/app/globals.css.css` → `creating new process` →
`node process exited before we could connect to it with exit code: 0`.
La causa raíz de ese fallo en la copia no se determinó; no se modificó la aplicación para ocultarlo. La verificación posterior del original figura arriba.
El reporte de TASK-001 conserva sus verificaciones de noviembre 5, que no sustituyen esta ejecución.
No se hizo validación jurídica de producción ni evaluación real de las metas de negocio.

## Primera tarea y asuntos pendientes

[LT-I1-001](../specs/task-i1-001.md): contrato e intérprete de diagnóstico/checklist en
los módulos existentes, con criterios AC01–AC12 y fixtures sintéticos. Ingeniería puede
comenzar sin reabrir decisiones. Laura completa LT-I1-002 en paralelo como trabajo de contenido:
preguntas/opciones, obligatoriedad y ramas ya identificadas. Publicar requiere validar ese contenido.

Los catálogos son artefactos versionados, no funciones activas. Los criterios jurídicos,
fuentes vigentes, severidades, textos de cláusulas y políticas de privacidad quedan como
validación profesional pendiente conforme a la propuesta aprobada. Los proveedores y
esquemas físicos son detalle de implementación. No quedan apartados originales sin recuperar.

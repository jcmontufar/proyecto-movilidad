# Roadmap y dependencias

**Proyecto:** proyecto-movilidad · **BATCH:** 00.6.4 · **Versión:** v1.0-RC4 candidata para aprobación documental y diseño posterior.
**Fecha:** 27 de noviembre de 2026 (Guatemala). Fuentes: TRANSFERENCIA-BATCH-00.md y prototipo.pdf. Sin implementación ni pruebas ejecutadas.

BATCH 00.1 visión/reglas; 00.2 selección tecnológica y arquitectura; 00.3 factibilidad preliminar con validaciones pendientes; 00.4 documentación candidata y auditoría. BATCH 01 diseño arquitectura, ER, UML, contratos API, seguridad y prototipos. BATCH 02 siete POC; BATCH 03 infraestructura base; BATCH 04 desarrollo funcional incremental; BATCH 05 validación integral; BATCH 06 piloto Quezaltepeque. Subdividir implementación según dependencias, sin inventar fechas. Cada BATCH objetivos, historias, criterios, restricciones, pruebas, evidencias e informe de cierre. Usuario aprueba decisiones; ChatGPT analiza y revisa; Work consolida documentos; Codex implementa/audita en repo privado, no modifica reglas sin autorización.

**Instrucción a Work:** usar esta transferencia y prototipo.pdf para producir los 18 Markdown y ZIP. No tratar este archivo como exportación textual completa, ni copiar propuestas como hechos aprobados. Conservar IDs, vincular RF/RN/DEC/MOD/POC, incluir criterios positivos, negativos, límite y concurrencia. Mantener asuntos pendientes en registro visible, sin inventar acuerdos. Validar coherencia de referencias y numeración, precedencia tarifaria/cancelación, límites de servicio y contabilidad. Declarar hallazgos y cualquier limitación. Antecedente de entrega Work: no implementar código ni afirmar pruebas ejecutadas. Publicación documental RC4 en rama/PR autorizada por BATCH 00.6.4, sin merge automático. Versión 1.0 candidata, no definitiva hasta revisión del Product Owner y auditoría técnica de Codex.

## Entregables y salida por etapa

| BATCH | Objetivo/entregable | Criterio de salida | Dependencia |
|---|---|---|---|
| 00.1 | Visión y reglas consolidadas | Fuentes y decisiones identificadas | Historial |
| 00.2 | Selección tecnológica/arquitectura | Aprobados y condicionados diferenciados | 00.1 |
| 00.3 | Factibilidad preliminar | Supuestos, costos ilustrativos y validaciones visibles | 00.2 |
| 00.4 | 18 Markdown y auditoría | Candidata RC1 como línea base | Transferencia + PDF |
| 00.4.1 | Refinamiento y auditoría RC2 | 18 Markdown revisados, equivalencias, trazabilidad y permisos pendientes visibles | RC1 + transferencia; aprobación final pendiente |
| 01 | Arquitectura detallada, ER/UML, API, seguridad, prototipos | Contratos e invariantes revisados; pendientes dependientes resueltos | Candidata revisada |
| 02 | Siete POC | Evidencias, resultados y decisiones de continuidad | 01 |
| 03 | Infraestructura base | Entornos y operación reproducibles según diseño aprobado | 02 y proveedores validados |
| 04 | Funcionalidades incrementales | RF/CA aplicables, regresión y evidencia por incremento | 03 |
| 05 | Validación integral | E2E, seguridad, finanzas, fallos y carga con hallazgos resueltos | 04 |
| 06 | Piloto Quezaltepeque | Permisos/contratos/costos/soporte validados y seguimiento operativo | 05 + habilitación PO |

## Secuencia funcional propuesta para BATCH 04

Identidad/roles/territorio → clientes/conductores/vehículos/flotillas/jornadas → saldo/recargas/reservas → tarifas/solicitudes/negociación/adjudicación → viajes/encomiendas/siguiente servicio → chat/GPS/notificaciones → conducta/soporte/supervisión/reportes/auditoría. Es una propuesta de orden, no autorización para implementar ni una nueva división contractual de BATCH.

## Expansión territorial

Después de evaluar el piloto: validar municipio, polígonos y requisitos propios; habilitar conductores y políticas; medir costos y capacidad; ampliar por etapas. Una base nacional centralizada inicial, sin clonar aplicación o base por municipio. Redis, particiones, réplicas y microservicios solo ante evidencia. No fechas ni promesas de cobertura nacional inmediata.


## Revisión de impacto BATCH 00.4.1

BATCH 00.4.1 refina/audita RC1 y produce RC2 antes de la aprobación de la especificación. BATCH 01 diseña contratos, permisos y precisiones con decisiones PO cuando corresponda; BATCH 02 mantiene siete POC pendientes. Fechas, dependencias de desarrollo y etapas 03–06 sin cambios. No autorización de código.


## Consolidación documental RC4 — BATCH 00.6.4

PR #1 de auditoría 00.5 integrado; sus cinco documentos/21 HALL se conservan históricos sin modificación. RC4 consolida DEC-094–157 y precedencia de cancelaciones 00.6.3.1, 18 documentos base y cinco entregables de consolidación. El repositorio es PUBLIC por decisión PO; no cambiar visibilidad. RC4 es candidata a aprobación documental y diseño, no autorización para implementar o iniciar BATCH 01. Después de revisar/aprobar RC4, el PO emitirá mandato específico de diseño; contratos/POC/validación legal siguen sus puertas y ninguna fecha comercial se inventa.

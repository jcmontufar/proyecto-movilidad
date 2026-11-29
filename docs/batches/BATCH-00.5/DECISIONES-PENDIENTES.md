# Decisiones pendientes y puertas — BATCH 00.5

Base: `acb864b7e37a69f3c2e7df3e60c467170cd0ae00`. Fecha: 27/11/2026, Guatemala. Registro para decisión futura: **ninguna propuesta de este documento se considera aprobada**. Se mantienen los 20 PEN, sin crear DEC nuevas ni cambiar acuerdos.

Dictamen: **APTO CON CONDICIONES PARA BATCH 01**. Los grupos indican etapa principal propuesta; una dependencia puede reaparecer como puerta de POC/implementación. Preparar diseño no permite implementar un dominio cuyo contrato aún depende de decisión PO.

## Bloqueantes para BATCH 01

No se demostró bloqueo global para comenzar diseño. Se propone al PO aprobar el dictamen condicionado y emitir el mandato de BATCH 01. No implica aprobar la salida de diseño antes de resolver los contratos dependientes. Si no se acepta mantener estas puertas, no procede declarar aprobada esa salida.

## Resolubles durante BATCH 01

| Pendiente | Decisión o entrega requerida | Hallazgo | Puerta de cierre |
|---|---|---|---|
| PEN-06 | PO define precisión, redondeo, momento y ejemplos de reserva/cargo/reverso; diseño fija representación exacta | HALL-001 | Antes de implementar Finance y aceptar casos monetarios dependientes de POC-06 |
| PEN-07 | PO ratifica umbral ordinario y efectos de interrupción; diseño resuelve frontera inicio/cancelación y cronómetro de gracia | HALL-003/004 | Antes de implementar cancelación/liquidación dependiente; interrupción segura siempre |
| PEN-11 | PO/proveedor acuerdan reversión, déficit, conciliación y ajustes; cubrir fondos distribuidos/consumidos | HALL-005 | Antes de implementar reversos y aprobar esa cobertura de POC-05/06 |
| PEN-12 | PO ratifica causales, escala, ventanas, apelaciones y facultades; diseño conserva verificación/deduplicación | HALL-016 | Antes de implementar restricciones/suspensiones; no adoptar ejemplos |
| PEN-14 | PO/especialistas definen retención/consulta/eliminación y privacidad; diseño precisa fase/GPS obsoleto/revocación | HALL-008/012 | Antes de implementar datos sensibles; POC-01/04 requiere contrato de sus escenarios |
| PEN-16 | PO decide negociación abierta al cambiar política; diseño define tiempo, frontera, orden y configuración ausente/incompatible | HALL-002 | Antes de implementar Marketplace/Pricing/Finance y aprobar escenarios de política dependientes |
| PEN-17 | Diseño de monorepo, ORM/PostGIS, cola, hosting y límites sin adoptar candidatos como aprobados | HALL-013 | Salida de diseño técnico revisada; PO aprueba proveedor/cambio estructural si corresponde |
| PEN-19 | PO resuelve cambios vehículo/afiliación durante servicio y facultades de desafiliación; múltiples encargados/vencimiento siguen propuestas | HALL-006 | Antes de implementar facultades y flujos dependientes |

## Bloqueantes para POC específicas

| Pendiente | Decisión/contrato previo | POC afectada | Hallazgo |
|---|---|---|---|
| PEN-03 | Proveedor y aceptación del modelo de fondos/distribución/devolución; aprobar alcance de sandbox y contrato comercial antes de productivo | POC-05 | HALL-011/021 |
| PEN-04 | Muestra de campo, rutas y umbrales de cobertura/ETA antes de aceptar candidato | POC-03 | HALL-011/015 |
| PEN-13 | Expiraciones/radios/retraso y reloj/fronteras autorizados; 180/30 s no se ratifican por aparecer en ejemplo | POC-02/04/06 según escenario; puede medirse infraestructura sin afirmar aceptación funcional | HALL-003/011/015 |
| PEN-15 | Tránsito intermedio fuera de municipio y oráculo para frontera/GPS impreciso | POC-02/03 | HALL-015 |
| PEN-20 | Muestra, carga, ventana, métricas y objetivos; RPO/RTO/accesibilidad/presupuesto aplicables | POC-01/03/04/07, según protocolo | HALL-011/012/013 |

PEN-06/07/11/14/16 de la sección anterior también bloquean escenarios concretos de POC-04/05/06 cuando estos requieren su resultado. Un fixture sintético permite medir una invariante técnica; no ratifica reglas comerciales ni completa toda la aceptación. Las siete POC conservan su alcance: no se ejecutó ni se añadió ninguna.

## Resolubles antes de implementación

| Pendiente | Decisión requerida | Dominio / puerta | Hallazgo |
|---|---|---|---|
| PEN-01 / DEC-020 | PO define quién absorbe pasarela y monto bruto/neto acreditable; separar saldo de comisión de viaje | Recargas/conciliación; resolver antes de aceptar protocolo económico de POC-05 si depende de esos montos | HALL-021 |
| PEN-02 / DEC-032 | PO y revisión pertinente definen compensación cliente ante incumplimiento; no se infiere monto ni facultad de soporte | Incidentes/cancelaciones/liquidación; no confundir con prohibición vigente de compensar conductor por cancelación cliente | HALL-004 |
| PEN-09 | PO con revisión local define peso/dimensiones/prohibidos, carga discrepante, custodia y responsabilidad | Aceptación de carga/encomiendas; capacidad real validada antes de operar | HALL-017 |
| PEN-10 | PO define desenlace sin acuerdo/pagador/saldo y facultades de soporte; comisión adicional no ratificada implícitamente | Devoluciones; antes de implementar y aceptar liquidación dependiente POC-06 | HALL-009 |

## Resolubles antes del lanzamiento

| Pendiente | Evidencia y aprobación requeridas | Advertencia de dependencia anterior | Hallazgo |
|---|---|---|---|
| PEN-05 | Investigación y aprobación de tarifas municipales reales por servicio | Q4 es referencia; diseñar datos configurables no valida tarifa local | HALL-017/021 |
| PEN-08 | Revisión profesional de exigibilidad/seguridad/clasificación de cargo de emergencia, con decisión PO | Adelantar antes de implementar cobro excepcional; no cambiar DEC-044 unilateralmente | HALL-004 |
| PEN-18 | Validación local profesional municipal/legal/tributaria/seguros/facturación/saldo/privacidad/encomiendas | Adelantar toda conclusión que cambie contratos de implementación o pruebas; esta auditoría no emite dictamen jurídico | HALL-004/008/017/021 |

Las condiciones comerciales de PEN-03 y el costo/presupuesto también deben estar confirmados antes del piloto. No se fijan responsables nominales, fechas comerciales, autorizaciones legales o acuerdos con proveedor por esta auditoría.

## Entregas técnicas y facultades por concretar

| Asunto | Decisión PO / entrega técnica | Puerta |
|---|---|---|
| PER-P01–P07/P10/P11 | PO confirma facultades de rol/soporte/exportación/motor/sanción; diseño define acción/recurso/campo/fase y revocación | Antes de implementar accesos; POC-04 requiere matriz de sus escenarios (HALL-008) |
| PER-P08/P09 | Múltiples encargados sigue propuesta; PO define iniciador/desenlace de desafiliación | Antes de implementar; preservar historia/fondos/retiro de seguimiento vigentes (HALL-006) |
| Estados/recuperación | UML o tabla total de entidades con actores, guardas, terminalidad, errores, carreras y recuperación; PO decide vacíos de negocio | Salida BATCH 01, antes de POC-06/dominio afectado (HALL-010) |
| PIN inicio/entrega | Diseñar generación/custodia/autorización/uso único; PO aprueba expiración/bloqueos/recuperación con impacto operativo | Antes de implementar y aceptar seguridad correspondiente (HALL-007) |
| Eventos/Outbox/recursos | Propietario de datos/efectos, mapa MOD→dominio, contratos sin ciclos, atomicidad/idempotencia/reconciliación y recursos municipales | Diseño BATCH 01, validación POC-06/07; sin arquitectura nueva (HALL-013) |
| Analítica/exportación | PO valida horas/ventas/ámbitos; diseño fija fórmula/corte/estado/columnas y fixtures | Antes de implementar reportes (HALL-018) |
| CA P/C/M | Completar oráculos conservando IDs y separar comprobación editorial de caso funcional | Diseño y antes de aceptación BATCH 04/05; corrección solo en BATCH autorizado (HALL-014) |
| RF-07.01 | En corrección autorizada, añadir referencia de autorización o herencia transversal; no crear facultad | Mejora documental sin bloqueo global (HALL-020) |
| Fuentes originales | Aportar/autorizar PDF/transferencia solo si se requiere certificar fidelidad, revisando sensibilidad | Limita afirmaciones de origen, no bloquea diseño interno (HALL-019) |

## Ratificaciones que no se solicitan nuevamente

DEC-074–081 ya están ratificadas: motor, ámbitos, versiones, historia, flags, auditoría, gestión de cambios y vigencia no requieren nueva aprobación de su existencia. Sí requieren contratos/decisiones que RC3 deja abiertos. No se reabren Q25 individual, 5% inicial, prioridad flotilla, máximo actual+un siguiente, efectivo, PIN inicio/entrega ni mínimos por persona/bulto sin recargo automático por distancia.

Las 19 RN propuestas, 16 pendientes y cuatro históricas no se implementan por tener trazabilidad; las tres futuras permanecen fuera MVP. El diseño puede estudiar opciones, pero el PO decide reglas comerciales y cambios de alcance/arquitectura por proceso formal.

## Evidencia para cerrar un pendiente

Registrar decisión expresa PO cuando corresponda, ámbito/vigencia, referencias DEC/RN/RF/CA/PEN, contrato revisado, escenarios de frontera e impacto en otras políticas. Actualizar documentos mediante BATCH autorizado; esta auditoría no crea DEC-094 ni convierte recomendaciones en reglas. La lista completa y las ubicaciones exactas de PEN-01–20 están en [trazabilidad](TRAZABILIDAD.md) por sus documentos de origen y en la [matriz](MATRIZ-HALLAZGOS.md).

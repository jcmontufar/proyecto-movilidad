# proyecto-movilidad — especificación v1.0-RC4

**Proyecto:** proyecto-movilidad · **BATCH:** 00.6.4 · **Versión:** v1.0-RC4 candidata.
**Fecha:** 28/11/2026, Guatemala. Fuente: mandato aprobado BATCH 00.6.1–00.6.3 y adenda prevalente 00.6.3.1 (DEC-150–157), consolidación 00.6.4. Documentación; sin implementación ni POC ejecutadas.

**Estado:** candidata a aprobación documental y diseño posterior; no producción ni autorización automática de implementación. Repositorio PUBLIC por decisión expresa PO. Rama de consolidación `docs/batch-00.6.4-consolidacion`; base integrada `f52f8bc90b3a9c20d35217e6d370463be6ead210` (PR #1 de auditoría fusionado).

Piloto Quezaltepeque, Chiquimula. Horizonte gradual de 340 municipios sin capacidad demostrada. Se conserva arquitectura/stack/MVP, 28 módulos y siete POC pendientes. Cliente paga efectivo; mínimo por persona/bulto sin recargo automático por distancia; 5% inicial y Q25 mínimo individual. Q4 referencia, no tarifa municipal validada.

## Inventario comprobado RC3 → RC4

| Elemento | RC3 | RC4 | Conservación |
|---|---:|---:|---|
| Decisiones identificadas | 93 | 157 | DEC-001–093 históricas conservadas; 64 nuevas DEC-094–157, no todas vigentes simultáneas |
| Módulos funcionales | 28 | 28 | IDs/nombres/resultados de la tabla de alcance conservados |
| Reglas individuales | 159 | 223 | Todos los IDs originales y 64 reglas nuevas, incluida historia de DEC-108 |
| RF individuales | 111 | 132 | 111 IDs conservados + 21 responsabilidades justificadas |
| CA | 393 | 477 | 393 IDs conservados + 84 CA, sin bajas ni renumeración |
| POC | 7 | 7 | Definiciones originales conservadas; no ejecutadas |
| Hallazgos históricos de auditoría | 21 | 21 | Mismos HALL-001–021; no inventar cierre técnico |
| Documentos base / auditoría histórica / consolidación | 18 / 5 / 0 | 18 / 5 / 5 | Solo documentos afectados se actualizan; auditoría 00.5 intacta |

## Políticas y precedencia

DEC-094–096: dos decimales exactos ROUND_HALF_UP, calcular/redondear/reservar al adjudicar; finalización normal cobra reserva exacta y reversos usan originales. DEC-097 congela comercio al publicar solicitud vigente; DEC-098 separa seguridad/suspensiones inmediatas.

Adenda 00.6.3.1 prevalece: radio inicial 500 m, configurable por municipio/tipo; dentro (<=radio) bloquea ordinaria incluso en gracia. Gracia 30 s desde adjudicación solo fuera del radio y antes de inicio. Agotada exige retraso respecto al límite fijado al adjudicar y distancia fuera del radio, simultáneos. ETA dinámico no amplía plazo; siguiente considera restante actual/transición/traslado. PIN formaliza inicio, no bloqueo previo. DEC-108 histórica sustituida por DEC-150–157; referencias DEC-034/049/106/107/130 actualizadas.

Radio no es llegada. Servidor verifica ubicación reciente/precisa y llegada efectiva; siete minutos de incomparecencia parten de llegada verificada, notificación y contactos. Ausencia verificada libera reserva sin comisión conductor ni deuda automática cliente; registra incumplimiento para evaluación disciplinaria. Asistencia excepcional/interrupción segura siguen disponibles; tolerancia/precisión/antigüedad GPS en BATCH 01, sin números inventados.

Devolución de encomienda por incumplimiento destinatario requiere llegada válida, >=7 min, contactos, notificación remitente, instancias agotadas, sin entrega ni culpa conductor. Recargo inicial 50% informado previamente/configurable, a cargo remitente; no renegociar recargo estándar. PIN independiente al retornar; no abandono. Q20+Q10=Q30 comercial y Q1.50 de comisión al 5% presupone cobro íntegro; no equivale a efectivo recibido. Saldo insuficiente no bloquea retorno seguro, pero liquidación excepcional pendiente.

Máximo comercial cuatro pasajeros excluido piloto, siempre menor que límite legal/homologado/seguro; no autoriza asiento delantero ilegal. Nuevos paquetes exigen acuerdo previo, mínimo y reserva actualizados. PIN 4 dígitos seguro/servidor/único, 5 fallos y bloqueo inicial 5 min; teléfonos registrados para pasajero/remitente y SMS al destinatario declarado. Sin PIN al conductor anticipado, texto plano o logs. Sanciones: ventana 30 días, dos advertencias, 2/24/72 h y sexta revisión; indefinida por administrador autorizado motivada/evidenciada/notificada/auditada con revisión, sin borrar historia/saldos ni impedir seguridad.

## Condiciones y fuentes

DEC-099–103 siguen condicionadas a validación legal/contractual; DEC-105 a factibilidad/contrato; DEC-120/139 a revisión legal. DEC-044 de emergencia atribuible al conductor no queda legalmente validada ni se aplica al no-show cliente verificado. Liquidación adicional excepcional, custodia máxima, negativa de pago/pagadores distintos, proveedor/cobertura/costos SMS y contratos de recuperación/expiración PIN siguen pendientes. Ninguna POC, benchmark, seguridad ejecutada o cumplimiento legal se acredita por estos documentos.

Fuentes de decisión: mandato de consolidación 00.6.4 (DEC-094–132 recuperadas del texto del mandato en el chat de planificación), continuación explícita DEC-133–149 y adenda DEC-150–157 remitidas por el PO. Se incorporan decisiones normalizadas, sin publicar conversaciones privadas, códigos reales, teléfonos o datos personales. prototipo.pdf y TRANSFERENCIA-BATCH-00.md siguen ausentes de las ubicaciones locales inspeccionadas; no se inventan. Los ZIP y Git conservan antecedentes RC1/RC2/RC3.

## Documentos base

| Archivo | Acceso |
|---|---|
| README.md | [README.md](README.md) |
| AGENTS.md | [AGENTS.md](AGENTS.md) |
| 01-VISION.md | [docs/00-analisis/01-VISION.md](docs/00-analisis/01-VISION.md) |
| 02-ALCANCE.md | [docs/00-analisis/02-ALCANCE.md](docs/00-analisis/02-ALCANCE.md) |
| 03-ACTORES.md | [docs/00-analisis/03-ACTORES.md](docs/00-analisis/03-ACTORES.md) |
| 04-MODELO-NEGOCIO.md | [docs/00-analisis/04-MODELO-NEGOCIO.md](docs/00-analisis/04-MODELO-NEGOCIO.md) |
| 05-REGLAS-NEGOCIO.md | [docs/00-analisis/05-REGLAS-NEGOCIO.md](docs/00-analisis/05-REGLAS-NEGOCIO.md) |
| 06-REQUERIMIENTOS-FUNCIONALES.md | [docs/00-analisis/06-REQUERIMIENTOS-FUNCIONALES.md](docs/00-analisis/06-REQUERIMIENTOS-FUNCIONALES.md) |
| 07-REQUERIMIENTOS-NO-FUNCIONALES.md | [docs/00-analisis/07-REQUERIMIENTOS-NO-FUNCIONALES.md](docs/00-analisis/07-REQUERIMIENTOS-NO-FUNCIONALES.md) |
| 08-FLUJOS-OPERATIVOS.md | [docs/00-analisis/08-FLUJOS-OPERATIVOS.md](docs/00-analisis/08-FLUJOS-OPERATIVOS.md) |
| 09-STACK-TECNOLOGICO.md | [docs/00-analisis/09-STACK-TECNOLOGICO.md](docs/00-analisis/09-STACK-TECNOLOGICO.md) |
| 10-FACTIBILIDAD.md | [docs/00-analisis/10-FACTIBILIDAD.md](docs/00-analisis/10-FACTIBILIDAD.md) |
| 11-DECISIONES.md | [docs/00-analisis/11-DECISIONES.md](docs/00-analisis/11-DECISIONES.md) |
| 12-RIESGOS.md | [docs/00-analisis/12-RIESGOS.md](docs/00-analisis/12-RIESGOS.md) |
| 13-PLAN-POC.md | [docs/00-analisis/13-PLAN-POC.md](docs/00-analisis/13-PLAN-POC.md) |
| 14-ROADMAP.md | [docs/00-analisis/14-ROADMAP.md](docs/00-analisis/14-ROADMAP.md) |
| 15-GESTION-CAMBIOS.md | [docs/00-analisis/15-GESTION-CAMBIOS.md](docs/00-analisis/15-GESTION-CAMBIOS.md) |
| ADR-001.md | [docs/decisiones/ADR-001.md](docs/decisiones/ADR-001.md) |

## Entregables de consolidación

- [DECISIONES-APROBADAS.md](docs/batches/BATCH-00.6.4/DECISIONES-APROBADAS.md)
- [MATRIZ-RESOLUCION-HALLAZGOS.md](docs/batches/BATCH-00.6.4/MATRIZ-RESOLUCION-HALLAZGOS.md)
- [IMPACTO-DOCUMENTAL.md](docs/batches/BATCH-00.6.4/IMPACTO-DOCUMENTAL.md)
- [TRAZABILIDAD-ACTUALIZADA.md](docs/batches/BATCH-00.6.4/TRAZABILIDAD-ACTUALIZADA.md)
- [INFORME-CIERRE.md](docs/batches/BATCH-00.6.4/INFORME-CIERRE.md)

## Historia y alcance de aprobación

RC3 y la auditoría BATCH 00.5 se preservan en Git y sus cinco documentos históricos, incluyendo dictamen APTO CON CONDICIONES aprobado por PO. La aprobación comercial posterior no borra sus 21 hallazgos ni los cierra técnicamente. Sus referencias de línea se interpretan sobre el commit de base histórico, no sobre líneas nuevas de RC4. Visión, stack y ADR no afectados se conservan byte a byte aunque sus encabezados de origen indiquen RC2; la versión del conjunto actual se registra aquí. El registro detallado RC3→RC4 conserva textos reemplazados y motivos.

Entregar RC4 en PR sin merge ni auto-merge. Después de revisión PO se emitirá mandato específico de BATCH 01; este BATCH no lo inicia.

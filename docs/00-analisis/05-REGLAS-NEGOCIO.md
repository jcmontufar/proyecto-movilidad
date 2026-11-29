# Catálogo individual de reglas por dominio

**Proyecto:** proyecto-movilidad · **BATCH:** 00.6.4 · **Versión:** v1.0-RC4 candidata.
**Fecha:** 28/11/2026, Guatemala. Fuente: mandato aprobado BATCH 00.6.1–00.6.3 y adenda prevalente 00.6.3.1 (DEC-150–157), consolidación 00.6.4. Documentación; sin implementación ni POC ejecutadas.

Se conservan los IDs RN originales; las nuevas reglas descomponen DEC-094–157 sin crear módulos. **Vigente** no demuestra implementación; **Condicionada** exige validación señalada; **Sustituida/parcialmente** conserva historia y no autoriza regla reemplazada. Propuestas no ratificadas siguen sin exigibilidad. Las equivalencias RC1 son históricas.

## Catálogo canónico RC4

| ID | Regla individual | Estado | Fuente | RF aplicables / disposición | Precisión |
|---|---|---|---|---|---|
| RN-IAM-001 | La sesión válida puede persistir entre aperturas de la aplicación. | Vigente | T §1; PDF p.3 | RF-01.01 | — |
| RN-IAM-002 | Una sesión inválida no habilita operaciones autenticadas. | Vigente | T §3 MOD-01 | RF-01.02 | — |
| RN-IAM-003 | Cada operación exige autorización según rol y ámbito de datos. | Vigente | T §1,3 MOD-02; PDF p.3; DEC-137, DEC-138 | RF-02.01, RF-02.02, RF-03.02, RF-04.03, RF-07.01, RF-08.02, RF-18.01, RF-27.01 | HALL-020: herencia transversal explícita también en RF-07.01. |
| RN-CLI-001 | El cliente registra y actualiza su propio perfil. | Vigente | T §1,3 MOD-03; PDF p.2 | RF-03.01, RF-03.02 | — |
| RN-CLI-002 | Las restricciones de cuenta se aplican en backend. | Vigente | DEC-029; T §3 MOD-03 | RF-03.03 | — |
| RN-CON-001 | El conductor mantiene datos y documentación privados. | Vigente | T §1,3 MOD-04; PDF pp.1–2 | RF-04.01, RF-04.03 | — |
| RN-CON-002 | Un conductor no aprobado no opera. | Vigente | T §3 MOD-04 | RF-04.02 | — |
| RN-VEH-001 | Independientes y encargados pueden registrar vehículos. | Vigente | DEC-017 | RF-05.01 | — |
| RN-VEH-002 | El vehículo requiere aprobación administrativa para operar. | Vigente | DEC-017 | RF-05.02 | — |
| RN-VEH-003 | Capacidad compatible con servicio; pasajeros: menor entre cuatro y capacidad legal autorizada, sin contar piloto. Carga según vehículo real autorizado. | Vigente | T §3 MOD-05; DEC-118, DEC-124 | RF-05.03 | No autoriza asiento delantero si homologación/normativa/seguridad no lo permiten; sin pesos/dimensiones inventados. |
| RN-VEH-004 | Control de vencimiento documental | Propuesta | T §4 Flotillas | Sin RF exigible: propuesta no ratificada | No habilitar sin decisión/diseño aprobado. |
| RN-JOR-001 | Un conductor utiliza distintos vehículos mediante asignaciones a lo largo del tiempo. | Vigente | DEC-004 | RF-06.01 | — |
| RN-JOR-002 | Un vehículo puede tener distintos conductores en turnos no simultáneos. | Vigente | DEC-005 | RF-06.01 | — |
| RN-JOR-003 | No se admite doble asignación operativa simultánea de conductor. | Vigente | T §3 MOD-06; T §4 Flotillas | RF-06.01 | — |
| RN-JOR-004 | Cada servicio conserva conductor, vehículo, jornada y contexto de flotilla. | Vigente | T §4 Flotillas | RF-06.02 | — |
| RN-JOR-005 | No cambiar vehículo o afiliación durante servicio activo | Propuesta | T §4 Flotillas | Sin RF exigible: propuesta no ratificada | No habilitar sin decisión/diseño aprobado. |
| RN-TER-001 | Tuc-tuc opera exclusivamente dentro del municipio asignado. | Vigente | DEC-012, DEC-066 | RF-07.02 | — |
| RN-TER-002 | El municipio se describe por nombre, departamento, país y localización. | Vigente | T §1; PDF p.2 | RF-07.01 | — |
| RN-FLO-001 | Pueden operar conductores independientes o afiliados. | Vigente | DEC-002 | RF-08.01 | — |
| RN-FLO-002 | El encargado invita al conductor a su flotilla. | Vigente | DEC-015 | RF-08.02 | — |
| RN-FLO-003 | La afiliación requiere aceptación del conductor. | Vigente | DEC-015 | RF-08.03 | — |
| RN-FLO-004 | Un conductor tiene como máximo una afiliación activa. | Vigente | DEC-016 | RF-08.03 | — |
| RN-FLO-005 | Se conserva historial de pertenencia a flotillas. | Vigente | T §4 Flotillas | RF-08.04, RF-26.04 | — |
| RN-FLO-006 | Múltiples encargados autorizados | Propuesta | T §4 Flotillas | Sin RF exigible: propuesta no ratificada | No habilitar sin decisión/diseño aprobado. |
| RN-TAR-001 | Mínimo pasajeros = personas × base municipal por persona. | Vigente | DEC-026, DEC-082 | RF-09.01 | — |
| RN-TAR-002 | Mínimo encomiendas = bultos/bolsas/paquetes × base municipal por unidad. | Vigente | DEC-026, DEC-083 | RF-09.02 | — |
| RN-TAR-003 | Toda oferta o contraoferta debe ser mayor o igual al mínimo. | Vigente | DEC-091, DEC-026 | RF-09.04, RF-11.01, RF-11.02 | — |
| RN-TAR-004 | La distancia no genera recargo automático en pasajeros ni encomiendas tuc-tuc. | Vigente | DEC-090 | RF-09.05, RF-16.04 | — |
| RN-TAR-005 | Las tarifas son independientes por municipio y tipo de servicio. | Vigente | DEC-093 | RF-09.03, RF-28.01 | — |
| RN-TAR-006 | Q4 por persona es referencia configurable, no tarifa local validada. | Vigente | DEC-084 | RF-09.01 | — |
| RN-TAR-007 | Q4 por bulto es referencia configurable, no tarifa local validada. | Vigente | DEC-085 | RF-09.02 | — |
| RN-SOL-001 | La solicitud declara origen, destino, cantidad y oferta antes de negociar. | Vigente | T §1,4 Solicitudes; PDF p.2 | RF-10.01 | — |
| RN-SOL-002 | Solo conductores activos y elegibles reciben solicitudes. | Vigente | T §4 Solicitudes | RF-10.02 | Revalidar municipio, vehículo, capacidad, GPS y cupo al adjudicar; déficit/desafiliación según DEC-098/100/113, respetando condiciones contractuales. No sustituye radio de distribución pendiente por radio de protección. |
| RN-SOL-003 | Expiración de solicitud a 180 segundos como valor propuesto. | Propuesta | T §4 Solicitudes | Sin RF exigible: propuesta no ratificada | No habilitar sin decisión/diseño aprobado. |
| RN-SOL-004 | Radios y ampliación progresiva configurables | Propuesta | T §4 Solicitudes | Sin RF exigible: propuesta no ratificada | No habilitar sin decisión/diseño aprobado. |
| RN-NEG-001 | Cliente y conductor pueden emitir contraofertas en ambos sentidos. | Vigente | DEC-007, DEC-091 | RF-11.01, RF-11.02 | — |
| RN-NEG-002 | La negociación conserva historial y versiones de ofertas. | Vigente | T §3 MOD-11; T §4 Solicitudes | RF-11.03 | — |
| RN-NEG-003 | La expiración de la oferta se valida antes de aceptación. | Vigente | T §1,3 MOD-11; PDF p.2 | RF-11.04 | — |
| RN-NEG-004 | Ofertas de conductores competidores son privadas. | Vigente | T §3 MOD-11; T §4 Solicitudes | RF-11.05 | — |
| RN-NEG-005 | Expiración de oferta a 30 segundos como valor propuesto. | Propuesta | T §4 Solicitudes | Sin RF exigible: propuesta no ratificada | No habilitar sin decisión/diseño aprobado. |
| RN-ADJ-001 | La adjudicación de un servicio es exclusiva. | Vigente | T §3 MOD-12; T §4 Solicitudes | RF-12.01 | — |
| RN-ADJ-002 | Adjudicación y reserva de comisión ocurren en la misma transacción. | Vigente | DEC-019; T §4 Solicitudes; T §5 | RF-12.02 | — |
| RN-ADJ-003 | Adjudicar cierra las negociaciones competidoras del servicio. | Vigente | T §4 Solicitudes | RF-12.03 | — |
| RN-RES-001 | Se permite como máximo un servicio en ejecución. | Vigente | DEC-045 | RF-13.01 | — |
| RN-RES-002 | Se permite como máximo un siguiente servicio reservado. | Vigente | DEC-036, DEC-045 | RF-13.02 | — |
| RN-RES-003 | Estando activo, el conductor recibe solicitudes siguientes durante cualquier momento del actual. | Vigente | DEC-046 | RF-13.03 | — |
| RN-RES-004 | No se inicia el siguiente servicio antes de finalizar el actual. | Vigente | T §4 Solicitudes | RF-13.04 | — |
| RN-RES-005 | ETA del siguiente incluye restante actual, desplazamiento y transición. | Vigente | DEC-048; T §4 Solicitudes | RF-13.05 | — |
| RN-RES-006 | No se muestra etiqueta ocupado/disponible durante negociación. | Vigente | DEC-048 | RF-13.06 | — |
| RN-RES-007 | No se expone ubicación o destino del cliente anterior. | Vigente | DEC-048; T §4 GPS | RF-13.06, RF-16.03 | — |
| RN-RES-008 | Cancelación sin sanción por retraso relevante, umbral pendiente | Propuesta | T §4 Solicitudes | Sin RF exigible: propuesta no ratificada | No habilitar sin decisión/diseño aprobado. |
| RN-VIA-001 | El viaje de pasajeros inicia con PIN válido del servicio. | Vigente | DEC-018 | RF-14.01 | — |
| RN-VIA-002 | El servicio conserva estado y datos del viaje y participantes. | Vigente | T §1,4 Viaje; PDF pp.2–3 | RF-14.02, RF-14.03, RF-15.02, RF-23.08 | — |
| RN-ENC-001 | Encomiendas están incluidas en MVP. | Vigente | DEC-008 | RF-15.01, RF-15.02 | — |
| RN-ENC-002 | El pagador del transporte, remitente o destinatario, se acuerda antes de adjudicar. | Vigente | DEC-023; T §4 Encomiendas | RF-15.01 | — |
| RN-ENC-003 | El destinatario no requiere cuenta. | Vigente | DEC-037 | RF-15.03 | — |
| RN-ENC-004 | La entrega requiere PIN del destinatario. | Vigente | DEC-024 | RF-15.05 | — |
| RN-ENC-005 | PIN de entrega enviado por SMS al teléfono declarado del destinatario; no se envía anticipadamente al conductor. | Vigente | DEC-131, DEC-132, DEC-135 | RF-15.04 | Sustituye SMS opcional y distribución dependiente solo del remitente; proveedor y recuperación pendientes. |
| RN-ENC-006 | Devolución estándar por incumplimiento atribuible al destinatario al agotar entrega: recargo inicial 50% del precio original, informado antes de contratar, a cargo del remitente. | Vigente | DEC-115, DEC-116, DEC-121, DEC-122, DEC-123, DEC-147 | RF-15.06 | No exige renegociar recargo estándar; requiere llegada válida, >=7 min, contactos, notificación, agotamiento, sin entrega ni culpa del conductor. |
| RN-ENC-007 | Registrar recargo de devolución y total comercial separado de efectivo recibido; comisión sobre total conforme DEC-148, con excepción de saldo por resolver. | Vigente | DEC-123, DEC-147, DEC-148, DEC-149 | RF-15.07 | No genera deuda automática al cliente ni cobro coercitivo. |
| RN-ENC-008 | No se abandona la encomienda ante imposibilidad de entrega. | Vigente | T §4 Encomiendas | RF-15.06 | — |
| RN-ENC-009 | No se incluyen compras por encargo ni cobro del valor de mercancías. | Vigente | T §3,4 Encomiendas | RF-15.08 | — |
| RN-ENC-010 | Propuesta histórica de reserva adicional y liquidación conjunta; comisión sobre total aprobada por DEC-148, liquidación excepcional aún pendiente DEC-149. | Sustituida parcialmente | T §4 Encomiendas; DEC-148, DEC-149 | Sin RF operativo propio: antecedente sustituido o validación pendiente; consultar reglas RC4 de las decisiones citadas. | No presumir fórmula de cobro adicional con saldo insuficiente; reglas nuevas separan total comercial, cobro real e incidencia. |
| RN-GEO-001 | El conductor activo transmite ubicación. | Vigente | DEC-014; T §4 GPS | RF-16.01, RF-26.01 | — |
| RN-GEO-002 | El conductor inactivo muestra únicamente última ubicación fechada e identificada como histórica. | Vigente | DEC-014; T §4 GPS | RF-16.02, RF-26.02 | — |
| RN-GEO-003 | Desconectar la jornada detiene la transmisión GPS. | Vigente | T §3 MOD-06; T §7 POC-01 | RF-06.03 | — |
| RN-GEO-004 | El cliente asignado accede al seguimiento autorizado según fase. | Vigente | T §1,4 GPS; PDF p.1 | RF-16.03 | — |
| RN-GEO-005 | Distancia y duración son información de apoyo para negociar. | Vigente | DEC-092 | RF-13.05, RF-16.04 | — |
| RN-GEO-006 | Frecuencia GPS adaptativa según estado | Propuesta | T §4 GPS | Sin RF exigible: propuesta no ratificada | No habilitar sin decisión/diseño aprobado. |
| RN-COM-001 | Chat del servicio está limitado a participantes autorizados. | Vigente | T §1,3 MOD-17 | RF-17.01, RF-17.02 | — |
| RN-COM-002 | Notas de voz y llamadas IP están fuera del MVP. | Vigente | T §1,3 MOD-17 | RF-17.03 | — |
| RN-NOT-001 | Los eventos generan notificaciones a usuarios autorizados. | Vigente | T §3 MOD-18 | RF-18.01 | — |
| RN-NOT-002 | Ante falla push se recupera el estado verdadero desde API. | Vigente | T §3 MOD-18 | RF-18.02 | — |
| RN-SAL-001 | El cliente paga efectivo directamente al conductor. | Vigente | DEC-011 | RF-19.05 | — |
| RN-SAL-002 | La comisión de plataforma se obtiene de saldo prepago. | Vigente | DEC-019; T §4 Saldo | RF-19.05 | — |
| RN-SAL-003 | Existen cuenta individual y cuenta de flotilla. | Vigente | DEC-003; T §4 Saldo | RF-19.01 | — |
| RN-SAL-004 | Se distinguen fondos personales y aportes de flotilla. | Vigente | DEC-022, DEC-028; T §4 Saldo | RF-19.02 | — |
| RN-SAL-005 | Se consume aporte de flotilla antes que saldo personal. | Vigente | DEC-028 | RF-19.03 | — |
| RN-SAL-006 | Saldo disponible insuficiente impide nueva adjudicación. | Vigente | T §4 Saldo | RF-12.02, RF-19.04, RF-22.02 | — |
| RN-SAL-007 | No se permite doble gasto ni saldo negativo por concurrencia. | Vigente | T §3 MOD-19; T §7 POC-06 | RF-19.04 | — |
| RN-SAL-008 | FIFO dentro de procedencia | Propuesta | T §4 Saldo | Sin RF exigible: propuesta no ratificada | No habilitar sin decisión/diseño aprobado. |
| RN-SAL-009 | Ledger de doble partida como diseño candidato. | Propuesta | T §4 Saldo | Sin RF exigible: propuesta no ratificada | No habilitar sin decisión/diseño aprobado. |
| RN-SAL-010 | Lotes de fondos como diseño candidato. | Propuesta | T §4 Saldo | Sin RF exigible: propuesta no ratificada | No habilitar sin decisión/diseño aprobado. |
| RN-SAL-011 | Movimientos compensatorios como diseño candidato. | Propuesta | T §4 Saldo | Sin RF exigible: propuesta no ratificada | No habilitar sin decisión/diseño aprobado. |
| RN-REC-001 | La recarga mínima individual es Q25. | Vigente | DEC-021 | RF-20.01 | — |
| RN-REC-002 | Se ofrece pasarela desde lanzamiento, con proveedor condicionado. | Vigente | DEC-009, DEC-055 | RF-20.01 | — |
| RN-REC-003 | Solo confirmación autenticada del backend con monto y referencia válidos permite acreditar. | Vigente | T §4 Saldo; T §7 POC-05 | RF-20.03, RF-20.05 | — |
| RN-REC-004 | Un pago confirmado se acredita una única vez. | Vigente | T §3 MOD-20; T §7 POC-05 | RF-20.04 | — |
| RN-REC-005 | La recarga no es automáticamente comisión devengada. | Vigente | T §4 Saldo | RF-20.05 | — |
| RN-REC-006 | El checkout es alojado; plataforma no captura datos de tarjeta. | Vigente | T §4 Saldo | RF-20.02 | — |
| RN-TRA-001 | La flotilla puede distribuir saldo y efectuar recargas directas. | Vigente | DEC-003 | RF-21.01 | — |
| RN-TRA-002 | La transferencia conserva total y procedencia de fondos. | Vigente | T §3 MOD-21; T §7 POC-06 | RF-21.01, RF-21.03 | — |
| RN-TRA-003 | Al desafiliarse se devuelve solo aporte de flotilla no consumido. | Vigente | DEC-022 | RF-21.02, RF-21.03 | — |
| RN-TRA-004 | Fondos comprometidos se resuelven antes de su devolución. | Vigente | T §4 Saldo | RF-21.02, RF-21.03 | — |
| RN-TRA-005 | Retornar aporte libre de flotilla a su cuenta interna al terminar desafiliación, sin retiro de efectivo y preservando fondos personales. | Vigente | DEC-114 | RF-21.03 | Compromisos se liquidan antes; seguimiento se revoca al finalizar afiliación. |
| RN-TRA-006 | La devolución al desafiliarse conserva íntegro el saldo personal. | Vigente | T §4 Saldo | RF-21.02, RF-21.03 | — |
| RN-FIN-001 | Comisión inicial = 5% configurable del precio final acordado. | Vigente | DEC-010; T §4 Tarifas | RF-22.01, RF-28.02 | — |
| RN-FIN-002 | Se reservan fondos concretos al adjudicar. | Vigente | DEC-019; T §4 Saldo | RF-22.02 | — |
| RN-FIN-003 | En finalización normal se cobra exactamente la comisión reservada, incluso con reclamo; cierre por incomparecencia verificada del cliente libera reserva sin comisión. | Vigente | DEC-019, DEC-096, DEC-156 | RF-14.03, RF-22.03 | No equiparar finalización normal, interrupción y fin de compromiso por ausencia; excepción financiera de devolución pendiente. |
| RN-FIN-004 | Cobro y liberación son idempotentes y mutuamente consistentes. | Vigente | T §3 MOD-22; T §7 POC-06 | RF-14.03, RF-22.03, RF-22.04, RF-23.03 | — |
| RN-FIN-005 | Sin adjudicación no hay reserva ni comisión. | Vigente | T §4 Viaje | RF-22.05 | — |
| RN-CAN-001 | Cliente que cancela injustificadamente antes de inicio no genera deuda. | Vigente | DEC-029, DEC-042 | RF-23.01 | — |
| RN-CAN-002 | Cancelación injustificada cliente libera reserva financiera. | Vigente | DEC-042 | RF-22.04, RF-23.03 | — |
| RN-CAN-003 | Cancelación injustificada cliente se evalúa para advertencias/restricciones. | Vigente | DEC-042 | RF-23.02 | — |
| RN-CAN-004 | No hay compensación económica por cancelación cliente en MVP. | Vigente | DEC-042 | RF-23.01 | — |
| RN-CAN-005 | Incumplimiento/cancelación conductor tras adjudicación cobra solo equivalente comisión. | Vigente | DEC-031, DEC-043 | RF-23.04 | — |
| RN-CAN-006 | Cancelación conductor por emergencia mantiene cargo equivalente comisión. | Condicionada | DEC-044; DEC-110, DEC-156 | RF-23.05 | Condición legal/seguridad vigente; jamás exige continuar inseguro. Incomparecencia verificada del cliente no es cancelación atribuible al conductor: liberar reserva sin comisión. |
| RN-CAN-007 | Gracia de 30 s desde adjudicación de servidor, solo antes de inicio y fuera del radio de protección inicial 500 m. | Vigente | DEC-034, DEC-106, DEC-107, DEC-150, DEC-152 | RF-23.06 | A los 30 s completos termina gracia; a distancia igual al radio se bloquea ordinaria. |
| RN-CAN-008 | Antes de inicio, dentro del radio se bloquea ordinaria; fuera del radio se permite durante gracia o, agotada, solo si plazo de llegada se ha superado. Después de inicio ordinaria bloqueada. | Vigente | DEC-049, DEC-150, DEC-151, DEC-152, DEC-153, DEC-154 | RF-23.07 | Distancia al punto de recogida acordado, no al teléfono móvil. ETA dinámico no amplía plazo fijado. |
| RN-CAN-009 | Siempre se permite interrupción por seguridad, emergencia o desacuerdo. | Vigente | DEC-049, DEC-109, DEC-110, DEC-157 | RF-23.05, RF-23.08 | Asistencia excepcional por bloqueo injustificado/GPS/emergencia; interrupción segura disponible al margen del bloqueo ordinario. |
| RN-CAN-010 | Antecedente: PIN como umbral de bloqueo ordinario; sustituido por proximidad y plazo DEC-150–157. | Sustituida | DEC-049, DEC-108; DEC-150, DEC-151, DEC-130 | Sin RF operativo propio: antecedente sustituido o validación pendiente; consultar reglas RC4 de las decisiones citadas. | PIN exclusivamente formaliza inicio; no origina el bloqueo previo. |
| RN-CAN-011 | Cancelación válida en gracia y fuera del radio libera reserva sin sanción; no se aplica a cancelación bloqueada ni genera deuda. | Vigente | DEC-106, DEC-107, DEC-150, DEC-152 | RF-23.06 | Idempotencia y exclusión con inicio/cobro; asistencia segura no se bloquea. |
| RN-CAN-012 | Comisión en interrupción sobre pactado según matriz propuesta | Propuesta | T §4 Viaje | Sin RF exigible: propuesta no ratificada | No habilitar sin decisión/diseño aprobado. |
| RN-CAL-001 | Calificación mutua usa estrellas 1–5 y comentario. | Vigente | DEC-040; T §1 PDF p.3 | RF-24.01 | — |
| RN-CAL-002 | Sanciones ordinarias por eventos verificados/deduplicados en ventana inicial 30 días: advertencia informativa, formal, 2 h, 24 h, 72 h, revisión administrativa; escala configurable. | Vigente | DEC-041, DEC-047, DEC-140, DEC-141, DEC-142 | RF-23.02, RF-24.02 | Suspensión indefinida exige administrador autorizado, motivo/evidencia/notificación/auditoría; no impide operaciones de seguridad DEC-143/144. |
| RN-CAL-003 | Un reporte unilateral o GPS aislado no basta para sanción como infracción probada. | Vigente | DEC-047; T §4 Viaje | RF-24.02, RF-25.02 | — |
| RN-CAL-004 | Publicación de calificación a doble ciego como propuesta. | Propuesta | T §4 Viaje | Sin RF exigible: propuesta no ratificada | No habilitar sin decisión/diseño aprobado. |
| RN-CAL-005 | Ventana de feedback de 48 horas como propuesta. | Propuesta | T §4 Viaje | Sin RF exigible: propuesta no ratificada | No habilitar sin decisión/diseño aprobado. |
| RN-INC-001 | Los reportes son privados y permiten evidencia. | Vigente | DEC-040; T §3 MOD-25 | RF-25.01 | — |
| RN-INC-002 | Las controversias se someten a revisión administrativa. | Vigente | DEC-047 | RF-25.02 | — |
| RN-SUP-001 | Encargado supervisa únicamente su flotilla. | Vigente | T §4 Flotillas/GPS | RF-02.02, RF-26.01, RF-26.02, RF-26.03 | — |
| RN-SUP-002 | Desafiliación retira acceso de seguimiento operativo al encargado. | Vigente | T §4 GPS | RF-26.04 | — |
| RN-SUP-003 | Supervisión ofrece estadísticas individuales y generales, gráficos y estados de subordinados. | Vigente | T §1,3 MOD-26; PDF p.1 | RF-26.03 | — |
| RN-REP-001 | Reportes filtran municipio, flotilla y período respetando permisos. | Vigente | T §1,3 MOD-27; PDF p.1 | RF-27.01 | — |
| RN-REP-002 | Exportación requiere permisos del ámbito de datos. | Vigente | T §1,3 MOD-27; PDF p.1 | RF-27.02 | — |
| RN-ADM-001 | Solo administrador general autorizado establece tarifas. | Vigente | DEC-035 | RF-28.01 | — |
| RN-ADM-002 | Solo administrador general autorizado establece comisiones. | Vigente | DEC-035 | RF-28.02 | — |
| RN-ADM-003 | Las acciones de administración conservan trazabilidad. | Vigente | T §3 MOD-28 | RF-28.03 | Auditoría de políticas DEC-079 ratificada; campos, permisos y retención técnica se precisan en BATCH 01. |
| RN-POL-001 | Motor de configuración de políticas | Vigente | DEC-074 | RF-28.04 | Ratificada expresamente por el PO en BATCH 00.4.2; diseño BATCH 01, no implementada. |
| RN-POL-002 | Jerarquía municipio+servicio > municipio > global | Vigente | DEC-075 | RF-28.05 | Ratificada expresamente por el PO en BATCH 00.4.2; diseño BATCH 01, no implementada. |
| RN-POL-003 | Versionamiento de políticas y tarifas | Vigente | DEC-076 | RF-28.06 | Ratificada expresamente por el PO en BATCH 00.4.2; diseño BATCH 01, no implementada. |
| RN-POL-004 | Snapshot de condiciones comerciales históricas por servicio | Vigente | DEC-077 | RF-22.06, RF-28.07 | Ratificada expresamente por el PO en BATCH 00.4.2; diseño BATCH 01, no implementada. |
| RN-POL-005 | Feature flags para activación progresiva | Vigente | DEC-078 | RF-28.08 | Ratificada expresamente por el PO en BATCH 00.4.2; diseño BATCH 01, no implementada. |
| RN-POL-006 | Auditoría de cambios de políticas con autor/fecha/motivo/valores | Vigente | DEC-079 | RF-28.09 | Ratificada expresamente por el PO en BATCH 00.4.2; diseño BATCH 01, no implementada. |
| RN-POL-007 | Procedimiento formal de gestión de cambios | Vigente | DEC-080 | RF-28.10 | Ratificada expresamente por el PO en BATCH 00.4.2; diseño BATCH 01, no implementada. |
| RN-POL-008 | Vigencia programada de políticas | Vigente | DEC-081 | RF-28.11 | Ratificada expresamente por el PO en BATCH 00.4.2; diseño BATCH 01, no implementada. |
| RN-PEN-001 | Factibilidad y contrato de absorción inicial del costo por plataforma aún deben validarse; capacidad configurable aprobada. | Pendiente | DEC-020, DEC-104, DEC-105 | Sin RF operativo propio: antecedente sustituido o validación pendiente; consultar reglas RC4 de las decisiones citadas. | Condición, no quién absorbe como decisión comercial desconocida. |
| RN-PEN-002 | Compensaciones legales/excepcionales permanecen sujetas a revisión; no hay compensación automática financiada por plataforma en MVP. | Pendiente | DEC-032, DEC-111 | Sin RF operativo propio: antecedente sustituido o validación pendiente; consultar reglas RC4 de las decisiones citadas. | Sin limitar derechos legales; no inventar montos. |
| RN-PEN-003 | Pendiente histórico de redondeo resuelto comercialmente por dos decimales y ROUND_HALF_UP. | Sustituida | DEC-094, DEC-095, DEC-096 | Sin RF operativo propio: antecedente sustituido o validación pendiente; consultar reglas RC4 de las decisiones citadas. | Diseño/validación financiera pendientes; no regla de redondeo abierta. |
| RN-PEN-004 | Límites de peso de encomiendas sin definir. | Pendiente | T §4 Encomiendas | Sin RF: definición pendiente | PEN-09 |
| RN-PEN-005 | Validación contractual/legal de política aprobada condicionada de contracargos y atribución de déficit permanece abierta. | Pendiente | DEC-099, DEC-100, DEC-101, DEC-102, DEC-103 | Sin RF operativo propio: antecedente sustituido o validación pendiente; consultar reglas RC4 de las decisiones citadas. | No ejecutar como facultad incondicionada. |
| RN-PEN-006 | Retención de posiciones GPS sin definir. | Pendiente | T §4 GPS | Sin RF: definición pendiente | PEN-14 |
| RN-PEN-007 | Tránsito por otro municipio sin política definida. | Pendiente | T §4 GPS | Sin RF: definición pendiente | PEN-15 |
| RN-PEN-008 | Congelación de negociación abierta resuelta comercialmente al publicar solicitud vigente; contrato técnico aún pendiente. | Sustituida | DEC-097, DEC-098 | Sin RF operativo propio: antecedente sustituido o validación pendiente; consultar reglas RC4 de las decisiones citadas. | Versiones e historia se preservan; seguridad inmediata no se congela. |
| RN-PEN-009 | Límites de dimensiones de encomiendas sin definir. | Pendiente | T §4 Encomiendas | Sin RF: definición pendiente | PEN-09 |
| RN-PEN-010 | Manejo de diferencias de carga declarada sin definir. | Pendiente | T §4 Encomiendas | Sin RF: definición pendiente | PEN-09 |
| RN-PEN-011 | Artículos prohibidos sin definir. | Pendiente | T §4 Encomiendas | Sin RF: definición pendiente | PEN-09 |
| RN-PEN-012 | Custodia de encomiendas sin definir. | Pendiente | T §4 Encomiendas | Sin RF: definición pendiente | PEN-09 |
| RN-PEN-013 | Responsabilidad sobre encomiendas sin definir. | Pendiente | T §4 Encomiendas | Sin RF: definición pendiente | PEN-09 |
| RN-PEN-014 | Retención de chat sin definir. | Pendiente | T §4 GPS | Sin RF: definición pendiente | PEN-14 |
| RN-PEN-015 | Permisos históricos detallados sin definir. | Pendiente | T §4 GPS | Sin RF: definición pendiente | PEN-14 |
| RN-PEN-016 | Validación contractual/legal de regularización de déficit aún pendiente; decisión comercial condicionada DEC-099–103 documentada. | Pendiente | DEC-099, DEC-100, DEC-101, DEC-102, DEC-103 | Sin RF operativo propio: antecedente sustituido o validación pendiente; consultar reglas RC4 de las decisiones citadas. | No confundir déficit económico con sobregiro por concurrencia. |
| RN-HIS-001 | Precio sugerido automático por base y distancia municipal. | Sustituida | DEC-006 | Sin RF ejecutable: antecedente sustituido | Sustituida por RN-TAR-001, RN-TAR-002 y RN-TAR-004; no implementar recargo automático. |
| RN-HIS-002 | Penalización económica adicional por etapa. | Sustituida | DEC-025 | Sin RF ejecutable: antecedente sustituido | Prevalecen RN-CAN-001–006. |
| RN-HIS-003 | Compensar conductor mediante penalización al cliente. | Sustituida | DEC-030 | Sin RF ejecutable: antecedente sustituido | Prevalece RN-CAN-004. |
| RN-HIS-004 | Montos fijos por municipio y etapa como penalización adicional. | Sustituida parcialmente | DEC-033 | Sin RF ejecutable: antecedente sustituido | No activar extra; parte futura pendiente. |
| RN-FUT-001 | Transporte privado por flete completo. | Vigente futuro | DEC-086 | Sin RF MVP: fuera de alcance | Fuera MVP. |
| RN-FUT-002 | Capacidad determina elegibilidad del transporte privado, no precio por pasajero. | Vigente futuro | DEC-087 | Sin RF MVP: fuera de alcance | Fuera MVP. |
| RN-FUT-003 | Tarifa diferenciada por categoría transporte privado. | Vigente futuro | DEC-088 | Sin RF MVP: fuera de alcance | Fuera MVP. |
| RN-FIN-006 | Importes monetarios con dos decimales y aritmética exacta, sin cálculos financieros mediante punto flotante binario. | Vigente | DEC-094 | RF-22.01, RF-22.07 | Ratificación comercial; diseño/validación posteriores. |
| RN-FIN-007 | Redondeo comercial al centavo más cercano, ROUND_HALF_UP. | Vigente | DEC-095 | RF-22.01, RF-22.07 | Ratificación comercial; diseño/validación posteriores. |
| RN-FIN-008 | Calcular, redondear y reservar la comisión al adjudicar. Cobrar exactamente el importe reservado en la finalización normal. Reversiones basadas en los importes originales. | Vigente | DEC-096 | RF-12.02, RF-22.01, RF-22.02, RF-22.03, RF-22.07 | Ratificación comercial; diseño/validación posteriores. |
| RN-POL-009 | Congelar las políticas comerciales al publicar la solicitud. Mantener su versión durante negociación, adjudicación y ejecución mientras la solicitud permanezca vigente. | Vigente | DEC-097 | RF-11.03, RF-22.06, RF-28.07, RF-28.12 | Ratificación comercial; diseño/validación posteriores. |
| RN-IAM-004 | Las restricciones de seguridad y suspensiones podrán aplicarse inmediatamente, sin quedar congeladas con las políticas comerciales. | Vigente | DEC-098 | RF-03.03, RF-10.02, RF-28.08, RF-28.12 | Ratificación comercial; diseño/validación posteriores. |
| RN-SAL-012 | Registrar déficits financieros de forma independiente cuando exista un contracargo confirmado. | Condicionada | DEC-099 | RF-19.06, RF-20.05 | C: decisión comercial aprobada condicionada a validación contractual y legal; diseño/implementación no ejecutados |
| RN-SAL-013 | Restringir nuevas adjudicaciones mientras exista déficit atribuible al responsable financiero. No impedir la finalización segura de servicios existentes. | Condicionada | DEC-100 | RF-10.02, RF-19.04, RF-19.07 | C: decisión comercial aprobada condicionada a validación contractual y legal; diseño/implementación no ejecutados |
| RN-REC-007 | Aplicar prioritariamente las nuevas recargas del responsable financiero a la regularización de su déficit. | Condicionada | DEC-101 | RF-20.04, RF-20.06 | C: decisión comercial aprobada condicionada a validación contractual y legal; diseño/implementación no ejecutados |
| RN-SAL-014 | Separar responsabilidades personales y de flotilla. No utilizar automáticamente saldo personal para cubrir contracargos atribuibles a la flotilla. | Condicionada | DEC-102 | RF-19.02, RF-19.06, RF-19.07, RF-20.06, RF-21.01 | C: decisión comercial aprobada condicionada a validación contractual y legal; diseño/implementación no ejecutados |
| RN-FIN-009 | Ajustes financieros manuales sujetos a autorización específica, evidencia, justificación y auditoría. Soporte ordinario no puede modificar saldos. | Condicionada | DEC-103 | RF-22.10, RF-25.02 | C: decisión comercial aprobada condicionada a validación contractual y legal; diseño/implementación no ejecutados |
| RN-REC-008 | Política configurable de absorción de costos de pasarela. | Vigente | DEC-104 | RF-20.01, RF-20.07 | Ratificación comercial; diseño/validación posteriores. |
| RN-REC-009 | La plataforma absorberá inicialmente los costos de procesamiento de recargas, sujeto a factibilidad económica y contractual. | Condicionada | DEC-105 | RF-20.04, RF-20.07 | C: absorción inicial por plataforma sujeta a factibilidad económica y contractual |
| RN-CAN-013 | Período de gracia de 30 segundos desde la adjudicación registrada por servidor, disponible únicamente mientras el conductor permanezca fuera del radio de protección (inicial 500 m). | Vigente | DEC-106 | RF-23.06 | Ratificación comercial; diseño/validación posteriores. |
| RN-CAN-014 | Antes del inicio, cancelación durante la gracia sin sanción y con liberación de reserva solo fuera del radio; después de la gracia exige plazo de llegada superado y distancia mayor que el radio, simultáneamente. Motivo y reincidencia se evalúan conforme a la política aplicable. | Vigente | DEC-107 | RF-23.01, RF-23.03, RF-23.06 | Ratificación comercial; diseño/validación posteriores. |
| RN-CAN-015 | Validación del PIN como límite de cancelación ordinaria del viaje de pasajeros. | Sustituida | DEC-108 | Sin RF operativo: decisión histórica sustituida por DEC-150–157. | S: sustituida por DEC-150–157; se conserva la decisión histórica PIN como umbral, sin vigencia operativa |
| RN-CAN-016 | Diferenciar cancelación, interrupción y finalización anticipada acordada. | Vigente | DEC-109 | RF-14.03, RF-23.08, RF-23.11 | Ratificación comercial; diseño/validación posteriores. |
| RN-CAN-017 | Prioridad de interrupción segura sobre cobros, sanciones y disputas económicas. | Vigente | DEC-110 | RF-23.05, RF-23.08, RF-23.11 | Ratificación comercial; diseño/validación posteriores. |
| RN-CAN-018 | No establecer compensaciones monetarias automáticas financiadas por la plataforma en el MVP, sin limitar derechos legales. | Vigente | DEC-111 | RF-23.01 | Ratificación comercial; diseño/validación posteriores. |
| RN-FLO-007 | Desafiliación iniciada por conductor o encargado autorizado, sin requerir consentimiento de la contraparte. | Vigente | DEC-112 | RF-08.04, RF-08.05 | Ratificación comercial; diseño/validación posteriores. |
| RN-FLO-008 | Estado de desafiliación pendiente mientras se liquidan compromisos existentes. Bloquear nuevas adjudicaciones y transferencias de flotilla durante el proceso. Permitir resolver servicios previamente adjudicados. | Vigente | DEC-113 | RF-08.05, RF-10.02, RF-21.01 | Ratificación comercial; diseño/validación posteriores. |
| RN-TRA-007 | Devolver fondos no consumidos de flotilla a su cuenta interna, sin retiro de efectivo. Conservar fondos personales y procedencia financiera. Revocar seguimiento en tiempo real al finalizar la afiliación. | Vigente | DEC-114 | RF-08.05, RF-21.02, RF-21.03, RF-26.04 | Ratificación comercial; diseño/validación posteriores. |
| RN-ENC-011 | Devolución obligatoria de encomienda al origen al agotarse las instancias de entrega por ausencia o incumplimiento atribuible al destinatario. | Vigente | DEC-115 | RF-15.06, RF-15.09 | Ratificación comercial; diseño/validación posteriores. |
| RN-ENC-012 | Recargo de devolución equivalente inicialmente al 50% del precio original acordado. Sustituye la propuesta de negociar libremente el importe adicional en estos casos. | Vigente | DEC-116 | RF-15.06, RF-15.07, RF-22.08 | Ratificación comercial; diseño/validación posteriores. |
| RN-INC-003 | Escalar a soporte los incidentes de entrega o devolución no resueltos. No abandonar paquetes ni simular entregas. | Vigente | DEC-117 | RF-15.06, RF-15.09, RF-25.02 | Ratificación comercial; diseño/validación posteriores. |
| RN-VEH-005 | Capacidad de carga configurable según vehículo autorizado. | Vigente | DEC-118 | RF-05.03, RF-15.11 | Ratificación comercial; diseño/validación posteriores. |
| RN-ENC-013 | Renegociación previa al transporte cuando existan paquetes adicionales no declarados. Recalcular mínimo, obtener aceptación de ambas partes y verificar actualización de reserva. Rechazar carga insegura. | Vigente | DEC-119 | RF-10.01, RF-15.01, RF-15.11 | Ratificación comercial; diseño/validación posteriores. |
| RN-ENC-014 | Política de mercancías prohibidas, custodia y responsabilidad sujeta a validación legal. | Condicionada | DEC-120 | RF-15.01 | C: mercancías prohibidas, custodia y responsabilidad sujetas a validación legal |
| RN-ENC-015 | Tiempo inicial de espera de siete minutos en el punto de entrega. | Vigente | DEC-121 | RF-15.06, RF-15.09 | Ratificación comercial; diseño/validación posteriores. |
| RN-ENC-016 | Notificación obligatoria al remitente e intentos de contacto antes de iniciar devolución por entrega fallida. | Vigente | DEC-122 | RF-15.06, RF-15.09 | Ratificación comercial; diseño/validación posteriores. |
| RN-ENC-017 | El remitente será responsable del recargo de devolución. | Vigente | DEC-123 | RF-15.07, RF-22.08 | Ratificación comercial; diseño/validación posteriores. |
| RN-VEH-006 | Máximo comercial de cuatro pasajeros por mototaxi, excluyendo al piloto. Distribución planteada de tres pasajeros atrás y uno adelante, exclusivamente cuando la capacidad homologada, normativa y seguridad de la unidad lo permitan. Aplicar siempre el menor límite entre cuatro y la capacidad legal autorizada. | Condicionada | DEC-124 | RF-05.03, RF-09.01 | V condicionado a homologación, normativa y seguridad de la unidad; menor entre cuatro y capacidad legal autorizada |
| RN-IAM-005 | PIN de cuatro dígitos generado mediante mecanismo criptográficamente seguro en el servidor. | Vigente | DEC-125 | RF-01.03, RF-14.01, RF-15.05 | Ratificación comercial; diseño/validación posteriores. |
| RN-IAM-006 | PIN de uso único vinculado a servicio y operación. | Vigente | DEC-126 | RF-01.03, RF-14.01, RF-15.05 | Ratificación comercial; diseño/validación posteriores. |
| RN-IAM-007 | Cinco intentos fallidos consecutivos y bloqueo temporal inicial de cinco minutos. Diseñar adicionalmente controles acumulativos contra abuso. | Vigente | DEC-127 | RF-01.03, RF-14.01, RF-15.05 | Ratificación comercial; diseño/validación posteriores. |
| RN-IAM-008 | Validación del PIN exclusivamente en el servidor, almacenamiento protegido y prohibición de exposición anticipada al conductor. | Vigente | DEC-128 | RF-01.03, RF-14.01, RF-15.05 | Ratificación comercial; diseño/validación posteriores. |
| RN-VIA-003 | Envío del PIN de inicio al teléfono registrado del pasajero solicitante. | Vigente | DEC-129 | RF-01.03, RF-14.01 | Ratificación comercial; diseño/validación posteriores. |
| RN-VIA-004 | El pasajero proporciona el PIN al conductor en el punto de recogida; validarlo formaliza el inicio. El PIN no determina el bloqueo previo de cancelación ordinaria, regido por DEC-150–157. | Vigente | DEC-130 | RF-01.03, RF-14.01 | Ratificación comercial; diseño/validación posteriores. |
| RN-ENC-018 | Envío mediante SMS del PIN de entrega de encomienda al teléfono declarado del destinatario. | Vigente | DEC-131 | RF-01.03, RF-15.04 | Ratificación comercial; diseño/validación posteriores. |
| RN-ENC-019 | El destinatario no requiere cuenta registrada ni aplicación instalada. | Vigente | DEC-132 | RF-01.03, RF-15.03 | Ratificación comercial; diseño/validación posteriores. |
| RN-ENC-020 | PIN independiente de devolución enviado al teléfono registrado del remitente. | Vigente | DEC-133 | RF-01.03, RF-15.07, RF-15.10 | Ratificación comercial; diseño/validación posteriores. |
| RN-ENC-021 | Invalidar PIN de entrega al autorizar devolución. | Vigente | DEC-134 | RF-01.03, RF-15.05, RF-15.10 | Ratificación comercial; diseño/validación posteriores. |
| RN-ENC-022 | Formulario de encomiendas con nombre, teléfono y ubicación del destinatario. Incluir origen, responsable de pago, oferta económica y aceptación informada de condiciones. | Vigente | DEC-135 | RF-15.01, RF-15.11 | Ratificación comercial; diseño/validación posteriores. |
| RN-ENC-023 | Declaración obligatoria de cantidad, descripción general y tamaño aproximado de paquetes, bolsas o bultos. Peso, fotografías e indicaciones especiales opcionales. | Vigente | DEC-136 | RF-15.01, RF-15.11 | Ratificación comercial; diseño/validación posteriores. |
| RN-IAM-009 | Principio de mínimo privilegio y autorización por recurso, operación y fase. | Vigente | DEC-137 | RF-02.01, RF-02.02, RF-02.03, RF-04.03, RF-07.01, RF-16.03, RF-27.02 | Ratificación comercial; diseño/validación posteriores. |
| RN-IAM-010 | Aislamiento de información entre flotillas, incluyendo prohibición de consultar fondos personales de conductores sin facultad específica. | Vigente | DEC-138 | RF-02.02, RF-02.03, RF-19.01, RF-26.03 | Ratificación comercial; diseño/validación posteriores. |
| RN-IAM-011 | Políticas de retención sujetas a revisión legal. Referencias iniciales: GPS detallado 30 días, rutas resumidas 90 días, conversaciones 90 días, evidencias de incidentes un año o hasta resolver el caso. No tratar estas referencias como plazos legales certificados. Definir retención contable y fiscal conforme a normativa. | Condicionada | DEC-139 | RF-16.02, RF-17.02, RF-25.01, RF-28.09, RF-28.13 | C: referencias de retención sujetas a revisión legal; no plazos legales certificados |
| RN-CAL-006 | Sanciones progresivas por incumplimientos verificados, con deduplicación de eventos y posibilidad de revisión. | Vigente | DEC-140 | RF-03.03, RF-23.02, RF-24.02, RF-24.03 | Ratificación comercial; diseño/validación posteriores. |
| RN-CAL-007 | Ventana inicial configurable de reincidencia de 30 días. | Vigente | DEC-141 | RF-24.02, RF-24.03 | Ratificación comercial; diseño/validación posteriores. |
| RN-CAL-008 | Escala ordinaria: primera falta advertencia informativa; segunda advertencia formal; tercera suspensión 2 horas; cuarta 24 horas; quinta 72 horas; sexta suspensión pendiente de revisión administrativa. | Vigente | DEC-142 | RF-24.02, RF-24.03 | Ratificación comercial; diseño/validación posteriores. |
| RN-CAL-009 | Administrador autorizado puede imponer suspensión indefinida, sin recorrer necesariamente los niveles ordinarios, con motivo, evidencia, notificación y auditoría. | Vigente | DEC-143 | RF-24.02, RF-24.03 | Ratificación comercial; diseño/validación posteriores. |
| RN-CAL-010 | Revisión administrativa y posibilidad de levantar sanciones. No eliminar automáticamente cuentas, historial ni saldos. Las restricciones no impiden completar operaciones de seguridad. | Vigente | DEC-144 | RF-24.02, RF-24.03, RF-25.02 | Ratificación comercial; diseño/validación posteriores. |
| RN-ENC-024 | Cronómetro de siete minutos controlado por servidor desde llegada válida al destino, considerando proximidad y precisión GPS. | Vigente | DEC-145 | RF-15.06, RF-15.09 | Ratificación comercial; diseño/validación posteriores. |
| RN-ENC-025 | Evidencia de llegada, espera e intentos de comunicación con destinatario y remitente. | Vigente | DEC-146 | RF-15.06, RF-15.09 | Ratificación comercial; diseño/validación posteriores. |
| RN-ENC-026 | Recargo de devolución configurable por municipio y tipo de servicio, informado al remitente antes de contratar. Aplicar la política comercial correspondiente a la solicitud. | Vigente | DEC-147 | RF-15.06, RF-15.07, RF-22.08 | Ratificación comercial; diseño/validación posteriores. |
| RN-FIN-010 | Comisión de plataforma sobre importe total del servicio, incluyendo recargo autorizado de devolución. | Vigente | DEC-148 | RF-15.07, RF-22.01, RF-22.08 | Ratificación comercial; diseño/validación posteriores. |
| RN-FIN-011 | Insuficiencia de saldo no impedirá devolución segura del paquete. Registrar incidencia financiera; liquidación excepcional sigue pendiente. | Vigente | DEC-149 | RF-15.06, RF-22.09 | V para devolución segura; liquidación financiera excepcional pendiente |
| RN-CAN-019 | Bloqueo de cancelación ordinaria cuando el conductor se encuentra dentro del radio de proximidad. | Vigente | DEC-150 | RF-23.06, RF-23.07, RF-23.09 | Ratificación comercial; diseño/validación posteriores. |
| RN-CAN-020 | Finalizado el período de gracia, la cancelación ordinaria únicamente se permite cuando se ha superado el tiempo límite de llegada y el conductor permanece fuera del radio de proximidad. | Vigente | DEC-151 | RF-23.07 | Ratificación comercial; diseño/validación posteriores. |
| RN-CAN-021 | Radio inicial de proximidad de 500 metros, configurable por municipio y tipo de servicio. | Vigente | DEC-152 | RF-23.07, RF-23.09 | Ratificación comercial; diseño/validación posteriores. |
| RN-RES-009 | Tiempo límite de llegada establecido al adjudicar el servicio, independiente del ETA dinámico. No se amplía automáticamente. | Vigente | DEC-153 | RF-12.04, RF-13.05, RF-23.07 | Ratificación comercial; diseño/validación posteriores. |
| RN-GEO-007 | Verificación de proximidad y llegada efectiva mediante GPS y servidor. | Vigente | DEC-154 | RF-16.01, RF-23.07, RF-23.09 | Ratificación comercial; diseño/validación posteriores. |
| RN-CAN-022 | Período de espera de siete minutos ante incomparecencia del pasajero, contado desde la llegada efectiva verificada. | Vigente | DEC-155 | RF-23.03, RF-23.10 | Ratificación comercial; diseño/validación posteriores. |
| RN-CAN-023 | Liberación de la comisión reservada ante incomparecencia verificada del cliente. | Vigente | DEC-156 | RF-22.04, RF-23.03, RF-23.10 | Ratificación comercial; diseño/validación posteriores. |
| RN-CAN-024 | Mecanismo excepcional de asistencia ante bloqueos injustificados, fallos de GPS, emergencias o riesgos de seguridad. | Vigente | DEC-157 | RF-23.08, RF-23.11 | Ratificación comercial; diseño/validación posteriores. |

## Equivalencia histórica RC1/RC2 (no catálogo operativo adicional)

Las tablas siguientes documentan aliases/correcciones anteriores; el catálogo RC4 anterior prevalece y sus estados son actuales.


La equivalencia reconstruye el significado de la fila histórica, no conserva sus enlaces RF erróneos. Las reglas sin antecedente RN numérico se incorporan desde T/PDF con su origen, no como nueva facultad.

| Alias RC1 | RN individuales equivalentes RC2 | Corrección |
|---|---|---|
| RN-001 | RN-TAR-001, RN-TAR-002, RN-TAR-003, RN-TAR-004, RN-TAR-005, RN-TAR-006, RN-TAR-007, RN-SOL-001, RN-NEG-001, RN-GEO-005, RN-ADM-001, RN-HIS-001 | Consultar RF de cada regla; alias no ejecutable |
| RN-002 | RN-TER-001, RN-SOL-002 | Consultar RF de cada regla; alias no ejecutable |
| RN-003 | RN-VEH-001, RN-VEH-002, RN-VEH-003, RN-JOR-001, RN-JOR-002, RN-JOR-003, RN-JOR-004, RN-FLO-001, RN-FLO-002, RN-FLO-003, RN-FLO-004, RN-FLO-005, RN-SUP-001, RN-SUP-002 | Consultar RF de cada regla; alias no ejecutable |
| RN-004 | RN-SAL-001, RN-SAL-002, RN-SAL-003, RN-FIN-001, RN-FIN-003, RN-ADM-002, RN-ADM-003 | Consultar RF de cada regla; alias no ejecutable |
| RN-005 | RN-ADJ-001, RN-ADJ-002, RN-SAL-002, RN-SAL-004, RN-SAL-005, RN-SAL-006, RN-SAL-007, RN-FIN-002, RN-FIN-003, RN-FIN-004, RN-FIN-005 | Consultar RF de cada regla; alias no ejecutable |
| RN-006 | RN-REC-001, RN-REC-002, RN-REC-003, RN-REC-004 | Consultar RF de cada regla; alias no ejecutable |
| RN-007 | RN-SAL-003, RN-SAL-004, RN-TRA-001, RN-TRA-002, RN-TRA-003, RN-TRA-004, RN-TRA-006 | Consultar RF de cada regla; alias no ejecutable |
| RN-008 | RN-SOL-002, RN-RES-001, RN-RES-002, RN-RES-003, RN-RES-004 | Consultar RF de cada regla; alias no ejecutable |
| RN-009 | RN-RES-005, RN-RES-006, RN-RES-007, RN-GEO-004, RN-GEO-005, RN-COM-001 | Consultar RF de cada regla; alias no ejecutable |
| RN-010 | RN-VIA-001, RN-ENC-003, RN-ENC-004, RN-ENC-005 | Consultar RF de cada regla; alias no ejecutable |
| RN-011 | RN-CLI-002, RN-CAN-001, RN-CAN-002, RN-CAN-003, RN-CAN-004, RN-HIS-002, RN-HIS-003 | Consultar RF de cada regla; alias no ejecutable |
| RN-012 | RN-CAN-005, RN-CAN-006, RN-HIS-002, RN-HIS-004 | Consultar RF de cada regla; alias no ejecutable |
| RN-013 | RN-CAL-001, RN-CAL-002, RN-CAL-003, RN-INC-001, RN-INC-002 | Consultar RF de cada regla; alias no ejecutable |
| RN-014 | RN-GEO-001, RN-GEO-002, RN-GEO-003, RN-GEO-004, RN-SUP-001, RN-SUP-002 | Consultar RF de cada regla; alias no ejecutable |
| RN-015 | RN-ENC-002, RN-ENC-006, RN-ENC-007 | Consultar RF de cada regla; alias no ejecutable |
| RN-016 | RN-CAN-007, RN-CAN-008, RN-CAN-009 | Consultar RF de cada regla; alias no ejecutable |

## Referencias erróneas de RC1 retiradas

| Referencia anterior | Hallazgo | Tratamiento RC2 |
|---|---|---|
| RF-01 → RN-001–002 | Tarifas/territorio no especificaban sesión | RF-01.01/02 → RN-IAM-001/002 |
| RF-02 → RN-028 | RN inexistente; reglas 002/008 tampoco autorizaban RBAC | RF-02.01/02 → RN-IAM-003 y RN-SUP-001 |
| RF-04 → RN-004 | Comisión no define documentación/aprobación conductor | RF-04.01–03 → RN-CON-001/002, RN-IAM-003 |
| RF-05/06 → RN-003 agrupada | No diferenciaba registro/aprobación y exclusividad | RN-VEH-001–003 y RN-JOR-001–004 con RF separados |
| RF-17 → RN-009 | Privacidad de pasajero no era regla suficiente de chat | RF-17.01/02 → RN-COM-001 |
| RF-18 → RN-005 | Reserva financiera no define notificación ni recuperación | RF-18.01/02 → RN-NOT-001/002 |
| RF-27 → RN-004 | Comisión no autoriza reportes ni exportación | RF-27.01/02 → RN-REP-001/002 y RN-IAM-003 |
| RF-28 → RN-001/004 | Tarifas/comisión agrupadas no separaban facultad y propuestas | RF-28.01–03 vigentes; RF-28.04–11 vigentes tras ratificación DEC-074–081 (propuestas en RC2) |

Se regeneró toda la relación inversa RN↔RF desde el catálogo individual. Identificadores antiguos no deben usarse para deducir permisos o pruebas. Los restantes enlaces fueron revisados por operación, no trasladados por semejanza de número.


## Precedencia RC4

DEC-150–157 sustituyen el PIN como umbral de bloqueo ordinario de DEC-108. DEC-097 congela comercio en publicación; DEC-098 separa seguridad inmediata. DEC-094–096 resuelven redondeo; DEC-114 ratifica retorno interno; DEC-131 hace obligatorio SMS al destinatario; DEC-115/116/147 sustituyen renegociación libre del recargo estándar cuando se cumplen las condiciones aprobadas. Sin deuda monetaria automática ni coerción. Revisión legal/contractual y liquidación excepcional siguen pendientes.

# Catálogo individual de reglas por dominio

**Proyecto:** proyecto-movilidad · **BATCH:** 00.4.2 · **Versión:** v1.0-RC3 candidata para auditoría técnica de Codex.
**Fecha de línea base:** 27/11/2026, Guatemala. Fuentes: paquete BATCH 00.4 v1.0 candidata y TRANSFERENCIA-BATCH-00.md. Esta revisión registra la ratificación expresa del PO únicamente de DEC-074–081; no añade decisiones ni implementa código. POC pendientes.

## Convenciones y autoridad

RN-DOM-NNN identifica una regla individual; no una nueva decisión. Estados: Vigente (incluye precisiones pendientes explícitas), Propuesta (sin ratificación), Pendiente (no definición), Sustituida/parcialmente y Vigente futuro (fuera MVP). Se conservan los 93 identificadores DEC; solo DEC-074–081 cambian de D a V por ratificación expresa en BATCH 00.4.2. Las 16 RN anteriores eran agrupaciones y quedan como aliases históricos en la tabla de equivalencias, no como reglas activas adicionales.

T = TRANSFERENCIA-BATCH-00.md; § indica sección. La fuente puede ser DEC o T/PDF sin DEC numerada. No se atribuye una aprobación nueva a una derivación de criterio. POC es validación técnica parcial futura; BATCH 04/05 cubre aceptación funcional. Para reglas pendientes/históricas sin RF se expresa por qué, en lugar de forzar una cadena falsa.

## Catálogo canónico

| ID | Regla individual | Estado | Fuente | RF aplicables RC2 / disposición | Precisión |
|---|---|---|---|---|---|
| RN-IAM-001 | La sesión válida puede persistir entre aperturas de la aplicación. | Vigente | T §1; PDF p.3 | RF-01.01 | — |
| RN-IAM-002 | Una sesión inválida no habilita operaciones autenticadas. | Vigente | T §3 MOD-01 | RF-01.02 | — |
| RN-IAM-003 | Cada operación exige autorización según rol y ámbito de datos. | Vigente | T §1,3 MOD-02; PDF p.3 | RF-02.01, RF-02.02, RF-03.02, RF-04.03, RF-08.02, RF-18.01, RF-27.01 | — |
| RN-CLI-001 | El cliente registra y actualiza su propio perfil. | Vigente | T §1,3 MOD-03; PDF p.2 | RF-03.01, RF-03.02 | — |
| RN-CLI-002 | Las restricciones de cuenta se aplican en backend. | Vigente | DEC-029; T §3 MOD-03 | RF-03.03 | — |
| RN-CON-001 | El conductor mantiene datos y documentación privados. | Vigente | T §1,3 MOD-04; PDF pp.1–2 | RF-04.01, RF-04.03 | — |
| RN-CON-002 | Un conductor no aprobado no opera. | Vigente | T §3 MOD-04 | RF-04.02 | — |
| RN-VEH-001 | Independientes y encargados pueden registrar vehículos. | Vigente | DEC-017 | RF-05.01 | — |
| RN-VEH-002 | El vehículo requiere aprobación administrativa para operar. | Vigente | DEC-017 | RF-05.02 | — |
| RN-VEH-003 | La capacidad del vehículo debe ser compatible con el servicio solicitado. | Vigente | T §3 MOD-05; T §4 Solicitudes | RF-05.03 | — |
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
| RN-SOL-002 | Solo conductores activos y elegibles reciben solicitudes. | Vigente | T §4 Solicitudes | RF-10.02 | Elegibilidad municipal, vehículo, capacidad, saldo, GPS vigente y límites de servicio; umbrales pendientes. |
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
| RN-ENC-005 | El remitente comparte el PIN de entrega; SMS es opcional. | Vigente | DEC-038 | RF-15.04 | — |
| RN-ENC-006 | La devolución lleva costo adicional acordado. | Vigente | DEC-039 | RF-15.06 | — |
| RN-ENC-007 | El adicional de devolución debe quedar registrado. | Vigente | DEC-039 | RF-15.07 | — |
| RN-ENC-008 | No se abandona la encomienda ante imposibilidad de entrega. | Vigente | T §4 Encomiendas | RF-15.06 | — |
| RN-ENC-009 | No se incluyen compras por encargo ni cobro del valor de mercancías. | Vigente | T §3,4 Encomiendas | RF-15.08 | — |
| RN-ENC-010 | Reservar comisión adicional de devolución y liquidar total | Propuesta | T §4 Encomiendas | Sin RF exigible: propuesta no ratificada | No habilitar sin decisión/diseño aprobado. |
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
| RN-TRA-005 | Retorno de fondos de flotilla como movimiento interno | Propuesta | T §4 Saldo | Sin RF exigible: propuesta no ratificada | No habilitar sin decisión/diseño aprobado. |
| RN-TRA-006 | La devolución al desafiliarse conserva íntegro el saldo personal. | Vigente | T §4 Saldo | RF-21.02, RF-21.03 | — |
| RN-FIN-001 | Comisión inicial = 5% configurable del precio final acordado. | Vigente | DEC-010; T §4 Tarifas | RF-22.01, RF-28.02 | — |
| RN-FIN-002 | Se reservan fondos concretos al adjudicar. | Vigente | DEC-019; T §4 Saldo | RF-22.02 | — |
| RN-FIN-003 | La comisión se cobra al finalizar, incluso con reclamo. | Vigente | DEC-019; T §4 Viaje | RF-14.03, RF-22.03 | — |
| RN-FIN-004 | Cobro y liberación son idempotentes y mutuamente consistentes. | Vigente | T §3 MOD-22; T §7 POC-06 | RF-14.03, RF-22.03, RF-22.04, RF-23.03 | — |
| RN-FIN-005 | Sin adjudicación no hay reserva ni comisión. | Vigente | T §4 Viaje | RF-22.05 | — |
| RN-CAN-001 | Cliente que cancela injustificadamente antes de inicio no genera deuda. | Vigente | DEC-029, DEC-042 | RF-23.01 | — |
| RN-CAN-002 | Cancelación injustificada cliente libera reserva financiera. | Vigente | DEC-042 | RF-22.04, RF-23.03 | — |
| RN-CAN-003 | Cancelación injustificada cliente se evalúa para advertencias/restricciones. | Vigente | DEC-042 | RF-23.02 | — |
| RN-CAN-004 | No hay compensación económica por cancelación cliente en MVP. | Vigente | DEC-042 | RF-23.01 | — |
| RN-CAN-005 | Incumplimiento/cancelación conductor tras adjudicación cobra solo equivalente comisión. | Vigente | DEC-031, DEC-043 | RF-23.04 | — |
| RN-CAN-006 | Cancelación conductor por emergencia mantiene cargo equivalente comisión. | Vigente | DEC-044 | RF-23.05 | Revisión jurídica/seguridad pendiente; siempre interrupción segura. |
| RN-CAN-007 | Período de gracia cliente es 30 segundos configurable. | Vigente | DEC-034 | RF-23.06 | Punto de inicio y frontera exacta no definidos. |
| RN-CAN-008 | Cancelación ordinaria cliente se restringe tras inicio, sin umbral literal ratificado. | Vigente en principio | DEC-049 | RF-23.07 | No presume que PIN sea umbral de bloqueo. |
| RN-CAN-009 | Siempre se permite interrupción por seguridad, emergencia o desacuerdo. | Vigente | DEC-049; T §4 Viaje | RF-23.05, RF-23.08 | — |
| RN-CAN-010 | PIN como umbral de bloqueo de cancelación ordinaria | Propuesta | DEC-049; T §4 Viaje | Sin RF exigible: propuesta no ratificada | No habilitar sin decisión/diseño aprobado. |
| RN-CAN-011 | Liberación en gracia sin responsabilidad conductor según matriz propuesta | Propuesta | T §4 Viaje | Sin RF exigible: propuesta no ratificada | No habilitar sin decisión/diseño aprobado. |
| RN-CAN-012 | Comisión en interrupción sobre pactado según matriz propuesta | Propuesta | T §4 Viaje | Sin RF exigible: propuesta no ratificada | No habilitar sin decisión/diseño aprobado. |
| RN-CAL-001 | Calificación mutua usa estrellas 1–5 y comentario. | Vigente | DEC-040; T §1 PDF p.3 | RF-24.01 | — |
| RN-CAL-002 | Se aplican advertencias y suspensiones temporales progresivas por reincidencia verificable. | Vigente | DEC-041, DEC-047 | RF-23.02, RF-24.02 | Escala y ventanas pendientes; no automatizar un ejemplo. |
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
| RN-PEN-001 | Responsable de costo pasarela sin definir. | Pendiente | DEC-020 | Sin RF: definición pendiente | PEN-01 |
| RN-PEN-002 | Compensación cliente por incumplimiento conductor sin definir. | Pendiente | DEC-032 | Sin RF: definición pendiente | PEN-02 |
| RN-PEN-003 | Regla de redondeo monetario sin definir. | Pendiente | T §4 Tarifas | Sin RF: definición pendiente | PEN-06 |
| RN-PEN-004 | Límites de peso de encomiendas sin definir. | Pendiente | T §4 Encomiendas | Sin RF: definición pendiente | PEN-09 |
| RN-PEN-005 | Tratamiento de contracargos sin política aprobada. | Pendiente | T §4 Saldo | Sin RF: definición pendiente | PEN-11 |
| RN-PEN-006 | Retención de posiciones GPS sin definir. | Pendiente | T §4 GPS | Sin RF: definición pendiente | PEN-14 |
| RN-PEN-007 | Tránsito por otro municipio sin política definida. | Pendiente | T §4 GPS | Sin RF: definición pendiente | PEN-15 |
| RN-PEN-008 | Congelación en negociación abierta al cambiar tarifa sin definir. | Pendiente | T §6 | Sin RF: definición pendiente | PEN-16 |
| RN-PEN-009 | Límites de dimensiones de encomiendas sin definir. | Pendiente | T §4 Encomiendas | Sin RF: definición pendiente | PEN-09 |
| RN-PEN-010 | Manejo de diferencias de carga declarada sin definir. | Pendiente | T §4 Encomiendas | Sin RF: definición pendiente | PEN-09 |
| RN-PEN-011 | Artículos prohibidos sin definir. | Pendiente | T §4 Encomiendas | Sin RF: definición pendiente | PEN-09 |
| RN-PEN-012 | Custodia de encomiendas sin definir. | Pendiente | T §4 Encomiendas | Sin RF: definición pendiente | PEN-09 |
| RN-PEN-013 | Responsabilidad sobre encomiendas sin definir. | Pendiente | T §4 Encomiendas | Sin RF: definición pendiente | PEN-09 |
| RN-PEN-014 | Retención de chat sin definir. | Pendiente | T §4 GPS | Sin RF: definición pendiente | PEN-14 |
| RN-PEN-015 | Permisos históricos detallados sin definir. | Pendiente | T §4 GPS | Sin RF: definición pendiente | PEN-14 |
| RN-PEN-016 | Recuperación de déficit sin política aprobada. | Pendiente | T §4 Saldo | Sin RF: definición pendiente | PEN-11 |
| RN-HIS-001 | Precio sugerido automático por base y distancia municipal. | Sustituida | DEC-006 | Sin RF ejecutable: antecedente sustituido | Sustituida por RN-TAR-001, RN-TAR-002 y RN-TAR-004; no implementar recargo automático. |
| RN-HIS-002 | Penalización económica adicional por etapa. | Sustituida | DEC-025 | Sin RF ejecutable: antecedente sustituido | Prevalecen RN-CAN-001–006. |
| RN-HIS-003 | Compensar conductor mediante penalización al cliente. | Sustituida | DEC-030 | Sin RF ejecutable: antecedente sustituido | Prevalece RN-CAN-004. |
| RN-HIS-004 | Montos fijos por municipio y etapa como penalización adicional. | Sustituida parcialmente | DEC-033 | Sin RF ejecutable: antecedente sustituido | No activar extra; parte futura pendiente. |
| RN-FUT-001 | Transporte privado por flete completo. | Vigente futuro | DEC-086 | Sin RF MVP: fuera de alcance | Fuera MVP. |
| RN-FUT-002 | Capacidad determina elegibilidad del transporte privado, no precio por pasajero. | Vigente futuro | DEC-087 | Sin RF MVP: fuera de alcance | Fuera MVP. |
| RN-FUT-003 | Tarifa diferenciada por categoría transporte privado. | Vigente futuro | DEC-088 | Sin RF MVP: fuera de alcance | Fuera MVP. |

## Equivalencia de reglas anteriores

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

## Límites y precedencia preservados

Q4 referencia por persona/bulto; negociación >= mínimo; sin recargo por distancia. Máximo actual+uno siguiente. Cliente sin deuda; conductor comisión incluso emergencia, sin cargo extra. PIN inicia viaje, no ratifica por sí mismo bloqueo de cancelación. Tarifas/comisiones configurables por administrador general autorizado son vigentes; motor/herencia/versionamiento/snapshot/flags/auditoría de políticas/procedimiento/vigencia DEC-074–081 están ratificados por el PO. Ratificación no fija valores aún pendientes, permisos detallados, ni el tratamiento de negociación abierta. Revisión jurídica y demás pendientes siguen en [riesgos](12-RIESGOS.md).


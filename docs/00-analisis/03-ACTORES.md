# Actores, facultades y permisos pendientes

**Proyecto:** proyecto-movilidad · **BATCH:** 00.6.4 · **Versión:** v1.0-RC4 candidata para aprobación documental y diseño posterior.
**Fecha de línea base:** 27/11/2026, Guatemala. Fuentes: paquete BATCH 00.4 v1.0 candidata y TRANSFERENCIA-BATCH-00.md. RC4 incorpora DEC-094–157 con condiciones; adenda de cancelaciones prevalente y diseño pendiente. No implementa código. POC pendientes.

## Interpretación de la matriz

Las filas son facultades de negocio ya presentes en las fuentes, sujetas a RBAC y ámbito. No constituyen catálogo completo de roles/acciones de API ni crean nuevos permisos. “Administración facultada” conserva aprobación/revisión acordada; no significa acceso universal de todo administrador. El backend y la pasarela son responsabilidades de sistema/integración, no roles humanos.

| ID | Actor | Operación acordada | Ámbito | RF individuales | Origen | Restricción |
|---|---|---|---|---|---|---|
| PER-01 | Cliente | Registrar/actualizar perfil propio | Propio | RF-03.01, RF-03.02 | RN-CLI-001; T §1/3 | No editar restricciones ni datos ajenos. |
| PER-02 | Cliente | Crear solicitud de pasajeros/encomienda | Servicio propio | RF-10.01, RF-15.01 | RN-SOL-001; DEC-008 | Cuenta habilitada y cobertura validada. |
| PER-03 | Cliente | Negociar/contraofertar y aceptar oferta | Negociación propia | RF-11.01, RF-12.01 | DEC-007, DEC-091 | >= mínimo; oferta válida; sin leer competidor privado. |
| PER-04 | Cliente asignado | Consultar datos/seguimiento del proveedor | Servicio y fase autorizada | RF-16.03, RF-16.04 | T §1/4; DEC-048 | Sin pasajero anterior, sin acceso global a GPS. |
| PER-05 | Cliente | Cancelar si gracia/proximidad/plazo lo permiten; pedir asistencia e interrupción segura | Servicio propio | RF-23.01, RF-23.06, RF-23.07, RF-23.10, RF-23.11 | DEC-106, DEC-107, DEC-150–157 | Dentro de radio bloqueada ordinaria; asistencia disponible, PIN solo inicia; no deuda automática. |
| PER-06 | Cliente y conductor | Enviar/consultar chat | Servicio compartido autorizado | RF-17.01, RF-17.02 | T §3 MOD-17 | Sin facultad de chat para encargado/destinatario por inferencia. |
| PER-07 | Cliente y conductor | Calificar contraparte | Servicio propio | RF-24.01 | DEC-040 | Escala 1–5; ventana/doble ciego no ratificados. |
| PER-08 | Cliente y conductor | Reportar incidente privado | Contexto propio autorizado | RF-25.01 | DEC-040; T §3 MOD-25 | Reportar no prueba infracción ni da acceso a reportes ajenos. |
| PER-09 | Remitente | Acordar pagador del transporte | Encomienda propia | RF-15.01 | DEC-023 | Remitente o destinatario; no cobrar valor de mercancías. |
| PER-10 | Remitente / backend | Declarar teléfono del destinatario y enviar PIN por SMS | Encomienda propia | RF-15.01, RF-15.04 | DEC-131, DEC-135 | Destinatario no requiere cuenta; no mostrar código anticipadamente al conductor. |
| PER-11 | Destinatario | Recibir mediante PIN válido sin cuenta | Entrega de su encomienda | RF-15.03, RF-15.05 | DEC-024, DEC-037 | No acceso general a historial/chat/mapas. |
| PER-12 | Conductor aprobado | Operar activo con vehículo y municipio elegibles | Asignación propia | RF-04.02, RF-06.01, RF-10.02 | T §3/4; DEC-012 | Aprobación no amplía territorio ni cupo. |
| PER-13 | Conductor | Emitir contraoferta y aceptar acuerdo | Negociación autorizada | RF-11.02, RF-12.01 | DEC-007 | Sin editar oferta del competidor. |
| PER-14 | Conductor | Reservar siguiente | Operación propia | RF-13.02, RF-13.03 | DEC-036, DEC-045, DEC-046 | Máximo uno siguiente; activo; no viaje programado. |
| PER-15 | Conductor | Registrar inicio PIN/estados/cierre | Servicio adjudicado | RF-14.01, RF-14.02, RF-14.03 | DEC-018; T §1/3 | No iniciar siguiente antes del actual; no liquidar dos veces. |
| PER-16 | Conductor | Registrar recogida, entrega y devolución estándar verificada | Encomienda adjudicada | RF-15.02, RF-15.05, RF-15.06, RF-15.09, RF-15.10 | DEC-115–123, DEC-133–149 | Sin abandono, entrega simulada o adicional unilateral; retorno seguro aunque falte saldo. |
| PER-17 | Conductor | Registrar cancelación/emergencia/interrupción | Servicio propio | RF-23.04, RF-23.05, RF-23.08 | DEC-043, DEC-044, DEC-049 | Cargo equivalente comisión; no obliga a conducir inseguro. |
| PER-18 | Conductor | Consultar saldo propio y recargar | Cuenta individual | RF-19.02, RF-20.01 | DEC-021; T §4 Saldo | No retiro efectivo ni saldo de otra persona. |
| PER-19 | Conductor independiente | Registrar vehículo | Contexto propio | RF-05.01 | DEC-017 | No autoaprobar el vehículo. |
| PER-20 | Conductor | Aceptar invitación de afiliación | Afiliación propia | RF-08.03 | DEC-015, DEC-016 | Una activa; no aceptar por otra persona. |
| PER-21 | Encargado | Invitar conductor | Flotilla propia | RF-08.02 | DEC-015 | Aceptación del conductor necesaria. |
| PER-22 | Encargado | Registrar vehículos | Flotilla propia | RF-05.01 | DEC-017 | Aprobación administrativa separada. |
| PER-23 | Encargado | Recargar/distribuir saldo autorizado; iniciar desafiliación | Flotilla propia | RF-21.01, RF-08.05 | DEC-003, DEC-112–114, DEC-138 | Sin fondos ajenos/personales no autorizados; bloquear transferencias durante desafiliación pendiente. |
| PER-24 | Encargado | Supervisar ubicación y estadísticas | Subordinados actuales propios | RF-26.01, RF-26.02, RF-26.03 | DEC-014; T §1/4 | Inactivo solo histórica; exafiliado sin seguimiento actual. |
| PER-25 | Administrador general autorizado | Establecer tarifas municipales | Municipio/servicio | RF-28.01 | DEC-035, DEC-093 | No se atribuye a cualquier rol administrativo. |
| PER-26 | Administrador general autorizado | Establecer comisión | Configuración autorizada | RF-28.02 | DEC-035, DEC-010 | DEC-074–081 ratificadas; esta facultad no equivale a acceso irrestricto al motor. |
| PER-27 | Administración facultada | Aprobar operación/vehículo | Registro sometido a aprobación | RF-04.02, RF-05.02 | DEC-017; T §3 MOD-04; línea base 03 | Perfil exacto y revisión de documentos pendientes BATCH 01. |
| PER-28 | Revisión administrativa | Examinar controversias | Incidente autorizado | RF-25.02 | DEC-047 | No concede facultad de mover fondos ni suspender arbitrariamente. |
| PER-29 | Pasarela externa | Notificar confirmación de recarga al backend | Transacción referenciada | RF-20.03 | T §4/7 POC-05 | No acredita directamente; backend valida/deduplica. |
| PER-30 | Backend | Validar y ejecutar reserva/cargo/liberación | Servicio y cuenta autorizados | RF-12.02, RF-22.02, RF-22.03, RF-22.04 | DEC-019; T §5 | Responsabilidad del sistema, no permiso manual del soporte. |
| PER-31 | Usuario con permiso de reporte por definir | Consultar/exportar ámbito autorizado | Solo datos concedidos | RF-27.01, RF-27.02 | T §1/3 MOD-27 | Existe función, pero no se atribuye exportación irrestricta a un rol. |
| PER-32 | Administrador autorizado | Aplicar, revisar y levantar suspensión indefinida | Incidente/cuenta dentro de facultad explícita | RF-24.03 | DEC-143, DEC-144 | Motivo/evidencia/notificación/auditoría; no borra saldos/historia ni impide seguridad. |
| PER-33 | Cliente/conductor en contexto autorizado | Solicitar asistencia excepcional e interrupción segura | Servicio propio y riesgo/bloqueo/GPS | RF-23.11 | DEC-110, DEC-157 | Sin facultad implícita de ajuste financiero ni inventar verificación de llegada. |
| PER-34 | Conductor o encargado autorizado | Iniciar desafiliación sin consentimiento de contraparte | Afiliación propia/flotilla propia | RF-08.05 | DEC-112, DEC-113, DEC-114 | Pendiente mientras compromisos; bloquear nuevas adjudicaciones/transferencias y revocar seguimiento al finalizar. |

## Permisos y detalles de diseño: dependencia de BATCH 01

Los detalles técnicos siguientes no implican facultades universales. RC4 ratifica las facultades indicadas; BATCH 01 diseñará permisos y presentará decisiones cuando falte facultad de negocio; diseñar RBAC no sustituye autorización del Product Owner.

| ID | Permiso/detalle pendiente | Lo que sí está acordado | Dependencia y límite |
|---|---|---|---|
| PER-P01 | Alta/cambio de roles y administración de identidades | RBAC y sesión persistente | BATCH 01 define perfiles/acciones; nadie obtiene superusuario por defecto |
| PER-P02 | Consulta/edición completa de DPI, licencias y documentos | Datos privados y conductor aprobado | BATCH 01 minimización/campos/flujo; no acceso administrativo universal |
| PER-P03 | Asignación exacta de rol de soporte y alcance de evidencia | Revisión administrativa de controversias | BATCH 01 define acceso y asignación; no lectura de todo chat/GPS |
| PER-P04 | Ajustes excepcionales de saldo | DEC-103 aprobada condicionada: autorización específica, evidencia, justificación y auditoría | Soporte ordinario no modifica saldos; facultades/contrato y validación legal antes de implementar. |
| PER-P05 | Alta/edición de municipios, polígonos y activación territorial | Datos municipales, segmentación y alcance | BATCH 01 define facultad; encargado no cambia territorio propio arbitrariamente |
| PER-P06 | Matriz exacta de columnas/reportes/exportación por rol | Supervisión propia y reportes con permisos | BATCH 01; no exportación nacional implícita para encargado |
| PER-P07 | Consulta de auditoría, historia y retención | Mínimo privilegio DEC-137; referencias condicionadas DEC-139 | GPS 30 días/rutas y chats 90 días/evidencias un año o caso abierto son referencias legales por validar, no plazos certificados. |
| PER-P08 | Múltiples encargados y delegación dentro de flotilla | Encargado administra su grupo | Propuesta RN-FLO-006; no aprobada |
| PER-P09 | Iniciador/desenlace de desafiliación | Conductor o encargado autorizado, sin consentimiento contraparte; pendiente mientras compromisos; retorno interno | Diseño de estados/autoridad/revocación al terminar afiliación; no retiro de efectivo. |
| PER-P10 | Roles/acciones precisos para operar motor, versiones, flags, auditoría y vigencias | Capacidad ratificada DEC-074–081; administrador general autorizado fija tarifas/comisiones | BATCH 01 define RBAC y ámbito por operación; no se concede gestión irrestricta a soporte o encargado |
| PER-P11 | Revisión y ejecución de sanciones | Escala DEC-140–144 y facultad indefinida aprobadas con evidencia/notificación/auditoría | Perfil administrativo exacto/contratos en BATCH 01; no borra saldos ni impide resolver seguridad. |

## Datos y verificación negativa

Cliente: nombres, apellidos, teléfono y correo. Conductor: nombre, apellido, nacimiento, DPI, teléfono, licencia y correo. Vehículo: tarjeta de circulación, placa, calcomanía y fotografía (T §1 / PDF pp.1–2). No se inventan campos obligatorios o edición por terceros. Verificación específica de identidad por rol pendiente BATCH 01.

Probar en desarrollo posterior: actor autorizado propio, rol incorrecto, ID de otra flotilla/servicio, exafiliado y usuario sin sesión. El retiro de GPS no se satisface solo ocultando una vista. Datos enviados por push o exportación conservan los mismos límites. POC-04 aportará evidencia técnica de aislamiento; no valida por sí sola toda esta matriz. No hay pruebas de permisos ejecutadas en RC2.


## Revisión de facultades RC4

Administrador autorizado puede aplicar/levantar sanción indefinida motivada, con evidencia, notificación y auditoría (RF-24.03); no se concede a cualquier administrador/soporte ni acceso irrestricto a fondos. Soporte atiende bloqueos GPS/emergencias y devoluciones no resueltas sin facultad implícita de mover saldos. La matriz acción/recurso/fase y revocación se diseña en BATCH 01; mínimo privilegio/aislamiento son vigentes.

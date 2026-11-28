# Actores, facultades y permisos pendientes

**Proyecto:** proyecto-movilidad · **BATCH:** 00.4.2 · **Versión:** v1.0-RC3 candidata para auditoría técnica de Codex.
**Fecha de línea base:** 27/11/2026, Guatemala. Fuentes: paquete BATCH 00.4 v1.0 candidata y TRANSFERENCIA-BATCH-00.md. Esta revisión registra la ratificación expresa del PO únicamente de DEC-074–081; no añade decisiones ni implementa código. POC pendientes.

## Interpretación de la matriz

Las filas son facultades de negocio ya presentes en las fuentes, sujetas a RBAC y ámbito. No constituyen catálogo completo de roles/acciones de API ni crean nuevos permisos. “Administración facultada” conserva aprobación/revisión acordada; no significa acceso universal de todo administrador. El backend y la pasarela son responsabilidades de sistema/integración, no roles humanos.

| ID | Actor | Operación acordada | Ámbito | RF individuales | Origen | Restricción |
|---|---|---|---|---|---|---|
| PER-01 | Cliente | Registrar/actualizar perfil propio | Propio | RF-03.01, RF-03.02 | RN-CLI-001; T §1/3 | No editar restricciones ni datos ajenos. |
| PER-02 | Cliente | Crear solicitud de pasajeros/encomienda | Servicio propio | RF-10.01, RF-15.01 | RN-SOL-001; DEC-008 | Cuenta habilitada y cobertura validada. |
| PER-03 | Cliente | Negociar/contraofertar y aceptar oferta | Negociación propia | RF-11.01, RF-12.01 | DEC-007, DEC-091 | >= mínimo; oferta válida; sin leer competidor privado. |
| PER-04 | Cliente asignado | Consultar datos/seguimiento del proveedor | Servicio y fase autorizada | RF-16.03, RF-16.04 | T §1/4; DEC-048 | Sin pasajero anterior, sin acceso global a GPS. |
| PER-05 | Cliente | Cancelar conforme etapa y registrar interrupción segura | Servicio propio | RF-23.01, RF-23.07, RF-23.08 | DEC-029, DEC-042, DEC-049 | Umbral ordinario sin ratificar; no deuda. |
| PER-06 | Cliente y conductor | Enviar/consultar chat | Servicio compartido autorizado | RF-17.01, RF-17.02 | T §3 MOD-17 | Sin facultad de chat para encargado/destinatario por inferencia. |
| PER-07 | Cliente y conductor | Calificar contraparte | Servicio propio | RF-24.01 | DEC-040 | Escala 1–5; ventana/doble ciego no ratificados. |
| PER-08 | Cliente y conductor | Reportar incidente privado | Contexto propio autorizado | RF-25.01 | DEC-040; T §3 MOD-25 | Reportar no prueba infracción ni da acceso a reportes ajenos. |
| PER-09 | Remitente | Acordar pagador del transporte | Encomienda propia | RF-15.01 | DEC-023 | Remitente o destinatario; no cobrar valor de mercancías. |
| PER-10 | Remitente | Compartir PIN entrega | Encomienda propia | RF-15.04 | DEC-038 | SMS opcional; no nueva integración obligatoria. |
| PER-11 | Destinatario | Recibir mediante PIN válido sin cuenta | Entrega de su encomienda | RF-15.03, RF-15.05 | DEC-024, DEC-037 | No acceso general a historial/chat/mapas. |
| PER-12 | Conductor aprobado | Operar activo con vehículo y municipio elegibles | Asignación propia | RF-04.02, RF-06.01, RF-10.02 | T §3/4; DEC-012 | Aprobación no amplía territorio ni cupo. |
| PER-13 | Conductor | Emitir contraoferta y aceptar acuerdo | Negociación autorizada | RF-11.02, RF-12.01 | DEC-007 | Sin editar oferta del competidor. |
| PER-14 | Conductor | Reservar siguiente | Operación propia | RF-13.02, RF-13.03 | DEC-036, DEC-045, DEC-046 | Máximo uno siguiente; activo; no viaje programado. |
| PER-15 | Conductor | Registrar inicio PIN/estados/cierre | Servicio adjudicado | RF-14.01, RF-14.02, RF-14.03 | DEC-018; T §1/3 | No iniciar siguiente antes del actual; no liquidar dos veces. |
| PER-16 | Conductor | Registrar recogida/entrega/devolución acordada | Encomienda adjudicada | RF-15.02, RF-15.05, RF-15.06, RF-15.07 | DEC-024, DEC-039 | Sin abandono; sin fijar unilateralmente adicional. |
| PER-17 | Conductor | Registrar cancelación/emergencia/interrupción | Servicio propio | RF-23.04, RF-23.05, RF-23.08 | DEC-043, DEC-044, DEC-049 | Cargo equivalente comisión; no obliga a conducir inseguro. |
| PER-18 | Conductor | Consultar saldo propio y recargar | Cuenta individual | RF-19.02, RF-20.01 | DEC-021; T §4 Saldo | No retiro efectivo ni saldo de otra persona. |
| PER-19 | Conductor independiente | Registrar vehículo | Contexto propio | RF-05.01 | DEC-017 | No autoaprobar el vehículo. |
| PER-20 | Conductor | Aceptar invitación de afiliación | Afiliación propia | RF-08.03 | DEC-015, DEC-016 | Una activa; no aceptar por otra persona. |
| PER-21 | Encargado | Invitar conductor | Flotilla propia | RF-08.02 | DEC-015 | Aceptación del conductor necesaria. |
| PER-22 | Encargado | Registrar vehículos | Flotilla propia | RF-05.01 | DEC-017 | Aprobación administrativa separada. |
| PER-23 | Encargado | Recargar y distribuir saldo | Cuenta de flotilla y grupo propio | RF-21.01 | DEC-003 | No fondos de flotillas ajenas; procedencia conservada. |
| PER-24 | Encargado | Supervisar ubicación y estadísticas | Subordinados actuales propios | RF-26.01, RF-26.02, RF-26.03 | DEC-014; T §1/4 | Inactivo solo histórica; exafiliado sin seguimiento actual. |
| PER-25 | Administrador general autorizado | Establecer tarifas municipales | Municipio/servicio | RF-28.01 | DEC-035, DEC-093 | No se atribuye a cualquier rol administrativo. |
| PER-26 | Administrador general autorizado | Establecer comisión | Configuración autorizada | RF-28.02 | DEC-035, DEC-010 | DEC-074–081 ratificadas; esta facultad no equivale a acceso irrestricto al motor. |
| PER-27 | Administración facultada | Aprobar operación/vehículo | Registro sometido a aprobación | RF-04.02, RF-05.02 | DEC-017; T §3 MOD-04; línea base 03 | Perfil exacto y revisión de documentos pendientes BATCH 01. |
| PER-28 | Revisión administrativa | Examinar controversias | Incidente autorizado | RF-25.02 | DEC-047 | No concede facultad de mover fondos ni suspender arbitrariamente. |
| PER-29 | Pasarela externa | Notificar confirmación de recarga al backend | Transacción referenciada | RF-20.03 | T §4/7 POC-05 | No acredita directamente; backend valida/deduplica. |
| PER-30 | Backend | Validar y ejecutar reserva/cargo/liberación | Servicio y cuenta autorizados | RF-12.02, RF-22.02, RF-22.03, RF-22.04 | DEC-019; T §5 | Responsabilidad del sistema, no permiso manual del soporte. |
| PER-31 | Usuario con permiso de reporte por definir | Consultar/exportar ámbito autorizado | Solo datos concedidos | RF-27.01, RF-27.02 | T §1/3 MOD-27 | Existe función, pero no se atribuye exportación irrestricta a un rol. |

## Permisos no definidos: dependencia de BATCH 01

No se conceden en RC2. BATCH 01 diseñará permisos y presentará decisiones cuando falte facultad de negocio; diseñar RBAC no sustituye autorización del Product Owner.

| ID | Permiso/detalle pendiente | Lo que sí está acordado | Dependencia y límite |
|---|---|---|---|
| PER-P01 | Alta/cambio de roles y administración de identidades | RBAC y sesión persistente | BATCH 01 define perfiles/acciones; nadie obtiene superusuario por defecto |
| PER-P02 | Consulta/edición completa de DPI, licencias y documentos | Datos privados y conductor aprobado | BATCH 01 minimización/campos/flujo; no acceso administrativo universal |
| PER-P03 | Asignación exacta de rol de soporte y alcance de evidencia | Revisión administrativa de controversias | BATCH 01 define acceso y asignación; no lectura de todo chat/GPS |
| PER-P04 | Ajustar saldo, reversar cobros o resolver contracargos manualmente | Integridad financiera y controversias | Requiere decisión PO/contrato y BATCH 01; no concedido a soporte |
| PER-P05 | Alta/edición de municipios, polígonos y activación territorial | Datos municipales, segmentación y alcance | BATCH 01 define facultad; encargado no cambia territorio propio arbitrariamente |
| PER-P06 | Matriz exacta de columnas/reportes/exportación por rol | Supervisión propia y reportes con permisos | BATCH 01; no exportación nacional implícita para encargado |
| PER-P07 | Consulta de auditoría y conservación histórica de ubicación/chat | Trazabilidad y privacidad por ámbito | BATCH 01/PO definen alcance/retención PEN-14 |
| PER-P08 | Múltiples encargados y delegación dentro de flotilla | Encargado administra su grupo | Propuesta RN-FLO-006; no aprobada |
| PER-P09 | Iniciar desafiliación y resolver reservas durante ella | Devolución aporte no consumido y retiro de seguimiento | BATCH 01 define iniciador/flujo sin autorizar retiro de efectivo |
| PER-P10 | Roles/acciones precisos para operar motor, versiones, flags, auditoría y vigencias | Capacidad ratificada DEC-074–081; administrador general autorizado fija tarifas/comisiones | BATCH 01 define RBAC y ámbito por operación; no se concede gestión irrestricta a soporte o encargado |
| PER-P11 | Revisión/apelación y ejecución manual de sanciones | Automatización de verificables y revisión de controversias | BATCH 01/PO fijan causales, escala y facultades; PEN-12 |

## Datos y verificación negativa

Cliente: nombres, apellidos, teléfono y correo. Conductor: nombre, apellido, nacimiento, DPI, teléfono, licencia y correo. Vehículo: tarjeta de circulación, placa, calcomanía y fotografía (T §1 / PDF pp.1–2). No se inventan campos obligatorios o edición por terceros. Verificación específica de identidad por rol pendiente BATCH 01.

Probar en desarrollo posterior: actor autorizado propio, rol incorrecto, ID de otra flotilla/servicio, exafiliado y usuario sin sesión. El retiro de GPS no se satisface solo ocultando una vista. Datos enviados por push o exportación conservan los mismos límites. POC-04 aportará evidencia técnica de aislamiento; no valida por sí sola toda esta matriz. No hay pruebas de permisos ejecutadas en RC2.


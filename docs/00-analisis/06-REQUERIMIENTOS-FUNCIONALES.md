# Requerimientos funcionales individuales

**Proyecto:** proyecto-movilidad · **BATCH:** 00.6.4 · **Versión:** v1.0-RC4 candidata.
**Fecha:** 28/11/2026, Guatemala. Fuente: mandato aprobado BATCH 00.6.1–00.6.3 y adenda prevalente 00.6.3.1 (DEC-150–157), consolidación 00.6.4. Documentación; sin implementación ni POC ejecutadas.

RF-MM.OO identifica responsabilidad dentro del módulo conservado; CA-MM.OO-P/N/L/C son escenarios positivos, negativos, límite y concurrencia/reintento. Los 111 RF y 393 CA RC3 conservan IDs; las modificaciones y adiciones se justifican en IMPACTO-DOCUMENTAL. Un criterio de contrato futuro no acredita prueba ejecutada. Las condiciones de validación de sus RN se aplican aun cuando el RF preserve una invariante vigente.

## Índice de los 28 módulos y equivalencias históricas

| Módulo | Alias histórico | RF individuales RC4 |
|---|---|---|
| MOD-01 — Autenticación e identidad | RF-01 | RF-01.01, RF-01.02, RF-01.03 |
| MOD-02 — Roles y permisos | RF-02 | RF-02.01, RF-02.02, RF-02.03 |
| MOD-03 — Gestión de clientes | RF-03 | RF-03.01, RF-03.02, RF-03.03 |
| MOD-04 — Gestión de conductores | RF-04 | RF-04.01, RF-04.02, RF-04.03 |
| MOD-05 — Gestión de vehículos | RF-05 | RF-05.01, RF-05.02, RF-05.03 |
| MOD-06 — Asignaciones y jornadas | RF-06 | RF-06.01, RF-06.02, RF-06.03 |
| MOD-07 — Municipios y cobertura | RF-07 | RF-07.01, RF-07.02 |
| MOD-08 — Flotillas y afiliaciones | RF-08 | RF-08.01, RF-08.02, RF-08.03, RF-08.04, RF-08.05 |
| MOD-09 — Tarifas y precios mínimos | RF-09 | RF-09.01, RF-09.02, RF-09.03, RF-09.04, RF-09.05 |
| MOD-10 — Solicitudes de servicios | RF-10 | RF-10.01, RF-10.02 |
| MOD-11 — Negociación bidireccional | RF-11 | RF-11.01, RF-11.02, RF-11.03, RF-11.04, RF-11.05 |
| MOD-12 — Asignación de servicios | RF-12 | RF-12.01, RF-12.02, RF-12.03, RF-12.04 |
| MOD-13 — Reservas consecutivas | RF-13 | RF-13.01, RF-13.02, RF-13.03, RF-13.04, RF-13.05, RF-13.06 |
| MOD-14 — Viajes de pasajeros | RF-14 | RF-14.01, RF-14.02, RF-14.03 |
| MOD-15 — Encomiendas y devoluciones | RF-15 | RF-15.01, RF-15.02, RF-15.03, RF-15.04, RF-15.05, RF-15.06, RF-15.07, RF-15.08, RF-15.09, RF-15.10, RF-15.11 |
| MOD-16 — Geolocalización y seguimiento | RF-16 | RF-16.01, RF-16.02, RF-16.03, RF-16.04 |
| MOD-17 — Comunicación y chat | RF-17 | RF-17.01, RF-17.02, RF-17.03 |
| MOD-18 — Notificaciones | RF-18 | RF-18.01, RF-18.02 |
| MOD-19 — Cuentas de saldo | RF-19 | RF-19.01, RF-19.02, RF-19.03, RF-19.04, RF-19.05, RF-19.06, RF-19.07 |
| MOD-20 — Recargas y pasarela de pagos | RF-20 | RF-20.01, RF-20.02, RF-20.03, RF-20.04, RF-20.05, RF-20.06, RF-20.07 |
| MOD-21 — Transferencias y devolución de fondos | RF-21 | RF-21.01, RF-21.02, RF-21.03 |
| MOD-22 — Comisiones y reservas financieras | RF-22 | RF-22.01, RF-22.02, RF-22.03, RF-22.04, RF-22.05, RF-22.06, RF-22.07, RF-22.08, RF-22.09, RF-22.10 |
| MOD-23 — Cancelaciones y penalizaciones | RF-23 | RF-23.01, RF-23.02, RF-23.03, RF-23.04, RF-23.05, RF-23.06, RF-23.07, RF-23.08, RF-23.09, RF-23.10, RF-23.11 |
| MOD-24 — Calificaciones y comportamiento | RF-24 | RF-24.01, RF-24.02, RF-24.03 |
| MOD-25 — Incidentes y soporte | RF-25 | RF-25.01, RF-25.02 |
| MOD-26 — Supervisión de flotillas | RF-26 | RF-26.01, RF-26.02, RF-26.03, RF-26.04 |
| MOD-27 — Reportes y estadísticas | RF-27 | RF-27.01, RF-27.02 |
| MOD-28 — Administración y auditoría | RF-28 | RF-28.01, RF-28.02, RF-28.03, RF-28.04, RF-28.05, RF-28.06, RF-28.07, RF-28.08, RF-28.09, RF-28.10, RF-28.11, RF-28.12, RF-28.13 |

## MOD-01 — Autenticación e identidad

### RF-01.01 — Mantener sesión persistente

**Estado:** Vigente. **Responsabilidad:** Mantener sesión persistente. **Reglas:** RN-IAM-001.
**Origen:** secciones T/PDF consignadas en cada RN. **Dependencia:** BATCH 01 define contrato/validaciones sin ampliar la regla; BATCH 04/05 aporta evidencia real.

| Criterio | Escenario y resultado observable | Validación futura |
|---|---|---|
| CA-01.01-P | Tras reabrir con sesión aún válida, usuario accede a su ámbito sin nuevo registro. | POC-01 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-01.01-N | Sesión inválida no se restaura como válida. | POC-01 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-01.01-L | Caducidad exacta depende del contrato Auth de BATCH 01. | POC-01 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |

**Concurrencia:** se mantienen autorización, estados e invariantes transversales; diseño y pruebas posteriores no quedan exentos por ausencia de CA-C.

### RF-01.02 — Validar sesión de cada operación protegida

**Estado:** Vigente. **Responsabilidad:** Validar sesión de cada operación protegida. **Reglas:** RN-IAM-002.
**Origen:** secciones T/PDF consignadas en cada RN. **Dependencia:** BATCH 01 define contrato/validaciones sin ampliar la regla; BATCH 04/05 aporta evidencia real.

| Criterio | Escenario y resultado observable | Validación futura |
|---|---|---|
| CA-01.02-P | Petición autenticada válida continúa a autorización. | POC-04 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-01.02-N | Sin sesión válida, no devuelve datos ni ejecuta efecto. | POC-04 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-01.02-L | Sesión caducada se trata como inválida. | POC-04 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-01.02-C | Peticiones paralelas con token inválido son rechazadas. | POC-04 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |

### RF-01.03 — Proteger ciclo y comunicaciones de PIN

**Estado:** Vigente. **Responsabilidad:** Proteger ciclo y comunicaciones de PIN. **Reglas:** RN-IAM-005, RN-IAM-006, RN-IAM-007, RN-IAM-008, RN-VIA-003, RN-VIA-004, RN-ENC-018, RN-ENC-019, RN-ENC-020, RN-ENC-021.
**Origen:** DEC-125, DEC-126, DEC-127, DEC-128, DEC-129, DEC-130, DEC-131, DEC-132, DEC-133, DEC-134; secciones T/PDF de las RN conservadas. **Dependencia:** Diseño BATCH 01; no autoriza implementación. Condiciones legales/contractuales explícitas prevalecen.

| Criterio | Escenario y resultado observable | Validación futura |
|---|---|---|
| CA-01.03-P | PIN seguro de cuatro dígitos, vinculado a servicio/operación y de uso único; pasajero y remitente reciben en teléfono registrado, destinatario por SMS al declarado. | POC-04, POC-06 aporte técnico parcial; BATCH 04/05 tras diseño BATCH 01 y validaciones condicionantes; no POC adicional |
| CA-01.03-N | No validar en cliente, enviar al conductor ni guardar PIN en texto plano/logs; código ajeno/reutilizado/invalidado se rechaza. | POC-04, POC-06 aporte técnico parcial; BATCH 04/05 tras diseño BATCH 01 y validaciones condicionantes; no POC adicional |
| CA-01.03-L | Cinco fallos consecutivos activan bloqueo inicial cinco minutos; expiración/reenvío/cambio de número y controles acumulativos se diseñan en BATCH 01, sin valores inventados. | POC-04, POC-06 aporte técnico parcial; BATCH 04/05 tras diseño BATCH 01 y validaciones condicionantes; no POC adicional |
| CA-01.03-C | Reintentos simultáneos no duplican inicio/entrega; autorizar retorno invalida PIN original antes de confirmar operación de devolución incompatible. | POC-04, POC-06 aporte técnico parcial; BATCH 04/05 tras diseño BATCH 01 y validaciones condicionantes; no POC adicional |

## MOD-02 — Roles y permisos

### RF-02.01 — Autorizar operación por rol

**Estado:** Vigente. **Responsabilidad:** Autorizar operación por rol. **Reglas:** RN-IAM-003, RN-IAM-009.
**Origen:** DEC-137, DEC-138; secciones T/PDF de las RN conservadas. **Dependencia:** BATCH 01 define contrato/validaciones sin ampliar la regla; BATCH 04/05 aporta evidencia real.

| Criterio | Escenario y resultado observable | Validación futura |
|---|---|---|
| CA-02.01-P | Rol con facultad acordada ejecuta la operación dentro de su ámbito. | POC-04 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-02.01-N | Rol sin facultad no ejecuta la operación. | POC-04 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-02.01-L | Permiso pendiente no se presume concedido; detalle BATCH 01. | POC-04 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |

**Concurrencia:** se mantienen autorización, estados e invariantes transversales; diseño y pruebas posteriores no quedan exentos por ausencia de CA-C.

### RF-02.02 — Aislar datos por flotilla y servicio

**Estado:** Vigente. **Responsabilidad:** Aislar datos por flotilla y servicio. **Reglas:** RN-IAM-003, RN-SUP-001, RN-IAM-009, RN-IAM-010.
**Origen:** DEC-137, DEC-138; secciones T/PDF de las RN conservadas. **Dependencia:** BATCH 01 define contrato/validaciones sin ampliar la regla; BATCH 04/05 aporta evidencia real.

| Criterio | Escenario y resultado observable | Validación futura |
|---|---|---|
| CA-02.02-P | Encargado accede a datos de su grupo; participante a su servicio. | POC-04 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-02.02-N | Cambiar ID a flotilla/servicio ajeno no permite lectura ni efecto. | POC-04 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-02.02-L | Desafiliación aplica retiro de seguimiento según RF-26.04. | POC-04 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-02.02-C | Solicitudes concurrentes no mezclan datos de dos flotillas. | POC-04 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |

### RF-02.03 — Autorizar por recurso, operación y fase y revocar accesos

**Estado:** Vigente. **Responsabilidad:** Autorizar por recurso, operación y fase y revocar accesos. **Reglas:** RN-IAM-009, RN-IAM-010.
**Origen:** DEC-137, DEC-138; secciones T/PDF de las RN conservadas. **Dependencia:** Diseño BATCH 01; no autoriza implementación. Condiciones legales/contractuales explícitas prevalecen.

| Criterio | Escenario y resultado observable | Validación futura |
|---|---|---|
| CA-02.03-P | Acceso mínimo necesario de cada actor a datos de servicio/fase/flotilla; facultad específica para fondos personales. | POC-04 aporte técnico parcial; BATCH 04/05 tras diseño BATCH 01 y validaciones condicionantes; no POC adicional |
| CA-02.03-N | ID de otra flotilla, fase no permitida o consulta personal sin facultad se rechaza también en API/Storage/Realtime/exportaciones. | POC-04 aporte técnico parcial; BATCH 04/05 tras diseño BATCH 01 y validaciones condicionantes; no POC adicional |
| CA-02.03-L | Desafiliación final revoca seguimiento actual, conserva solo historia autorizada; no se fija plazo de propagación sin diseño. | POC-04 aporte técnico parcial; BATCH 04/05 tras diseño BATCH 01 y validaciones condicionantes; no POC adicional |
| CA-02.03-C | Lectura/suscripción concurrente con revocación no mantiene acceso indebido; tratamiento de mensajes en vuelo en BATCH 01. | POC-04 aporte técnico parcial; BATCH 04/05 tras diseño BATCH 01 y validaciones condicionantes; no POC adicional |

## MOD-03 — Gestión de clientes

### RF-03.01 — Registrar perfil de cliente

**Estado:** Vigente. **Responsabilidad:** Registrar perfil de cliente. **Reglas:** RN-CLI-001.
**Origen:** secciones T/PDF consignadas en cada RN. **Dependencia:** BATCH 01 define contrato/validaciones sin ampliar la regla; BATCH 04/05 aporta evidencia real.

| Criterio | Escenario y resultado observable | Validación futura |
|---|---|---|
| CA-03.01-P | Registro conserva nombres, apellidos, teléfono y correo declarados. | BATCH 04/05; no requiere POC específica |
| CA-03.01-N | Datos requeridos según diseño faltantes no producen perfil válido. | BATCH 04/05; no requiere POC específica |
| CA-03.01-L | Obligatoriedad y validación exacta se detallan en BATCH 01; no se inventa identidad extra. | BATCH 04/05; no requiere POC específica |

**Concurrencia:** se mantienen autorización, estados e invariantes transversales; diseño y pruebas posteriores no quedan exentos por ausencia de CA-C.

### RF-03.02 — Actualizar perfil propio

**Estado:** Vigente. **Responsabilidad:** Actualizar perfil propio. **Reglas:** RN-CLI-001, RN-IAM-003.
**Origen:** secciones T/PDF consignadas en cada RN. **Dependencia:** BATCH 01 define contrato/validaciones sin ampliar la regla; BATCH 04/05 aporta evidencia real.

| Criterio | Escenario y resultado observable | Validación futura |
|---|---|---|
| CA-03.02-P | Cliente modifica sus datos y posterior lectura refleja el cambio. | BATCH 04/05; no requiere POC específica |
| CA-03.02-N | Cliente no actualiza perfil de otro usuario. | BATCH 04/05; no requiere POC específica |
| CA-03.02-L | No concede edición de restricciones de cuenta. | BATCH 04/05; no requiere POC específica |

**Concurrencia:** se mantienen autorización, estados e invariantes transversales; diseño y pruebas posteriores no quedan exentos por ausencia de CA-C.

### RF-03.03 — Aplicar restricciones al solicitar

**Estado:** Vigente. **Responsabilidad:** Aplicar restricciones al solicitar. **Reglas:** RN-CLI-002, RN-IAM-004, RN-CAL-006.
**Origen:** DEC-029, DEC-098, DEC-140; secciones T/PDF de las RN conservadas. **Dependencia:** BATCH 01 define contrato/validaciones sin ampliar la regla; BATCH 04/05 aporta evidencia real.

| Criterio | Escenario y resultado observable | Validación futura |
|---|---|---|
| CA-03.03-P | Cuenta sin restricción aplicable puede solicitar si cumple las demás reglas. | BATCH 04/05; no requiere POC específica |
| CA-03.03-N | Restricción vigente aplicable impide la solicitud desde backend. | BATCH 04/05; no requiere POC específica |
| CA-03.03-L | Ventana inicial de reincidencia 30 días y escala DEC-140–144; se requiere evento verificado, revisión y seguridad, no sancionar por acusación aislada. | BATCH 04/05; no requiere POC específica |
| CA-03.03-C | Actualización de perfil no elimina restricción administrativa. | BATCH 04/05; no requiere POC específica |

## MOD-04 — Gestión de conductores

### RF-04.01 — Registrar datos de conductor

**Estado:** Vigente. **Responsabilidad:** Registrar datos de conductor. **Reglas:** RN-CON-001.
**Origen:** secciones T/PDF consignadas en cada RN. **Dependencia:** BATCH 01 define contrato/validaciones sin ampliar la regla; BATCH 04/05 aporta evidencia real.

| Criterio | Escenario y resultado observable | Validación futura |
|---|---|---|
| CA-04.01-P | Se conservan nombre, apellido, nacimiento, DPI, teléfono, licencia y correo del conductor. | BATCH 04/05; no requiere POC específica |
| CA-04.01-N | Acceso de tercero no autorizado a documentos es rechazado. | BATCH 04/05; no requiere POC específica |
| CA-04.01-L | Validación y permisos de edición documental pendientes BATCH 01. | BATCH 04/05; no requiere POC específica |

**Concurrencia:** se mantienen autorización, estados e invariantes transversales; diseño y pruebas posteriores no quedan exentos por ausencia de CA-C.

### RF-04.02 — Controlar habilitación de conductor

**Estado:** Vigente. **Responsabilidad:** Controlar habilitación de conductor. **Reglas:** RN-CON-002.
**Origen:** secciones T/PDF consignadas en cada RN. **Dependencia:** BATCH 01 define contrato/validaciones sin ampliar la regla; BATCH 04/05 aporta evidencia real.

| Criterio | Escenario y resultado observable | Validación futura |
|---|---|---|
| CA-04.02-P | Conductor aprobado cumple prerrequisito para operar. | BATCH 04/05; no requiere POC específica |
| CA-04.02-N | Conductor no aprobado no se activa para operar. | BATCH 04/05; no requiere POC específica |
| CA-04.02-L | Flujo y facultad administrativa detallada de aprobación se precisan en BATCH 01. | BATCH 04/05; no requiere POC específica |
| CA-04.02-C | Operaciones simultáneas no permiten saltar condición de aprobación. | BATCH 04/05; no requiere POC específica |

### RF-04.03 — Restringir consulta de documentación

**Estado:** Vigente. **Responsabilidad:** Restringir consulta de documentación. **Reglas:** RN-CON-001, RN-IAM-003, RN-IAM-009.
**Origen:** DEC-137, DEC-138; secciones T/PDF de las RN conservadas. **Dependencia:** BATCH 01 define contrato/validaciones sin ampliar la regla; BATCH 04/05 aporta evidencia real.

| Criterio | Escenario y resultado observable | Validación futura |
|---|---|---|
| CA-04.03-P | Actor con facultad definida consulta únicamente documentos de su ámbito. | POC-04 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-04.03-N | Cliente o conductor ajeno no obtiene DPI/licencia privados. | POC-04 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-04.03-L | Consulta administrativa exhaustiva no se presume; PER-P02 en actores. | POC-04 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |

**Concurrencia:** se mantienen autorización, estados e invariantes transversales; diseño y pruebas posteriores no quedan exentos por ausencia de CA-C.

## MOD-05 — Gestión de vehículos

### RF-05.01 — Registrar vehículo por actor facultado

**Estado:** Vigente. **Responsabilidad:** Registrar vehículo por actor facultado. **Reglas:** RN-VEH-001.
**Origen:** DEC-017; secciones T/PDF consignadas en cada RN. **Dependencia:** BATCH 01 define contrato/validaciones sin ampliar la regla; BATCH 04/05 aporta evidencia real.

| Criterio | Escenario y resultado observable | Validación futura |
|---|---|---|
| CA-05.01-P | Independiente o encargado registra tarjeta, placa, calcomanía y fotografía. | BATCH 04/05; no requiere POC específica |
| CA-05.01-N | Actor sin facultad de registro no crea un vehículo operativo. | BATCH 04/05; no requiere POC específica |
| CA-05.01-L | Registro no equivale a aprobación administrativa. | BATCH 04/05; no requiere POC específica |

**Concurrencia:** se mantienen autorización, estados e invariantes transversales; diseño y pruebas posteriores no quedan exentos por ausencia de CA-C.

### RF-05.02 — Exigir aprobación del vehículo

**Estado:** Vigente. **Responsabilidad:** Exigir aprobación del vehículo. **Reglas:** RN-VEH-002.
**Origen:** DEC-017; secciones T/PDF consignadas en cada RN. **Dependencia:** BATCH 01 define contrato/validaciones sin ampliar la regla; BATCH 04/05 aporta evidencia real.

| Criterio | Escenario y resultado observable | Validación futura |
|---|---|---|
| CA-05.02-P | Vehículo aprobado cumple condición documental de operación. | BATCH 04/05; no requiere POC específica |
| CA-05.02-N | Vehículo pendiente/no aprobado no se usa operativamente. | BATCH 04/05; no requiere POC específica |
| CA-05.02-L | No se añade control de vencimiento automático no ratificado. | BATCH 04/05; no requiere POC específica |

**Concurrencia:** se mantienen autorización, estados e invariantes transversales; diseño y pruebas posteriores no quedan exentos por ausencia de CA-C.

### RF-05.03 — Verificar capacidad del vehículo

**Estado:** Vigente. **Responsabilidad:** Verificar capacidad del vehículo. **Reglas:** RN-VEH-003, RN-VEH-005, RN-VEH-006.
**Origen:** DEC-118, DEC-124; secciones T/PDF de las RN conservadas. **Dependencia:** BATCH 01 define contrato/validaciones sin ampliar la regla; BATCH 04/05 aporta evidencia real.

| Criterio | Escenario y resultado observable | Validación futura |
|---|---|---|
| CA-05.03-P | De uno a cuatro pasajeros, excluido piloto, son elegibles solo si no superan capacidad legal/homologada/segura de esa unidad; carga según vehículo autorizado. | POC-02 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-05.03-N | Más de cuatro pasajeros o más que la capacidad legal autorizada de la unidad se rechazan; no habilitar asiento delantero sin homologación/norma/seguridad. | POC-02 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-05.03-L | Se aplica menor límite entre cuatro y capacidad legal: unidad autorizada para tres admite tres, rechaza cuatro; una para cuatro admite cuatro, rechaza cinco. Sin fijar pesos/dimensiones no validados. | POC-02 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |

**Concurrencia:** se mantienen autorización, estados e invariantes transversales; diseño y pruebas posteriores no quedan exentos por ausencia de CA-C.

## MOD-06 — Asignaciones y jornadas

### RF-06.01 — Asignar vehículo a jornada de conductor

**Estado:** Vigente. **Responsabilidad:** Asignar vehículo a jornada de conductor. **Reglas:** RN-JOR-001, RN-JOR-002, RN-JOR-003.
**Origen:** DEC-004, DEC-005; secciones T/PDF consignadas en cada RN. **Dependencia:** BATCH 01 define contrato/validaciones sin ampliar la regla; BATCH 04/05 aporta evidencia real.

| Criterio | Escenario y resultado observable | Validación futura |
|---|---|---|
| CA-06.01-P | Asignación válida identifica un conductor y un vehículo en jornada. | POC-06 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-06.01-N | Asignación solapada del mismo conductor o vehículo se rechaza. | POC-06 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-06.01-L | Turnos distintos permiten reutilización. | POC-06 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-06.01-C | Dos altas simultáneas nunca producen doble asignación operativa. | POC-06 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |

### RF-06.02 — Registrar contexto de servicio

**Estado:** Vigente. **Responsabilidad:** Registrar contexto de servicio. **Reglas:** RN-JOR-004.
**Origen:** secciones T/PDF consignadas en cada RN. **Dependencia:** BATCH 01 define contrato/validaciones sin ampliar la regla; BATCH 04/05 aporta evidencia real.

| Criterio | Escenario y resultado observable | Validación futura |
|---|---|---|
| CA-06.02-P | Servicio conserva conductor, vehículo, jornada y flotilla de su ejecución. | BATCH 04/05; no requiere POC específica |
| CA-06.02-N | Lectura histórica no sustituye contexto por afiliación actual. | BATCH 04/05; no requiere POC específica |
| CA-06.02-L | Desafiliación pendiente permite resolver servicios adjudicados conservando contexto original; no ratifica prohibición general de cambio de vehículo ni múltiples encargados. | BATCH 04/05; no requiere POC específica |

**Concurrencia:** se mantienen autorización, estados e invariantes transversales; diseño y pruebas posteriores no quedan exentos por ausencia de CA-C.

### RF-06.03 — Desconectar jornada y detener GPS

**Estado:** Vigente. **Responsabilidad:** Desconectar jornada y detener GPS. **Reglas:** RN-GEO-003.
**Origen:** secciones T/PDF consignadas en cada RN. **Dependencia:** BATCH 01 define contrato/validaciones sin ampliar la regla; BATCH 04/05 aporta evidencia real.

| Criterio | Escenario y resultado observable | Validación futura |
|---|---|---|
| CA-06.03-P | Al desconectar se detiene transmisión de ubicación de la jornada. | POC-01 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-06.03-N | Desconexión no sigue publicando muestras como conductor activo. | POC-01 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-06.03-L | No se exige al SO reactivar app tras cierre forzado. | POC-01 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-06.03-C | Muestras en vuelo no deben reabrir jornada ni presentarse como activas; mecanismo BATCH 01. | POC-01 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |

## MOD-07 — Municipios y cobertura

### RF-07.01 — Gestionar identificación territorial

**Estado:** Vigente. **Responsabilidad:** Gestionar identificación territorial. **Reglas:** RN-TER-002, RN-IAM-009, RN-IAM-003.
**Origen:** DEC-137, DEC-138; secciones T/PDF de las RN conservadas. **Dependencia:** BATCH 01 define contrato/validaciones sin ampliar la regla; BATCH 04/05 aporta evidencia real.

| Criterio | Escenario y resultado observable | Validación futura |
|---|---|---|
| CA-07.01-P | Registro municipal conserva nombre, departamento, país y localización. | BATCH 04/05; no requiere POC específica |
| CA-07.01-N | Datos territoriales ajenos no se exponen por falta de permiso. | BATCH 04/05; no requiere POC específica |
| CA-07.01-L | Quién crea/edita polígonos es permiso pendiente BATCH 01; no se atribuye a encargado. | BATCH 04/05; no requiere POC específica |

**Concurrencia:** se mantienen autorización, estados e invariantes transversales; diseño y pruebas posteriores no quedan exentos por ausencia de CA-C.

### RF-07.02 — Validar cobertura de origen y destino

**Estado:** Vigente. **Responsabilidad:** Validar cobertura de origen y destino. **Reglas:** RN-TER-001.
**Origen:** DEC-012, DEC-066; secciones T/PDF consignadas en cada RN. **Dependencia:** BATCH 01 define contrato/validaciones sin ampliar la regla; BATCH 04/05 aporta evidencia real.

| Criterio | Escenario y resultado observable | Validación futura |
|---|---|---|
| CA-07.02-P | Origen y destino dentro de municipio autorizado pasan control territorial. | POC-02, POC-07 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-07.02-N | Origen o destino fuera del territorio autorizado se rechaza. | POC-02, POC-07 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-07.02-L | Frontera y GPS impreciso requieren POC-02; ruta intermedia externa PEN-15. | POC-02, POC-07 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |

**Concurrencia:** se mantienen autorización, estados e invariantes transversales; diseño y pruebas posteriores no quedan exentos por ausencia de CA-C.

## MOD-08 — Flotillas y afiliaciones

### RF-08.01 — Clasificar conductor independiente o afiliado

**Estado:** Vigente. **Responsabilidad:** Clasificar conductor independiente o afiliado. **Reglas:** RN-FLO-001.
**Origen:** DEC-002; secciones T/PDF consignadas en cada RN. **Dependencia:** BATCH 01 define contrato/validaciones sin ampliar la regla; BATCH 04/05 aporta evidencia real.

| Criterio | Escenario y resultado observable | Validación futura |
|---|---|---|
| CA-08.01-P | Conductor se identifica con su condición de independiente o afiliado actual. | BATCH 04/05; no requiere POC específica |
| CA-08.01-N | Condición afiliado no se otorga sin aceptación. | BATCH 04/05; no requiere POC específica |
| CA-08.01-L | Sin afiliación activa mantiene condición independiente, sin inventar membresías múltiples. | BATCH 04/05; no requiere POC específica |

**Concurrencia:** se mantienen autorización, estados e invariantes transversales; diseño y pruebas posteriores no quedan exentos por ausencia de CA-C.

### RF-08.02 — Emitir invitación de flotilla

**Estado:** Vigente. **Responsabilidad:** Emitir invitación de flotilla. **Reglas:** RN-FLO-002, RN-IAM-003.
**Origen:** DEC-015; secciones T/PDF consignadas en cada RN. **Dependencia:** BATCH 01 define contrato/validaciones sin ampliar la regla; BATCH 04/05 aporta evidencia real.

| Criterio | Escenario y resultado observable | Validación futura |
|---|---|---|
| CA-08.02-P | Encargado invita conductor a su propio grupo. | BATCH 04/05; no requiere POC específica |
| CA-08.02-N | Actor sin facultad no invita en nombre de otra flotilla. | BATCH 04/05; no requiere POC específica |
| CA-08.02-L | Invitación por sí sola no concede supervisión. | BATCH 04/05; no requiere POC específica |

**Concurrencia:** se mantienen autorización, estados e invariantes transversales; diseño y pruebas posteriores no quedan exentos por ausencia de CA-C.

### RF-08.03 — Aceptar afiliación exclusiva

**Estado:** Vigente. **Responsabilidad:** Aceptar afiliación exclusiva. **Reglas:** RN-FLO-003, RN-FLO-004.
**Origen:** DEC-015, DEC-016; secciones T/PDF consignadas en cada RN. **Dependencia:** BATCH 01 define contrato/validaciones sin ampliar la regla; BATCH 04/05 aporta evidencia real.

| Criterio | Escenario y resultado observable | Validación futura |
|---|---|---|
| CA-08.03-P | Aceptación del conductor confirma afiliación si no tiene otra activa. | POC-06 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-08.03-N | Sin aceptación o con afiliación activa incompatible no se crea segunda. | POC-06 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-08.03-L | Conductor con cero afiliaciones puede aceptar una. | POC-06 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-08.03-C | Dos aceptaciones paralelas no generan dos flotillas activas. | POC-06 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |

### RF-08.04 — Conservar historial de pertenencia

**Estado:** Vigente. **Responsabilidad:** Conservar historial de pertenencia. **Reglas:** RN-FLO-005, RN-FLO-007.
**Origen:** DEC-112; secciones T/PDF de las RN conservadas. **Dependencia:** BATCH 01 define contrato/validaciones sin ampliar la regla; BATCH 04/05 aporta evidencia real.

| Criterio | Escenario y resultado observable | Validación futura |
|---|---|---|
| CA-08.04-P | Desafiliación conserva la pertenencia histórica. | BATCH 04/05; no requiere POC específica |
| CA-08.04-N | Una nueva afiliación no borra el contexto previo. | BATCH 04/05; no requiere POC específica |
| CA-08.04-L | Al finalizar afiliación se revoca seguimiento en tiempo real sin borrar historia; desafiliación pendiente y compromisos se rigen por DEC-112–114. | BATCH 04/05; no requiere POC específica |

**Concurrencia:** se mantienen autorización, estados e invariantes transversales; diseño y pruebas posteriores no quedan exentos por ausencia de CA-C.

### RF-08.05 — Gestionar desafiliación pendiente y sus compromisos

**Estado:** Vigente. **Responsabilidad:** Gestionar desafiliación pendiente y sus compromisos. **Reglas:** RN-FLO-007, RN-FLO-008, RN-TRA-007.
**Origen:** DEC-112, DEC-113, DEC-114; secciones T/PDF de las RN conservadas. **Dependencia:** Diseño BATCH 01; no autoriza implementación. Condiciones legales/contractuales explícitas prevalecen.

| Criterio | Escenario y resultado observable | Validación futura |
|---|---|---|
| CA-08.05-P | Conductor o encargado autorizado inicia sin consentimiento de contraparte; con compromisos queda pendiente, resuelve previos y luego retorna aporte libre/finaliza afiliación. | POC-06 aporte técnico parcial; BATCH 04/05 tras diseño BATCH 01 y validaciones condicionantes; no POC adicional |
| CA-08.05-N | Durante proceso no confirmar nuevas adjudicaciones ni transferencias de flotilla; nunca devolver reserva comprometida ni saldo personal. | POC-06 aporte técnico parcial; BATCH 04/05 tras diseño BATCH 01 y validaciones condicionantes; no POC adicional |
| CA-08.05-L | Sin compromisos puede finalizar conforme contrato; con actual y siguiente ambos compromisos deben resolverse, sin bloquear seguridad. | POC-06 aporte técnico parcial; BATCH 04/05 tras diseño BATCH 01 y validaciones condicionantes; no POC adicional |
| CA-08.05-C | Desafiliación/cobro/transferencia/nueva afiliación concurrentes no duplican pertenencia activa ni fondos; registro de origen preservado. | POC-06 aporte técnico parcial; BATCH 04/05 tras diseño BATCH 01 y validaciones condicionantes; no POC adicional |

## MOD-09 — Tarifas y precios mínimos

### RF-09.01 — Calcular mínimo de pasajeros

**Estado:** Vigente. **Responsabilidad:** Calcular mínimo de pasajeros. **Reglas:** RN-TAR-001, RN-TAR-006, RN-VEH-006.
**Origen:** DEC-026, DEC-082, DEC-084, DEC-124; secciones T/PDF de las RN conservadas. **Dependencia:** BATCH 01 define contrato/validaciones sin ampliar la regla; BATCH 04/05 aporta evidencia real.

| Criterio | Escenario y resultado observable | Validación futura |
|---|---|---|
| CA-09.01-P | Tres personas con base de referencia Q4 producen mínimo Q12. | BATCH 04/05; no requiere POC específica |
| CA-09.01-N | Cantidad cero/negativa no genera solicitud válida; no se calcula cobro arbitrario. | BATCH 04/05; no requiere POC específica |
| CA-09.01-L | Una persona usa una base; máximo efectivo menor entre cuatro y capacidad legal, sin incluir piloto ni asumir tarifa municipal real de Q4. | BATCH 04/05; no requiere POC específica |

**Concurrencia:** se mantienen autorización, estados e invariantes transversales; diseño y pruebas posteriores no quedan exentos por ausencia de CA-C.

### RF-09.02 — Calcular mínimo de encomiendas

**Estado:** Vigente. **Responsabilidad:** Calcular mínimo de encomiendas. **Reglas:** RN-TAR-002, RN-TAR-007.
**Origen:** DEC-026, DEC-083, DEC-085; secciones T/PDF consignadas en cada RN. **Dependencia:** BATCH 01 define contrato/validaciones sin ampliar la regla; BATCH 04/05 aporta evidencia real.

| Criterio | Escenario y resultado observable | Validación futura |
|---|---|---|
| CA-09.02-P | Tres bultos con base Q4 producen mínimo Q12. | BATCH 04/05; no requiere POC específica |
| CA-09.02-N | Cantidad inválida no produce oferta válida. | BATCH 04/05; no requiere POC específica |
| CA-09.02-L | Un bulto usa una base; peso/dimensiones siguen PEN-09. | BATCH 04/05; no requiere POC específica |

**Concurrencia:** se mantienen autorización, estados e invariantes transversales; diseño y pruebas posteriores no quedan exentos por ausencia de CA-C.

### RF-09.03 — Resolver base municipal por servicio

**Estado:** Vigente. **Responsabilidad:** Resolver base municipal por servicio. **Reglas:** RN-TAR-005.
**Origen:** DEC-093; secciones T/PDF consignadas en cada RN. **Dependencia:** BATCH 01 define contrato/validaciones sin ampliar la regla; BATCH 04/05 aporta evidencia real.

| Criterio | Escenario y resultado observable | Validación futura |
|---|---|---|
| CA-09.03-P | Pasajeros y bultos usan su respectiva base del municipio. | BATCH 04/05; no requiere POC específica |
| CA-09.03-N | No se aplica base de otro servicio o municipio silenciosamente. | BATCH 04/05; no requiere POC específica |
| CA-09.03-L | DEC-075 ratifica precedencia municipio+servicio > municipio > global; parámetros incompatibles o sin valor aplicable requieren contrato de BATCH 01. | BATCH 04/05; no requiere POC específica |

**Concurrencia:** se mantienen autorización, estados e invariantes transversales; diseño y pruebas posteriores no quedan exentos por ausencia de CA-C.

### RF-09.04 — Validar oferta respecto al mínimo

**Estado:** Vigente. **Responsabilidad:** Validar oferta respecto al mínimo. **Reglas:** RN-TAR-003.
**Origen:** DEC-091, DEC-026; secciones T/PDF consignadas en cada RN. **Dependencia:** BATCH 01 define contrato/validaciones sin ampliar la regla; BATCH 04/05 aporta evidencia real.

| Criterio | Escenario y resultado observable | Validación futura |
|---|---|---|
| CA-09.04-P | Oferta igual al mínimo supera este control. | POC-06 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-09.04-N | Oferta menor al mínimo se rechaza en backend. | POC-06 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-09.04-L | Adicional negociado puede ser cero; ambas partes pueden acordar mínimo. | POC-06 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-09.04-C | Contraofertas paralelas se validan cada una, sin permitir monto inferior. | POC-06 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |

### RF-09.05 — Excluir recargo automático por distancia

**Estado:** Vigente. **Responsabilidad:** Excluir recargo automático por distancia. **Reglas:** RN-TAR-004.
**Origen:** DEC-090; secciones T/PDF consignadas en cada RN. **Dependencia:** BATCH 01 define contrato/validaciones sin ampliar la regla; BATCH 04/05 aporta evidencia real.

| Criterio | Escenario y resultado observable | Validación futura |
|---|---|---|
| CA-09.05-P | Misma cantidad y base mantienen mínimo al cambiar distancia. | BATCH 04/05; no requiere POC específica |
| CA-09.05-N | Motor no suma importe por km en tuc-tuc. | BATCH 04/05; no requiere POC específica |
| CA-09.05-L | Aplica a pasajeros y bultos; flete futuro no se activa. | BATCH 04/05; no requiere POC específica |

**Concurrencia:** se mantienen autorización, estados e invariantes transversales; diseño y pruebas posteriores no quedan exentos por ausencia de CA-C.

## MOD-10 — Solicitudes de servicios

### RF-10.01 — Capturar solicitud de transporte

**Estado:** Vigente. **Responsabilidad:** Capturar solicitud de transporte. **Reglas:** RN-SOL-001, RN-ENC-013.
**Origen:** DEC-119; secciones T/PDF de las RN conservadas. **Dependencia:** BATCH 01 define contrato/validaciones sin ampliar la regla; BATCH 04/05 aporta evidencia real.

| Criterio | Escenario y resultado observable | Validación futura |
|---|---|---|
| CA-10.01-P | Cliente registra origen, destino, cantidad y oferta para su servicio. | BATCH 04/05; no requiere POC específica |
| CA-10.01-N | Falta de datos necesarios no genera solicitud válida. | BATCH 04/05; no requiere POC específica |
| CA-10.01-L | Cantidad se declara antes de negociar; paquetes adicionales exigen renegociación previa al transporte, nuevo mínimo, doble aceptación y actualización de reserva; carga insegura rechazada. | BATCH 04/05; no requiere POC específica |

**Concurrencia:** se mantienen autorización, estados e invariantes transversales; diseño y pruebas posteriores no quedan exentos por ausencia de CA-C.

### RF-10.02 — Distribuir a conductores elegibles

**Estado:** Vigente. **Responsabilidad:** Distribuir a conductores elegibles. **Reglas:** RN-SOL-002, RN-IAM-004, RN-SAL-013, RN-FLO-008.
**Origen:** DEC-098, DEC-100, DEC-113; secciones T/PDF de las RN conservadas. **Dependencia:** BATCH 01 define contrato/validaciones sin ampliar la regla; BATCH 04/05 aporta evidencia real.

| Criterio | Escenario y resultado observable | Validación futura |
|---|---|---|
| CA-10.02-P | Activos con municipio/vehículo/capacidad/saldo/GPS y cupo elegibles reciben solicitud. | POC-02, POC-04, POC-07 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-10.02-N | Inactivo o inelegible no recibe acceso a solicitud. | POC-02, POC-04, POC-07 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-10.02-L | Radio de protección inicial 500 m es de cancelación, no radio de distribución. Radios de búsqueda y edad/precisión GPS exactas siguen pendientes; déficit y desafiliación se aplican con condiciones de DEC-100/113. | POC-02, POC-04, POC-07 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-10.02-C | Cambios de cupo se revalidan al adjudicar; no confundir recibir con reservar. | POC-02, POC-04, POC-07 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |

## MOD-11 — Negociación bidireccional

### RF-11.01 — Registrar contraoferta de cliente

**Estado:** Vigente. **Responsabilidad:** Registrar contraoferta de cliente. **Reglas:** RN-NEG-001, RN-TAR-003.
**Origen:** DEC-007, DEC-091, DEC-026; secciones T/PDF consignadas en cada RN. **Dependencia:** BATCH 01 define contrato/validaciones sin ampliar la regla; BATCH 04/05 aporta evidencia real.

| Criterio | Escenario y resultado observable | Validación futura |
|---|---|---|
| CA-11.01-P | Cliente emite contraoferta >= mínimo al conductor correspondiente. | POC-04, POC-07 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-11.01-N | Cliente no contraoferta en negociación ajena. | POC-04, POC-07 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-11.01-L | No se cambia mínimo por distancia. | POC-04, POC-07 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-11.01-C | Contraofertas simultáneas preservan versiones independientes. | POC-04, POC-07 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |

### RF-11.02 — Registrar contraoferta de conductor

**Estado:** Vigente. **Responsabilidad:** Registrar contraoferta de conductor. **Reglas:** RN-NEG-001, RN-TAR-003.
**Origen:** DEC-007, DEC-091, DEC-026; secciones T/PDF consignadas en cada RN. **Dependencia:** BATCH 01 define contrato/validaciones sin ampliar la regla; BATCH 04/05 aporta evidencia real.

| Criterio | Escenario y resultado observable | Validación futura |
|---|---|---|
| CA-11.02-P | Conductor emite contraoferta >= mínimo a cliente de negociación autorizada. | POC-04, POC-07 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-11.02-N | Conductor no modifica oferta de competidor. | POC-04, POC-07 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-11.02-L | Oferta exactamente mínima permitida. | POC-04, POC-07 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-11.02-C | Contraofertas simultáneas no se atribuyen a otro conductor. | POC-04, POC-07 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |

### RF-11.03 — Conservar historial y versión de oferta

**Estado:** Vigente. **Responsabilidad:** Conservar historial y versión de oferta. **Reglas:** RN-NEG-002, RN-POL-009.
**Origen:** DEC-097; secciones T/PDF de las RN conservadas. **Dependencia:** BATCH 01 define contrato/validaciones sin ampliar la regla; BATCH 04/05 aporta evidencia real.

| Criterio | Escenario y resultado observable | Validación futura |
|---|---|---|
| CA-11.03-P | Solicitud publicada conserva versión de políticas comerciales durante negociación, adjudicación y ejecución mientras permanezca vigente; historial de ofertas y versiones recuperable. | POC-04, POC-07 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-11.03-N | Nueva oferta no sobrescribe historia como si no existiera. | POC-04, POC-07 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-11.03-L | Congelación comercial ocurre al publicar, no al adjudicar. Restricciones de seguridad/suspensiones pueden aplicar inmediatamente; contrato técnico de versiones en BATCH 01. | POC-04, POC-07 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-11.03-C | Emisiones paralelas no pierden una oferta confirmada. | POC-04, POC-07 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |

### RF-11.04 — Verificar expiración al aceptar

**Estado:** Vigente. **Responsabilidad:** Verificar expiración al aceptar. **Reglas:** RN-NEG-003.
**Origen:** secciones T/PDF consignadas en cada RN. **Dependencia:** BATCH 01 define contrato/validaciones sin ampliar la regla; BATCH 04/05 aporta evidencia real.

| Criterio | Escenario y resultado observable | Validación futura |
|---|---|---|
| CA-11.04-P | Oferta todavía válida puede pasar al proceso de adjudicación. | POC-06 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-11.04-N | Oferta vencida no se adjudica. | POC-06 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-11.04-L | Duración y frontera exacta de expiración pendientes; no adoptar 30 s. | POC-06 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-11.04-C | Aceptación/expiración concurrentes tienen un resultado consistente. | POC-06 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |

### RF-11.05 — Proteger ofertas de competidores

**Estado:** Vigente. **Responsabilidad:** Proteger ofertas de competidores. **Reglas:** RN-NEG-004.
**Origen:** secciones T/PDF consignadas en cada RN. **Dependencia:** BATCH 01 define contrato/validaciones sin ampliar la regla; BATCH 04/05 aporta evidencia real.

| Criterio | Escenario y resultado observable | Validación futura |
|---|---|---|
| CA-11.05-P | Cada negociación solo muestra las ofertas autorizadas de sus participantes. | POC-04 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-11.05-N | Conductor competidor no puede consultar esa oferta. | POC-04 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-11.05-L | Historial mantiene el mismo ámbito de privacidad. | POC-04 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-11.05-C | Suscripciones concurrentes no filtran ofertas de otra negociación. | POC-04 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |

## MOD-12 — Asignación de servicios

### RF-12.01 — Adjudicar de manera exclusiva

**Estado:** Vigente. **Responsabilidad:** Adjudicar de manera exclusiva. **Reglas:** RN-ADJ-001.
**Origen:** secciones T/PDF consignadas en cada RN. **Dependencia:** BATCH 01 define contrato/validaciones sin ampliar la regla; BATCH 04/05 aporta evidencia real.

| Criterio | Escenario y resultado observable | Validación futura |
|---|---|---|
| CA-12.01-P | Aceptación elegible confirma un adjudicatario. | POC-06, POC-07 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-12.01-N | Servicio ya adjudicado no acepta otro conductor. | POC-06, POC-07 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-12.01-L | Exclusividad por servicio y límites del conductor se verifican juntos. | POC-06, POC-07 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-12.01-C | Dos aceptaciones incompatibles confirman como máximo una. | POC-06, POC-07 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |

### RF-12.02 — Coordinar adjudicación con reserva

**Estado:** Vigente. **Responsabilidad:** Coordinar adjudicación con reserva. **Reglas:** RN-ADJ-002, RN-SAL-006, RN-FIN-008.
**Origen:** DEC-019, DEC-096; secciones T/PDF de las RN conservadas. **Dependencia:** BATCH 01 define contrato/validaciones sin ampliar la regla; BATCH 04/05 aporta evidencia real.

| Criterio | Escenario y resultado observable | Validación futura |
|---|---|---|
| CA-12.02-P | Adjudicación y reserva suficiente confirman juntas. | POC-06, POC-07 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-12.02-N | Fallo de reserva impide adjudicación. | POC-06, POC-07 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-12.02-L | Fondos exactamente iguales a la comisión calculada y redondeada ROUND_HALF_UP al adjudicar permiten reservar; Q10.10 al 5% produce Q0.51. | POC-06, POC-07 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-12.02-C | Fallo/rollback no deja reserva huérfana ni adjudicación sin fondos. | POC-06, POC-07 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |

### RF-12.03 — Cerrar negociaciones competidoras

**Estado:** Vigente. **Responsabilidad:** Cerrar negociaciones competidoras. **Reglas:** RN-ADJ-003.
**Origen:** secciones T/PDF consignadas en cada RN. **Dependencia:** BATCH 01 define contrato/validaciones sin ampliar la regla; BATCH 04/05 aporta evidencia real.

| Criterio | Escenario y resultado observable | Validación futura |
|---|---|---|
| CA-12.03-P | Tras adjudicación las otras negociaciones ya no son aceptables. | POC-04, POC-06, POC-07 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-12.03-N | Oferta de competidor no reasigna servicio confirmado. | POC-04, POC-06, POC-07 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-12.03-L | Persistencia verdadera prevalece sobre una notificación retrasada. | POC-04, POC-06, POC-07 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-12.03-C | Aceptación competidora tardía no produce segunda asignación. | POC-04, POC-06, POC-07 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |

### RF-12.04 — Fijar límite de llegada comprometido al adjudicar

**Estado:** Vigente. **Responsabilidad:** Fijar límite de llegada comprometido al adjudicar. **Reglas:** RN-RES-009.
**Origen:** DEC-153; secciones T/PDF de las RN conservadas. **Dependencia:** Diseño BATCH 01; no autoriza implementación. Condiciones legales/contractuales explícitas prevalecen.

| Criterio | Escenario y resultado observable | Validación futura |
|---|---|---|
| CA-12.04-P | Servidor registra límite de llegada al adjudicar; siguiente considera restante actual, transición y desplazamiento. | POC-06 aporte técnico parcial; BATCH 04/05 tras diseño BATCH 01 y validaciones condicionantes; no POC adicional |
| CA-12.04-N | ETA dinámico posterior mayor no amplía automáticamente límite ni cambia origen del reloj de gracia. | POC-06 aporte técnico parcial; BATCH 04/05 tras diseño BATCH 01 y validaciones condicionantes; no POC adicional |
| CA-12.04-L | En instante igual al límite no se ha superado; después se cumple retraso, pero cancelación ordinaria exige además distancia mayor al radio y estado permitido. | POC-06 aporte técnico parcial; BATCH 04/05 tras diseño BATCH 01 y validaciones condicionantes; no POC adicional |
| CA-12.04-C | Adjudicación/reintento/versiones de ETA conservan un único compromiso registrado y no retrasan unilateralmente el plazo. | POC-06 aporte técnico parcial; BATCH 04/05 tras diseño BATCH 01 y validaciones condicionantes; no POC adicional |

## MOD-13 — Reservas consecutivas

### RF-13.01 — Limitar ejecución a un servicio

**Estado:** Vigente. **Responsabilidad:** Limitar ejecución a un servicio. **Reglas:** RN-RES-001.
**Origen:** DEC-045; secciones T/PDF consignadas en cada RN. **Dependencia:** BATCH 01 define contrato/validaciones sin ampliar la regla; BATCH 04/05 aporta evidencia real.

| Criterio | Escenario y resultado observable | Validación futura |
|---|---|---|
| CA-13.01-P | Conductor con cero en ejecución puede iniciar el adjudicado permitido. | POC-06 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-13.01-N | Segundo servicio en ejecución simultáneo se rechaza. | POC-06 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-13.01-L | Actual finalizado deja libre ejecución según estados de BATCH 01. | POC-06 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-13.01-C | Dos inicios paralelos no dejan dos servicios en ejecución. | POC-06 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |

### RF-13.02 — Reservar un único siguiente

**Estado:** Vigente. **Responsabilidad:** Reservar un único siguiente. **Reglas:** RN-RES-002.
**Origen:** DEC-036, DEC-045; secciones T/PDF consignadas en cada RN. **Dependencia:** BATCH 01 define contrato/validaciones sin ampliar la regla; BATCH 04/05 aporta evidencia real.

| Criterio | Escenario y resultado observable | Validación futura |
|---|---|---|
| CA-13.02-P | Con actual y sin siguiente, conductor puede reservar uno elegible. | POC-06, POC-07 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-13.02-N | Con siguiente reservado no se reserva otro. | POC-06, POC-07 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-13.02-L | Máximo uno siguiente, no programación para fecha futura. | POC-06, POC-07 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-13.02-C | Dos adjudicaciones siguientes paralelas confirman como máximo una. | POC-06, POC-07 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |

### RF-13.03 — Recibir siguiente durante actual

**Estado:** Vigente. **Responsabilidad:** Recibir siguiente durante actual. **Reglas:** RN-RES-003.
**Origen:** DEC-046; secciones T/PDF consignadas en cada RN. **Dependencia:** BATCH 01 define contrato/validaciones sin ampliar la regla; BATCH 04/05 aporta evidencia real.

| Criterio | Escenario y resultado observable | Validación futura |
|---|---|---|
| CA-13.03-P | Activo recibe solicitudes siguientes al inicio, mitad y final del actual. | POC-04 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-13.03-N | No se aplica umbral de cinco minutos para permitir recepción. | POC-04 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-13.03-L | Inactivo no recibe aunque tenga servicio actual. | POC-04 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |

**Concurrencia:** se mantienen autorización, estados e invariantes transversales; diseño y pruebas posteriores no quedan exentos por ausencia de CA-C.

### RF-13.04 — Bloquear inicio prematuro de siguiente

**Estado:** Vigente. **Responsabilidad:** Bloquear inicio prematuro de siguiente. **Reglas:** RN-RES-004.
**Origen:** secciones T/PDF consignadas en cada RN. **Dependencia:** BATCH 01 define contrato/validaciones sin ampliar la regla; BATCH 04/05 aporta evidencia real.

| Criterio | Escenario y resultado observable | Validación futura |
|---|---|---|
| CA-13.04-P | Tras cierre permitido del actual, el siguiente puede iniciar según tipo de servicio: PIN para inicio de pasajeros; PIN de encomienda confirma entrega, no recogida. | POC-06 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-13.04-N | Actual en curso impide inicio del siguiente. | POC-06 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-13.04-L | Reserva siguiente no equivale a inicio. | POC-06 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-13.04-C | Cierre e inicio concurrentes respetan secuencia persistida. | POC-06 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |

### RF-13.05 — Informar ETA siguiente

**Estado:** Vigente. **Responsabilidad:** Informar ETA siguiente. **Reglas:** RN-RES-005, RN-GEO-005, RN-RES-009.
**Origen:** DEC-048, DEC-092, DEC-153; secciones T/PDF de las RN conservadas. **Dependencia:** BATCH 01 define contrato/validaciones sin ampliar la regla; BATCH 04/05 aporta evidencia real.

| Criterio | Escenario y resultado observable | Validación futura |
|---|---|---|
| CA-13.05-P | ETA dinámico incluye restante actual, desplazamiento y transición; plazo comprometido se fija al adjudicar considerando esos componentes y no se amplía automáticamente. | POC-03 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-13.05-N | No presentar solo distancia como espera total ni sustituir el plazo fijado por un ETA dinámico posterior mayor. | POC-03 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-13.05-L | Precisión/UX requiere POC-03; sin umbral nuevo. | POC-03 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |

**Concurrencia:** se mantienen autorización, estados e invariantes transversales; diseño y pruebas posteriores no quedan exentos por ausencia de CA-C.

### RF-13.06 — Ocultar estado ocupado y cliente anterior

**Estado:** Vigente. **Responsabilidad:** Ocultar estado ocupado y cliente anterior. **Reglas:** RN-RES-006, RN-RES-007.
**Origen:** DEC-048; secciones T/PDF consignadas en cada RN. **Dependencia:** BATCH 01 define contrato/validaciones sin ampliar la regla; BATCH 04/05 aporta evidencia real.

| Criterio | Escenario y resultado observable | Validación futura |
|---|---|---|
| CA-13.06-P | Negociación muestra ETA e información permitida sin etiqueta ocupado/disponible. | POC-04 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-13.06-N | No se exponen destino/ubicación del pasajero previo. | POC-04 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-13.06-L | Mismo control en mapa y mensajes, no solo texto. | POC-04 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-13.06-C | Clientes distintos simultáneos no acceden al contexto anterior. | POC-04 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |

## MOD-14 — Viajes de pasajeros

### RF-14.01 — Validar PIN para inicio pasajero

**Estado:** Vigente. **Responsabilidad:** Validar PIN para inicio pasajero. **Reglas:** RN-VIA-001, RN-IAM-005, RN-IAM-006, RN-IAM-007, RN-IAM-008, RN-VIA-003, RN-VIA-004.
**Origen:** DEC-018, DEC-125, DEC-126, DEC-127, DEC-128, DEC-129, DEC-130; secciones T/PDF de las RN conservadas. **Dependencia:** BATCH 01 define contrato/validaciones sin ampliar la regla; BATCH 04/05 aporta evidencia real.

| Criterio | Escenario y resultado observable | Validación futura |
|---|---|---|
| CA-14.01-P | PIN válido del pasajero, enviado a su teléfono registrado y comunicado al conductor en recogida, formaliza inicio si no hay actual incompatible. | POC-06 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-14.01-N | PIN incorrecto/ajeno/reutilizado no inicia; quinto fallo consecutivo activa bloqueo temporal inicial de cinco minutos; no enviar PIN anticipadamente al conductor. | POC-06 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-14.01-L | PIN de cuatro dígitos seguro/uso único validado por servidor; el bloqueo ordinario previo depende de proximidad/plazo, no de pedir o validar PIN. | POC-06 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-14.01-C | Reintento no duplica inicio ni habilita dos actuales. | POC-06 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |

### RF-14.02 — Actualizar estado y datos del viaje

**Estado:** Vigente. **Responsabilidad:** Actualizar estado y datos del viaje. **Reglas:** RN-VIA-002.
**Origen:** secciones T/PDF consignadas en cada RN. **Dependencia:** BATCH 01 define contrato/validaciones sin ampliar la regla; BATCH 04/05 aporta evidencia real.

| Criterio | Escenario y resultado observable | Validación futura |
|---|---|---|
| CA-14.02-P | Se consulta estado y participantes del viaje autorizado. | POC-06 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-14.02-N | Tercero no modifica ni consulta el viaje ajeno. | POC-06 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-14.02-L | Diagrama definitivo de transiciones se define en BATCH 01. | POC-06 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-14.02-C | Estados simultáneos no permiten finalización e inicio incompatibles. | POC-06 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |

### RF-14.03 — Finalizar viaje y solicitar liquidación

**Estado:** Vigente. **Responsabilidad:** Finalizar viaje y solicitar liquidación. **Reglas:** RN-VIA-002, RN-FIN-003, RN-FIN-004, RN-CAN-016.
**Origen:** DEC-019, DEC-096, DEC-109, DEC-156; secciones T/PDF de las RN conservadas. **Dependencia:** BATCH 01 define contrato/validaciones sin ampliar la regla; BATCH 04/05 aporta evidencia real.

| Criterio | Escenario y resultado observable | Validación futura |
|---|---|---|
| CA-14.03-P | Cierre registra finalización y liquida comisión aplicable una vez. | POC-06 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-14.03-N | Reclamo no elimina comisión del servicio finalizado. | POC-06 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-14.03-L | Distinguir cancelación, interrupción segura y finalización anticipada acordada; no inferir precio/cobro excepcional no aprobado ni compensación automática de plataforma. | POC-06 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-14.03-C | Dos cierres/reintentos no duplican cargo. | POC-06 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |

## MOD-15 — Encomiendas y devoluciones

### RF-15.01 — Registrar encomienda con pagador

**Estado:** Vigente. **Responsabilidad:** Registrar encomienda con pagador. **Reglas:** RN-ENC-001, RN-ENC-002, RN-ENC-013, RN-ENC-014, RN-ENC-022, RN-ENC-023.
**Origen:** DEC-008, DEC-023, DEC-119, DEC-120, DEC-135, DEC-136; secciones T/PDF de las RN conservadas. **Dependencia:** BATCH 01 define contrato/validaciones sin ampliar la regla; BATCH 04/05 aporta evidencia real.

| Criterio | Escenario y resultado observable | Validación futura |
|---|---|---|
| CA-15.01-P | Solicitud conserva origen/destino, remitente de cuenta, nombre/teléfono de destinatario, cantidad/descripción/tamaño, pagador/oferta y aceptación informada de condiciones de devolución. | BATCH 04/05; no requiere POC específica |
| CA-15.01-N | No adjudicar sin datos obligatorios o acuerdo de pagador; el PIN no se envía al conductor ni habilita acceso general del destinatario. | BATCH 04/05; no requiere POC específica |
| CA-15.01-L | Peso/fotografías/indicaciones opcionales; cantidad/descripción/tamaño obligatorios. Paquetes extra requieren acuerdo previo y reserva actualizada; mercancías/custodia condicionadas legalmente. | BATCH 04/05; no requiere POC específica |

**Concurrencia:** se mantienen autorización, estados e invariantes transversales; diseño y pruebas posteriores no quedan exentos por ausencia de CA-C.

### RF-15.02 — Registrar recogida y tránsito

**Estado:** Vigente. **Responsabilidad:** Registrar recogida y tránsito. **Reglas:** RN-ENC-001, RN-VIA-002.
**Origen:** DEC-008; secciones T/PDF consignadas en cada RN. **Dependencia:** BATCH 01 define contrato/validaciones sin ampliar la regla; BATCH 04/05 aporta evidencia real.

| Criterio | Escenario y resultado observable | Validación futura |
|---|---|---|
| CA-15.02-P | Servicio conserva recogida del artículo y fase de tránsito. | POC-06 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-15.02-N | Actor ajeno no cambia estado. | POC-06 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-15.02-L | Nombres/transiciones exactos se diseñan en BATCH 01. | POC-06 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-15.02-C | Actualizaciones no permiten entregar y devolver como cierres duplicados. | POC-06 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |

### RF-15.03 — Permitir destinatario sin cuenta

**Estado:** Vigente. **Responsabilidad:** Permitir destinatario sin cuenta. **Reglas:** RN-ENC-003, RN-ENC-019.
**Origen:** DEC-037, DEC-132; secciones T/PDF de las RN conservadas. **Dependencia:** BATCH 01 define contrato/validaciones sin ampliar la regla; BATCH 04/05 aporta evidencia real.

| Criterio | Escenario y resultado observable | Validación futura |
|---|---|---|
| CA-15.03-P | Destinatario sin cuenta ni app puede recibir con PIN válido enviado por SMS al teléfono declarado por remitente. | BATCH 04/05; no requiere POC específica |
| CA-15.03-N | No se exige crear cuenta como condición añadida. | BATCH 04/05; no requiere POC específica |
| CA-15.03-L | No concede al destinatario acceso general al historial ni al chat. | BATCH 04/05; no requiere POC específica |

**Concurrencia:** se mantienen autorización, estados e invariantes transversales; diseño y pruebas posteriores no quedan exentos por ausencia de CA-C.

### RF-15.04 — Enviar PIN de entrega al teléfono declarado del destinatario

**Estado:** Vigente. **Responsabilidad:** Enviar PIN de entrega al teléfono declarado del destinatario. **Reglas:** RN-ENC-005, RN-ENC-018.
**Origen:** DEC-131, DEC-132, DEC-135; secciones T/PDF de las RN conservadas. **Dependencia:** BATCH 01 define contrato/validaciones sin ampliar la regla; BATCH 04/05 aporta evidencia real.

| Criterio | Escenario y resultado observable | Validación futura |
|---|---|---|
| CA-15.04-P | Backend envía PIN de entrega por SMS al teléfono del destinatario declarado en formulario, sin exposición anticipada al conductor. | BATCH 04/05; no requiere POC específica |
| CA-15.04-N | No omitir el envío SMS aprobado para entrega de encomienda ni enviar el código al conductor; no exigir cuenta al destinatario. | BATCH 04/05; no requiere POC específica |
| CA-15.04-L | Proveedor/cobertura/costo SMS pendientes; BATCH 01 define reenvío/recuperación/expiración y cambio de número sin reemplazar unilateralmente el canal telefónico. | BATCH 04/05; no requiere POC específica |

**Concurrencia:** se mantienen autorización, estados e invariantes transversales; diseño y pruebas posteriores no quedan exentos por ausencia de CA-C.

### RF-15.05 — Validar PIN de entrega

**Estado:** Vigente. **Responsabilidad:** Validar PIN de entrega. **Reglas:** RN-ENC-004, RN-IAM-005, RN-IAM-006, RN-IAM-007, RN-IAM-008, RN-ENC-021.
**Origen:** DEC-024, DEC-125, DEC-126, DEC-127, DEC-128, DEC-134; secciones T/PDF de las RN conservadas. **Dependencia:** BATCH 01 define contrato/validaciones sin ampliar la regla; BATCH 04/05 aporta evidencia real.

| Criterio | Escenario y resultado observable | Validación futura |
|---|---|---|
| CA-15.05-P | PIN correspondiente permite confirmar entrega. | POC-06 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-15.05-N | PIN incorrecto, ajeno, reutilizado o invalidado por devolución no confirma entrega; validación exclusivamente servidor y bloqueo de intentos aplicable. | POC-06 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-15.05-L | Destinatario sin cuenta; PIN protegido y ausente de logs/texto plano. Autorizar devolución invalida PIN de entrega y exige PIN independiente de retorno. | POC-06 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-15.05-C | Reintento de entrega no duplica cierre/cargo. | POC-06 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |

### RF-15.06 — Aplicar devolución estándar por entrega fallida verificada

**Estado:** Vigente. **Responsabilidad:** Aplicar devolución estándar por entrega fallida verificada. **Reglas:** RN-ENC-006, RN-ENC-008, RN-ENC-011, RN-ENC-012, RN-INC-003, RN-ENC-015, RN-ENC-016, RN-ENC-024, RN-ENC-025, RN-ENC-026, RN-FIN-011.
**Origen:** DEC-115, DEC-116, DEC-117, DEC-121, DEC-122, DEC-123, DEC-145, DEC-146, DEC-147, DEC-149; secciones T/PDF de las RN conservadas. **Dependencia:** BATCH 01 define contrato/validaciones sin ampliar la regla; BATCH 04/05 aporta evidencia real.

| Criterio | Escenario y resultado observable | Validación futura |
|---|---|---|
| CA-15.06-P | Devolución al origen procede por incumplimiento del destinatario con llegada válida, espera >=7 min, contactos, notificación remitente, instancias agotadas, sin entrega confirmada ni culpa del conductor; recargo estándar inicial 50% informado previamente. | BATCH 04/05; no requiere POC específica |
| CA-15.06-N | No abandonar paquete, simular entrega, devolver antes de agotar condiciones ni exigir renegociar el recargo estándar autorizado; no coerción ni deuda automática cliente. | BATCH 04/05; no requiere POC específica |
| CA-15.06-L | Sin saldo se permite devolución segura con incidencia; si remitente no recibe al origen se escala a soporte. Custodia máxima, negativa de pago y liquidación excepcional pendientes. | BATCH 04/05; no requiere POC específica |

**Concurrencia:** se mantienen autorización, estados e invariantes transversales; diseño y pruebas posteriores no quedan exentos por ausencia de CA-C.

### RF-15.07 — Registrar recargo de devolución y total comercial

**Estado:** Vigente. **Responsabilidad:** Registrar recargo de devolución y total comercial. **Reglas:** RN-ENC-007, RN-ENC-012, RN-ENC-017, RN-ENC-020, RN-ENC-026, RN-FIN-010.
**Origen:** DEC-116, DEC-123, DEC-133, DEC-147, DEC-148, DEC-149; secciones T/PDF de las RN conservadas. **Dependencia:** BATCH 01 define contrato/validaciones sin ampliar la regla; BATCH 04/05 aporta evidencia real.

| Criterio | Escenario y resultado observable | Validación futura |
|---|---|---|
| CA-15.07-P | Precio original Q20 y recargo aprobado 50% producen Q10 adicional y Q30 total comercial, a cargo del remitente por recargo; con cobro íntegro y comisión 5% corresponde Q1.50. | POC-06 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-15.07-N | No registrar total comercial como efectivo cobrado sin evidencia ni generar deuda automática en cuenta cliente; no cargar adicional unilateral fuera de la política informada. | POC-06 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-15.07-L | Recargo configurable usa política de solicitud; comisión incluye recargo autorizado. Liquidación adicional con insuficiencia, pagadores distintos y negativa de pago sigue pendiente. | POC-06 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-15.07-C | Reintentos no duplican el adicional registrado; mecanismo BATCH 01. | POC-06 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |

### RF-15.08 — Excluir compra/cobro de mercancías

**Estado:** Vigente. **Responsabilidad:** Excluir compra/cobro de mercancías. **Reglas:** RN-ENC-009.
**Origen:** secciones T/PDF consignadas en cada RN. **Dependencia:** BATCH 01 define contrato/validaciones sin ampliar la regla; BATCH 04/05 aporta evidencia real.

| Criterio | Escenario y resultado observable | Validación futura |
|---|---|---|
| CA-15.08-P | Solo se registra pago del transporte acordado. | BATCH 04/05; no requiere POC específica |
| CA-15.08-N | No se habilitan compra por encargo ni cobro del valor de artículos. | BATCH 04/05; no requiere POC específica |
| CA-15.08-L | No confundir adicional de devolución con valor de mercancía. | BATCH 04/05; no requiere POC específica |

**Concurrencia:** se mantienen autorización, estados e invariantes transversales; diseño y pruebas posteriores no quedan exentos por ausencia de CA-C.

### RF-15.09 — Verificar espera y autorizar devolución al origen

**Estado:** Vigente. **Responsabilidad:** Verificar espera y autorizar devolución al origen. **Reglas:** RN-ENC-011, RN-INC-003, RN-ENC-015, RN-ENC-016, RN-ENC-024, RN-ENC-025.
**Origen:** DEC-115, DEC-117, DEC-121, DEC-122, DEC-145, DEC-146; secciones T/PDF de las RN conservadas. **Dependencia:** Diseño BATCH 01; no autoriza implementación. Condiciones legales/contractuales explícitas prevalecen.

| Criterio | Escenario y resultado observable | Validación futura |
|---|---|---|
| CA-15.09-P | Llegada válida destino, espera >=7 min, contactos, aviso al remitente, instancias agotadas, sin entrega y sin incumplimiento conductor habilitan devolución obligatoria al origen. | POC-06 aporte técnico parcial; BATCH 04/05 tras diseño BATCH 01 y validaciones condicionantes; no POC adicional |
| CA-15.09-N | No autorizar por solo radio/temporizador ni con entrega confirmada o incumplimiento atribuible al conductor; no abandono o entrega simulada. | POC-06 aporte técnico parcial; BATCH 04/05 tras diseño BATCH 01 y validaciones condicionantes; no POC adicional |
| CA-15.09-L | A 6:59.999 no se cumplen siete minutos; a 7:00.000 se cumple tiempo, pero aún exige todas las verificaciones. Si remitente no recibe, soporte; custodia máxima pendiente. | POC-06 aporte técnico parcial; BATCH 04/05 tras diseño BATCH 01 y validaciones condicionantes; no POC adicional |
| CA-15.09-C | Entrega y autorización de devolución concurrentes no confirman dos cierres; conservar llegada, espera y comunicaciones verificables. | POC-06 aporte técnico parcial; BATCH 04/05 tras diseño BATCH 01 y validaciones condicionantes; no POC adicional |

### RF-15.10 — Confirmar devolución con PIN independiente

**Estado:** Vigente. **Responsabilidad:** Confirmar devolución con PIN independiente. **Reglas:** RN-ENC-020, RN-ENC-021.
**Origen:** DEC-133, DEC-134; secciones T/PDF de las RN conservadas. **Dependencia:** Diseño BATCH 01; no autoriza implementación. Condiciones legales/contractuales explícitas prevalecen.

| Criterio | Escenario y resultado observable | Validación futura |
|---|---|---|
| CA-15.10-P | Autorizada devolución, invalidar PIN entrega y enviar nuevo PIN de retorno al teléfono registrado del remitente; validación servidor confirma retorno real. | POC-06 aporte técnico parcial; BATCH 04/05 tras diseño BATCH 01 y validaciones condicionantes; no POC adicional |
| CA-15.10-N | PIN de destinatario o retorno ajeno no confirma devolución; no simular entrega si remitente no recibe. | POC-06 aporte técnico parcial; BATCH 04/05 tras diseño BATCH 01 y validaciones condicionantes; no POC adicional |
| CA-15.10-L | Fallos SMS, reenvío, expiración y recuperación requieren contrato; soporte no obtiene permiso implícito para cerrar sin evidencia. | POC-06 aporte técnico parcial; BATCH 04/05 tras diseño BATCH 01 y validaciones condicionantes; no POC adicional |
| CA-15.10-C | Validación repetida confirma como máximo un retorno y no reutiliza código invalidado de entrega. | POC-06 aporte técnico parcial; BATCH 04/05 tras diseño BATCH 01 y validaciones condicionantes; no POC adicional |

### RF-15.11 — Gestionar paquetes adicionales antes del transporte

**Estado:** Vigente. **Responsabilidad:** Gestionar paquetes adicionales antes del transporte. **Reglas:** RN-VEH-005, RN-ENC-013, RN-ENC-022, RN-ENC-023.
**Origen:** DEC-118, DEC-119, DEC-135, DEC-136; secciones T/PDF de las RN conservadas. **Dependencia:** Diseño BATCH 01; no autoriza implementación. Condiciones legales/contractuales explícitas prevalecen.

| Criterio | Escenario y resultado observable | Validación futura |
|---|---|---|
| CA-15.11-P | Paquetes extra declarados antes de transportar recalculan mínimo, exigen aceptación bilateral y verificación/actualización de reserva con política de solicitud. | POC-06 aporte técnico parcial; BATCH 04/05 tras diseño BATCH 01 y validaciones condicionantes; no POC adicional |
| CA-15.11-N | Sin acuerdo, reserva suficiente conforme regla o capacidad segura no transportar carga adicional; no aplicar cobro arbitrario. | POC-06 aporte técnico parcial; BATCH 04/05 tras diseño BATCH 01 y validaciones condicionantes; no POC adicional |
| CA-15.11-L | Cantidad/descripción/tamaño obligatorios; peso/fotos/indicaciones opcionales, sin límites de peso/dimensión inventados. | POC-06 aporte técnico parcial; BATCH 04/05 tras diseño BATCH 01 y validaciones condicionantes; no POC adicional |
| CA-15.11-C | Renegociaciones y adjudicación/reserva concurrentes no aplican dos precios ni duplican compromiso; preservar versiones/evidencia de aceptación. | POC-06 aporte técnico parcial; BATCH 04/05 tras diseño BATCH 01 y validaciones condicionantes; no POC adicional |

## MOD-16 — Geolocalización y seguimiento

### RF-16.01 — Transmitir ubicación activa

**Estado:** Vigente. **Responsabilidad:** Transmitir ubicación activa. **Reglas:** RN-GEO-001, RN-GEO-007.
**Origen:** DEC-014, DEC-154; secciones T/PDF de las RN conservadas. **Dependencia:** BATCH 01 define contrato/validaciones sin ampliar la regla; BATCH 04/05 aporta evidencia real.

| Criterio | Escenario y resultado observable | Validación futura |
|---|---|---|
| CA-16.01-P | Conductor activo publica posiciones en flujo autorizado. | POC-01, POC-04, POC-07 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-16.01-N | Inactivo no se presenta como transmitiendo en vivo. | POC-01, POC-04, POC-07 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-16.01-L | Frecuencias adaptativas son propuestas; medir batería y SO. | POC-01, POC-04, POC-07 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-16.01-C | Posiciones retrasadas no reactivan jornada desconectada. | POC-01, POC-04, POC-07 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |

### RF-16.02 — Mostrar última posición histórica

**Estado:** Vigente. **Responsabilidad:** Mostrar última posición histórica. **Reglas:** RN-GEO-002, RN-IAM-011.
**Origen:** DEC-014, DEC-139; secciones T/PDF de las RN conservadas. **Dependencia:** BATCH 01 define contrato/validaciones sin ampliar la regla; BATCH 04/05 aporta evidencia real.

| Criterio | Escenario y resultado observable | Validación futura |
|---|---|---|
| CA-16.02-P | Inactivo muestra última posición con fecha y señal histórica. | POC-01, POC-04 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-16.02-N | Posición antigua no se etiqueta como actual en vivo. | POC-01, POC-04 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-16.02-L | Referencia de GPS detallado 30 días y ruta resumida 90 días es condicionada a revisión legal; antigüedad/precisión para llegada no se inventan. | POC-01, POC-04 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-16.02-C | Posiciones desordenadas no hacen pasar muestra anterior por actual. | POC-01, POC-04 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |

### RF-16.03 — Autorizar seguimiento por fase

**Estado:** Vigente. **Responsabilidad:** Autorizar seguimiento por fase. **Reglas:** RN-GEO-004, RN-RES-007, RN-IAM-009.
**Origen:** DEC-048, DEC-137; secciones T/PDF de las RN conservadas. **Dependencia:** BATCH 01 define contrato/validaciones sin ampliar la regla; BATCH 04/05 aporta evidencia real.

| Criterio | Escenario y resultado observable | Validación futura |
|---|---|---|
| CA-16.03-P | Cliente asignado ve proveedor dentro de fase autorizada. | POC-04 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-16.03-N | Cliente ajeno o pasajero siguiente no ve contexto privado previo. | POC-04 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-16.03-L | Autorizar por recurso/operación/fase con mínimo privilegio; detalle del siguiente y precisión de vista se diseña sin exponer contexto del pasajero previo. | POC-04 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-16.03-C | Cambio de servicio no filtra ubicación del cliente anterior. | POC-04 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |

### RF-16.04 — Mostrar distancias y duración de apoyo

**Estado:** Vigente. **Responsabilidad:** Mostrar distancias y duración de apoyo. **Reglas:** RN-GEO-005, RN-TAR-004.
**Origen:** DEC-092, DEC-090; secciones T/PDF consignadas en cada RN. **Dependencia:** BATCH 01 define contrato/validaciones sin ampliar la regla; BATCH 04/05 aporta evidencia real.

| Criterio | Escenario y resultado observable | Validación futura |
|---|---|---|
| CA-16.04-P | Conductor recibe distancia recogida/viaje, duración, cantidad y precio; cliente precio/proximidad/ETA/identificación/reputación permitidos. | POC-03 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-16.04-N | Mostrar distancia no modifica automáticamente el precio. | POC-03 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-16.04-L | UX y error aceptable se fijan en POC-03, no como tarifa por km. | POC-03 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |

**Concurrencia:** se mantienen autorización, estados e invariantes transversales; diseño y pruebas posteriores no quedan exentos por ausencia de CA-C.

## MOD-17 — Comunicación y chat

### RF-17.01 — Enviar mensaje de chat de servicio

**Estado:** Vigente. **Responsabilidad:** Enviar mensaje de chat de servicio. **Reglas:** RN-COM-001.
**Origen:** secciones T/PDF consignadas en cada RN. **Dependencia:** BATCH 01 define contrato/validaciones sin ampliar la regla; BATCH 04/05 aporta evidencia real.

| Criterio | Escenario y resultado observable | Validación futura |
|---|---|---|
| CA-17.01-P | Participante autorizado envía mensaje a conversación del servicio. | POC-04 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-17.01-N | Tercero no puede enviar suplantando participante. | POC-04 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-17.01-L | No habilita nota de voz ni llamada IP. | POC-04 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |

**Concurrencia:** se mantienen autorización, estados e invariantes transversales; diseño y pruebas posteriores no quedan exentos por ausencia de CA-C.

### RF-17.02 — Consultar chat autorizado

**Estado:** Vigente. **Responsabilidad:** Consultar chat autorizado. **Reglas:** RN-COM-001, RN-IAM-011.
**Origen:** DEC-139; secciones T/PDF de las RN conservadas. **Dependencia:** BATCH 01 define contrato/validaciones sin ampliar la regla; BATCH 04/05 aporta evidencia real.

| Criterio | Escenario y resultado observable | Validación futura |
|---|---|---|
| CA-17.02-P | Participante autorizado recupera mensajes del servicio. | POC-04 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-17.02-N | Cambiar identificador no revela conversación ajena. | POC-04 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-17.02-L | Referencia de conversaciones 90 días sujeta a revisión legal, no plazo certificado; acceso tras cierre por mínimo privilegio/fase y contrato BATCH 01. | POC-04 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-17.02-C | Reconexión recupera solo historial autorizado. | POC-04 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |

### RF-17.03 — Mantener voz y llamadas fuera del MVP

**Estado:** Vigente. **Responsabilidad:** Mantener voz y llamadas fuera del MVP. **Reglas:** RN-COM-002.
**Origen:** secciones T/PDF consignadas en cada RN. **Dependencia:** BATCH 01 define contrato/validaciones sin ampliar la regla; BATCH 04/05 aporta evidencia real.

| Criterio | Escenario y resultado observable | Validación futura |
|---|---|---|
| CA-17.03-P | MVP ofrece chat conforme alcance. | BATCH 04/05; no requiere POC específica |
| CA-17.03-N | No se ofrece llamada IP o nota de voz como función implementable del MVP. | BATCH 04/05; no requiere POC específica |
| CA-17.03-L | Conserva alcance original del PDF como antecedente sustituido. | BATCH 04/05; no requiere POC específica |

**Concurrencia:** se mantienen autorización, estados e invariantes transversales; diseño y pruebas posteriores no quedan exentos por ausencia de CA-C.

## MOD-18 — Notificaciones

### RF-18.01 — Notificar evento a destinatario autorizado

**Estado:** Vigente. **Responsabilidad:** Notificar evento a destinatario autorizado. **Reglas:** RN-NOT-001, RN-IAM-003.
**Origen:** secciones T/PDF consignadas en cada RN. **Dependencia:** BATCH 01 define contrato/validaciones sin ampliar la regla; BATCH 04/05 aporta evidencia real.

| Criterio | Escenario y resultado observable | Validación futura |
|---|---|---|
| CA-18.01-P | Evento del servicio genera notificación para su destinatario autorizado. | POC-04 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-18.01-N | Tercero no recibe datos privados por suscripción ajena. | POC-04 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-18.01-L | Payload y catálogo detallados BATCH 01, sin inventar eventos nuevos. | POC-04 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-18.01-C | Notificaciones repetidas no duplican transición/cargo de negocio. | POC-04 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |

### RF-18.02 — Recuperar estado tras falla push

**Estado:** Vigente. **Responsabilidad:** Recuperar estado tras falla push. **Reglas:** RN-NOT-002.
**Origen:** secciones T/PDF consignadas en cada RN. **Dependencia:** BATCH 01 define contrato/validaciones sin ampliar la regla; BATCH 04/05 aporta evidencia real.

| Criterio | Escenario y resultado observable | Validación futura |
|---|---|---|
| CA-18.02-P | Sin push, usuario autorizado obtiene estado persistido mediante API. | POC-01, POC-04 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-18.02-N | Ausencia de push no se interpreta como autorización o nueva adjudicación. | POC-01, POC-04 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-18.02-L | API es fuente de estado; no se exige entrega push garantizada. | POC-01, POC-04 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-18.02-C | Push retrasado no revierte estado más reciente. | POC-01, POC-04 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |

## MOD-19 — Cuentas de saldo

### RF-19.01 — Distinguir cuentas individual y flotilla

**Estado:** Vigente. **Responsabilidad:** Distinguir cuentas individual y flotilla. **Reglas:** RN-SAL-003, RN-IAM-010.
**Origen:** DEC-003, DEC-138; secciones T/PDF de las RN conservadas. **Dependencia:** BATCH 01 define contrato/validaciones sin ampliar la regla; BATCH 04/05 aporta evidencia real.

| Criterio | Escenario y resultado observable | Validación futura |
|---|---|---|
| CA-19.01-P | Se consulta saldo correspondiente a cuenta y ámbito autorizado. | BATCH 04/05; no requiere POC específica |
| CA-19.01-N | Actor ajeno no usa cuenta de otra flotilla; encargado sin facultad específica no consulta fondos personales de conductores. | BATCH 04/05; no requiere POC específica |
| CA-19.01-L | No se crea cuenta cliente para cobrar pasajes; cliente paga efectivo. | BATCH 04/05; no requiere POC específica |

**Concurrencia:** se mantienen autorización, estados e invariantes transversales; diseño y pruebas posteriores no quedan exentos por ausencia de CA-C.

### RF-19.02 — Consultar disponible, reservado y procedencia

**Estado:** Vigente. **Responsabilidad:** Consultar disponible, reservado y procedencia. **Reglas:** RN-SAL-004, RN-SAL-014.
**Origen:** DEC-022, DEC-028, DEC-102; secciones T/PDF de las RN conservadas. **Dependencia:** BATCH 01 define contrato/validaciones sin ampliar la regla; BATCH 04/05 aporta evidencia real.

| Criterio | Escenario y resultado observable | Validación futura |
|---|---|---|
| CA-19.02-P | Consulta distingue personal/flotilla y disponible/reservado. | POC-06 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-19.02-N | No se presenta fondo reservado como disponible para gastar. | POC-06 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-19.02-L | Desafiliación no convierte aporte flotilla en personal; contracargo atribuible a flotilla no se cubre automáticamente con fondos personales, política condicionada a validación. | POC-06 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-19.02-C | Consulta tras movimientos respeta balance confirmado. | POC-06 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |

### RF-19.03 — Seleccionar procedencia de consumo

**Estado:** Vigente. **Responsabilidad:** Seleccionar procedencia de consumo. **Reglas:** RN-SAL-005.
**Origen:** DEC-028; secciones T/PDF consignadas en cada RN. **Dependencia:** BATCH 01 define contrato/validaciones sin ampliar la regla; BATCH 04/05 aporta evidencia real.

| Criterio | Escenario y resultado observable | Validación futura |
|---|---|---|
| CA-19.03-P | Con ambas procedencias disponibles se aplica primero flotilla. | POC-06 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-19.03-N | No se consume personal antes que flotilla disponible para el cargo. | POC-06 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-19.03-L | Flotilla insuficiente permite completar con personal; FIFO interno sigue propuesta. | POC-06 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-19.03-C | Reservas paralelas no seleccionan el mismo fondo disponible dos veces. | POC-06 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |

### RF-19.04 — Impedir sobregiro concurrente

**Estado:** Vigente. **Responsabilidad:** Impedir sobregiro concurrente. **Reglas:** RN-SAL-006, RN-SAL-007, RN-SAL-013.
**Origen:** DEC-100; secciones T/PDF de las RN conservadas. **Dependencia:** BATCH 01 define contrato/validaciones sin ampliar la regla; BATCH 04/05 aporta evidencia real.

| Criterio | Escenario y resultado observable | Validación futura |
|---|---|---|
| CA-19.04-P | Disponible suficiente permite reservar importe aplicable. | POC-06, POC-07 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-19.04-N | Disponible inferior a reserva impide adjudicar. | POC-06, POC-07 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-19.04-L | Disponible igual a comisión ya redondeada permite reserva; para Q10.10 al 5% se requieren Q0.51, no Q0.50; déficit económico se registra separado de saldo negativo por concurrencia. | POC-06, POC-07 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-19.04-C | Dos reservas no generan doble gasto ni saldo negativo. | POC-06, POC-07 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |

### RF-19.05 — Cobrar plataforma desde saldo y no efectivo del cliente

**Estado:** Vigente. **Responsabilidad:** Cobrar plataforma desde saldo y no efectivo del cliente. **Reglas:** RN-SAL-001, RN-SAL-002.
**Origen:** DEC-011, DEC-019; secciones T/PDF consignadas en cada RN. **Dependencia:** BATCH 01 define contrato/validaciones sin ampliar la regla; BATCH 04/05 aporta evidencia real.

| Criterio | Escenario y resultado observable | Validación futura |
|---|---|---|
| CA-19.05-P | Cliente paga conductor; plataforma descuenta comisión del prepago. | BATCH 04/05; no requiere POC específica |
| CA-19.05-N | No se procesa pasaje como pago electrónico del cliente en plataforma. | BATCH 04/05; no requiere POC específica |
| CA-19.05-L | Efectivo del conductor no autoriza retiro de cuenta plataforma. | BATCH 04/05; no requiere POC específica |

**Concurrencia:** se mantienen autorización, estados e invariantes transversales; diseño y pruebas posteriores no quedan exentos por ausencia de CA-C.

### RF-19.06 — Registrar déficit confirmado y responsable financiero

**Estado:** Condicionado a validación contractual y legal. **Responsabilidad:** Registrar déficit confirmado y responsable financiero. **Reglas:** RN-SAL-012, RN-SAL-014.
**Origen:** DEC-099, DEC-102; secciones T/PDF de las RN conservadas. **Dependencia:** Diseño BATCH 01; no autoriza implementación. Condiciones legales/contractuales explícitas prevalecen.

| Criterio | Escenario y resultado observable | Validación futura |
|---|---|---|
| CA-19.06-P | Bajo validación contractual/legal, contracargo confirmado registra déficit separado y atribuido a responsable personal o flotilla con evidencia. | POC-05, POC-06 aporte técnico parcial; BATCH 04/05 tras diseño BATCH 01 y validaciones condicionantes; no POC adicional |
| CA-19.06-N | No confundir déficit económico con sobregiro concurrente ni cubrir contracargo de flotilla automáticamente con fondos personales. | POC-05, POC-06 aporte técnico parcial; BATCH 04/05 tras diseño BATCH 01 y validaciones condicionantes; no POC adicional |
| CA-19.06-L | Fondos consumidos/distribuidos requieren trazabilidad de origen; contrato y validación de reversión no se presumen aprobados por documento. | POC-05, POC-06 aporte técnico parcial; BATCH 04/05 tras diseño BATCH 01 y validaciones condicionantes; no POC adicional |
| CA-19.06-C | Repetir notificación de mismo contracargo no duplica déficit; atribución concurrente conserva un responsable financiero auditable. | POC-05, POC-06 aporte técnico parcial; BATCH 04/05 tras diseño BATCH 01 y validaciones condicionantes; no POC adicional |

### RF-19.07 — Restringir nuevas adjudicaciones por déficit atribuido

**Estado:** Condicionado a validación contractual y legal. **Responsabilidad:** Restringir nuevas adjudicaciones por déficit atribuido. **Reglas:** RN-SAL-013, RN-SAL-014.
**Origen:** DEC-100, DEC-102; secciones T/PDF de las RN conservadas. **Dependencia:** Diseño BATCH 01; no autoriza implementación. Condiciones legales/contractuales explícitas prevalecen.

| Criterio | Escenario y resultado observable | Validación futura |
|---|---|---|
| CA-19.07-P | Cuando se valide política condicionada, responsable con déficit tiene nuevas adjudicaciones restringidas conforme atribución. | POC-06 aporte técnico parcial; BATCH 04/05 tras diseño BATCH 01 y validaciones condicionantes; no POC adicional |
| CA-19.07-N | La restricción no impide completar servicios existentes de forma segura ni traslada automáticamente deuda de flotilla al conductor. | POC-06 aporte técnico parcial; BATCH 04/05 tras diseño BATCH 01 y validaciones condicionantes; no POC adicional |
| CA-19.07-L | Transición a déficit regularizado y alcance por cuenta requieren contrato técnico/validación; no fijar umbral adicional. | POC-06 aporte técnico parcial; BATCH 04/05 tras diseño BATCH 01 y validaciones condicionantes; no POC adicional |
| CA-19.07-C | Contracargo/adjudicación/regularización concurrentes revalidan restricción sin doble gasto ni bloqueo de seguridad. | POC-06 aporte técnico parcial; BATCH 04/05 tras diseño BATCH 01 y validaciones condicionantes; no POC adicional |

## MOD-20 — Recargas y pasarela de pagos

### RF-20.01 — Solicitar recarga individual con mínimo

**Estado:** Vigente. **Responsabilidad:** Solicitar recarga individual con mínimo. **Reglas:** RN-REC-001, RN-REC-002, RN-REC-008.
**Origen:** DEC-009, DEC-021, DEC-055, DEC-104; secciones T/PDF de las RN conservadas. **Dependencia:** BATCH 01 define contrato/validaciones sin ampliar la regla; BATCH 04/05 aporta evidencia real.

| Criterio | Escenario y resultado observable | Validación futura |
|---|---|---|
| CA-20.01-P | Recarga Q25 cumple mínimo individual para checkout condicionado. | POC-05 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-20.01-N | Importe menor Q25 es rechazado. | POC-05 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-20.01-L | No extender Q25 como mínimo flotilla sin acuerdo. | POC-05 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |

**Concurrencia:** se mantienen autorización, estados e invariantes transversales; diseño y pruebas posteriores no quedan exentos por ausencia de CA-C.

### RF-20.02 — Usar checkout alojado

**Estado:** Vigente. **Responsabilidad:** Usar checkout alojado. **Reglas:** RN-REC-006.
**Origen:** secciones T/PDF consignadas en cada RN. **Dependencia:** BATCH 01 define contrato/validaciones sin ampliar la regla; BATCH 04/05 aporta evidencia real.

| Criterio | Escenario y resultado observable | Validación futura |
|---|---|---|
| CA-20.02-P | Recarga se tramita por checkout de proveedor aprobado. | POC-05, POC-01 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-20.02-N | Formulario plataforma no captura datos de tarjeta. | POC-05, POC-01 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-20.02-L | Recurrente sigue candidato sujeto a contrato. | POC-05, POC-01 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |

**Concurrencia:** se mantienen autorización, estados e invariantes transversales; diseño y pruebas posteriores no quedan exentos por ausencia de CA-C.

### RF-20.03 — Validar confirmación de proveedor

**Estado:** Vigente. **Responsabilidad:** Validar confirmación de proveedor. **Reglas:** RN-REC-003.
**Origen:** secciones T/PDF consignadas en cada RN. **Dependencia:** BATCH 01 define contrato/validaciones sin ampliar la regla; BATCH 04/05 aporta evidencia real.

| Criterio | Escenario y resultado observable | Validación futura |
|---|---|---|
| CA-20.03-P | Backend autentica confirmación y comprueba monto/referencia. | POC-05 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-20.03-N | Callback inválido, monto incorrecto o pago no confirmado no acredita. | POC-05 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-20.03-L | Retorno visual de checkout no es confirmación de pago. | POC-05 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-20.03-C | Llegada desordenada no acredita pago que sigue no confirmado. | POC-05 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |

### RF-20.04 — Acreditar recarga una sola vez

**Estado:** Vigente. **Responsabilidad:** Acreditar recarga una sola vez. **Reglas:** RN-REC-004, RN-REC-007, RN-REC-009.
**Origen:** DEC-101, DEC-105; secciones T/PDF de las RN conservadas. **Dependencia:** BATCH 01 define contrato/validaciones sin ampliar la regla; BATCH 04/05 aporta evidencia real.

| Criterio | Escenario y resultado observable | Validación futura |
|---|---|---|
| CA-20.04-P | Pago confirmado autentica monto/referencia y acredita una sola vez el importe de recarga; plataforma absorbe inicialmente costo sujeto a factibilidad/contrato, sin descuento unilateral al saldo y con regularización de déficit condicionada cuando corresponda. | POC-05, POC-06 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-20.04-N | Mismo pago no produce abono adicional. | POC-05, POC-06 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-20.04-L | Pago fallido/no confirmado no aumenta saldo. | POC-05, POC-06 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-20.04-C | Callbacks duplicados y reintentos paralelos crean un solo abono. | POC-05, POC-06 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |

### RF-20.05 — Conservar registro y conciliación de recarga

**Estado:** Vigente. **Responsabilidad:** Conservar registro y conciliación de recarga. **Reglas:** RN-REC-003, RN-REC-005, RN-SAL-012.
**Origen:** DEC-099; secciones T/PDF de las RN conservadas. **Dependencia:** Política RC4 aprobada con condiciones indicadas en cada RN; diseño y pruebas posteriores, sin cerrar validación legal/contractual.

| Criterio | Escenario y resultado observable | Validación futura |
|---|---|---|
| CA-20.05-P | Registro conserva fecha, monto, proveedor, facturación y estado para contrastar confirmación. | POC-05 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-20.05-N | Recarga no se cuenta automáticamente como comisión ganada. | POC-05 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-20.05-L | Contracargo confirmado origina déficit separado atribuido al responsable, con nuevas adjudicaciones restringidas y regularización prioritaria por sus recargas; política DEC-099–103 condicionada a validación contractual/legal. | POC-05 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-20.05-C | Conciliación no vuelve a acreditar pago ya aplicado. | POC-05 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |

### RF-20.06 — Regularizar déficit con nuevas recargas del responsable

**Estado:** Condicionado a validación contractual y legal. **Responsabilidad:** Regularizar déficit con nuevas recargas del responsable. **Reglas:** RN-REC-007, RN-SAL-014.
**Origen:** DEC-101, DEC-102; secciones T/PDF de las RN conservadas. **Dependencia:** Diseño BATCH 01; no autoriza implementación. Condiciones legales/contractuales explícitas prevalecen.

| Criterio | Escenario y resultado observable | Validación futura |
|---|---|---|
| CA-20.06-P | Tras validación legal/contractual, nueva recarga confirmada del responsable se aplica prioritariamente a su déficit. | POC-05, POC-06 aporte técnico parcial; BATCH 04/05 tras diseño BATCH 01 y validaciones condicionantes; no POC adicional |
| CA-20.06-N | No usar recarga de otra responsabilidad o saldo personal para déficit de flotilla automáticamente; no abono duplicado por webhook. | POC-05, POC-06 aporte técnico parcial; BATCH 04/05 tras diseño BATCH 01 y validaciones condicionantes; no POC adicional |
| CA-20.06-L | Recarga menor, igual o mayor a déficit se reconcilia conforme contrato; importes exactos y originales auditables, sin inventar regla excepcional faltante. | POC-05, POC-06 aporte técnico parcial; BATCH 04/05 tras diseño BATCH 01 y validaciones condicionantes; no POC adicional |
| CA-20.06-C | Contracargo/recarga/reintento concurrentes no regularizan dos veces ni convierten misma porción en disponible y regularización. | POC-05, POC-06 aporte técnico parcial; BATCH 04/05 tras diseño BATCH 01 y validaciones condicionantes; no POC adicional |

### RF-20.07 — Configurar absorción del costo de pasarela

**Estado:** Capacidad vigente; absorción inicial condicionada a factibilidad y contrato. **Responsabilidad:** Configurar absorción del costo de pasarela. **Reglas:** RN-REC-008, RN-REC-009.
**Origen:** DEC-104, DEC-105; secciones T/PDF de las RN conservadas. **Dependencia:** Diseño BATCH 01; no autoriza implementación. Condiciones legales/contractuales explícitas prevalecen.

| Criterio | Escenario y resultado observable | Validación futura |
|---|---|---|
| CA-20.07-P | Política permite configurar absorción; inicialmente plataforma asume procesamiento si factibilidad/contrato lo validan, separando importe de recarga y costo del proveedor. | POC-05 aporte técnico parcial; BATCH 04/05 tras diseño BATCH 01 y validaciones condicionantes; no POC adicional |
| CA-20.07-N | No descontar costo unilateral del saldo recargado ni afirmar cotización/viabilidad aprobada; Q25 mínimo solo individual. | POC-05 aporte técnico parcial; BATCH 04/05 tras diseño BATCH 01 y validaciones condicionantes; no POC adicional |
| CA-20.07-L | Cambio comercial aprobado usa versión y comunicación aplicables; costos reales/SMS/proveedor pendientes de validación. | POC-05 aporte técnico parcial; BATCH 04/05 tras diseño BATCH 01 y validaciones condicionantes; no POC adicional |
| CA-20.07-C | Confirmaciones/conciliación repetidas no duplican abono ni costo; cada importe mantiene origen/referencia. | POC-05 aporte técnico parcial; BATCH 04/05 tras diseño BATCH 01 y validaciones condicionantes; no POC adicional |

## MOD-21 — Transferencias y devolución de fondos

### RF-21.01 — Distribuir saldo de flotilla

**Estado:** Vigente. **Responsabilidad:** Distribuir saldo de flotilla. **Reglas:** RN-TRA-001, RN-TRA-002, RN-SAL-014, RN-FLO-008.
**Origen:** DEC-003, DEC-102, DEC-113; secciones T/PDF de las RN conservadas. **Dependencia:** BATCH 01 define contrato/validaciones sin ampliar la regla; BATCH 04/05 aporta evidencia real.

| Criterio | Escenario y resultado observable | Validación futura |
|---|---|---|
| CA-21.01-P | Encargado autorizado distribuye dentro de su grupo conservando total/procedencia. | POC-06 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-21.01-N | No distribuir sin disponible, a cuenta ajena no autorizada o durante desafiliación pendiente; no usar personal para contracargo de flotilla automáticamente. | POC-06 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-21.01-L | Recarga directa permitida; atribución detallada de lotes sigue diseño candidato. | POC-06 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-21.01-C | Transferencias paralelas no gastan dos veces el mismo disponible. | POC-06 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |

### RF-21.02 — Determinar devolución al desafiliarse

**Estado:** Vigente. **Responsabilidad:** Determinar devolución al desafiliarse. **Reglas:** RN-TRA-003, RN-TRA-004, RN-TRA-006, RN-TRA-007.
**Origen:** DEC-022, DEC-114; secciones T/PDF de las RN conservadas. **Dependencia:** BATCH 01 define contrato/validaciones sin ampliar la regla; BATCH 04/05 aporta evidencia real.

| Criterio | Escenario y resultado observable | Validación futura |
|---|---|---|
| CA-21.02-P | Conductor o encargado autorizado puede iniciar desafiliación sin consentimiento de contraparte; resolver compromisos antes de determinar aporte libre a retornar. | POC-06 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-21.02-N | Cálculo no toma saldo personal ni aporte consumido. | POC-06 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-21.02-L | Si no hay aporte libre no se devuelve importe inventado. | POC-06 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-21.02-C | Consumo/reserva simultánea no permite devolver fondos comprometidos. | POC-06 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |

### RF-21.03 — Ejecutar devolución preservando fondos

**Estado:** Vigente. **Responsabilidad:** Ejecutar devolución preservando fondos. **Reglas:** RN-TRA-002, RN-TRA-003, RN-TRA-004, RN-TRA-006, RN-TRA-007, RN-TRA-005.
**Origen:** DEC-022, DEC-114; secciones T/PDF de las RN conservadas. **Dependencia:** Política RC4 aprobada con condiciones indicadas en cada RN; diseño y pruebas posteriores, sin cerrar validación legal/contractual.

| Criterio | Escenario y resultado observable | Validación futura |
|---|---|---|
| CA-21.03-P | Al liquidar compromisos se devuelve aporte libre a cuenta interna de flotilla, sin retiro de efectivo; conserva personal, procedencia e historia y finaliza afiliación/revoca seguimiento. | POC-06 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-21.03-N | No se duplica devolución por reintento. | POC-06 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-21.03-L | Con reservas existentes, desafiliación queda pendiente, bloquea nuevas adjudicaciones/transferencias de flotilla y permite resolver servicios previos; no devolver comprometido. | POC-06 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-21.03-C | Desafiliación/transferencia/cobro concurrentes conservan balance. | POC-06 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |

## MOD-22 — Comisiones y reservas financieras

### RF-22.01 — Calcular comisión sobre precio pactado

**Estado:** Vigente. **Responsabilidad:** Calcular comisión sobre precio pactado. **Reglas:** RN-FIN-001, RN-FIN-006, RN-FIN-007, RN-FIN-008, RN-FIN-010.
**Origen:** DEC-010, DEC-094, DEC-095, DEC-096, DEC-148; secciones T/PDF de las RN conservadas. **Dependencia:** Política RC4 aprobada con condiciones indicadas en cada RN; diseño y pruebas posteriores, sin cerrar validación legal/contractual.

| Criterio | Escenario y resultado observable | Validación futura |
|---|---|---|
| CA-22.01-P | Importes a dos decimales y aritmética exacta: Q15 al 5% genera Q0.75; Q10.10 al 5% redondea Q0.505 a Q0.51 por ROUND_HALF_UP. | BATCH 04/05; no requiere POC específica |
| CA-22.01-N | No usar punto flotante binario, calcular comisión sobre recargas ni alterar al finalizar el importe normal ya calculado/redondeado/reservado al adjudicar. | BATCH 04/05; no requiere POC específica |
| CA-22.01-L | Redondear al centavo más cercano ROUND_HALF_UP; reversiones usan importes originales. Devolución Q20+Q10, cobrada íntegramente al 5%, comisión Q1.50; excepción de saldo pendiente. | BATCH 04/05; no requiere POC específica |

**Concurrencia:** se mantienen autorización, estados e invariantes transversales; diseño y pruebas posteriores no quedan exentos por ausencia de CA-C.

### RF-22.02 — Reservar fondos al adjudicar

**Estado:** Vigente. **Responsabilidad:** Reservar fondos al adjudicar. **Reglas:** RN-FIN-002, RN-SAL-006, RN-FIN-008.
**Origen:** DEC-019, DEC-096; secciones T/PDF de las RN conservadas. **Dependencia:** BATCH 01 define contrato/validaciones sin ampliar la regla; BATCH 04/05 aporta evidencia real.

| Criterio | Escenario y resultado observable | Validación futura |
|---|---|---|
| CA-22.02-P | Importe de comisión queda comprometido a servicio adjudicado. | POC-06, POC-07 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-22.02-N | Fondos insuficientes no permiten confirmar reserva/adjudicación. | POC-06, POC-07 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-22.02-L | Reserva no equivale a comisión devengada. | POC-06, POC-07 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-22.02-C | Reintento no crea dos reservas por el mismo compromiso. | POC-06, POC-07 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |

### RF-22.03 — Aplicar cobro final idempotente

**Estado:** Vigente. **Responsabilidad:** Aplicar cobro final idempotente. **Reglas:** RN-FIN-003, RN-FIN-004, RN-FIN-008.
**Origen:** DEC-019, DEC-096, DEC-156; secciones T/PDF de las RN conservadas. **Dependencia:** BATCH 01 define contrato/validaciones sin ampliar la regla; BATCH 04/05 aporta evidencia real.

| Criterio | Escenario y resultado observable | Validación futura |
|---|---|---|
| CA-22.03-P | Finalización normal cobra exactamente una vez el importe calculado/redondeado/reservado al adjudicar, aun con reclamo; no recálculo por política posterior. | POC-06, POC-07 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-22.03-N | Repetición de cierre no duplica cargo. | POC-06, POC-07 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-22.03-L | Cargo por cancelación atribuible al conductor/emergencia sigue condicionado a revisión legal/seguridad; incomparecencia verificada cliente libera reserva sin comisión al conductor. | POC-06, POC-07 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-22.03-C | Cargo contra liberación concurrentes producen solo efecto válido. | POC-06, POC-07 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |

### RF-22.04 — Liberar reserva cuando corresponde

**Estado:** Vigente. **Responsabilidad:** Liberar reserva cuando corresponde. **Reglas:** RN-FIN-004, RN-CAN-002, RN-CAN-023.
**Origen:** DEC-042, DEC-156; secciones T/PDF de las RN conservadas. **Dependencia:** BATCH 01 define contrato/validaciones sin ampliar la regla; BATCH 04/05 aporta evidencia real.

| Criterio | Escenario y resultado observable | Validación futura |
|---|---|---|
| CA-22.04-P | Cancelación cliente permitida conforme gracia/proximidad/plazo o incomparecencia verificada libera reserva una vez, sin deuda automática. | POC-06, POC-07 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-22.04-N | No se libera fondo ya consumido como si siguiera reservado. | POC-06, POC-07 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-22.04-L | No cobrar comisión al conductor por incomparecencia verificada: llegada efectiva, aviso, espera siete minutos, contactos y ausencia verificados; no basta entrar en radio. | POC-06, POC-07 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-22.04-C | Liberaciones duplicadas no aumentan disponible dos veces. | POC-06, POC-07 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |

### RF-22.05 — Evitar reserva antes de adjudicación

**Estado:** Vigente. **Responsabilidad:** Evitar reserva antes de adjudicación. **Reglas:** RN-FIN-005.
**Origen:** secciones T/PDF consignadas en cada RN. **Dependencia:** BATCH 01 define contrato/validaciones sin ampliar la regla; BATCH 04/05 aporta evidencia real.

| Criterio | Escenario y resultado observable | Validación futura |
|---|---|---|
| CA-22.05-P | Solicitud sin adjudicar conserva cero reserva y cero comisión. | POC-06 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-22.05-N | Oferta o contraoferta por sí sola no compromete comisión. | POC-06 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-22.05-L | Negociaciones múltiples no generan múltiples reservas. | POC-06 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-22.05-C | Solicitudes no adjudicadas paralelas no consumen saldo. | POC-06 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |

### RF-22.06 — Conservar condiciones comerciales del servicio

**Estado:** Vigente. **Responsabilidad:** Conservar condiciones comerciales del servicio. **Reglas:** RN-POL-004, RN-POL-009.
**Origen:** DEC-077, DEC-097; secciones T/PDF de las RN conservadas. **Dependencia:** Política RC4 aprobada con condiciones indicadas en cada RN; diseño y pruebas posteriores, sin cerrar validación legal/contractual.

| Criterio | Escenario y resultado observable | Validación futura |
|---|---|---|
| CA-22.06-P | Solicitud publicada con versión comercial 5% conserva esa versión mientras siga vigente; Q20 adjudicados conservan comisión Q1 aunque versión nueva sea 7%. | BATCH 04/05 tras diseño BATCH 01; no requiere POC adicional |
| CA-22.06-N | Una nueva tarifa o comisión no recalcula retroactivamente condiciones de un servicio ya adjudicado. | BATCH 04/05 tras diseño BATCH 01; no requiere POC adicional |
| CA-22.06-L | Congelación comercial desde publicación; seguridad/suspensión inmediata no queda congelada. Paquetes extra solo alteran precio con acuerdo previo, mínimo y reserva actualizados, conservando política aplicable. | BATCH 04/05 tras diseño BATCH 01; no requiere POC adicional |
| CA-22.06-C | Publicación/cambio de política concurrentes conservan una versión comercial única por solicitud; adjudicación usa la de solicitud vigente, no elige silenciosamente otra. | BATCH 04/05 tras diseño BATCH 01; no requiere POC adicional |

### RF-22.07 — Aplicar contrato monetario exacto y redondeo

**Estado:** Vigente. **Responsabilidad:** Aplicar contrato monetario exacto y redondeo. **Reglas:** RN-FIN-006, RN-FIN-007, RN-FIN-008.
**Origen:** DEC-094, DEC-095, DEC-096; secciones T/PDF de las RN conservadas. **Dependencia:** Diseño BATCH 01; no autoriza implementación. Condiciones legales/contractuales explícitas prevalecen.

| Criterio | Escenario y resultado observable | Validación futura |
|---|---|---|
| CA-22.07-P | Dos decimales y cálculo exacto ROUND_HALF_UP: Q10.10 al 5% produce Q0.505 intermedio y Q0.51 reservado al adjudicar. | POC-06 aporte técnico parcial; BATCH 04/05 tras diseño BATCH 01 y validaciones condicionantes; no POC adicional |
| CA-22.07-N | Prohibido punto flotante binario en finanzas y recalcular importe reservado al cierre normal; no redondear usando regla distinta. | POC-06 aporte técnico parcial; BATCH 04/05 tras diseño BATCH 01 y validaciones condicionantes; no POC adicional |
| CA-22.07-L | Q10.09 al 5% = Q0.5045 → Q0.50; Q10.11 al 5% = Q0.5055 → Q0.51; reversión usa importe original. | POC-06 aporte técnico parcial; BATCH 04/05 tras diseño BATCH 01 y validaciones condicionantes; no POC adicional |
| CA-22.07-C | Reintentos de adjudicación/cargo/reversión conservan el mismo importe original sin deriva por redondeos sucesivos. | POC-06 aporte técnico parcial; BATCH 04/05 tras diseño BATCH 01 y validaciones condicionantes; no POC adicional |

### RF-22.08 — Calcular comisión sobre total comercial de devolución

**Estado:** Vigente. **Responsabilidad:** Calcular comisión sobre total comercial de devolución. **Reglas:** RN-ENC-012, RN-ENC-017, RN-ENC-026, RN-FIN-010.
**Origen:** DEC-116, DEC-123, DEC-147, DEC-148; secciones T/PDF de las RN conservadas. **Dependencia:** Diseño BATCH 01; no autoriza implementación. Condiciones legales/contractuales explícitas prevalecen.

| Criterio | Escenario y resultado observable | Validación futura |
|---|---|---|
| CA-22.08-P | Q20 original más recargo aprobado 50%=Q10 da total comercial Q30; con cobro íntegro, comisión 5%=Q1.50. | POC-06 aporte técnico parcial; BATCH 04/05 tras diseño BATCH 01 y validaciones condicionantes; no POC adicional |
| CA-22.08-N | No equiparar total exigible a efectivo recibido ni usar solo precio original como base de comisión del servicio con recargo autorizado. | POC-06 aporte técnico parcial; BATCH 04/05 tras diseño BATCH 01 y validaciones condicionantes; no POC adicional |
| CA-22.08-L | Recargo se informa antes de contratar y corresponde a política congelada de solicitud; cobro parcial/negativa/pagadores distintos y liquidación adicional insuficiente siguen pendientes. | POC-06 aporte técnico parcial; BATCH 04/05 tras diseño BATCH 01 y validaciones condicionantes; no POC adicional |
| CA-22.08-C | Reintentos no duplican recargo registrado ni comisión; reserva/cargo adicional excepcional debe definirse antes de implementar. | POC-06 aporte técnico parcial; BATCH 04/05 tras diseño BATCH 01 y validaciones condicionantes; no POC adicional |

### RF-22.09 — Preservar devolución segura con saldo insuficiente

**Estado:** Vigente para seguridad; liquidación excepcional pendiente. **Responsabilidad:** Preservar devolución segura con saldo insuficiente. **Reglas:** RN-FIN-011.
**Origen:** DEC-149; secciones T/PDF de las RN conservadas. **Dependencia:** Diseño BATCH 01; no autoriza implementación. Condiciones legales/contractuales explícitas prevalecen.

| Criterio | Escenario y resultado observable | Validación futura |
|---|---|---|
| CA-22.09-P | Insuficiencia de saldo no bloquea devolución segura al origen; registrar incidencia financiera y mantener trazabilidad. | POC-06 aporte técnico parcial; BATCH 04/05 tras diseño BATCH 01 y validaciones condicionantes; no POC adicional |
| CA-22.09-N | No inventar sobregiro, deuda automática del cliente, cobro coercitivo o autorización de soporte para mover fondos. | POC-06 aporte técnico parcial; BATCH 04/05 tras diseño BATCH 01 y validaciones condicionantes; no POC adicional |
| CA-22.09-L | Liquidación de comisión adicional/negativa de pago/custodia máxima permanece pendiente; cero disponible no elimina deber de devolución segura. | POC-06 aporte técnico parcial; BATCH 04/05 tras diseño BATCH 01 y validaciones condicionantes; no POC adicional |
| CA-22.09-C | Devolución/incidencia/cierre concurrentes no duplican movimientos ni simulan cobro de fondos inexistentes. | POC-06 aporte técnico parcial; BATCH 04/05 tras diseño BATCH 01 y validaciones condicionantes; no POC adicional |

### RF-22.10 — Controlar ajustes financieros manuales excepcionales

**Estado:** Condicionado a validación contractual y legal. **Responsabilidad:** Controlar ajustes financieros manuales excepcionales. **Reglas:** RN-FIN-009.
**Origen:** DEC-103; secciones T/PDF de las RN conservadas. **Dependencia:** Diseño BATCH 01; no autoriza implementación. Condiciones legales/contractuales explícitas prevalecen.

| Criterio | Escenario y resultado observable | Validación futura |
|---|---|---|
| CA-22.10-P | Tras validación contractual/legal, ajuste manual específico requiere actor facultado, autorización, evidencia, justificación y rastro. | POC-06 aporte técnico parcial; BATCH 04/05 tras diseño BATCH 01 y validaciones condicionantes; no POC adicional |
| CA-22.10-N | Soporte ordinario no modifica saldos ni revierte cobros por mera capacidad de revisar controversia. | POC-06 aporte técnico parcial; BATCH 04/05 tras diseño BATCH 01 y validaciones condicionantes; no POC adicional |
| CA-22.10-L | Matriz de facultades y contrato de aprobación se diseñan sin conceder superusuario; no se ratifica ledger candidato por esta decisión. | POC-06 aporte técnico parcial; BATCH 04/05 tras diseño BATCH 01 y validaciones condicionantes; no POC adicional |
| CA-22.10-C | Repetición o dos aprobaciones del mismo ajuste no duplican efecto; conservar decisión y movimiento original auditables. | POC-06 aporte técnico parcial; BATCH 04/05 tras diseño BATCH 01 y validaciones condicionantes; no POC adicional |

## MOD-23 — Cancelaciones y penalizaciones

### RF-23.01 — Registrar cancelación cliente sin deuda

**Estado:** Vigente. **Responsabilidad:** Registrar cancelación cliente sin deuda. **Reglas:** RN-CAN-001, RN-CAN-004, RN-CAN-014, RN-CAN-018.
**Origen:** DEC-029, DEC-042, DEC-107, DEC-111; secciones T/PDF de las RN conservadas. **Dependencia:** BATCH 01 define contrato/validaciones sin ampliar la regla; BATCH 04/05 aporta evidencia real.

| Criterio | Escenario y resultado observable | Validación futura |
|---|---|---|
| CA-23.01-P | Cancelación ordinaria cliente antes de inicio se permite en gracia solo fuera del radio o, después, con plazo superado y fuera del radio; sin deuda/compensación automática plataforma. | POC-06 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-23.01-N | No se añade penalización monetaria al cliente. | POC-06 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-23.01-L | Dentro de radio inicial 500 m se bloquea ordinaria incluso en gracia; incumplimientos se evalúan disciplinariamente sin automatizar deuda, preservando derechos legales. | POC-06 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-23.01-C | Cancelación repetida no crea movimientos monetarios nuevos. | POC-06 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |

### RF-23.02 — Registrar conducta ante cancelación cliente

**Estado:** Vigente. **Responsabilidad:** Registrar conducta ante cancelación cliente. **Reglas:** RN-CAN-003, RN-CAL-002, RN-CAL-006.
**Origen:** DEC-041, DEC-042, DEC-047, DEC-140, DEC-141, DEC-142; secciones T/PDF de las RN conservadas. **Dependencia:** BATCH 01 define contrato/validaciones sin ampliar la regla; BATCH 04/05 aporta evidencia real.

| Criterio | Escenario y resultado observable | Validación futura |
|---|---|---|
| CA-23.02-P | Evento verificable queda disponible para evaluar advertencia/restricción. | POC-06 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-23.02-N | No se sanciona por reporte unilateral sin verificación. | POC-06 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-23.02-L | Ventana inicial 30 días; faltas 1/2 advertencias informativa/formal; 3/4/5 suspensiones 2/24/72 h; 6 pendiente revisión. Administrador puede indefinida motivada/evidenciada/auditada sin recorrido obligatorio. | POC-06 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-23.02-C | Evento duplicado no cuenta dos veces. | POC-06 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |

### RF-23.03 — Solicitar liberación por cancelación cliente

**Estado:** Vigente. **Responsabilidad:** Solicitar liberación por cancelación cliente. **Reglas:** RN-CAN-002, RN-FIN-004, RN-CAN-014, RN-CAN-022, RN-CAN-023.
**Origen:** DEC-042, DEC-107, DEC-155, DEC-156; secciones T/PDF de las RN conservadas. **Dependencia:** BATCH 01 define contrato/validaciones sin ampliar la regla; BATCH 04/05 aporta evidencia real.

| Criterio | Escenario y resultado observable | Validación futura |
|---|---|---|
| CA-23.03-P | Cancelación cliente permitida solicita liberación; incomparecencia verificada también libera toda reserva sin cargo al conductor y registra incumplimiento verificable. | POC-06 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-23.03-N | No se genera compensación al conductor en MVP. | POC-06 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-23.03-L | Entrada al radio no equivale llegada ni inicia siete minutos; no declarar ausencia con GPS inválido/obsoleto ni por reporte unilateral. | POC-06 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-23.03-C | Cancelación/cierre concurrentes no liberan y cobran mismos fondos. | POC-06 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |

### RF-23.04 — Cobrar equivalente comisión por cancelación conductor

**Estado:** Vigente. **Responsabilidad:** Cobrar equivalente comisión por cancelación conductor. **Reglas:** RN-CAN-005.
**Origen:** DEC-031, DEC-043; secciones T/PDF consignadas en cada RN. **Dependencia:** BATCH 01 define contrato/validaciones sin ampliar la regla; BATCH 04/05 aporta evidencia real.

| Criterio | Escenario y resultado observable | Validación futura |
|---|---|---|
| CA-23.04-P | Tras adjudicación cancelación/incumplimiento conductor carga equivalente comisión. | POC-06 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-23.04-N | No se añade monto fijo extra. | POC-06 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-23.04-L | No cargo antes de adjudicar; cierre por incomparecencia verificada cliente no se trata como cancelación del conductor ni cobra comisión. | POC-06 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-23.04-C | Reintento de cancelación no duplica cargo. | POC-06 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |

### RF-23.05 — Conservar comisión ante emergencia conductor

**Estado:** Condicionado a revisión legal y de seguridad. **Responsabilidad:** Conservar comisión ante emergencia conductor. **Reglas:** RN-CAN-006, RN-CAN-009, RN-CAN-017.
**Origen:** DEC-044, DEC-049, DEC-109, DEC-110, DEC-156, DEC-157; secciones T/PDF de las RN conservadas. **Dependencia:** BATCH 01 define contrato/validaciones sin ampliar la regla; BATCH 04/05 aporta evidencia real.

| Criterio | Escenario y resultado observable | Validación futura |
|---|---|---|
| CA-23.05-P | Emergencia permite interrumpir y registra cargo equivalente comisión conforme acuerdo vigente. | POC-06 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-23.05-N | No se libera automáticamente por emergencia ni se exige continuar conducción. | POC-06 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-23.05-L | DEC-044 continúa condicionada a revisión legal/seguridad; asistencia e interrupción segura prevalecen; no confundir ausencia cliente verificada con emergencia atribuible al conductor. | POC-06 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-23.05-C | Doble aviso de emergencia no duplica cargo. | POC-06 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |

### RF-23.06 — Aplicar período de gracia configurable

**Estado:** Vigente. **Responsabilidad:** Aplicar período de gracia configurable. **Reglas:** RN-CAN-007, RN-CAN-013, RN-CAN-014, RN-CAN-019, RN-CAN-011.
**Origen:** DEC-034, DEC-106, DEC-107, DEC-150, DEC-152; secciones T/PDF de las RN conservadas. **Dependencia:** DEC-106/107/150–157; contrato de tiempo/GPS/concurrencia en BATCH 01, sin inventar umbrales técnicos.

| Criterio | Escenario y resultado observable | Validación futura |
|---|---|---|
| CA-23.06-P | Servidor inicia gracia al adjudicar; antes de completar 30 s permite cancelación ordinaria solo si no ha iniciado y distancia válida al punto acordado es mayor que radio inicial 500 m. | BATCH 04/05; no requiere POC específica |
| CA-23.06-N | Durante gracia, distancia <=500 m bloquea ordinaria; no reiniciar cronómetro por reconexión, cambio ETA o entrada/salida del radio. | BATCH 04/05; no requiere POC específica |
| CA-23.06-L | A 29.999 s y 500.001 m opera gracia; a 30.000 s está agotada y exige plazo superado más distancia >500 m. A 500.000 m nunca se permite por gracia. | BATCH 04/05; no requiere POC específica |
| CA-23.06-C | Cancelación concurrente con inicio o fin de gracia se decide con tiempo/estado/ubicación de servidor; no confirmar a la vez inicio y cancelación incompatibles. | BATCH 04/05; no requiere POC específica |

### RF-23.07 — Restringir cancelación ordinaria por proximidad y plazo

**Estado:** Vigente. **Responsabilidad:** Restringir cancelación ordinaria por proximidad y plazo. **Reglas:** RN-CAN-008, RN-CAN-019, RN-CAN-020, RN-CAN-021, RN-RES-009, RN-GEO-007.
**Origen:** DEC-049, DEC-150, DEC-151, DEC-152, DEC-153, DEC-154; secciones T/PDF de las RN conservadas. **Dependencia:** DEC-150–157 prevalecen sobre DEC-108 histórica; precisión/antigüedad/tolerancia GPS en BATCH 01.

| Criterio | Escenario y resultado observable | Validación futura |
|---|---|---|
| CA-23.07-P | Agotada gracia y antes de inicio, solo permite ordinaria si tiempo servidor supera estrictamente el límite fijado al adjudicar y distancia válida supera radio inicial 500 m. | BATCH 04/05; no requiere POC específica |
| CA-23.07-N | Si no se supera plazo o distancia es <=500 m se bloquea ordinaria; un ETA dinámico mayor no amplía el límite. Asistencia/interrupción segura siguen disponibles. | BATCH 04/05; no requiere POC específica |
| CA-23.07-L | Igualdad con límite de llegada no es superarlo; 499.999/500.000 m están dentro y 500.001 m fuera con GPS válido. PIN formaliza inicio, no define comienzo del bloqueo previo. | BATCH 04/05; no requiere POC específica |
| CA-23.07-C | Cancelación/inicio/cambio GPS concurrentes respetan un estado coherente y reciente de servidor; sin datos precisos no se inventa proximidad/llegada y se ofrece asistencia. | BATCH 04/05; no requiere POC específica |

### RF-23.08 — Registrar interrupción segura

**Estado:** Vigente. **Responsabilidad:** Registrar interrupción segura. **Reglas:** RN-CAN-009, RN-VIA-002, RN-CAN-016, RN-CAN-017, RN-CAN-024.
**Origen:** DEC-049, DEC-109, DEC-110, DEC-157; secciones T/PDF de las RN conservadas. **Dependencia:** BATCH 01 define contrato/validaciones sin ampliar la regla; BATCH 04/05 aporta evidencia real.

| Criterio | Escenario y resultado observable | Validación futura |
|---|---|---|
| CA-23.08-P | Seguridad, emergencia, fallo GPS o bloqueo injustificado permiten solicitar asistencia excepcional; interrupción segura disponible sin exigir continuar por disputa económica. | POC-06 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-23.08-N | Sistema no obliga a continuar ni autoriza coerción de cobro. | POC-06 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-23.08-L | Distinguir cancelación, interrupción y finalización anticipada acordada; no compensación automática de plataforma sin limitar derechos; precio/liquidación excepcional/legal por resolver. | POC-06 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-23.08-C | Incidente y transición simultáneos preservan evidencia. | POC-06 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |

### RF-23.09 — Verificar proximidad y llegada efectiva por servidor

**Estado:** Vigente. **Responsabilidad:** Verificar proximidad y llegada efectiva por servidor. **Reglas:** RN-CAN-019, RN-CAN-021, RN-GEO-007.
**Origen:** DEC-150, DEC-152, DEC-154; secciones T/PDF de las RN conservadas. **Dependencia:** Diseño BATCH 01; no autoriza implementación. Condiciones legales/contractuales explícitas prevalecen.

| Criterio | Escenario y resultado observable | Validación futura |
|---|---|---|
| CA-23.09-P | Servidor compara ubicación reciente/precisa con recogida acordada; radio inicial R=500 m configurable por municipio/tipo; llegada efectiva requiere verificación distinta. | POC-01, POC-02, POC-04 aporte técnico parcial; BATCH 04/05 tras diseño BATCH 01 y validaciones condicionantes; no POC adicional |
| CA-23.09-N | GPS inválido/obsoleto/impreciso no acredita cercanía/lejanía/llegada; entrada en radio no inicia espera de siete minutos. | POC-01, POC-02, POC-04 aporte técnico parcial; BATCH 04/05 tras diseño BATCH 01 y validaciones condicionantes; no POC adicional |
| CA-23.09-L | 499.999 m y 500.000 m están dentro, 500.001 m fuera si ubicación válida; tolerancia de llegada, precisión y antigüedad se concretan en BATCH 01, no con otro número inventado. | POC-01, POC-02, POC-04 aporte técnico parcial; BATCH 04/05 tras diseño BATCH 01 y validaciones condicionantes; no POC adicional |
| CA-23.09-C | Muestras desordenadas o lectura concurrente con inicio/cancelación no falsifican llegada ni reabren una transición terminal; asistencia disponible. | POC-01, POC-02, POC-04 aporte técnico parcial; BATCH 04/05 tras diseño BATCH 01 y validaciones condicionantes; no POC adicional |

### RF-23.10 — Verificar incomparecencia del pasajero y liberar reserva

**Estado:** Vigente. **Responsabilidad:** Verificar incomparecencia del pasajero y liberar reserva. **Reglas:** RN-CAN-022, RN-CAN-023.
**Origen:** DEC-155, DEC-156; secciones T/PDF de las RN conservadas. **Dependencia:** Diseño BATCH 01; no autoriza implementación. Condiciones legales/contractuales explícitas prevalecen.

| Criterio | Escenario y resultado observable | Validación futura |
|---|---|---|
| CA-23.10-P | Llegada efectiva verificada → notificar pasajero → iniciar siete minutos → registrar contactos → verificar ausencia → finalizar compromiso → liberar reserva y registrar incumplimiento. | POC-06 aporte técnico parcial; BATCH 04/05 tras diseño BATCH 01 y validaciones condicionantes; no POC adicional |
| CA-23.10-N | No cobrar comisión al conductor por ausencia cliente verificada, crear deuda automática cliente ni contar espera desde entrar en radio de protección. | POC-06 aporte técnico parcial; BATCH 04/05 tras diseño BATCH 01 y validaciones condicionantes; no POC adicional |
| CA-23.10-L | A 6:59.999 no alcanza espera; a 7:00.000 solo procede si se verifican llegada/aviso/contactos/ausencia. No inferir llegada con GPS inválido/obsoleto. | POC-06 aporte técnico parcial; BATCH 04/05 tras diseño BATCH 01 y validaciones condicionantes; no POC adicional |
| CA-23.10-C | PIN/incomparecencia/cancelación/reintento concurrentes no confirman inicio y ausencia incompatibles ni liberan/cobran misma reserva dos veces. | POC-06 aporte técnico parcial; BATCH 04/05 tras diseño BATCH 01 y validaciones condicionantes; no POC adicional |

### RF-23.11 — Mantener asistencia excepcional e interrupción segura

**Estado:** Vigente. **Responsabilidad:** Mantener asistencia excepcional e interrupción segura. **Reglas:** RN-CAN-016, RN-CAN-017, RN-CAN-024.
**Origen:** DEC-109, DEC-110, DEC-157; secciones T/PDF de las RN conservadas. **Dependencia:** Diseño BATCH 01; no autoriza implementación. Condiciones legales/contractuales explícitas prevalecen.

| Criterio | Escenario y resultado observable | Validación futura |
|---|---|---|
| CA-23.11-P | Bloqueo injustificado, fallo GPS, emergencia o riesgo permiten asistencia excepcional y registro; interrupción segura prioritaria. | POC-06 aporte técnico parcial; BATCH 04/05 tras diseño BATCH 01 y validaciones condicionantes; no POC adicional |
| CA-23.11-N | Bloqueo de ordinaria por radio/plazo/PIN no suprime asistencia ni obliga a continuar por cobro/sanción. | POC-06 aporte técnico parcial; BATCH 04/05 tras diseño BATCH 01 y validaciones condicionantes; no POC adicional |
| CA-23.11-L | Asistencia no inventa llegada ni facultades de ajuste; contrato de recuperación y alcance soporte se define en BATCH 01. | POC-06 aporte técnico parcial; BATCH 04/05 tras diseño BATCH 01 y validaciones condicionantes; no POC adicional |
| CA-23.11-C | Solicitud repetida conserva evidencia sin crear cargos o sanciones duplicados ni transiciones incompatibles. | POC-06 aporte técnico parcial; BATCH 04/05 tras diseño BATCH 01 y validaciones condicionantes; no POC adicional |

## MOD-24 — Calificaciones y comportamiento

### RF-24.01 — Registrar calificación mutua

**Estado:** Vigente. **Responsabilidad:** Registrar calificación mutua. **Reglas:** RN-CAL-001.
**Origen:** DEC-040; secciones T/PDF consignadas en cada RN. **Dependencia:** BATCH 01 define contrato/validaciones sin ampliar la regla; BATCH 04/05 aporta evidencia real.

| Criterio | Escenario y resultado observable | Validación futura |
|---|---|---|
| CA-24.01-P | Cliente y conductor califican contraparte con estrellas 1–5 y comentario. | BATCH 04/05; no requiere POC específica |
| CA-24.01-N | Valor fuera de 1–5 se rechaza. | BATCH 04/05; no requiere POC específica |
| CA-24.01-L | 1 y 5 válidos; ventana/doble ciego siguen propuestas. | BATCH 04/05; no requiere POC específica |

**Concurrencia:** se mantienen autorización, estados e invariantes transversales; diseño y pruebas posteriores no quedan exentos por ausencia de CA-C.

### RF-24.02 — Evaluar reincidencia verificable

**Estado:** Vigente. **Responsabilidad:** Evaluar reincidencia verificable. **Reglas:** RN-CAL-002, RN-CAL-003, RN-CAL-006, RN-CAL-007, RN-CAL-008, RN-CAL-009, RN-CAL-010.
**Origen:** DEC-041, DEC-047, DEC-140, DEC-141, DEC-142, DEC-143, DEC-144; secciones T/PDF de las RN conservadas. **Dependencia:** Política RC4 aprobada con condiciones indicadas en cada RN; diseño y pruebas posteriores, sin cerrar validación legal/contractual.

| Criterio | Escenario y resultado observable | Validación futura |
|---|---|---|
| CA-24.02-P | Eventos verificados y deduplicados alimentan escala aprobada en ventana inicial configurable 30 días: dos advertencias, suspensiones 2/24/72 h y sexta pendiente de revisión. | POC-06 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-24.02-N | GPS aislado o acusación sola no se convierten en infracción probada. | POC-06 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-24.02-L | Suspensión indefinida solo por administrador autorizado con motivo/evidencia/notificación/auditoría y revisión/levantamiento; no borra cuenta/historia/saldos ni impide seguridad. | POC-06 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-24.02-C | Duplicado de evento no incrementa reincidencia dos veces. | POC-06 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |

### RF-24.03 — Aplicar y revisar suspensión indefinida autorizada

**Estado:** Vigente. **Responsabilidad:** Aplicar y revisar suspensión indefinida autorizada. **Reglas:** RN-CAL-006, RN-CAL-007, RN-CAL-008, RN-CAL-009, RN-CAL-010.
**Origen:** DEC-140, DEC-141, DEC-142, DEC-143, DEC-144; secciones T/PDF de las RN conservadas. **Dependencia:** Diseño BATCH 01; no autoriza implementación. Condiciones legales/contractuales explícitas prevalecen.

| Criterio | Escenario y resultado observable | Validación futura |
|---|---|---|
| CA-24.03-P | Administrador autorizado impone suspensión indefinida motivada/evidenciada/notificada/auditada sin recorrer necesariamente escala; puede revisarla y levantarla. | POC-04, POC-06 aporte técnico parcial; BATCH 04/05 tras diseño BATCH 01 y validaciones condicionantes; no POC adicional |
| CA-24.03-N | No borrar cuenta, historial o saldos ni impedir finalizar seguro servicio o devolver paquete; soporte sin facultad no suspende indefinidamente. | POC-04, POC-06 aporte técnico parcial; BATCH 04/05 tras diseño BATCH 01 y validaciones condicionantes; no POC adicional |
| CA-24.03-L | Escala ordinaria: advertencias 1/2, 2 h/24 h/72 h en 3/4/5, sexta revisión; ventana inicial 30 días configurable. | POC-04, POC-06 aporte técnico parcial; BATCH 04/05 tras diseño BATCH 01 y validaciones condicionantes; no POC adicional |
| CA-24.03-C | Evento duplicado no suma reincidencia; sanción/revocación concurrentes protegen acceso sin interrumpir acciones de seguridad. | POC-04, POC-06 aporte técnico parcial; BATCH 04/05 tras diseño BATCH 01 y validaciones condicionantes; no POC adicional |

## MOD-25 — Incidentes y soporte

### RF-25.01 — Registrar reporte privado con evidencia

**Estado:** Vigente. **Responsabilidad:** Registrar reporte privado con evidencia. **Reglas:** RN-INC-001, RN-IAM-011.
**Origen:** DEC-040, DEC-139; secciones T/PDF de las RN conservadas. **Dependencia:** BATCH 01 define contrato/validaciones sin ampliar la regla; BATCH 04/05 aporta evidencia real.

| Criterio | Escenario y resultado observable | Validación futura |
|---|---|---|
| CA-25.01-P | Participante reporta incidente y evidencia en contexto de servicio autorizado. | BATCH 04/05; no requiere POC específica |
| CA-25.01-N | Reporte no es público ni visible a tercero no facultado. | BATCH 04/05; no requiere POC específica |
| CA-25.01-L | Evidencias: referencia un año o hasta resolver caso condicionada a revisión legal; tipos/custodia técnica en BATCH 01, no plazo legal certificado. | BATCH 04/05; no requiere POC específica |
| CA-25.01-C | Reporte y cierre coexisten sin borrar comisión ni evidencia. | BATCH 04/05; no requiere POC específica |

### RF-25.02 — Someter controversia a revisión administrativa

**Estado:** Vigente. **Responsabilidad:** Someter controversia a revisión administrativa. **Reglas:** RN-INC-002, RN-CAL-003, RN-FIN-009, RN-INC-003, RN-CAL-010.
**Origen:** DEC-047, DEC-103, DEC-117, DEC-144; secciones T/PDF de las RN conservadas. **Dependencia:** BATCH 01 define contrato/validaciones sin ampliar la regla; BATCH 04/05 aporta evidencia real.

| Criterio | Escenario y resultado observable | Validación futura |
|---|---|---|
| CA-25.02-P | Caso controvertido queda para revisión humana administrativa. | BATCH 04/05; no requiere POC específica |
| CA-25.02-N | No se resuelve como probado por declaración unilateral. | BATCH 04/05; no requiere POC específica |
| CA-25.02-L | Soporte ordinario no modifica saldo; ajuste específico requiere autorización/evidencia/justificación/auditoría bajo condiciones legales/contractuales. Revisor/campos concretos en BATCH 01. | BATCH 04/05; no requiere POC específica |

**Concurrencia:** se mantienen autorización, estados e invariantes transversales; diseño y pruebas posteriores no quedan exentos por ausencia de CA-C.

## MOD-26 — Supervisión de flotillas

### RF-26.01 — Supervisar ubicación activa propia

**Estado:** Vigente. **Responsabilidad:** Supervisar ubicación activa propia. **Reglas:** RN-SUP-001, RN-GEO-001.
**Origen:** DEC-014; secciones T/PDF consignadas en cada RN. **Dependencia:** BATCH 01 define contrato/validaciones sin ampliar la regla; BATCH 04/05 aporta evidencia real.

| Criterio | Escenario y resultado observable | Validación futura |
|---|---|---|
| CA-26.01-P | Encargado consulta activos de su flotilla. | POC-04 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-26.01-N | No consulta activos de otro grupo. | POC-04 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-26.01-L | Ocultar datos cliente anterior sigue RF-13.06. | POC-04 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-26.01-C | Cambio afiliación no mantiene suscripción indebida. | POC-04 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |

### RF-26.02 — Consultar posición inactiva histórica

**Estado:** Vigente. **Responsabilidad:** Consultar posición inactiva histórica. **Reglas:** RN-SUP-001, RN-GEO-002.
**Origen:** DEC-014; secciones T/PDF consignadas en cada RN. **Dependencia:** BATCH 01 define contrato/validaciones sin ampliar la regla; BATCH 04/05 aporta evidencia real.

| Criterio | Escenario y resultado observable | Validación futura |
|---|---|---|
| CA-26.02-P | Encargado ve última posición fechada de inactivos propios. | POC-04 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-26.02-N | No se presenta como seguimiento en vivo. | POC-04 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-26.02-L | Ruta resumida 90 días/GPS detallado 30 días son referencias condicionadas a revisión legal; permiso histórico no otorga seguimiento actual del exafiliado. | POC-04 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |

**Concurrencia:** se mantienen autorización, estados e invariantes transversales; diseño y pruebas posteriores no quedan exentos por ausencia de CA-C.

### RF-26.03 — Consultar estadísticas de subordinados

**Estado:** Vigente. **Responsabilidad:** Consultar estadísticas de subordinados. **Reglas:** RN-SUP-003, RN-SUP-001, RN-IAM-010.
**Origen:** DEC-138; secciones T/PDF de las RN conservadas. **Dependencia:** BATCH 01 define contrato/validaciones sin ampliar la regla; BATCH 04/05 aporta evidencia real.

| Criterio | Escenario y resultado observable | Validación futura |
|---|---|---|
| CA-26.03-P | Se muestran ventas, horas, viajes, gráficos y estados individuales/generales de su grupo. | BATCH 04/05; no requiere POC específica |
| CA-26.03-N | No agrega datos privados de otra flotilla. | BATCH 04/05; no requiere POC específica |
| CA-26.03-L | Definición de horas/ventas se precisa en BATCH 01 sin inventar fórmula. | BATCH 04/05; no requiere POC específica |

**Concurrencia:** se mantienen autorización, estados e invariantes transversales; diseño y pruebas posteriores no quedan exentos por ausencia de CA-C.

### RF-26.04 — Retirar acceso operativo tras desafiliación

**Estado:** Vigente. **Responsabilidad:** Retirar acceso operativo tras desafiliación. **Reglas:** RN-SUP-002, RN-FLO-005, RN-TRA-007.
**Origen:** DEC-114; secciones T/PDF de las RN conservadas. **Dependencia:** BATCH 01 define contrato/validaciones sin ampliar la regla; BATCH 04/05 aporta evidencia real.

| Criterio | Escenario y resultado observable | Validación futura |
|---|---|---|
| CA-26.04-P | Al finalizar afiliación, tras resolver compromisos de desafiliación pendiente, exencargado pierde seguimiento en tiempo real, sin borrar historia. | POC-04 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-26.04-N | Historial no autoriza seguimiento actual. | POC-04 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-26.04-L | No borrar pertenencia histórica autorizada. | POC-04 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-26.04-C | Desafiliación y lectura/suscripción simultáneas no mantienen acceso en vivo. | POC-04 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |

## MOD-27 — Reportes y estadísticas

### RF-27.01 — Consultar reportes filtrados

**Estado:** Vigente. **Responsabilidad:** Consultar reportes filtrados. **Reglas:** RN-REP-001, RN-IAM-003.
**Origen:** secciones T/PDF consignadas en cada RN. **Dependencia:** BATCH 01 define contrato/validaciones sin ampliar la regla; BATCH 04/05 aporta evidencia real.

| Criterio | Escenario y resultado observable | Validación futura |
|---|---|---|
| CA-27.01-P | Usuario facultado obtiene historial, usuarios/proveedores/reviews/montos/viajes por municipio según su ámbito y período. | BATCH 04/05; no requiere POC específica |
| CA-27.01-N | Filtro no amplía permisos a flotilla ajena. | BATCH 04/05; no requiere POC específica |
| CA-27.01-L | Período sin datos no inventa viajes/ventas; desglose de perfiles pendiente. | BATCH 04/05; no requiere POC específica |

**Concurrencia:** se mantienen autorización, estados e invariantes transversales; diseño y pruebas posteriores no quedan exentos por ausencia de CA-C.

### RF-27.02 — Exportar datos autorizados

**Estado:** Vigente. **Responsabilidad:** Exportar datos autorizados. **Reglas:** RN-REP-002, RN-IAM-009.
**Origen:** DEC-137; secciones T/PDF de las RN conservadas. **Dependencia:** BATCH 01 define contrato/validaciones sin ampliar la regla; BATCH 04/05 aporta evidencia real.

| Criterio | Escenario y resultado observable | Validación futura |
|---|---|---|
| CA-27.02-P | Exportación contiene únicamente resultado autorizado de filtros. | BATCH 04/05; no requiere POC específica |
| CA-27.02-N | Petición de exportación sin permiso se rechaza en backend. | BATCH 04/05; no requiere POC específica |
| CA-27.02-L | Formato/columnas exactos BATCH 01; no asignar exportación general al encargado. | BATCH 04/05; no requiere POC específica |
| CA-27.02-C | Exportaciones simultáneas mantienen ámbitos separados. | BATCH 04/05; no requiere POC específica |

## MOD-28 — Administración y auditoría

### RF-28.01 — Modificar tarifa por administrador general autorizado

**Estado:** Vigente. **Responsabilidad:** Modificar tarifa por administrador general autorizado. **Reglas:** RN-ADM-001, RN-TAR-005.
**Origen:** DEC-035, DEC-093; secciones T/PDF consignadas en cada RN. **Dependencia:** BATCH 01 define contrato/validaciones sin ampliar la regla; BATCH 04/05 aporta evidencia real.

| Criterio | Escenario y resultado observable | Validación futura |
|---|---|---|
| CA-28.01-P | Administrador general autorizado establece base municipal del servicio. | BATCH 04/05; no requiere POC específica |
| CA-28.01-N | Encargado/conductor/cliente no cambia tarifa. | BATCH 04/05; no requiere POC específica |
| CA-28.01-L | Política comercial se congela al publicar solicitud; nueva vigencia no cambia solicitud aún vigente ni servicios existentes. Radio inicial de cancelación 500 m configurable por municipio/servicio; cambios requieren gobierno aprobado. | BATCH 04/05; no requiere POC específica |

**Concurrencia:** se mantienen autorización, estados e invariantes transversales; diseño y pruebas posteriores no quedan exentos por ausencia de CA-C.

### RF-28.02 — Modificar comisión por administrador general autorizado

**Estado:** Vigente. **Responsabilidad:** Modificar comisión por administrador general autorizado. **Reglas:** RN-ADM-002, RN-FIN-001.
**Origen:** DEC-035, DEC-010; secciones T/PDF consignadas en cada RN. **Dependencia:** BATCH 01 define contrato/validaciones sin ampliar la regla; BATCH 04/05 aporta evidencia real.

| Criterio | Escenario y resultado observable | Validación futura |
|---|---|---|
| CA-28.02-P | Administrador general autorizado establece comisión configurable. | BATCH 04/05; no requiere POC específica |
| CA-28.02-N | Actor sin facultad no altera porcentaje. | BATCH 04/05; no requiere POC específica |
| CA-28.02-L | No habilita porcentaje nuevo por ejemplo ilustrativo 7%. | BATCH 04/05; no requiere POC específica |

**Concurrencia:** se mantienen autorización, estados e invariantes transversales; diseño y pruebas posteriores no quedan exentos por ausencia de CA-C.

### RF-28.03 — Conservar trazabilidad administrativa

**Estado:** Vigente. **Responsabilidad:** Conservar trazabilidad administrativa. **Reglas:** RN-ADM-003.
**Origen:** secciones T/PDF consignadas en cada RN. **Dependencia:** BATCH 01 define contrato/validaciones sin ampliar la regla; BATCH 04/05 aporta evidencia real.

| Criterio | Escenario y resultado observable | Validación futura |
|---|---|---|
| CA-28.03-P | Acción administrativa autorizada queda trazable. | BATCH 04/05; no requiere POC específica |
| CA-28.03-N | Actor no autorizado no altera operación ajena ni borra rastro por permiso supuesto. | BATCH 04/05; no requiere POC específica |
| CA-28.03-L | DEC-079 ratifica auditoría de modificaciones de políticas; permisos/retención/contrato técnico se precisan en BATCH 01. | BATCH 04/05; no requiere POC específica |

**Concurrencia:** se mantienen autorización, estados e invariantes transversales; diseño y pruebas posteriores no quedan exentos por ausencia de CA-C.

### RF-28.04 — Resolver políticas mediante motor de configuración

**Estado:** Vigente. **Responsabilidad:** Resolver políticas mediante motor de configuración. **Reglas:** RN-POL-001.
**Origen:** DEC-074, ratificada expresamente por el Product Owner en BATCH 00.4.2. **Dependencia:** BATCH 01 define contrato/validaciones sin ampliar la regla; BATCH 04/05 aporta evidencia real.

| Criterio | Escenario y resultado observable | Validación futura |
|---|---|---|
| CA-28.04-P | Motor resuelve parámetros de negocio configurables admitidos por el sistema y permite identificar la configuración aplicada. | BATCH 04/05 tras diseño BATCH 01; no requiere POC adicional |
| CA-28.04-N | Motor no ejecuta reglas arbitrarias ni habilita operaciones fuera del alcance implementado. | BATCH 04/05 tras diseño BATCH 01; no requiere POC adicional |
| CA-28.04-L | Cambiar un parámetro fuera de límites soportados requiere cambio formal de código/diseño; esquema y límites técnicos se precisan en BATCH 01. | BATCH 04/05 tras diseño BATCH 01; no requiere POC adicional |

**Concurrencia:** se mantienen autorización, estados e invariantes transversales; diseño y pruebas posteriores no quedan exentos por ausencia de CA-C.

### RF-28.05 — Resolver configuración por ámbito

**Estado:** Vigente. **Responsabilidad:** Resolver configuración por ámbito. **Reglas:** RN-POL-002.
**Origen:** DEC-075, ratificada expresamente por el Product Owner en BATCH 00.4.2. **Dependencia:** BATCH 01 define contrato/validaciones sin ampliar la regla; BATCH 04/05 aporta evidencia real.

| Criterio | Escenario y resultado observable | Validación futura |
|---|---|---|
| CA-28.05-P | Para un parámetro con valores definidos en los tres ámbitos, prevalece municipio+tipo de servicio sobre municipio y este sobre global. | BATCH 04/05 tras diseño BATCH 01; no requiere POC adicional |
| CA-28.05-N | Valor específico de un municipio o servicio no afecta solicitudes de otro ámbito. | BATCH 04/05 tras diseño BATCH 01; no requiere POC adicional |
| CA-28.05-L | Cuando no existe valor específico se evalúa el siguiente ámbito definido; caso sin configuración aplicable y validaciones de compatibilidad se precisan en BATCH 01. | BATCH 04/05 tras diseño BATCH 01; no requiere POC adicional |

**Concurrencia:** se mantienen autorización, estados e invariantes transversales; diseño y pruebas posteriores no quedan exentos por ausencia de CA-C.

### RF-28.06 — Versionar políticas y tarifas

**Estado:** Vigente. **Responsabilidad:** Versionar políticas y tarifas. **Reglas:** RN-POL-003.
**Origen:** DEC-076, ratificada expresamente por el Product Owner en BATCH 00.4.2. **Dependencia:** BATCH 01 define contrato/validaciones sin ampliar la regla; BATCH 04/05 aporta evidencia real.

| Criterio | Escenario y resultado observable | Validación futura |
|---|---|---|
| CA-28.06-P | Modificación aprobada crea versión identificable y mantiene accesible la referencia histórica de la versión anterior. | BATCH 04/05 tras diseño BATCH 01; no requiere POC adicional |
| CA-28.06-N | Editar condiciones vigentes no sobrescribe la versión histórica usada por un servicio adjudicado. | BATCH 04/05 tras diseño BATCH 01; no requiere POC adicional |
| CA-28.06-L | Cambios simultáneos deben conservar versiones inequívocas sin perder la historia; numeración, control de conflicto y contrato se precisan en BATCH 01. | BATCH 04/05 tras diseño BATCH 01; no requiere POC adicional |

**Concurrencia:** se mantienen autorización, estados e invariantes transversales; diseño y pruebas posteriores no quedan exentos por ausencia de CA-C.

### RF-28.07 — Vincular servicio con condiciones comerciales históricas

**Estado:** Vigente. **Responsabilidad:** Vincular servicio con condiciones comerciales históricas. **Reglas:** RN-POL-004, RN-POL-009.
**Origen:** DEC-077, DEC-097; secciones T/PDF de las RN conservadas. **Dependencia:** Política RC4 aprobada con condiciones indicadas en cada RN; diseño y pruebas posteriores, sin cerrar validación legal/contractual.

| Criterio | Escenario y resultado observable | Validación futura |
|---|---|---|
| CA-28.07-P | Desde publicación se recuperan versión y condiciones aplicadas a solicitud/servicio para reproducir comisión; no tomar configuración actual al consultar historia. | BATCH 04/05 tras diseño BATCH 01; no requiere POC adicional |
| CA-28.07-N | No se reemplaza la referencia comercial histórica por la configuración actual al consultar el servicio. | BATCH 04/05 tras diseño BATCH 01; no requiere POC adicional |
| CA-28.07-L | Negociación de solicitud vigente conserva versión desde publicación; seguridad/suspensiones inmediatas quedan separadas de congelación comercial. | BATCH 04/05 tras diseño BATCH 01; no requiere POC adicional |

**Concurrencia:** se mantienen autorización, estados e invariantes transversales; diseño y pruebas posteriores no quedan exentos por ausencia de CA-C.

### RF-28.08 — Controlar activación progresiva mediante Feature Flags

**Estado:** Vigente. **Responsabilidad:** Controlar activación progresiva mediante Feature Flags. **Reglas:** RN-POL-005, RN-IAM-004.
**Origen:** DEC-078, DEC-098; secciones T/PDF de las RN conservadas. **Dependencia:** BATCH 01 define contrato/validaciones sin ampliar la regla; BATCH 04/05 aporta evidencia real.

| Criterio | Escenario y resultado observable | Validación futura |
|---|---|---|
| CA-28.08-P | Una capacidad ya implementada puede habilitarse progresivamente según flag configurado en su ámbito autorizado. | BATCH 04/05 tras diseño BATCH 01; no requiere POC adicional |
| CA-28.08-N | Un flag no crea código inexistente, no amplía permisos y no habilita funcionalidades excluidas del MVP. | BATCH 04/05 tras diseño BATCH 01; no requiere POC adicional |
| CA-28.08-L | Flag no cambia historia ni máximo actual+siguiente; restricciones de seguridad/suspensiones pueden aplicarse inmediatamente, sin impedir resolución segura de compromisos. | BATCH 04/05 tras diseño BATCH 01; no requiere POC adicional |

**Concurrencia:** se mantienen autorización, estados e invariantes transversales; diseño y pruebas posteriores no quedan exentos por ausencia de CA-C.

### RF-28.09 — Auditar modificaciones de políticas

**Estado:** Vigente. **Responsabilidad:** Auditar modificaciones de políticas. **Reglas:** RN-POL-006, RN-IAM-011.
**Origen:** DEC-079, DEC-139; secciones T/PDF de las RN conservadas. **Dependencia:** BATCH 01 define contrato/validaciones sin ampliar la regla; BATCH 04/05 aporta evidencia real.

| Criterio | Escenario y resultado observable | Validación futura |
|---|---|---|
| CA-28.09-P | Cada modificación de política conserva autor, fecha, motivo, valores anteriores/nuevos y vigencia, vinculados a versión y ámbito afectados. | BATCH 04/05 tras diseño BATCH 01; no requiere POC adicional |
| CA-28.09-N | Un cambio no se considera trazable si no permite identificar quién lo realizó y qué valores modificó; no se concede a cualquier rol acceso a la auditoría. | BATCH 04/05 tras diseño BATCH 01; no requiere POC adicional |
| CA-28.09-L | Rastro distingue cambios sin borrar anterior; retención de datos y contable/fiscal requiere revisión legal y permisos BATCH 01, no acceso administrativo universal. | BATCH 04/05 tras diseño BATCH 01; no requiere POC adicional |

**Concurrencia:** se mantienen autorización, estados e invariantes transversales; diseño y pruebas posteriores no quedan exentos por ausencia de CA-C.

### RF-28.10 — Aplicar procedimiento formal de gestión de cambios

**Estado:** Vigente. **Responsabilidad:** Aplicar procedimiento formal de gestión de cambios. **Reglas:** RN-POL-007.
**Origen:** DEC-080, ratificada expresamente por el Product Owner en BATCH 00.4.2. **Dependencia:** BATCH 01 define contrato/validaciones sin ampliar la regla; BATCH 04/05 aporta evidencia real.

| Criterio | Escenario y resultado observable | Validación futura |
|---|---|---|
| CA-28.10-P | Cambio registra solicitud, impacto, aprobación, plan de aplicación/reversión, validaciones y actualización documental según el procedimiento de 15-GESTION-CAMBIOS.md. | BATCH 04/05 tras diseño BATCH 01; no requiere POC adicional |
| CA-28.10-N | Propuesta no aprobada o edición documental no reemplaza por sí misma una regla de negocio vigente. | BATCH 04/05 tras diseño BATCH 01; no requiere POC adicional |
| CA-28.10-L | Un cambio estructural requiere rama/revisión/pruebas/despliegue en su etapa autorizada; RC3 solo documenta y no ejecuta implementación. | BATCH 04/05 tras diseño BATCH 01; no requiere POC adicional |

**Concurrencia:** se mantienen autorización, estados e invariantes transversales; diseño y pruebas posteriores no quedan exentos por ausencia de CA-C.

### RF-28.11 — Programar entrada en vigor de políticas

**Estado:** Vigente. **Responsabilidad:** Programar entrada en vigor de políticas. **Reglas:** RN-POL-008.
**Origen:** DEC-081, ratificada expresamente por el Product Owner en BATCH 00.4.2. **Dependencia:** BATCH 01 define contrato/validaciones sin ampliar la regla; BATCH 04/05 aporta evidencia real.

| Criterio | Escenario y resultado observable | Validación futura |
|---|---|---|
| CA-28.11-P | Versión aprobada programa vigencia; antes no reemplaza vigente, desde ella nuevas solicitudes usan versión aplicable al publicarse; solicitudes vigentes previas conservan la suya. | BATCH 04/05 tras diseño BATCH 01; no requiere POC adicional |
| CA-28.11-N | Programar una versión no altera condiciones históricas de servicios ya adjudicados ni habilita versión no aprobada. | BATCH 04/05 tras diseño BATCH 01; no requiere POC adicional |
| CA-28.11-L | Zona/precisión/orden simultáneo técnico en BATCH 01; congelación comercial resuelta en publicación, límite de llegada se fija en adjudicación y no aumenta con ETA dinámico. | BATCH 04/05 tras diseño BATCH 01; no requiere POC adicional |

**Concurrencia:** se mantienen autorización, estados e invariantes transversales; diseño y pruebas posteriores no quedan exentos por ausencia de CA-C.

### RF-28.12 — Congelar comercio en publicación y separar seguridad inmediata

**Estado:** Vigente. **Responsabilidad:** Congelar comercio en publicación y separar seguridad inmediata. **Reglas:** RN-POL-009, RN-IAM-004.
**Origen:** DEC-097, DEC-098; secciones T/PDF de las RN conservadas. **Dependencia:** Diseño BATCH 01; no autoriza implementación. Condiciones legales/contractuales explícitas prevalecen.

| Criterio | Escenario y resultado observable | Validación futura |
|---|---|---|
| CA-28.12-P | Publicar solicitud vigente fija versión comercial durante negociación/adjudicación/ejecución; seguridad y suspensiones pueden aplicar inmediatamente. | POC-06, POC-07 aporte técnico parcial; BATCH 04/05 tras diseño BATCH 01 y validaciones condicionantes; no POC adicional |
| CA-28.12-N | Nueva tarifa/recargo/comisión no reemplaza versión de solicitud vigente; congelación no anula suspensión o interrupción segura. | POC-06, POC-07 aporte técnico parcial; BATCH 04/05 tras diseño BATCH 01 y validaciones condicionantes; no POC adicional |
| CA-28.12-L | Duración de vigencia de solicitud no se inventa; expiración/publicación/cambio de versión requiere contrato técnico de servidor en BATCH 01. | POC-06, POC-07 aporte técnico parcial; BATCH 04/05 tras diseño BATCH 01 y validaciones condicionantes; no POC adicional |
| CA-28.12-C | Publicación/cambio de política eligen una versión inequívoca, sin mezcla; restricciones de seguridad no se congelan como precio. | POC-06, POC-07 aporte técnico parcial; BATCH 04/05 tras diseño BATCH 01 y validaciones condicionantes; no POC adicional |

### RF-28.13 — Gestionar retención de datos condicionada a revisión legal

**Estado:** Condicionado a revisión legal de retención. **Responsabilidad:** Gestionar retención de datos condicionada a revisión legal. **Reglas:** RN-IAM-011.
**Origen:** DEC-139; secciones T/PDF de las RN conservadas. **Dependencia:** Diseño BATCH 01; no autoriza implementación. Condiciones legales/contractuales explícitas prevalecen.

| Criterio | Escenario y resultado observable | Validación futura |
|---|---|---|
| CA-28.13-P | Registrar como referencias iniciales condicionadas GPS detallado 30 días, rutas resumidas 90 días, chats 90 días y evidencia incidentes un año o hasta resolver caso. | BATCH 04/05 tras diseño BATCH 01 y validaciones condicionantes; no POC adicional |
| CA-28.13-N | No presentar referencias como plazos legales certificados ni borrar evidencia/contabilidad por un cronómetro sin política validada. | BATCH 04/05 tras diseño BATCH 01 y validaciones condicionantes; no POC adicional |
| CA-28.13-L | Retención contable/fiscal, eliminación, conflicto caso abierto/plazo y facultades se concretan con revisión legal; mínimo privilegio permanente. | BATCH 04/05 tras diseño BATCH 01 y validaciones condicionantes; no POC adicional |
| CA-28.13-C | Retención/revisión/incidente concurrentes conservan trazabilidad y acceso autorizado; no implementar eliminación irreversible antes de contrato validado. | BATCH 04/05 tras diseño BATCH 01 y validaciones condicionantes; no POC adicional |

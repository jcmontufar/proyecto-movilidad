# Requerimientos funcionales individuales

**Proyecto:** proyecto-movilidad · **BATCH:** 00.4.2 · **Versión:** v1.0-RC3 candidata para auditoría técnica de Codex.
**Fecha de línea base:** 27/11/2026, Guatemala. Fuentes: paquete BATCH 00.4 v1.0 candidata y TRANSFERENCIA-BATCH-00.md. Esta revisión registra la ratificación expresa del PO únicamente de DEC-074–081; no añade decisiones ni implementa código. POC pendientes.

## Convenciones y estado

RF-MM.OO identifica operación/responsabilidad dentro de MOD-MM; no crea módulos. RF-MM sin sufijo queda como alias histórico de agrupación, ya no requisito verificable. CA-MM.OO-P/N/L/C identifica positivo, negativo, límite y concurrencia/reintento, respectivamente. Cada criterio tiene resultado observable; sus precondiciones son el actor, datos y estado indicados en el requisito. No se añaden reglas de reintento fuera de las invariantes acordadas. DEC-074–081 y sus nueve RF dependientes pasan a vigentes por ratificación expresa en BATCH 00.4.2; los IDs existentes se conservan.

“Vigente” identifica contenido de fuentes, no aprobación final de RC2 ni autorización de implementación. Propuesta se documenta condicionalmente; no satisface una política aprobada. Si un dato de aceptación depende de PEN o BATCH 01, se declara y no se inventa. La ausencia de C significa que no hay invariante concurrente adicional definida para esa operación; no garantiza que la futura implementación esté exenta de pruebas.

T = TRANSFERENCIA-BATCH-00.md. RN aporta origen DEC o T/PDF cuando no existe decisión numerada; no se fabrica DEC para campos del prototipo. Véanse [reglas y equivalencias](05-REGLAS-NEGOCIO.md) y [permisos](03-ACTORES.md). Las POC solo validan la porción técnica de su alcance, no todos los CA del RF relacionado; el resto se verifica en BATCH 04/05, después de diseño/ratificación cuando proceda.

## Índice y migración de los 28 RF generales

| Módulo conservado | RF general anterior (alias) | RF individuales RC2 |
|---|---|---|
| MOD-01 — Autenticación e identidad | RF-01 | RF-01.01, RF-01.02 |
| MOD-02 — Roles y permisos | RF-02 | RF-02.01, RF-02.02 |
| MOD-03 — Gestión de clientes | RF-03 | RF-03.01, RF-03.02, RF-03.03 |
| MOD-04 — Gestión de conductores | RF-04 | RF-04.01, RF-04.02, RF-04.03 |
| MOD-05 — Gestión de vehículos | RF-05 | RF-05.01, RF-05.02, RF-05.03 |
| MOD-06 — Asignaciones y jornadas | RF-06 | RF-06.01, RF-06.02, RF-06.03 |
| MOD-07 — Municipios y cobertura | RF-07 | RF-07.01, RF-07.02 |
| MOD-08 — Flotillas y afiliaciones | RF-08 | RF-08.01, RF-08.02, RF-08.03, RF-08.04 |
| MOD-09 — Tarifas y precios mínimos | RF-09 | RF-09.01, RF-09.02, RF-09.03, RF-09.04, RF-09.05 |
| MOD-10 — Solicitudes de servicios | RF-10 | RF-10.01, RF-10.02 |
| MOD-11 — Negociación bidireccional | RF-11 | RF-11.01, RF-11.02, RF-11.03, RF-11.04, RF-11.05 |
| MOD-12 — Asignación de servicios | RF-12 | RF-12.01, RF-12.02, RF-12.03 |
| MOD-13 — Reservas consecutivas | RF-13 | RF-13.01, RF-13.02, RF-13.03, RF-13.04, RF-13.05, RF-13.06 |
| MOD-14 — Viajes de pasajeros | RF-14 | RF-14.01, RF-14.02, RF-14.03 |
| MOD-15 — Encomiendas y devoluciones | RF-15 | RF-15.01, RF-15.02, RF-15.03, RF-15.04, RF-15.05, RF-15.06, RF-15.07, RF-15.08 |
| MOD-16 — Geolocalización y seguimiento | RF-16 | RF-16.01, RF-16.02, RF-16.03, RF-16.04 |
| MOD-17 — Comunicación y chat | RF-17 | RF-17.01, RF-17.02, RF-17.03 |
| MOD-18 — Notificaciones | RF-18 | RF-18.01, RF-18.02 |
| MOD-19 — Cuentas de saldo | RF-19 | RF-19.01, RF-19.02, RF-19.03, RF-19.04, RF-19.05 |
| MOD-20 — Recargas y pasarela de pagos | RF-20 | RF-20.01, RF-20.02, RF-20.03, RF-20.04, RF-20.05 |
| MOD-21 — Transferencias y devolución de fondos | RF-21 | RF-21.01, RF-21.02, RF-21.03 |
| MOD-22 — Comisiones y reservas financieras | RF-22 | RF-22.01, RF-22.02, RF-22.03, RF-22.04, RF-22.05, RF-22.06 |
| MOD-23 — Cancelaciones y penalizaciones | RF-23 | RF-23.01, RF-23.02, RF-23.03, RF-23.04, RF-23.05, RF-23.06, RF-23.07, RF-23.08 |
| MOD-24 — Calificaciones y comportamiento | RF-24 | RF-24.01, RF-24.02 |
| MOD-25 — Incidentes y soporte | RF-25 | RF-25.01, RF-25.02 |
| MOD-26 — Supervisión de flotillas | RF-26 | RF-26.01, RF-26.02, RF-26.03, RF-26.04 |
| MOD-27 — Reportes y estadísticas | RF-27 | RF-27.01, RF-27.02 |
| MOD-28 — Administración y auditoría | RF-28 | RF-28.01, RF-28.02, RF-28.03, RF-28.04, RF-28.05, RF-28.06, RF-28.07, RF-28.08, RF-28.09, RF-28.10, RF-28.11 |

## MOD-01 — Autenticación e identidad

### RF-01.01 — Mantener sesión persistente

**Estado:** Vigente. **Responsabilidad:** Mantener sesión persistente. **Reglas:** RN-IAM-001.
**Origen:** secciones T/PDF consignadas en cada RN. **Dependencia:** BATCH 01 define contrato/validaciones sin ampliar la regla.

| Criterio | Escenario y resultado observable | Validación futura |
|---|---|---|
| CA-01.01-P | Tras reabrir con sesión aún válida, usuario accede a su ámbito sin nuevo registro. | POC-01 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-01.01-N | Sesión inválida no se restaura como válida. | POC-01 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-01.01-L | Caducidad exacta depende del contrato Auth de BATCH 01. | POC-01 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |

**Concurrencia:** no se añade escenario específico distinto a autorización e invariantes transversales; diseño y pruebas de implementación posteriores.
### RF-01.02 — Validar sesión de cada operación protegida

**Estado:** Vigente. **Responsabilidad:** Validar sesión de cada operación protegida. **Reglas:** RN-IAM-002.
**Origen:** secciones T/PDF consignadas en cada RN. **Dependencia:** BATCH 01 define contrato/validaciones sin ampliar la regla.

| Criterio | Escenario y resultado observable | Validación futura |
|---|---|---|
| CA-01.02-P | Petición autenticada válida continúa a autorización. | POC-04 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-01.02-N | Sin sesión válida, no devuelve datos ni ejecuta efecto. | POC-04 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-01.02-L | Sesión caducada se trata como inválida. | POC-04 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-01.02-C | Peticiones paralelas con token inválido son rechazadas. | POC-04 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |


## MOD-02 — Roles y permisos

### RF-02.01 — Autorizar operación por rol

**Estado:** Vigente. **Responsabilidad:** Autorizar operación por rol. **Reglas:** RN-IAM-003.
**Origen:** secciones T/PDF consignadas en cada RN. **Dependencia:** BATCH 01 define contrato/validaciones sin ampliar la regla.

| Criterio | Escenario y resultado observable | Validación futura |
|---|---|---|
| CA-02.01-P | Rol con facultad acordada ejecuta la operación dentro de su ámbito. | POC-04 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-02.01-N | Rol sin facultad no ejecuta la operación. | POC-04 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-02.01-L | Permiso pendiente no se presume concedido; detalle BATCH 01. | POC-04 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |

**Concurrencia:** no se añade escenario específico distinto a autorización e invariantes transversales; diseño y pruebas de implementación posteriores.
### RF-02.02 — Aislar datos por flotilla y servicio

**Estado:** Vigente. **Responsabilidad:** Aislar datos por flotilla y servicio. **Reglas:** RN-IAM-003, RN-SUP-001.
**Origen:** secciones T/PDF consignadas en cada RN. **Dependencia:** BATCH 01 define contrato/validaciones sin ampliar la regla.

| Criterio | Escenario y resultado observable | Validación futura |
|---|---|---|
| CA-02.02-P | Encargado accede a datos de su grupo; participante a su servicio. | POC-04 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-02.02-N | Cambiar ID a flotilla/servicio ajeno no permite lectura ni efecto. | POC-04 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-02.02-L | Desafiliación aplica retiro de seguimiento según RF-26.04. | POC-04 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-02.02-C | Solicitudes concurrentes no mezclan datos de dos flotillas. | POC-04 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |


## MOD-03 — Gestión de clientes

### RF-03.01 — Registrar perfil de cliente

**Estado:** Vigente. **Responsabilidad:** Registrar perfil de cliente. **Reglas:** RN-CLI-001.
**Origen:** secciones T/PDF consignadas en cada RN. **Dependencia:** BATCH 01 define contrato/validaciones sin ampliar la regla.

| Criterio | Escenario y resultado observable | Validación futura |
|---|---|---|
| CA-03.01-P | Registro conserva nombres, apellidos, teléfono y correo declarados. | BATCH 04/05; no requiere POC específica |
| CA-03.01-N | Datos requeridos según diseño faltantes no producen perfil válido. | BATCH 04/05; no requiere POC específica |
| CA-03.01-L | Obligatoriedad y validación exacta se detallan en BATCH 01; no se inventa identidad extra. | BATCH 04/05; no requiere POC específica |

**Concurrencia:** no se añade escenario específico distinto a autorización e invariantes transversales; diseño y pruebas de implementación posteriores.
### RF-03.02 — Actualizar perfil propio

**Estado:** Vigente. **Responsabilidad:** Actualizar perfil propio. **Reglas:** RN-CLI-001, RN-IAM-003.
**Origen:** secciones T/PDF consignadas en cada RN. **Dependencia:** BATCH 01 define contrato/validaciones sin ampliar la regla.

| Criterio | Escenario y resultado observable | Validación futura |
|---|---|---|
| CA-03.02-P | Cliente modifica sus datos y posterior lectura refleja el cambio. | BATCH 04/05; no requiere POC específica |
| CA-03.02-N | Cliente no actualiza perfil de otro usuario. | BATCH 04/05; no requiere POC específica |
| CA-03.02-L | No concede edición de restricciones de cuenta. | BATCH 04/05; no requiere POC específica |

**Concurrencia:** no se añade escenario específico distinto a autorización e invariantes transversales; diseño y pruebas de implementación posteriores.
### RF-03.03 — Aplicar restricciones al solicitar

**Estado:** Vigente. **Responsabilidad:** Aplicar restricciones al solicitar. **Reglas:** RN-CLI-002.
**Origen:** DEC-029; secciones T/PDF consignadas en cada RN. **Dependencia:** BATCH 01 define contrato/validaciones sin ampliar la regla.

| Criterio | Escenario y resultado observable | Validación futura |
|---|---|---|
| CA-03.03-P | Cuenta sin restricción aplicable puede solicitar si cumple las demás reglas. | BATCH 04/05; no requiere POC específica |
| CA-03.03-N | Restricción vigente aplicable impide la solicitud desde backend. | BATCH 04/05; no requiere POC específica |
| CA-03.03-L | Escala y causales definitivas pendientes de PEN-12. | BATCH 04/05; no requiere POC específica |
| CA-03.03-C | Actualización de perfil no elimina restricción administrativa. | BATCH 04/05; no requiere POC específica |


## MOD-04 — Gestión de conductores

### RF-04.01 — Registrar datos de conductor

**Estado:** Vigente. **Responsabilidad:** Registrar datos de conductor. **Reglas:** RN-CON-001.
**Origen:** secciones T/PDF consignadas en cada RN. **Dependencia:** BATCH 01 define contrato/validaciones sin ampliar la regla.

| Criterio | Escenario y resultado observable | Validación futura |
|---|---|---|
| CA-04.01-P | Se conservan nombre, apellido, nacimiento, DPI, teléfono, licencia y correo del conductor. | BATCH 04/05; no requiere POC específica |
| CA-04.01-N | Acceso de tercero no autorizado a documentos es rechazado. | BATCH 04/05; no requiere POC específica |
| CA-04.01-L | Validación y permisos de edición documental pendientes BATCH 01. | BATCH 04/05; no requiere POC específica |

**Concurrencia:** no se añade escenario específico distinto a autorización e invariantes transversales; diseño y pruebas de implementación posteriores.
### RF-04.02 — Controlar habilitación de conductor

**Estado:** Vigente. **Responsabilidad:** Controlar habilitación de conductor. **Reglas:** RN-CON-002.
**Origen:** secciones T/PDF consignadas en cada RN. **Dependencia:** BATCH 01 define contrato/validaciones sin ampliar la regla.

| Criterio | Escenario y resultado observable | Validación futura |
|---|---|---|
| CA-04.02-P | Conductor aprobado cumple prerrequisito para operar. | BATCH 04/05; no requiere POC específica |
| CA-04.02-N | Conductor no aprobado no se activa para operar. | BATCH 04/05; no requiere POC específica |
| CA-04.02-L | Flujo y facultad administrativa detallada de aprobación se precisan en BATCH 01. | BATCH 04/05; no requiere POC específica |
| CA-04.02-C | Operaciones simultáneas no permiten saltar condición de aprobación. | BATCH 04/05; no requiere POC específica |

### RF-04.03 — Restringir consulta de documentación

**Estado:** Vigente. **Responsabilidad:** Restringir consulta de documentación. **Reglas:** RN-CON-001, RN-IAM-003.
**Origen:** secciones T/PDF consignadas en cada RN. **Dependencia:** BATCH 01 define contrato/validaciones sin ampliar la regla.

| Criterio | Escenario y resultado observable | Validación futura |
|---|---|---|
| CA-04.03-P | Actor con facultad definida consulta únicamente documentos de su ámbito. | POC-04 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-04.03-N | Cliente o conductor ajeno no obtiene DPI/licencia privados. | POC-04 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-04.03-L | Consulta administrativa exhaustiva no se presume; PER-P02 en actores. | POC-04 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |

**Concurrencia:** no se añade escenario específico distinto a autorización e invariantes transversales; diseño y pruebas de implementación posteriores.

## MOD-05 — Gestión de vehículos

### RF-05.01 — Registrar vehículo por actor facultado

**Estado:** Vigente. **Responsabilidad:** Registrar vehículo por actor facultado. **Reglas:** RN-VEH-001.
**Origen:** DEC-017; secciones T/PDF consignadas en cada RN. **Dependencia:** BATCH 01 define contrato/validaciones sin ampliar la regla.

| Criterio | Escenario y resultado observable | Validación futura |
|---|---|---|
| CA-05.01-P | Independiente o encargado registra tarjeta, placa, calcomanía y fotografía. | BATCH 04/05; no requiere POC específica |
| CA-05.01-N | Actor sin facultad de registro no crea un vehículo operativo. | BATCH 04/05; no requiere POC específica |
| CA-05.01-L | Registro no equivale a aprobación administrativa. | BATCH 04/05; no requiere POC específica |

**Concurrencia:** no se añade escenario específico distinto a autorización e invariantes transversales; diseño y pruebas de implementación posteriores.
### RF-05.02 — Exigir aprobación del vehículo

**Estado:** Vigente. **Responsabilidad:** Exigir aprobación del vehículo. **Reglas:** RN-VEH-002.
**Origen:** DEC-017; secciones T/PDF consignadas en cada RN. **Dependencia:** BATCH 01 define contrato/validaciones sin ampliar la regla.

| Criterio | Escenario y resultado observable | Validación futura |
|---|---|---|
| CA-05.02-P | Vehículo aprobado cumple condición documental de operación. | BATCH 04/05; no requiere POC específica |
| CA-05.02-N | Vehículo pendiente/no aprobado no se usa operativamente. | BATCH 04/05; no requiere POC específica |
| CA-05.02-L | No se añade control de vencimiento automático no ratificado. | BATCH 04/05; no requiere POC específica |

**Concurrencia:** no se añade escenario específico distinto a autorización e invariantes transversales; diseño y pruebas de implementación posteriores.
### RF-05.03 — Verificar capacidad del vehículo

**Estado:** Vigente. **Responsabilidad:** Verificar capacidad del vehículo. **Reglas:** RN-VEH-003.
**Origen:** secciones T/PDF consignadas en cada RN. **Dependencia:** BATCH 01 define contrato/validaciones sin ampliar la regla.

| Criterio | Escenario y resultado observable | Validación futura |
|---|---|---|
| CA-05.03-P | Cantidad declarada igual o menor a capacidad autorizada resulta elegible. | POC-02 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-05.03-N | Cantidad superior a capacidad no resulta elegible. | POC-02 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-05.03-L | Igualdad con capacidad permitida; capacidades reales requieren validación. | POC-02 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |

**Concurrencia:** no se añade escenario específico distinto a autorización e invariantes transversales; diseño y pruebas de implementación posteriores.

## MOD-06 — Asignaciones y jornadas

### RF-06.01 — Asignar vehículo a jornada de conductor

**Estado:** Vigente. **Responsabilidad:** Asignar vehículo a jornada de conductor. **Reglas:** RN-JOR-001, RN-JOR-002, RN-JOR-003.
**Origen:** DEC-004, DEC-005; secciones T/PDF consignadas en cada RN. **Dependencia:** BATCH 01 define contrato/validaciones sin ampliar la regla.

| Criterio | Escenario y resultado observable | Validación futura |
|---|---|---|
| CA-06.01-P | Asignación válida identifica un conductor y un vehículo en jornada. | POC-06 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-06.01-N | Asignación solapada del mismo conductor o vehículo se rechaza. | POC-06 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-06.01-L | Turnos distintos permiten reutilización. | POC-06 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-06.01-C | Dos altas simultáneas nunca producen doble asignación operativa. | POC-06 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |

### RF-06.02 — Registrar contexto de servicio

**Estado:** Vigente. **Responsabilidad:** Registrar contexto de servicio. **Reglas:** RN-JOR-004.
**Origen:** secciones T/PDF consignadas en cada RN. **Dependencia:** BATCH 01 define contrato/validaciones sin ampliar la regla.

| Criterio | Escenario y resultado observable | Validación futura |
|---|---|---|
| CA-06.02-P | Servicio conserva conductor, vehículo, jornada y flotilla de su ejecución. | BATCH 04/05; no requiere POC específica |
| CA-06.02-N | Lectura histórica no sustituye contexto por afiliación actual. | BATCH 04/05; no requiere POC específica |
| CA-06.02-L | No impone prohibición nueva de cambio durante servicio; esa propuesta sigue pendiente. | BATCH 04/05; no requiere POC específica |

**Concurrencia:** no se añade escenario específico distinto a autorización e invariantes transversales; diseño y pruebas de implementación posteriores.
### RF-06.03 — Desconectar jornada y detener GPS

**Estado:** Vigente. **Responsabilidad:** Desconectar jornada y detener GPS. **Reglas:** RN-GEO-003.
**Origen:** secciones T/PDF consignadas en cada RN. **Dependencia:** BATCH 01 define contrato/validaciones sin ampliar la regla.

| Criterio | Escenario y resultado observable | Validación futura |
|---|---|---|
| CA-06.03-P | Al desconectar se detiene transmisión de ubicación de la jornada. | POC-01 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-06.03-N | Desconexión no sigue publicando muestras como conductor activo. | POC-01 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-06.03-L | No se exige al SO reactivar app tras cierre forzado. | POC-01 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-06.03-C | Muestras en vuelo no deben reabrir jornada ni presentarse como activas; mecanismo BATCH 01. | POC-01 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |


## MOD-07 — Municipios y cobertura

### RF-07.01 — Gestionar identificación territorial

**Estado:** Vigente. **Responsabilidad:** Gestionar identificación territorial. **Reglas:** RN-TER-002.
**Origen:** secciones T/PDF consignadas en cada RN. **Dependencia:** BATCH 01 define contrato/validaciones sin ampliar la regla.

| Criterio | Escenario y resultado observable | Validación futura |
|---|---|---|
| CA-07.01-P | Registro municipal conserva nombre, departamento, país y localización. | BATCH 04/05; no requiere POC específica |
| CA-07.01-N | Datos territoriales ajenos no se exponen por falta de permiso. | BATCH 04/05; no requiere POC específica |
| CA-07.01-L | Quién crea/edita polígonos es permiso pendiente BATCH 01; no se atribuye a encargado. | BATCH 04/05; no requiere POC específica |

**Concurrencia:** no se añade escenario específico distinto a autorización e invariantes transversales; diseño y pruebas de implementación posteriores.
### RF-07.02 — Validar cobertura de origen y destino

**Estado:** Vigente. **Responsabilidad:** Validar cobertura de origen y destino. **Reglas:** RN-TER-001.
**Origen:** DEC-012, DEC-066; secciones T/PDF consignadas en cada RN. **Dependencia:** BATCH 01 define contrato/validaciones sin ampliar la regla.

| Criterio | Escenario y resultado observable | Validación futura |
|---|---|---|
| CA-07.02-P | Origen y destino dentro de municipio autorizado pasan control territorial. | POC-02, POC-07 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-07.02-N | Origen o destino fuera del territorio autorizado se rechaza. | POC-02, POC-07 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-07.02-L | Frontera y GPS impreciso requieren POC-02; ruta intermedia externa PEN-15. | POC-02, POC-07 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |

**Concurrencia:** no se añade escenario específico distinto a autorización e invariantes transversales; diseño y pruebas de implementación posteriores.

## MOD-08 — Flotillas y afiliaciones

### RF-08.01 — Clasificar conductor independiente o afiliado

**Estado:** Vigente. **Responsabilidad:** Clasificar conductor independiente o afiliado. **Reglas:** RN-FLO-001.
**Origen:** DEC-002; secciones T/PDF consignadas en cada RN. **Dependencia:** BATCH 01 define contrato/validaciones sin ampliar la regla.

| Criterio | Escenario y resultado observable | Validación futura |
|---|---|---|
| CA-08.01-P | Conductor se identifica con su condición de independiente o afiliado actual. | BATCH 04/05; no requiere POC específica |
| CA-08.01-N | Condición afiliado no se otorga sin aceptación. | BATCH 04/05; no requiere POC específica |
| CA-08.01-L | Sin afiliación activa mantiene condición independiente, sin inventar membresías múltiples. | BATCH 04/05; no requiere POC específica |

**Concurrencia:** no se añade escenario específico distinto a autorización e invariantes transversales; diseño y pruebas de implementación posteriores.
### RF-08.02 — Emitir invitación de flotilla

**Estado:** Vigente. **Responsabilidad:** Emitir invitación de flotilla. **Reglas:** RN-FLO-002, RN-IAM-003.
**Origen:** DEC-015; secciones T/PDF consignadas en cada RN. **Dependencia:** BATCH 01 define contrato/validaciones sin ampliar la regla.

| Criterio | Escenario y resultado observable | Validación futura |
|---|---|---|
| CA-08.02-P | Encargado invita conductor a su propio grupo. | BATCH 04/05; no requiere POC específica |
| CA-08.02-N | Actor sin facultad no invita en nombre de otra flotilla. | BATCH 04/05; no requiere POC específica |
| CA-08.02-L | Invitación por sí sola no concede supervisión. | BATCH 04/05; no requiere POC específica |

**Concurrencia:** no se añade escenario específico distinto a autorización e invariantes transversales; diseño y pruebas de implementación posteriores.
### RF-08.03 — Aceptar afiliación exclusiva

**Estado:** Vigente. **Responsabilidad:** Aceptar afiliación exclusiva. **Reglas:** RN-FLO-003, RN-FLO-004.
**Origen:** DEC-015, DEC-016; secciones T/PDF consignadas en cada RN. **Dependencia:** BATCH 01 define contrato/validaciones sin ampliar la regla.

| Criterio | Escenario y resultado observable | Validación futura |
|---|---|---|
| CA-08.03-P | Aceptación del conductor confirma afiliación si no tiene otra activa. | POC-06 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-08.03-N | Sin aceptación o con afiliación activa incompatible no se crea segunda. | POC-06 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-08.03-L | Conductor con cero afiliaciones puede aceptar una. | POC-06 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-08.03-C | Dos aceptaciones paralelas no generan dos flotillas activas. | POC-06 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |

### RF-08.04 — Conservar historial de pertenencia

**Estado:** Vigente. **Responsabilidad:** Conservar historial de pertenencia. **Reglas:** RN-FLO-005.
**Origen:** secciones T/PDF consignadas en cada RN. **Dependencia:** BATCH 01 define contrato/validaciones sin ampliar la regla.

| Criterio | Escenario y resultado observable | Validación futura |
|---|---|---|
| CA-08.04-P | Desafiliación conserva la pertenencia histórica. | BATCH 04/05; no requiere POC específica |
| CA-08.04-N | Una nueva afiliación no borra el contexto previo. | BATCH 04/05; no requiere POC específica |
| CA-08.04-L | Historial no autoriza GPS actual del exafiliado; RF-26.04. | BATCH 04/05; no requiere POC específica |

**Concurrencia:** no se añade escenario específico distinto a autorización e invariantes transversales; diseño y pruebas de implementación posteriores.

## MOD-09 — Tarifas y precios mínimos

### RF-09.01 — Calcular mínimo de pasajeros

**Estado:** Vigente. **Responsabilidad:** Calcular mínimo de pasajeros. **Reglas:** RN-TAR-001, RN-TAR-006.
**Origen:** DEC-026, DEC-082, DEC-084; secciones T/PDF consignadas en cada RN. **Dependencia:** BATCH 01 define contrato/validaciones sin ampliar la regla.

| Criterio | Escenario y resultado observable | Validación futura |
|---|---|---|
| CA-09.01-P | Tres personas con base de referencia Q4 producen mínimo Q12. | BATCH 04/05; no requiere POC específica |
| CA-09.01-N | Cantidad cero/negativa no genera solicitud válida; no se calcula cobro arbitrario. | BATCH 04/05; no requiere POC específica |
| CA-09.01-L | Una persona usa una base; límites físicos según capacidad, sin tarifa local asumida. | BATCH 04/05; no requiere POC específica |

**Concurrencia:** no se añade escenario específico distinto a autorización e invariantes transversales; diseño y pruebas de implementación posteriores.
### RF-09.02 — Calcular mínimo de encomiendas

**Estado:** Vigente. **Responsabilidad:** Calcular mínimo de encomiendas. **Reglas:** RN-TAR-002, RN-TAR-007.
**Origen:** DEC-026, DEC-083, DEC-085; secciones T/PDF consignadas en cada RN. **Dependencia:** BATCH 01 define contrato/validaciones sin ampliar la regla.

| Criterio | Escenario y resultado observable | Validación futura |
|---|---|---|
| CA-09.02-P | Tres bultos con base Q4 producen mínimo Q12. | BATCH 04/05; no requiere POC específica |
| CA-09.02-N | Cantidad inválida no produce oferta válida. | BATCH 04/05; no requiere POC específica |
| CA-09.02-L | Un bulto usa una base; peso/dimensiones siguen PEN-09. | BATCH 04/05; no requiere POC específica |

**Concurrencia:** no se añade escenario específico distinto a autorización e invariantes transversales; diseño y pruebas de implementación posteriores.
### RF-09.03 — Resolver base municipal por servicio

**Estado:** Vigente. **Responsabilidad:** Resolver base municipal por servicio. **Reglas:** RN-TAR-005.
**Origen:** DEC-093; secciones T/PDF consignadas en cada RN. **Dependencia:** BATCH 01 define contrato/validaciones sin ampliar la regla.

| Criterio | Escenario y resultado observable | Validación futura |
|---|---|---|
| CA-09.03-P | Pasajeros y bultos usan su respectiva base del municipio. | BATCH 04/05; no requiere POC específica |
| CA-09.03-N | No se aplica base de otro servicio o municipio silenciosamente. | BATCH 04/05; no requiere POC específica |
| CA-09.03-L | DEC-075 ratifica precedencia municipio+servicio > municipio > global; parámetros incompatibles o sin valor aplicable requieren contrato de BATCH 01. | BATCH 04/05; no requiere POC específica |

**Concurrencia:** no se añade escenario específico distinto a autorización e invariantes transversales; diseño y pruebas de implementación posteriores.
### RF-09.04 — Validar oferta respecto al mínimo

**Estado:** Vigente. **Responsabilidad:** Validar oferta respecto al mínimo. **Reglas:** RN-TAR-003.
**Origen:** DEC-091, DEC-026; secciones T/PDF consignadas en cada RN. **Dependencia:** BATCH 01 define contrato/validaciones sin ampliar la regla.

| Criterio | Escenario y resultado observable | Validación futura |
|---|---|---|
| CA-09.04-P | Oferta igual al mínimo supera este control. | POC-06 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-09.04-N | Oferta menor al mínimo se rechaza en backend. | POC-06 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-09.04-L | Adicional negociado puede ser cero; ambas partes pueden acordar mínimo. | POC-06 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-09.04-C | Contraofertas paralelas se validan cada una, sin permitir monto inferior. | POC-06 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |

### RF-09.05 — Excluir recargo automático por distancia

**Estado:** Vigente. **Responsabilidad:** Excluir recargo automático por distancia. **Reglas:** RN-TAR-004.
**Origen:** DEC-090; secciones T/PDF consignadas en cada RN. **Dependencia:** BATCH 01 define contrato/validaciones sin ampliar la regla.

| Criterio | Escenario y resultado observable | Validación futura |
|---|---|---|
| CA-09.05-P | Misma cantidad y base mantienen mínimo al cambiar distancia. | BATCH 04/05; no requiere POC específica |
| CA-09.05-N | Motor no suma importe por km en tuc-tuc. | BATCH 04/05; no requiere POC específica |
| CA-09.05-L | Aplica a pasajeros y bultos; flete futuro no se activa. | BATCH 04/05; no requiere POC específica |

**Concurrencia:** no se añade escenario específico distinto a autorización e invariantes transversales; diseño y pruebas de implementación posteriores.

## MOD-10 — Solicitudes de servicios

### RF-10.01 — Capturar solicitud de transporte

**Estado:** Vigente. **Responsabilidad:** Capturar solicitud de transporte. **Reglas:** RN-SOL-001.
**Origen:** secciones T/PDF consignadas en cada RN. **Dependencia:** BATCH 01 define contrato/validaciones sin ampliar la regla.

| Criterio | Escenario y resultado observable | Validación futura |
|---|---|---|
| CA-10.01-P | Cliente registra origen, destino, cantidad y oferta para su servicio. | BATCH 04/05; no requiere POC específica |
| CA-10.01-N | Falta de datos necesarios no genera solicitud válida. | BATCH 04/05; no requiere POC específica |
| CA-10.01-L | Cantidad declarada antes de negociación; diferencias posteriores PEN-09. | BATCH 04/05; no requiere POC específica |

**Concurrencia:** no se añade escenario específico distinto a autorización e invariantes transversales; diseño y pruebas de implementación posteriores.
### RF-10.02 — Distribuir a conductores elegibles

**Estado:** Vigente. **Responsabilidad:** Distribuir a conductores elegibles. **Reglas:** RN-SOL-002.
**Origen:** secciones T/PDF consignadas en cada RN. **Dependencia:** BATCH 01 define contrato/validaciones sin ampliar la regla.

| Criterio | Escenario y resultado observable | Validación futura |
|---|---|---|
| CA-10.02-P | Activos con municipio/vehículo/capacidad/saldo/GPS y cupo elegibles reciben solicitud. | POC-02, POC-04, POC-07 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-10.02-N | Inactivo o inelegible no recibe acceso a solicitud. | POC-02, POC-04, POC-07 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-10.02-L | Radios/edad máxima GPS pendientes; no se fija 180 s ni radio. | POC-02, POC-04, POC-07 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-10.02-C | Cambios de cupo se revalidan al adjudicar; no confundir recibir con reservar. | POC-02, POC-04, POC-07 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |


## MOD-11 — Negociación bidireccional

### RF-11.01 — Registrar contraoferta de cliente

**Estado:** Vigente. **Responsabilidad:** Registrar contraoferta de cliente. **Reglas:** RN-NEG-001, RN-TAR-003.
**Origen:** DEC-007, DEC-091, DEC-026; secciones T/PDF consignadas en cada RN. **Dependencia:** BATCH 01 define contrato/validaciones sin ampliar la regla.

| Criterio | Escenario y resultado observable | Validación futura |
|---|---|---|
| CA-11.01-P | Cliente emite contraoferta >= mínimo al conductor correspondiente. | POC-04, POC-07 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-11.01-N | Cliente no contraoferta en negociación ajena. | POC-04, POC-07 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-11.01-L | No se cambia mínimo por distancia. | POC-04, POC-07 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-11.01-C | Contraofertas simultáneas preservan versiones independientes. | POC-04, POC-07 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |

### RF-11.02 — Registrar contraoferta de conductor

**Estado:** Vigente. **Responsabilidad:** Registrar contraoferta de conductor. **Reglas:** RN-NEG-001, RN-TAR-003.
**Origen:** DEC-007, DEC-091, DEC-026; secciones T/PDF consignadas en cada RN. **Dependencia:** BATCH 01 define contrato/validaciones sin ampliar la regla.

| Criterio | Escenario y resultado observable | Validación futura |
|---|---|---|
| CA-11.02-P | Conductor emite contraoferta >= mínimo a cliente de negociación autorizada. | POC-04, POC-07 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-11.02-N | Conductor no modifica oferta de competidor. | POC-04, POC-07 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-11.02-L | Oferta exactamente mínima permitida. | POC-04, POC-07 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-11.02-C | Contraofertas simultáneas no se atribuyen a otro conductor. | POC-04, POC-07 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |

### RF-11.03 — Conservar historial y versión de oferta

**Estado:** Vigente. **Responsabilidad:** Conservar historial y versión de oferta. **Reglas:** RN-NEG-002.
**Origen:** secciones T/PDF consignadas en cada RN. **Dependencia:** BATCH 01 define contrato/validaciones sin ampliar la regla.

| Criterio | Escenario y resultado observable | Validación futura |
|---|---|---|
| CA-11.03-P | Se recupera secuencia de ofertas y versiones de una negociación. | POC-04, POC-07 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-11.03-N | Nueva oferta no sobrescribe historia como si no existiera. | POC-04, POC-07 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-11.03-L | Estrategia de versiones se define en BATCH 01. | POC-04, POC-07 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-11.03-C | Emisiones paralelas no pierden una oferta confirmada. | POC-04, POC-07 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |

### RF-11.04 — Verificar expiración al aceptar

**Estado:** Vigente. **Responsabilidad:** Verificar expiración al aceptar. **Reglas:** RN-NEG-003.
**Origen:** secciones T/PDF consignadas en cada RN. **Dependencia:** BATCH 01 define contrato/validaciones sin ampliar la regla.

| Criterio | Escenario y resultado observable | Validación futura |
|---|---|---|
| CA-11.04-P | Oferta todavía válida puede pasar al proceso de adjudicación. | POC-06 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-11.04-N | Oferta vencida no se adjudica. | POC-06 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-11.04-L | Duración y frontera exacta de expiración pendientes; no adoptar 30 s. | POC-06 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-11.04-C | Aceptación/expiración concurrentes tienen un resultado consistente. | POC-06 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |

### RF-11.05 — Proteger ofertas de competidores

**Estado:** Vigente. **Responsabilidad:** Proteger ofertas de competidores. **Reglas:** RN-NEG-004.
**Origen:** secciones T/PDF consignadas en cada RN. **Dependencia:** BATCH 01 define contrato/validaciones sin ampliar la regla.

| Criterio | Escenario y resultado observable | Validación futura |
|---|---|---|
| CA-11.05-P | Cada negociación solo muestra las ofertas autorizadas de sus participantes. | POC-04 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-11.05-N | Conductor competidor no puede consultar esa oferta. | POC-04 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-11.05-L | Historial mantiene el mismo ámbito de privacidad. | POC-04 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-11.05-C | Suscripciones concurrentes no filtran ofertas de otra negociación. | POC-04 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |


## MOD-12 — Asignación de servicios

### RF-12.01 — Adjudicar de manera exclusiva

**Estado:** Vigente. **Responsabilidad:** Adjudicar de manera exclusiva. **Reglas:** RN-ADJ-001.
**Origen:** secciones T/PDF consignadas en cada RN. **Dependencia:** BATCH 01 define contrato/validaciones sin ampliar la regla.

| Criterio | Escenario y resultado observable | Validación futura |
|---|---|---|
| CA-12.01-P | Aceptación elegible confirma un adjudicatario. | POC-06, POC-07 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-12.01-N | Servicio ya adjudicado no acepta otro conductor. | POC-06, POC-07 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-12.01-L | Exclusividad por servicio y límites del conductor se verifican juntos. | POC-06, POC-07 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-12.01-C | Dos aceptaciones incompatibles confirman como máximo una. | POC-06, POC-07 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |

### RF-12.02 — Coordinar adjudicación con reserva

**Estado:** Vigente. **Responsabilidad:** Coordinar adjudicación con reserva. **Reglas:** RN-ADJ-002, RN-SAL-006.
**Origen:** DEC-019; secciones T/PDF consignadas en cada RN. **Dependencia:** BATCH 01 define contrato/validaciones sin ampliar la regla.

| Criterio | Escenario y resultado observable | Validación futura |
|---|---|---|
| CA-12.02-P | Adjudicación y reserva suficiente confirman juntas. | POC-06, POC-07 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-12.02-N | Fallo de reserva impide adjudicación. | POC-06, POC-07 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-12.02-L | Fondos exactamente suficientes permiten reservar, sin inventar redondeo. | POC-06, POC-07 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-12.02-C | Fallo/rollback no deja reserva huérfana ni adjudicación sin fondos. | POC-06, POC-07 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |

### RF-12.03 — Cerrar negociaciones competidoras

**Estado:** Vigente. **Responsabilidad:** Cerrar negociaciones competidoras. **Reglas:** RN-ADJ-003.
**Origen:** secciones T/PDF consignadas en cada RN. **Dependencia:** BATCH 01 define contrato/validaciones sin ampliar la regla.

| Criterio | Escenario y resultado observable | Validación futura |
|---|---|---|
| CA-12.03-P | Tras adjudicación las otras negociaciones ya no son aceptables. | POC-04, POC-06, POC-07 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-12.03-N | Oferta de competidor no reasigna servicio confirmado. | POC-04, POC-06, POC-07 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-12.03-L | Persistencia verdadera prevalece sobre una notificación retrasada. | POC-04, POC-06, POC-07 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-12.03-C | Aceptación competidora tardía no produce segunda asignación. | POC-04, POC-06, POC-07 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |


## MOD-13 — Reservas consecutivas

### RF-13.01 — Limitar ejecución a un servicio

**Estado:** Vigente. **Responsabilidad:** Limitar ejecución a un servicio. **Reglas:** RN-RES-001.
**Origen:** DEC-045; secciones T/PDF consignadas en cada RN. **Dependencia:** BATCH 01 define contrato/validaciones sin ampliar la regla.

| Criterio | Escenario y resultado observable | Validación futura |
|---|---|---|
| CA-13.01-P | Conductor con cero en ejecución puede iniciar el adjudicado permitido. | POC-06 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-13.01-N | Segundo servicio en ejecución simultáneo se rechaza. | POC-06 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-13.01-L | Actual finalizado deja libre ejecución según estados de BATCH 01. | POC-06 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-13.01-C | Dos inicios paralelos no dejan dos servicios en ejecución. | POC-06 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |

### RF-13.02 — Reservar un único siguiente

**Estado:** Vigente. **Responsabilidad:** Reservar un único siguiente. **Reglas:** RN-RES-002.
**Origen:** DEC-036, DEC-045; secciones T/PDF consignadas en cada RN. **Dependencia:** BATCH 01 define contrato/validaciones sin ampliar la regla.

| Criterio | Escenario y resultado observable | Validación futura |
|---|---|---|
| CA-13.02-P | Con actual y sin siguiente, conductor puede reservar uno elegible. | POC-06, POC-07 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-13.02-N | Con siguiente reservado no se reserva otro. | POC-06, POC-07 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-13.02-L | Máximo uno siguiente, no programación para fecha futura. | POC-06, POC-07 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-13.02-C | Dos adjudicaciones siguientes paralelas confirman como máximo una. | POC-06, POC-07 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |

### RF-13.03 — Recibir siguiente durante actual

**Estado:** Vigente. **Responsabilidad:** Recibir siguiente durante actual. **Reglas:** RN-RES-003.
**Origen:** DEC-046; secciones T/PDF consignadas en cada RN. **Dependencia:** BATCH 01 define contrato/validaciones sin ampliar la regla.

| Criterio | Escenario y resultado observable | Validación futura |
|---|---|---|
| CA-13.03-P | Activo recibe solicitudes siguientes al inicio, mitad y final del actual. | POC-04 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-13.03-N | No se aplica umbral de cinco minutos para permitir recepción. | POC-04 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-13.03-L | Inactivo no recibe aunque tenga servicio actual. | POC-04 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |

**Concurrencia:** no se añade escenario específico distinto a autorización e invariantes transversales; diseño y pruebas de implementación posteriores.
### RF-13.04 — Bloquear inicio prematuro de siguiente

**Estado:** Vigente. **Responsabilidad:** Bloquear inicio prematuro de siguiente. **Reglas:** RN-RES-004.
**Origen:** secciones T/PDF consignadas en cada RN. **Dependencia:** BATCH 01 define contrato/validaciones sin ampliar la regla.

| Criterio | Escenario y resultado observable | Validación futura |
|---|---|---|
| CA-13.04-P | Tras cierre del actual, siguiente puede iniciar si cumple PIN y demás reglas. | POC-06 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-13.04-N | Actual en curso impide inicio del siguiente. | POC-06 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-13.04-L | Reserva siguiente no equivale a inicio. | POC-06 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-13.04-C | Cierre e inicio concurrentes respetan secuencia persistida. | POC-06 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |

### RF-13.05 — Informar ETA siguiente

**Estado:** Vigente. **Responsabilidad:** Informar ETA siguiente. **Reglas:** RN-RES-005, RN-GEO-005.
**Origen:** DEC-048, DEC-092; secciones T/PDF consignadas en cada RN. **Dependencia:** BATCH 01 define contrato/validaciones sin ampliar la regla.

| Criterio | Escenario y resultado observable | Validación futura |
|---|---|---|
| CA-13.05-P | ETA incluye restante actual, desplazamiento y transición. | POC-03 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-13.05-N | No se presenta solo distancia hasta recogida como espera total. | POC-03 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-13.05-L | Precisión/UX requiere POC-03; sin umbral nuevo. | POC-03 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |

**Concurrencia:** no se añade escenario específico distinto a autorización e invariantes transversales; diseño y pruebas de implementación posteriores.
### RF-13.06 — Ocultar estado ocupado y cliente anterior

**Estado:** Vigente. **Responsabilidad:** Ocultar estado ocupado y cliente anterior. **Reglas:** RN-RES-006, RN-RES-007.
**Origen:** DEC-048; secciones T/PDF consignadas en cada RN. **Dependencia:** BATCH 01 define contrato/validaciones sin ampliar la regla.

| Criterio | Escenario y resultado observable | Validación futura |
|---|---|---|
| CA-13.06-P | Negociación muestra ETA e información permitida sin etiqueta ocupado/disponible. | POC-04 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-13.06-N | No se exponen destino/ubicación del pasajero previo. | POC-04 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-13.06-L | Mismo control en mapa y mensajes, no solo texto. | POC-04 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-13.06-C | Clientes distintos simultáneos no acceden al contexto anterior. | POC-04 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |


## MOD-14 — Viajes de pasajeros

### RF-14.01 — Validar PIN para inicio pasajero

**Estado:** Vigente. **Responsabilidad:** Validar PIN para inicio pasajero. **Reglas:** RN-VIA-001.
**Origen:** DEC-018; secciones T/PDF consignadas en cada RN. **Dependencia:** BATCH 01 define contrato/validaciones sin ampliar la regla.

| Criterio | Escenario y resultado observable | Validación futura |
|---|---|---|
| CA-14.01-P | PIN válido de ese servicio permite inicio si no hay actual incompatible. | POC-06 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-14.01-N | PIN incorrecto/ajeno no inicia. | POC-06 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-14.01-L | No convierte PIN en umbral aprobado de bloqueo cliente. | POC-06 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-14.01-C | Reintento no duplica inicio ni habilita dos actuales. | POC-06 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |

### RF-14.02 — Actualizar estado y datos del viaje

**Estado:** Vigente. **Responsabilidad:** Actualizar estado y datos del viaje. **Reglas:** RN-VIA-002.
**Origen:** secciones T/PDF consignadas en cada RN. **Dependencia:** BATCH 01 define contrato/validaciones sin ampliar la regla.

| Criterio | Escenario y resultado observable | Validación futura |
|---|---|---|
| CA-14.02-P | Se consulta estado y participantes del viaje autorizado. | POC-06 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-14.02-N | Tercero no modifica ni consulta el viaje ajeno. | POC-06 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-14.02-L | Diagrama definitivo de transiciones se define en BATCH 01. | POC-06 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-14.02-C | Estados simultáneos no permiten finalización e inicio incompatibles. | POC-06 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |

### RF-14.03 — Finalizar viaje y solicitar liquidación

**Estado:** Vigente. **Responsabilidad:** Finalizar viaje y solicitar liquidación. **Reglas:** RN-VIA-002, RN-FIN-003, RN-FIN-004.
**Origen:** DEC-019; secciones T/PDF consignadas en cada RN. **Dependencia:** BATCH 01 define contrato/validaciones sin ampliar la regla.

| Criterio | Escenario y resultado observable | Validación futura |
|---|---|---|
| CA-14.03-P | Cierre registra finalización y liquida comisión aplicable una vez. | POC-06 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-14.03-N | Reclamo no elimina comisión del servicio finalizado. | POC-06 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-14.03-L | Tratamiento de interrupción no se equipara sin decisión a finalización normal. | POC-06 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-14.03-C | Dos cierres/reintentos no duplican cargo. | POC-06 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |


## MOD-15 — Encomiendas y devoluciones

### RF-15.01 — Registrar encomienda con pagador

**Estado:** Vigente. **Responsabilidad:** Registrar encomienda con pagador. **Reglas:** RN-ENC-001, RN-ENC-002.
**Origen:** DEC-008, DEC-023; secciones T/PDF consignadas en cada RN. **Dependencia:** BATCH 01 define contrato/validaciones sin ampliar la regla.

| Criterio | Escenario y resultado observable | Validación futura |
|---|---|---|
| CA-15.01-P | Antes de adjudicar se identifica remitente, destinatario, bultos y pagador acordado. | BATCH 04/05; no requiere POC específica |
| CA-15.01-N | No se adjudica encomienda sin acuerdo de quién paga transporte. | BATCH 04/05; no requiere POC específica |
| CA-15.01-L | Remitente y destinatario pueden diferir; no se cobra mercancía. | BATCH 04/05; no requiere POC específica |

**Concurrencia:** no se añade escenario específico distinto a autorización e invariantes transversales; diseño y pruebas de implementación posteriores.
### RF-15.02 — Registrar recogida y tránsito

**Estado:** Vigente. **Responsabilidad:** Registrar recogida y tránsito. **Reglas:** RN-ENC-001, RN-VIA-002.
**Origen:** DEC-008; secciones T/PDF consignadas en cada RN. **Dependencia:** BATCH 01 define contrato/validaciones sin ampliar la regla.

| Criterio | Escenario y resultado observable | Validación futura |
|---|---|---|
| CA-15.02-P | Servicio conserva recogida del artículo y fase de tránsito. | POC-06 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-15.02-N | Actor ajeno no cambia estado. | POC-06 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-15.02-L | Nombres/transiciones exactos se diseñan en BATCH 01. | POC-06 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-15.02-C | Actualizaciones no permiten entregar y devolver como cierres duplicados. | POC-06 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |

### RF-15.03 — Permitir destinatario sin cuenta

**Estado:** Vigente. **Responsabilidad:** Permitir destinatario sin cuenta. **Reglas:** RN-ENC-003.
**Origen:** DEC-037; secciones T/PDF consignadas en cada RN. **Dependencia:** BATCH 01 define contrato/validaciones sin ampliar la regla.

| Criterio | Escenario y resultado observable | Validación futura |
|---|---|---|
| CA-15.03-P | Entrega puede completarse a destinatario no registrado con PIN válido. | BATCH 04/05; no requiere POC específica |
| CA-15.03-N | No se exige crear cuenta como condición añadida. | BATCH 04/05; no requiere POC específica |
| CA-15.03-L | No concede al destinatario acceso general al historial ni al chat. | BATCH 04/05; no requiere POC específica |

**Concurrencia:** no se añade escenario específico distinto a autorización e invariantes transversales; diseño y pruebas de implementación posteriores.
### RF-15.04 — Compartir PIN de entrega mediante remitente

**Estado:** Vigente. **Responsabilidad:** Compartir PIN de entrega mediante remitente. **Reglas:** RN-ENC-005.
**Origen:** DEC-038; secciones T/PDF consignadas en cada RN. **Dependencia:** BATCH 01 define contrato/validaciones sin ampliar la regla.

| Criterio | Escenario y resultado observable | Validación futura |
|---|---|---|
| CA-15.04-P | Remitente comparte PIN necesario con destinatario. | BATCH 04/05; no requiere POC específica |
| CA-15.04-N | No se considera SMS obligatorio para entregar. | BATCH 04/05; no requiere POC específica |
| CA-15.04-L | Proveedor SMS y canal exacto continúan condicionados; no se añade mensajería nueva. | BATCH 04/05; no requiere POC específica |

**Concurrencia:** no se añade escenario específico distinto a autorización e invariantes transversales; diseño y pruebas de implementación posteriores.
### RF-15.05 — Validar PIN de entrega

**Estado:** Vigente. **Responsabilidad:** Validar PIN de entrega. **Reglas:** RN-ENC-004.
**Origen:** DEC-024; secciones T/PDF consignadas en cada RN. **Dependencia:** BATCH 01 define contrato/validaciones sin ampliar la regla.

| Criterio | Escenario y resultado observable | Validación futura |
|---|---|---|
| CA-15.05-P | PIN correspondiente permite confirmar entrega. | POC-06 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-15.05-N | PIN incorrecto/ajeno no confirma entrega. | POC-06 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-15.05-L | Cuenta no requerida para destinatario. | POC-06 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-15.05-C | Reintento de entrega no duplica cierre/cargo. | POC-06 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |

### RF-15.06 — Acordar adicional de devolución

**Estado:** Vigente. **Responsabilidad:** Acordar adicional de devolución. **Reglas:** RN-ENC-006, RN-ENC-008.
**Origen:** DEC-039; secciones T/PDF consignadas en cada RN. **Dependencia:** BATCH 01 define contrato/validaciones sin ampliar la regla.

| Criterio | Escenario y resultado observable | Validación futura |
|---|---|---|
| CA-15.06-P | Imposibilidad de entregar conduce a acuerdo de devolución con adicional. | BATCH 04/05; no requiere POC específica |
| CA-15.06-N | No se inventa adicional sin acuerdo ni se abandona artículo. | BATCH 04/05; no requiere POC específica |
| CA-15.06-L | Sin acuerdo/saldo requiere soporte; PEN-10 sigue pendiente. | BATCH 04/05; no requiere POC específica |

**Concurrencia:** no se añade escenario específico distinto a autorización e invariantes transversales; diseño y pruebas de implementación posteriores.
### RF-15.07 — Registrar costo de devolución

**Estado:** Vigente. **Responsabilidad:** Registrar costo de devolución. **Reglas:** RN-ENC-007.
**Origen:** DEC-039; secciones T/PDF consignadas en cada RN. **Dependencia:** BATCH 01 define contrato/validaciones sin ampliar la regla.

| Criterio | Escenario y resultado observable | Validación futura |
|---|---|---|
| CA-15.07-P | Adicional acordado queda asociado a devolución y servicio. | POC-06 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-15.07-N | No se registra como acordado un monto unilateral. | POC-06 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-15.07-L | Reserva adicional y liquidación conjunta RN-ENC-010 siguen propuestas. | POC-06 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-15.07-C | Reintentos no duplican el adicional registrado; mecanismo BATCH 01. | POC-06 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |

### RF-15.08 — Excluir compra/cobro de mercancías

**Estado:** Vigente. **Responsabilidad:** Excluir compra/cobro de mercancías. **Reglas:** RN-ENC-009.
**Origen:** secciones T/PDF consignadas en cada RN. **Dependencia:** BATCH 01 define contrato/validaciones sin ampliar la regla.

| Criterio | Escenario y resultado observable | Validación futura |
|---|---|---|
| CA-15.08-P | Solo se registra pago del transporte acordado. | BATCH 04/05; no requiere POC específica |
| CA-15.08-N | No se habilitan compra por encargo ni cobro del valor de artículos. | BATCH 04/05; no requiere POC específica |
| CA-15.08-L | No confundir adicional de devolución con valor de mercancía. | BATCH 04/05; no requiere POC específica |

**Concurrencia:** no se añade escenario específico distinto a autorización e invariantes transversales; diseño y pruebas de implementación posteriores.

## MOD-16 — Geolocalización y seguimiento

### RF-16.01 — Transmitir ubicación activa

**Estado:** Vigente. **Responsabilidad:** Transmitir ubicación activa. **Reglas:** RN-GEO-001.
**Origen:** DEC-014; secciones T/PDF consignadas en cada RN. **Dependencia:** BATCH 01 define contrato/validaciones sin ampliar la regla.

| Criterio | Escenario y resultado observable | Validación futura |
|---|---|---|
| CA-16.01-P | Conductor activo publica posiciones en flujo autorizado. | POC-01, POC-04, POC-07 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-16.01-N | Inactivo no se presenta como transmitiendo en vivo. | POC-01, POC-04, POC-07 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-16.01-L | Frecuencias adaptativas son propuestas; medir batería y SO. | POC-01, POC-04, POC-07 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-16.01-C | Posiciones retrasadas no reactivan jornada desconectada. | POC-01, POC-04, POC-07 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |

### RF-16.02 — Mostrar última posición histórica

**Estado:** Vigente. **Responsabilidad:** Mostrar última posición histórica. **Reglas:** RN-GEO-002.
**Origen:** DEC-014; secciones T/PDF consignadas en cada RN. **Dependencia:** BATCH 01 define contrato/validaciones sin ampliar la regla.

| Criterio | Escenario y resultado observable | Validación futura |
|---|---|---|
| CA-16.02-P | Inactivo muestra última posición con fecha y señal histórica. | POC-01, POC-04 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-16.02-N | Posición antigua no se etiqueta como actual en vivo. | POC-01, POC-04 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-16.02-L | Retención de muestras y obsolescencia exacta siguen pendientes. | POC-01, POC-04 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-16.02-C | Posiciones desordenadas no hacen pasar muestra anterior por actual. | POC-01, POC-04 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |

### RF-16.03 — Autorizar seguimiento por fase

**Estado:** Vigente. **Responsabilidad:** Autorizar seguimiento por fase. **Reglas:** RN-GEO-004, RN-RES-007.
**Origen:** DEC-048; secciones T/PDF consignadas en cada RN. **Dependencia:** BATCH 01 define contrato/validaciones sin ampliar la regla.

| Criterio | Escenario y resultado observable | Validación futura |
|---|---|---|
| CA-16.03-P | Cliente asignado ve proveedor dentro de fase autorizada. | POC-04 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-16.03-N | Cliente ajeno o pasajero siguiente no ve contexto privado previo. | POC-04 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-16.03-L | Detalle de fase y privacidad del siguiente se diseña en BATCH 01. | POC-04 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-16.03-C | Cambio de servicio no filtra ubicación del cliente anterior. | POC-04 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |

### RF-16.04 — Mostrar distancias y duración de apoyo

**Estado:** Vigente. **Responsabilidad:** Mostrar distancias y duración de apoyo. **Reglas:** RN-GEO-005, RN-TAR-004.
**Origen:** DEC-092, DEC-090; secciones T/PDF consignadas en cada RN. **Dependencia:** BATCH 01 define contrato/validaciones sin ampliar la regla.

| Criterio | Escenario y resultado observable | Validación futura |
|---|---|---|
| CA-16.04-P | Conductor recibe distancia recogida/viaje, duración, cantidad y precio; cliente precio/proximidad/ETA/identificación/reputación permitidos. | POC-03 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-16.04-N | Mostrar distancia no modifica automáticamente el precio. | POC-03 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-16.04-L | UX y error aceptable se fijan en POC-03, no como tarifa por km. | POC-03 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |

**Concurrencia:** no se añade escenario específico distinto a autorización e invariantes transversales; diseño y pruebas de implementación posteriores.

## MOD-17 — Comunicación y chat

### RF-17.01 — Enviar mensaje de chat de servicio

**Estado:** Vigente. **Responsabilidad:** Enviar mensaje de chat de servicio. **Reglas:** RN-COM-001.
**Origen:** secciones T/PDF consignadas en cada RN. **Dependencia:** BATCH 01 define contrato/validaciones sin ampliar la regla.

| Criterio | Escenario y resultado observable | Validación futura |
|---|---|---|
| CA-17.01-P | Participante autorizado envía mensaje a conversación del servicio. | POC-04 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-17.01-N | Tercero no puede enviar suplantando participante. | POC-04 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-17.01-L | No habilita nota de voz ni llamada IP. | POC-04 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |

**Concurrencia:** no se añade escenario específico distinto a autorización e invariantes transversales; diseño y pruebas de implementación posteriores.
### RF-17.02 — Consultar chat autorizado

**Estado:** Vigente. **Responsabilidad:** Consultar chat autorizado. **Reglas:** RN-COM-001.
**Origen:** secciones T/PDF consignadas en cada RN. **Dependencia:** BATCH 01 define contrato/validaciones sin ampliar la regla.

| Criterio | Escenario y resultado observable | Validación futura |
|---|---|---|
| CA-17.02-P | Participante autorizado recupera mensajes del servicio. | POC-04 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-17.02-N | Cambiar identificador no revela conversación ajena. | POC-04 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-17.02-L | Acceso tras cierre y retención pendientes BATCH 01. | POC-04 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-17.02-C | Reconexión recupera solo historial autorizado. | POC-04 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |

### RF-17.03 — Mantener voz y llamadas fuera del MVP

**Estado:** Vigente. **Responsabilidad:** Mantener voz y llamadas fuera del MVP. **Reglas:** RN-COM-002.
**Origen:** secciones T/PDF consignadas en cada RN. **Dependencia:** BATCH 01 define contrato/validaciones sin ampliar la regla.

| Criterio | Escenario y resultado observable | Validación futura |
|---|---|---|
| CA-17.03-P | MVP ofrece chat conforme alcance. | BATCH 04/05; no requiere POC específica |
| CA-17.03-N | No se ofrece llamada IP o nota de voz como función implementable del MVP. | BATCH 04/05; no requiere POC específica |
| CA-17.03-L | Conserva alcance original del PDF como antecedente sustituido. | BATCH 04/05; no requiere POC específica |

**Concurrencia:** no se añade escenario específico distinto a autorización e invariantes transversales; diseño y pruebas de implementación posteriores.

## MOD-18 — Notificaciones

### RF-18.01 — Notificar evento a destinatario autorizado

**Estado:** Vigente. **Responsabilidad:** Notificar evento a destinatario autorizado. **Reglas:** RN-NOT-001, RN-IAM-003.
**Origen:** secciones T/PDF consignadas en cada RN. **Dependencia:** BATCH 01 define contrato/validaciones sin ampliar la regla.

| Criterio | Escenario y resultado observable | Validación futura |
|---|---|---|
| CA-18.01-P | Evento del servicio genera notificación para su destinatario autorizado. | POC-04 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-18.01-N | Tercero no recibe datos privados por suscripción ajena. | POC-04 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-18.01-L | Payload y catálogo detallados BATCH 01, sin inventar eventos nuevos. | POC-04 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-18.01-C | Notificaciones repetidas no duplican transición/cargo de negocio. | POC-04 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |

### RF-18.02 — Recuperar estado tras falla push

**Estado:** Vigente. **Responsabilidad:** Recuperar estado tras falla push. **Reglas:** RN-NOT-002.
**Origen:** secciones T/PDF consignadas en cada RN. **Dependencia:** BATCH 01 define contrato/validaciones sin ampliar la regla.

| Criterio | Escenario y resultado observable | Validación futura |
|---|---|---|
| CA-18.02-P | Sin push, usuario autorizado obtiene estado persistido mediante API. | POC-01, POC-04 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-18.02-N | Ausencia de push no se interpreta como autorización o nueva adjudicación. | POC-01, POC-04 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-18.02-L | API es fuente de estado; no se exige entrega push garantizada. | POC-01, POC-04 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-18.02-C | Push retrasado no revierte estado más reciente. | POC-01, POC-04 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |


## MOD-19 — Cuentas de saldo

### RF-19.01 — Distinguir cuentas individual y flotilla

**Estado:** Vigente. **Responsabilidad:** Distinguir cuentas individual y flotilla. **Reglas:** RN-SAL-003.
**Origen:** DEC-003; secciones T/PDF consignadas en cada RN. **Dependencia:** BATCH 01 define contrato/validaciones sin ampliar la regla.

| Criterio | Escenario y resultado observable | Validación futura |
|---|---|---|
| CA-19.01-P | Se consulta saldo correspondiente a cuenta y ámbito autorizado. | BATCH 04/05; no requiere POC específica |
| CA-19.01-N | Actor ajeno no usa cuenta de otra flotilla. | BATCH 04/05; no requiere POC específica |
| CA-19.01-L | No se crea cuenta cliente para cobrar pasajes; cliente paga efectivo. | BATCH 04/05; no requiere POC específica |

**Concurrencia:** no se añade escenario específico distinto a autorización e invariantes transversales; diseño y pruebas de implementación posteriores.
### RF-19.02 — Consultar disponible, reservado y procedencia

**Estado:** Vigente. **Responsabilidad:** Consultar disponible, reservado y procedencia. **Reglas:** RN-SAL-004.
**Origen:** DEC-022, DEC-028; secciones T/PDF consignadas en cada RN. **Dependencia:** BATCH 01 define contrato/validaciones sin ampliar la regla.

| Criterio | Escenario y resultado observable | Validación futura |
|---|---|---|
| CA-19.02-P | Consulta distingue personal/flotilla y disponible/reservado. | POC-06 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-19.02-N | No se presenta fondo reservado como disponible para gastar. | POC-06 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-19.02-L | Desafiliación no convierte fondo de flotilla en personal. | POC-06 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-19.02-C | Consulta tras movimientos respeta balance confirmado. | POC-06 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |

### RF-19.03 — Seleccionar procedencia de consumo

**Estado:** Vigente. **Responsabilidad:** Seleccionar procedencia de consumo. **Reglas:** RN-SAL-005.
**Origen:** DEC-028; secciones T/PDF consignadas en cada RN. **Dependencia:** BATCH 01 define contrato/validaciones sin ampliar la regla.

| Criterio | Escenario y resultado observable | Validación futura |
|---|---|---|
| CA-19.03-P | Con ambas procedencias disponibles se aplica primero flotilla. | POC-06 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-19.03-N | No se consume personal antes que flotilla disponible para el cargo. | POC-06 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-19.03-L | Flotilla insuficiente permite completar con personal; FIFO interno sigue propuesta. | POC-06 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-19.03-C | Reservas paralelas no seleccionan el mismo fondo disponible dos veces. | POC-06 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |

### RF-19.04 — Impedir sobregiro concurrente

**Estado:** Vigente. **Responsabilidad:** Impedir sobregiro concurrente. **Reglas:** RN-SAL-006, RN-SAL-007.
**Origen:** secciones T/PDF consignadas en cada RN. **Dependencia:** BATCH 01 define contrato/validaciones sin ampliar la regla.

| Criterio | Escenario y resultado observable | Validación futura |
|---|---|---|
| CA-19.04-P | Disponible suficiente permite reservar importe aplicable. | POC-06, POC-07 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-19.04-N | Disponible inferior a reserva impide adjudicar. | POC-06, POC-07 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-19.04-L | Igualdad exacta permite reserva; regla redondeo PEN-06. | POC-06, POC-07 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-19.04-C | Dos reservas no generan doble gasto ni saldo negativo. | POC-06, POC-07 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |

### RF-19.05 — Cobrar plataforma desde saldo y no efectivo del cliente

**Estado:** Vigente. **Responsabilidad:** Cobrar plataforma desde saldo y no efectivo del cliente. **Reglas:** RN-SAL-001, RN-SAL-002.
**Origen:** DEC-011, DEC-019; secciones T/PDF consignadas en cada RN. **Dependencia:** BATCH 01 define contrato/validaciones sin ampliar la regla.

| Criterio | Escenario y resultado observable | Validación futura |
|---|---|---|
| CA-19.05-P | Cliente paga conductor; plataforma descuenta comisión del prepago. | BATCH 04/05; no requiere POC específica |
| CA-19.05-N | No se procesa pasaje como pago electrónico del cliente en plataforma. | BATCH 04/05; no requiere POC específica |
| CA-19.05-L | Efectivo del conductor no autoriza retiro de cuenta plataforma. | BATCH 04/05; no requiere POC específica |

**Concurrencia:** no se añade escenario específico distinto a autorización e invariantes transversales; diseño y pruebas de implementación posteriores.

## MOD-20 — Recargas y pasarela de pagos

### RF-20.01 — Solicitar recarga individual con mínimo

**Estado:** Vigente. **Responsabilidad:** Solicitar recarga individual con mínimo. **Reglas:** RN-REC-001, RN-REC-002.
**Origen:** DEC-021, DEC-009, DEC-055; secciones T/PDF consignadas en cada RN. **Dependencia:** BATCH 01 define contrato/validaciones sin ampliar la regla.

| Criterio | Escenario y resultado observable | Validación futura |
|---|---|---|
| CA-20.01-P | Recarga Q25 cumple mínimo individual para checkout condicionado. | POC-05 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-20.01-N | Importe menor Q25 es rechazado. | POC-05 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-20.01-L | No extender Q25 como mínimo flotilla sin acuerdo. | POC-05 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |

**Concurrencia:** no se añade escenario específico distinto a autorización e invariantes transversales; diseño y pruebas de implementación posteriores.
### RF-20.02 — Usar checkout alojado

**Estado:** Vigente. **Responsabilidad:** Usar checkout alojado. **Reglas:** RN-REC-006.
**Origen:** secciones T/PDF consignadas en cada RN. **Dependencia:** BATCH 01 define contrato/validaciones sin ampliar la regla.

| Criterio | Escenario y resultado observable | Validación futura |
|---|---|---|
| CA-20.02-P | Recarga se tramita por checkout de proveedor aprobado. | POC-05, POC-01 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-20.02-N | Formulario plataforma no captura datos de tarjeta. | POC-05, POC-01 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-20.02-L | Recurrente sigue candidato sujeto a contrato. | POC-05, POC-01 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |

**Concurrencia:** no se añade escenario específico distinto a autorización e invariantes transversales; diseño y pruebas de implementación posteriores.
### RF-20.03 — Validar confirmación de proveedor

**Estado:** Vigente. **Responsabilidad:** Validar confirmación de proveedor. **Reglas:** RN-REC-003.
**Origen:** secciones T/PDF consignadas en cada RN. **Dependencia:** BATCH 01 define contrato/validaciones sin ampliar la regla.

| Criterio | Escenario y resultado observable | Validación futura |
|---|---|---|
| CA-20.03-P | Backend autentica confirmación y comprueba monto/referencia. | POC-05 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-20.03-N | Callback inválido, monto incorrecto o pago no confirmado no acredita. | POC-05 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-20.03-L | Retorno visual de checkout no es confirmación de pago. | POC-05 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-20.03-C | Llegada desordenada no acredita pago que sigue no confirmado. | POC-05 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |

### RF-20.04 — Acreditar recarga una sola vez

**Estado:** Vigente. **Responsabilidad:** Acreditar recarga una sola vez. **Reglas:** RN-REC-004.
**Origen:** secciones T/PDF consignadas en cada RN. **Dependencia:** BATCH 01 define contrato/validaciones sin ampliar la regla.

| Criterio | Escenario y resultado observable | Validación futura |
|---|---|---|
| CA-20.04-P | Pago confirmado acredita el importe correspondiente una vez. | POC-05, POC-06 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-20.04-N | Mismo pago no produce abono adicional. | POC-05, POC-06 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-20.04-L | Pago fallido/no confirmado no aumenta saldo. | POC-05, POC-06 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-20.04-C | Callbacks duplicados y reintentos paralelos crean un solo abono. | POC-05, POC-06 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |

### RF-20.05 — Conservar registro y conciliación de recarga

**Estado:** Vigente. **Responsabilidad:** Conservar registro y conciliación de recarga. **Reglas:** RN-REC-003, RN-REC-005.
**Origen:** secciones T/PDF consignadas en cada RN. **Dependencia:** BATCH 01 define contrato/validaciones sin ampliar la regla.

| Criterio | Escenario y resultado observable | Validación futura |
|---|---|---|
| CA-20.05-P | Registro conserva fecha, monto, proveedor, facturación y estado para contrastar confirmación. | POC-05 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-20.05-N | Recarga no se cuenta automáticamente como comisión ganada. | POC-05 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-20.05-L | Contracargo/recuperación déficit permanecen PEN-11. | POC-05 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-20.05-C | Conciliación no vuelve a acreditar pago ya aplicado. | POC-05 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |


## MOD-21 — Transferencias y devolución de fondos

### RF-21.01 — Distribuir saldo de flotilla

**Estado:** Vigente. **Responsabilidad:** Distribuir saldo de flotilla. **Reglas:** RN-TRA-001, RN-TRA-002.
**Origen:** DEC-003; secciones T/PDF consignadas en cada RN. **Dependencia:** BATCH 01 define contrato/validaciones sin ampliar la regla.

| Criterio | Escenario y resultado observable | Validación futura |
|---|---|---|
| CA-21.01-P | Encargado autorizado distribuye dentro de su grupo conservando total/procedencia. | POC-06 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-21.01-N | Distribución a cuenta ajena no autorizada o sin disponible no se realiza. | POC-06 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-21.01-L | Recarga directa permitida; atribución detallada de lotes sigue diseño candidato. | POC-06 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-21.01-C | Transferencias paralelas no gastan dos veces el mismo disponible. | POC-06 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |

### RF-21.02 — Determinar devolución al desafiliarse

**Estado:** Vigente. **Responsabilidad:** Determinar devolución al desafiliarse. **Reglas:** RN-TRA-003, RN-TRA-004, RN-TRA-006.
**Origen:** DEC-022; secciones T/PDF consignadas en cada RN. **Dependencia:** BATCH 01 define contrato/validaciones sin ampliar la regla.

| Criterio | Escenario y resultado observable | Validación futura |
|---|---|---|
| CA-21.02-P | Se identifica aporte de flotilla no consumido y no comprometido. | POC-06 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-21.02-N | Cálculo no toma saldo personal ni aporte consumido. | POC-06 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-21.02-L | Si no hay aporte libre no se devuelve importe inventado. | POC-06 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-21.02-C | Consumo/reserva simultánea no permite devolver fondos comprometidos. | POC-06 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |

### RF-21.03 — Ejecutar devolución preservando fondos

**Estado:** Vigente. **Responsabilidad:** Ejecutar devolución preservando fondos. **Reglas:** RN-TRA-002, RN-TRA-003, RN-TRA-004, RN-TRA-006.
**Origen:** DEC-022; secciones T/PDF consignadas en cada RN. **Dependencia:** BATCH 01 define contrato/validaciones sin ampliar la regla.

| Criterio | Escenario y resultado observable | Validación futura |
|---|---|---|
| CA-21.03-P | Devolución de aporte libre conserva total y saldo personal. | POC-06 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-21.03-N | No se duplica devolución por reintento. | POC-06 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-21.03-L | Modalidad retorno interno RN-TRA-005 sigue propuesta; no implica retiro efectivo. | POC-06 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-21.03-C | Desafiliación/transferencia/cobro concurrentes conservan balance. | POC-06 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |


## MOD-22 — Comisiones y reservas financieras

### RF-22.01 — Calcular comisión sobre precio pactado

**Estado:** Vigente. **Responsabilidad:** Calcular comisión sobre precio pactado. **Reglas:** RN-FIN-001.
**Origen:** DEC-010; secciones T/PDF consignadas en cada RN. **Dependencia:** BATCH 01 define contrato/validaciones sin ampliar la regla.

| Criterio | Escenario y resultado observable | Validación futura |
|---|---|---|
| CA-22.01-P | Precio Q15 al 5% genera Q0.75 de comisión. | BATCH 04/05; no requiere POC específica |
| CA-22.01-N | No se calcula sobre cantidad de recargas ni solo base mínima. | BATCH 04/05; no requiere POC específica |
| CA-22.01-L | Redondeo en fracciones distintas requiere PEN-06; no se fija regla nueva. | BATCH 04/05; no requiere POC específica |

**Concurrencia:** no se añade escenario específico distinto a autorización e invariantes transversales; diseño y pruebas de implementación posteriores.
### RF-22.02 — Reservar fondos al adjudicar

**Estado:** Vigente. **Responsabilidad:** Reservar fondos al adjudicar. **Reglas:** RN-FIN-002, RN-SAL-006.
**Origen:** DEC-019; secciones T/PDF consignadas en cada RN. **Dependencia:** BATCH 01 define contrato/validaciones sin ampliar la regla.

| Criterio | Escenario y resultado observable | Validación futura |
|---|---|---|
| CA-22.02-P | Importe de comisión queda comprometido a servicio adjudicado. | POC-06, POC-07 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-22.02-N | Fondos insuficientes no permiten confirmar reserva/adjudicación. | POC-06, POC-07 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-22.02-L | Reserva no equivale a comisión devengada. | POC-06, POC-07 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-22.02-C | Reintento no crea dos reservas por el mismo compromiso. | POC-06, POC-07 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |

### RF-22.03 — Aplicar cobro final idempotente

**Estado:** Vigente. **Responsabilidad:** Aplicar cobro final idempotente. **Reglas:** RN-FIN-003, RN-FIN-004.
**Origen:** DEC-019; secciones T/PDF consignadas en cada RN. **Dependencia:** BATCH 01 define contrato/validaciones sin ampliar la regla.

| Criterio | Escenario y resultado observable | Validación futura |
|---|---|---|
| CA-22.03-P | Finalización devenga cargo una sola vez aun con reclamo. | POC-06, POC-07 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-22.03-N | Repetición de cierre no duplica cargo. | POC-06, POC-07 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-22.03-L | Clasificación de cargo por incumplimiento sigue pendiente. | POC-06, POC-07 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-22.03-C | Cargo contra liberación concurrentes producen solo efecto válido. | POC-06, POC-07 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |

### RF-22.04 — Liberar reserva cuando corresponde

**Estado:** Vigente. **Responsabilidad:** Liberar reserva cuando corresponde. **Reglas:** RN-FIN-004, RN-CAN-002.
**Origen:** DEC-042; secciones T/PDF consignadas en cada RN. **Dependencia:** BATCH 01 define contrato/validaciones sin ampliar la regla.

| Criterio | Escenario y resultado observable | Validación futura |
|---|---|---|
| CA-22.04-P | Cancelación cliente que cumple regla libera compromiso una vez. | POC-06, POC-07 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-22.04-N | No se libera fondo ya consumido como si siguiera reservado. | POC-06, POC-07 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-22.04-L | Motivo/responsabilidad se resuelve según matriz sin cerrar pendientes. | POC-06, POC-07 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-22.04-C | Liberaciones duplicadas no aumentan disponible dos veces. | POC-06, POC-07 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |

### RF-22.05 — Evitar reserva antes de adjudicación

**Estado:** Vigente. **Responsabilidad:** Evitar reserva antes de adjudicación. **Reglas:** RN-FIN-005.
**Origen:** secciones T/PDF consignadas en cada RN. **Dependencia:** BATCH 01 define contrato/validaciones sin ampliar la regla.

| Criterio | Escenario y resultado observable | Validación futura |
|---|---|---|
| CA-22.05-P | Solicitud sin adjudicar conserva cero reserva y cero comisión. | POC-06 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-22.05-N | Oferta o contraoferta por sí sola no compromete comisión. | POC-06 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-22.05-L | Negociaciones múltiples no generan múltiples reservas. | POC-06 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-22.05-C | Solicitudes no adjudicadas paralelas no consumen saldo. | POC-06 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |

### RF-22.06 — Conservar condiciones comerciales del servicio

**Estado:** Vigente. **Responsabilidad:** Conservar condiciones comerciales del servicio. **Reglas:** RN-POL-004.
**Origen:** DEC-077, ratificada expresamente por el Product Owner en BATCH 00.4.2. **Dependencia:** diseño de contratos y permisos de BATCH 01; implementación no autorizada por esta entrega. PEN-16 conserva negociación abierta pendiente.

| Criterio | Escenario y resultado observable | Validación futura |
|---|---|---|
| CA-22.06-P | Servicio Q20 adjudicado bajo 5% conserva comisión Q1 aunque entre en vigor una nueva versión al 7%. | BATCH 04/05 tras diseño BATCH 01; no requiere POC adicional |
| CA-22.06-N | Una nueva tarifa o comisión no recalcula retroactivamente condiciones de un servicio ya adjudicado. | BATCH 04/05 tras diseño BATCH 01; no requiere POC adicional |
| CA-22.06-L | Momento de congelación y tratamiento de negociación abierta siguen pendientes en PEN-16; no se elige una regla por esta ratificación. | BATCH 04/05 tras diseño BATCH 01; no requiere POC adicional |
| CA-22.06-C | Cambio de política y adjudicación concurrentes deben conservar una única versión comercial por servicio; orden y contrato de frontera se precisan en BATCH 01. | BATCH 04/05 tras diseño BATCH 01; no requiere POC adicional |

## MOD-23 — Cancelaciones y penalizaciones

### RF-23.01 — Registrar cancelación cliente sin deuda

**Estado:** Vigente. **Responsabilidad:** Registrar cancelación cliente sin deuda. **Reglas:** RN-CAN-001, RN-CAN-004.
**Origen:** DEC-029, DEC-042; secciones T/PDF consignadas en cada RN. **Dependencia:** BATCH 01 define contrato/validaciones sin ampliar la regla.

| Criterio | Escenario y resultado observable | Validación futura |
|---|---|---|
| CA-23.01-P | Cancelación injustificada antes de inicio no genera deuda ni compensación económica MVP. | POC-06 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-23.01-N | No se añade penalización monetaria al cliente. | POC-06 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-23.01-L | Restricciones de comportamiento independientes; RF-23.02. | POC-06 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-23.01-C | Cancelación repetida no crea movimientos monetarios nuevos. | POC-06 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |

### RF-23.02 — Registrar conducta ante cancelación cliente

**Estado:** Vigente. **Responsabilidad:** Registrar conducta ante cancelación cliente. **Reglas:** RN-CAN-003, RN-CAL-002.
**Origen:** DEC-042, DEC-041, DEC-047; secciones T/PDF consignadas en cada RN. **Dependencia:** BATCH 01 define contrato/validaciones sin ampliar la regla.

| Criterio | Escenario y resultado observable | Validación futura |
|---|---|---|
| CA-23.02-P | Evento verificable queda disponible para evaluar advertencia/restricción. | POC-06 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-23.02-N | No se sanciona por reporte unilateral sin verificación. | POC-06 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-23.02-L | Umbrales/ventanas pendientes; no aplicar ejemplo 2–72 horas. | POC-06 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-23.02-C | Evento duplicado no cuenta dos veces. | POC-06 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |

### RF-23.03 — Solicitar liberación por cancelación cliente

**Estado:** Vigente. **Responsabilidad:** Solicitar liberación por cancelación cliente. **Reglas:** RN-CAN-002, RN-FIN-004.
**Origen:** DEC-042; secciones T/PDF consignadas en cada RN. **Dependencia:** BATCH 01 define contrato/validaciones sin ampliar la regla.

| Criterio | Escenario y resultado observable | Validación futura |
|---|---|---|
| CA-23.03-P | Cancelación injustificada válida solicita liberar reserva según RF-22.04. | POC-06 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-23.03-N | No se genera compensación al conductor en MVP. | POC-06 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-23.03-L | Responsabilidad o gracia controvertidas no se resuelven por suposición. | POC-06 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-23.03-C | Cancelación/cierre concurrentes no liberan y cobran mismos fondos. | POC-06 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |

### RF-23.04 — Cobrar equivalente comisión por cancelación conductor

**Estado:** Vigente. **Responsabilidad:** Cobrar equivalente comisión por cancelación conductor. **Reglas:** RN-CAN-005.
**Origen:** DEC-031, DEC-043; secciones T/PDF consignadas en cada RN. **Dependencia:** BATCH 01 define contrato/validaciones sin ampliar la regla.

| Criterio | Escenario y resultado observable | Validación futura |
|---|---|---|
| CA-23.04-P | Tras adjudicación cancelación/incumplimiento conductor carga equivalente comisión. | POC-06 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-23.04-N | No se añade monto fijo extra. | POC-06 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-23.04-L | No hay cargo antes de adjudicar por el solo hecho de negociar. | POC-06 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-23.04-C | Reintento de cancelación no duplica cargo. | POC-06 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |

### RF-23.05 — Conservar comisión ante emergencia conductor

**Estado:** Vigente. **Responsabilidad:** Conservar comisión ante emergencia conductor. **Reglas:** RN-CAN-006, RN-CAN-009.
**Origen:** DEC-044, DEC-049; secciones T/PDF consignadas en cada RN. **Dependencia:** BATCH 01 define contrato/validaciones sin ampliar la regla.

| Criterio | Escenario y resultado observable | Validación futura |
|---|---|---|
| CA-23.05-P | Emergencia permite interrumpir y registra cargo equivalente comisión conforme acuerdo vigente. | POC-06 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-23.05-N | No se libera automáticamente por emergencia ni se exige continuar conducción. | POC-06 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-23.05-L | Revisión jurídica/seguridad PEN-08; registro no resuelve exigibilidad legal. | POC-06 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-23.05-C | Doble aviso de emergencia no duplica cargo. | POC-06 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |

### RF-23.06 — Aplicar período de gracia configurable

**Estado:** Vigente con precisión pendiente. **Responsabilidad:** Aplicar período de gracia configurable. **Reglas:** RN-CAN-007.
**Origen:** DEC-034; secciones T/PDF consignadas en cada RN. **Dependencia:** PEN-13 y matriz de gracia.

| Criterio | Escenario y resultado observable | Validación futura |
|---|---|---|
| CA-23.06-P | Período configurado parte de referencia vigente 30 s. | BATCH 04/05; no requiere POC específica |
| CA-23.06-N | No se fija a otra duración por criterio editorial. | BATCH 04/05; no requiere POC específica |
| CA-23.06-L | Origen del cronómetro y frontera exacta pendientes BATCH 01; casos completos condicionados. | BATCH 04/05; no requiere POC específica |
| CA-23.06-C | Carrera temporizador/cancelación requiere contrato antes de implementar. | BATCH 04/05; no requiere POC específica |

### RF-23.07 — Restringir cancelación ordinaria según umbral ratificado

**Estado:** Vigente en principio. **Responsabilidad:** Restringir cancelación ordinaria según umbral ratificado. **Reglas:** RN-CAN-008.
**Origen:** DEC-049; secciones T/PDF consignadas en cada RN. **Dependencia:** PEN-07; BATCH 01.

| Criterio | Escenario y resultado observable | Validación futura |
|---|---|---|
| CA-23.07-P | Una vez ratificado umbral, cancelación ordinaria posterior se restringe. | BATCH 04/05; no requiere POC específica |
| CA-23.07-N | No se bloquea interrupción segura ni se presume PIN aprobado como umbral. | BATCH 04/05; no requiere POC específica |
| CA-23.07-L | Criterio condicionado: umbral exacto PEN-07. | BATCH 04/05; no requiere POC específica |
| CA-23.07-C | Resolución inicio/cancelación simultáneos pendiente de umbral. | BATCH 04/05; no requiere POC específica |

### RF-23.08 — Registrar interrupción segura

**Estado:** Vigente. **Responsabilidad:** Registrar interrupción segura. **Reglas:** RN-CAN-009, RN-VIA-002.
**Origen:** DEC-049; secciones T/PDF consignadas en cada RN. **Dependencia:** BATCH 01 define contrato/validaciones sin ampliar la regla.

| Criterio | Escenario y resultado observable | Validación futura |
|---|---|---|
| CA-23.08-P | Se permite registrar interrupción por seguridad/emergencia/desacuerdo. | POC-06 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-23.08-N | Sistema no obliga a continuar ni autoriza coerción de cobro. | POC-06 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-23.08-L | Precio íntegro/comisión de interrupción siguen contrato/legal pendientes. | POC-06 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-23.08-C | Incidente y transición simultáneos preservan evidencia. | POC-06 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |


## MOD-24 — Calificaciones y comportamiento

### RF-24.01 — Registrar calificación mutua

**Estado:** Vigente. **Responsabilidad:** Registrar calificación mutua. **Reglas:** RN-CAL-001.
**Origen:** DEC-040; secciones T/PDF consignadas en cada RN. **Dependencia:** BATCH 01 define contrato/validaciones sin ampliar la regla.

| Criterio | Escenario y resultado observable | Validación futura |
|---|---|---|
| CA-24.01-P | Cliente y conductor califican contraparte con estrellas 1–5 y comentario. | BATCH 04/05; no requiere POC específica |
| CA-24.01-N | Valor fuera de 1–5 se rechaza. | BATCH 04/05; no requiere POC específica |
| CA-24.01-L | 1 y 5 válidos; ventana/doble ciego siguen propuestas. | BATCH 04/05; no requiere POC específica |

**Concurrencia:** no se añade escenario específico distinto a autorización e invariantes transversales; diseño y pruebas de implementación posteriores.
### RF-24.02 — Evaluar reincidencia verificable

**Estado:** Vigente. **Responsabilidad:** Evaluar reincidencia verificable. **Reglas:** RN-CAL-002, RN-CAL-003.
**Origen:** DEC-041, DEC-047; secciones T/PDF consignadas en cada RN. **Dependencia:** BATCH 01 define contrato/validaciones sin ampliar la regla.

| Criterio | Escenario y resultado observable | Validación futura |
|---|---|---|
| CA-24.02-P | Eventos verificables alimentan advertencias/suspensiones progresivas. | POC-06 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-24.02-N | GPS aislado o acusación sola no se convierten en infracción probada. | POC-06 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-24.02-L | Escala definitiva depende de PEN-12, no inventar umbrales. | POC-06 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-24.02-C | Duplicado de evento no incrementa reincidencia dos veces. | POC-06 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |


## MOD-25 — Incidentes y soporte

### RF-25.01 — Registrar reporte privado con evidencia

**Estado:** Vigente. **Responsabilidad:** Registrar reporte privado con evidencia. **Reglas:** RN-INC-001.
**Origen:** DEC-040; secciones T/PDF consignadas en cada RN. **Dependencia:** BATCH 01 define contrato/validaciones sin ampliar la regla.

| Criterio | Escenario y resultado observable | Validación futura |
|---|---|---|
| CA-25.01-P | Participante reporta incidente y evidencia en contexto de servicio autorizado. | BATCH 04/05; no requiere POC específica |
| CA-25.01-N | Reporte no es público ni visible a tercero no facultado. | BATCH 04/05; no requiere POC específica |
| CA-25.01-L | Retención y tipos de evidencia se diseñan en BATCH 01. | BATCH 04/05; no requiere POC específica |
| CA-25.01-C | Reporte y cierre coexisten sin borrar comisión ni evidencia. | BATCH 04/05; no requiere POC específica |

### RF-25.02 — Someter controversia a revisión administrativa

**Estado:** Vigente. **Responsabilidad:** Someter controversia a revisión administrativa. **Reglas:** RN-INC-002, RN-CAL-003.
**Origen:** DEC-047; secciones T/PDF consignadas en cada RN. **Dependencia:** BATCH 01 define contrato/validaciones sin ampliar la regla.

| Criterio | Escenario y resultado observable | Validación futura |
|---|---|---|
| CA-25.02-P | Caso controvertido queda para revisión humana administrativa. | BATCH 04/05; no requiere POC específica |
| CA-25.02-N | No se resuelve como probado por declaración unilateral. | BATCH 04/05; no requiere POC específica |
| CA-25.02-L | Rol/campos/facultad de ajustar fondos son pendientes PER-P03/P04; no se conceden. | BATCH 04/05; no requiere POC específica |

**Concurrencia:** no se añade escenario específico distinto a autorización e invariantes transversales; diseño y pruebas de implementación posteriores.

## MOD-26 — Supervisión de flotillas

### RF-26.01 — Supervisar ubicación activa propia

**Estado:** Vigente. **Responsabilidad:** Supervisar ubicación activa propia. **Reglas:** RN-SUP-001, RN-GEO-001.
**Origen:** DEC-014; secciones T/PDF consignadas en cada RN. **Dependencia:** BATCH 01 define contrato/validaciones sin ampliar la regla.

| Criterio | Escenario y resultado observable | Validación futura |
|---|---|---|
| CA-26.01-P | Encargado consulta activos de su flotilla. | POC-04 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-26.01-N | No consulta activos de otro grupo. | POC-04 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-26.01-L | Ocultar datos cliente anterior sigue RF-13.06. | POC-04 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-26.01-C | Cambio afiliación no mantiene suscripción indebida. | POC-04 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |

### RF-26.02 — Consultar posición inactiva histórica

**Estado:** Vigente. **Responsabilidad:** Consultar posición inactiva histórica. **Reglas:** RN-SUP-001, RN-GEO-002.
**Origen:** DEC-014; secciones T/PDF consignadas en cada RN. **Dependencia:** BATCH 01 define contrato/validaciones sin ampliar la regla.

| Criterio | Escenario y resultado observable | Validación futura |
|---|---|---|
| CA-26.02-P | Encargado ve última posición fechada de inactivos propios. | POC-04 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-26.02-N | No se presenta como seguimiento en vivo. | POC-04 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-26.02-L | Historial detallado depende de retención/permiso BATCH 01. | POC-04 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |

**Concurrencia:** no se añade escenario específico distinto a autorización e invariantes transversales; diseño y pruebas de implementación posteriores.
### RF-26.03 — Consultar estadísticas de subordinados

**Estado:** Vigente. **Responsabilidad:** Consultar estadísticas de subordinados. **Reglas:** RN-SUP-003, RN-SUP-001.
**Origen:** secciones T/PDF consignadas en cada RN. **Dependencia:** BATCH 01 define contrato/validaciones sin ampliar la regla.

| Criterio | Escenario y resultado observable | Validación futura |
|---|---|---|
| CA-26.03-P | Se muestran ventas, horas, viajes, gráficos y estados individuales/generales de su grupo. | BATCH 04/05; no requiere POC específica |
| CA-26.03-N | No agrega datos privados de otra flotilla. | BATCH 04/05; no requiere POC específica |
| CA-26.03-L | Definición de horas/ventas se precisa en BATCH 01 sin inventar fórmula. | BATCH 04/05; no requiere POC específica |

**Concurrencia:** no se añade escenario específico distinto a autorización e invariantes transversales; diseño y pruebas de implementación posteriores.
### RF-26.04 — Retirar acceso operativo tras desafiliación

**Estado:** Vigente. **Responsabilidad:** Retirar acceso operativo tras desafiliación. **Reglas:** RN-SUP-002, RN-FLO-005.
**Origen:** secciones T/PDF consignadas en cada RN. **Dependencia:** BATCH 01 define contrato/validaciones sin ampliar la regla.

| Criterio | Escenario y resultado observable | Validación futura |
|---|---|---|
| CA-26.04-P | Exencargado pierde seguimiento del conductor desafiliado. | POC-04 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-26.04-N | Historial no autoriza seguimiento actual. | POC-04 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-26.04-L | No borrar pertenencia histórica autorizada. | POC-04 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| CA-26.04-C | Desafiliación y lectura/suscripción simultáneas no mantienen acceso en vivo. | POC-04 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |


## MOD-27 — Reportes y estadísticas

### RF-27.01 — Consultar reportes filtrados

**Estado:** Vigente. **Responsabilidad:** Consultar reportes filtrados. **Reglas:** RN-REP-001, RN-IAM-003.
**Origen:** secciones T/PDF consignadas en cada RN. **Dependencia:** BATCH 01 define contrato/validaciones sin ampliar la regla.

| Criterio | Escenario y resultado observable | Validación futura |
|---|---|---|
| CA-27.01-P | Usuario facultado obtiene historial, usuarios/proveedores/reviews/montos/viajes por municipio según su ámbito y período. | BATCH 04/05; no requiere POC específica |
| CA-27.01-N | Filtro no amplía permisos a flotilla ajena. | BATCH 04/05; no requiere POC específica |
| CA-27.01-L | Período sin datos no inventa viajes/ventas; desglose de perfiles pendiente. | BATCH 04/05; no requiere POC específica |

**Concurrencia:** no se añade escenario específico distinto a autorización e invariantes transversales; diseño y pruebas de implementación posteriores.
### RF-27.02 — Exportar datos autorizados

**Estado:** Vigente. **Responsabilidad:** Exportar datos autorizados. **Reglas:** RN-REP-002.
**Origen:** secciones T/PDF consignadas en cada RN. **Dependencia:** BATCH 01 define contrato/validaciones sin ampliar la regla.

| Criterio | Escenario y resultado observable | Validación futura |
|---|---|---|
| CA-27.02-P | Exportación contiene únicamente resultado autorizado de filtros. | BATCH 04/05; no requiere POC específica |
| CA-27.02-N | Petición de exportación sin permiso se rechaza en backend. | BATCH 04/05; no requiere POC específica |
| CA-27.02-L | Formato/columnas exactos BATCH 01; no asignar exportación general al encargado. | BATCH 04/05; no requiere POC específica |
| CA-27.02-C | Exportaciones simultáneas mantienen ámbitos separados. | BATCH 04/05; no requiere POC específica |


## MOD-28 — Administración y auditoría

### RF-28.01 — Modificar tarifa por administrador general autorizado

**Estado:** Vigente. **Responsabilidad:** Modificar tarifa por administrador general autorizado. **Reglas:** RN-ADM-001, RN-TAR-005.
**Origen:** DEC-035, DEC-093; secciones T/PDF consignadas en cada RN. **Dependencia:** BATCH 01 define contrato/validaciones sin ampliar la regla.

| Criterio | Escenario y resultado observable | Validación futura |
|---|---|---|
| CA-28.01-P | Administrador general autorizado establece base municipal del servicio. | BATCH 04/05; no requiere POC específica |
| CA-28.01-N | Encargado/conductor/cliente no cambia tarifa. | BATCH 04/05; no requiere POC específica |
| CA-28.01-L | Programación de vigencia DEC-081 ratificada; contrato temporal se precisa en BATCH 01 y negociación abierta sigue PEN-16. | BATCH 04/05; no requiere POC específica |

**Concurrencia:** no se añade escenario específico distinto a autorización e invariantes transversales; diseño y pruebas de implementación posteriores.
### RF-28.02 — Modificar comisión por administrador general autorizado

**Estado:** Vigente. **Responsabilidad:** Modificar comisión por administrador general autorizado. **Reglas:** RN-ADM-002, RN-FIN-001.
**Origen:** DEC-035, DEC-010; secciones T/PDF consignadas en cada RN. **Dependencia:** BATCH 01 define contrato/validaciones sin ampliar la regla.

| Criterio | Escenario y resultado observable | Validación futura |
|---|---|---|
| CA-28.02-P | Administrador general autorizado establece comisión configurable. | BATCH 04/05; no requiere POC específica |
| CA-28.02-N | Actor sin facultad no altera porcentaje. | BATCH 04/05; no requiere POC específica |
| CA-28.02-L | No habilita porcentaje nuevo por ejemplo ilustrativo 7%. | BATCH 04/05; no requiere POC específica |

**Concurrencia:** no se añade escenario específico distinto a autorización e invariantes transversales; diseño y pruebas de implementación posteriores.
### RF-28.03 — Conservar trazabilidad administrativa

**Estado:** Vigente. **Responsabilidad:** Conservar trazabilidad administrativa. **Reglas:** RN-ADM-003.
**Origen:** secciones T/PDF consignadas en cada RN. **Dependencia:** BATCH 01 define contrato/validaciones sin ampliar la regla.

| Criterio | Escenario y resultado observable | Validación futura |
|---|---|---|
| CA-28.03-P | Acción administrativa autorizada queda trazable. | BATCH 04/05; no requiere POC específica |
| CA-28.03-N | Actor no autorizado no altera operación ajena ni borra rastro por permiso supuesto. | BATCH 04/05; no requiere POC específica |
| CA-28.03-L | DEC-079 ratifica auditoría de modificaciones de políticas; permisos/retención/contrato técnico se precisan en BATCH 01. | BATCH 04/05; no requiere POC específica |

**Concurrencia:** no se añade escenario específico distinto a autorización e invariantes transversales; diseño y pruebas de implementación posteriores.
### RF-28.04 — Resolver políticas mediante motor de configuración

**Estado:** Vigente. **Responsabilidad:** Resolver políticas mediante motor de configuración. **Reglas:** RN-POL-001.
**Origen:** DEC-074, ratificada expresamente por el Product Owner en BATCH 00.4.2. **Dependencia:** diseño de contratos y permisos de BATCH 01; implementación no autorizada por esta entrega.

| Criterio | Escenario y resultado observable | Validación futura |
|---|---|---|
| CA-28.04-P | Motor resuelve parámetros de negocio configurables admitidos por el sistema y permite identificar la configuración aplicada. | BATCH 04/05 tras diseño BATCH 01; no requiere POC adicional |
| CA-28.04-N | Motor no ejecuta reglas arbitrarias ni habilita operaciones fuera del alcance implementado. | BATCH 04/05 tras diseño BATCH 01; no requiere POC adicional |
| CA-28.04-L | Cambiar un parámetro fuera de límites soportados requiere cambio formal de código/diseño; esquema y límites técnicos se precisan en BATCH 01. | BATCH 04/05 tras diseño BATCH 01; no requiere POC adicional |

**Concurrencia:** contrato de modificación/configuración simultánea en BATCH 01; se conservan autorización, versiones e historia, sin fijar resolución no acordada.

### RF-28.05 — Resolver configuración por ámbito

**Estado:** Vigente. **Responsabilidad:** Resolver configuración por ámbito. **Reglas:** RN-POL-002.
**Origen:** DEC-075, ratificada expresamente por el Product Owner en BATCH 00.4.2. **Dependencia:** diseño de contratos y permisos de BATCH 01; implementación no autorizada por esta entrega.

| Criterio | Escenario y resultado observable | Validación futura |
|---|---|---|
| CA-28.05-P | Para un parámetro con valores definidos en los tres ámbitos, prevalece municipio+tipo de servicio sobre municipio y este sobre global. | BATCH 04/05 tras diseño BATCH 01; no requiere POC adicional |
| CA-28.05-N | Valor específico de un municipio o servicio no afecta solicitudes de otro ámbito. | BATCH 04/05 tras diseño BATCH 01; no requiere POC adicional |
| CA-28.05-L | Cuando no existe valor específico se evalúa el siguiente ámbito definido; caso sin configuración aplicable y validaciones de compatibilidad se precisan en BATCH 01. | BATCH 04/05 tras diseño BATCH 01; no requiere POC adicional |

**Concurrencia:** contrato de modificación/configuración simultánea en BATCH 01; se conservan autorización, versiones e historia, sin fijar resolución no acordada.

### RF-28.06 — Versionar políticas y tarifas

**Estado:** Vigente. **Responsabilidad:** Versionar políticas y tarifas. **Reglas:** RN-POL-003.
**Origen:** DEC-076, ratificada expresamente por el Product Owner en BATCH 00.4.2. **Dependencia:** diseño de contratos y permisos de BATCH 01; implementación no autorizada por esta entrega.

| Criterio | Escenario y resultado observable | Validación futura |
|---|---|---|
| CA-28.06-P | Modificación aprobada crea versión identificable y mantiene accesible la referencia histórica de la versión anterior. | BATCH 04/05 tras diseño BATCH 01; no requiere POC adicional |
| CA-28.06-N | Editar condiciones vigentes no sobrescribe la versión histórica usada por un servicio adjudicado. | BATCH 04/05 tras diseño BATCH 01; no requiere POC adicional |
| CA-28.06-L | Cambios simultáneos deben conservar versiones inequívocas sin perder la historia; numeración, control de conflicto y contrato se precisan en BATCH 01. | BATCH 04/05 tras diseño BATCH 01; no requiere POC adicional |

**Concurrencia:** contrato de modificación/configuración simultánea en BATCH 01; se conservan autorización, versiones e historia, sin fijar resolución no acordada.

### RF-28.07 — Vincular servicio con condiciones comerciales históricas

**Estado:** Vigente. **Responsabilidad:** Vincular servicio con condiciones comerciales históricas. **Reglas:** RN-POL-004.
**Origen:** DEC-077, ratificada expresamente por el Product Owner en BATCH 00.4.2. **Dependencia:** diseño de contratos y permisos de BATCH 01; implementación no autorizada por esta entrega. PEN-16 conserva negociación abierta pendiente.

| Criterio | Escenario y resultado observable | Validación futura |
|---|---|---|
| CA-28.07-P | Servicio adjudicado permite recuperar condiciones comerciales y versión aplicadas para reproducir su comisión pactada. | BATCH 04/05 tras diseño BATCH 01; no requiere POC adicional |
| CA-28.07-N | No se reemplaza la referencia comercial histórica por la configuración actual al consultar el servicio. | BATCH 04/05 tras diseño BATCH 01; no requiere POC adicional |
| CA-28.07-L | Conservación histórica no resuelve cuándo se congela una negociación aún abierta; PEN-16 permanece pendiente. | BATCH 04/05 tras diseño BATCH 01; no requiere POC adicional |

**Concurrencia:** contrato de modificación/configuración simultánea en BATCH 01; se conservan autorización, versiones e historia, sin fijar resolución no acordada.

### RF-28.08 — Controlar activación progresiva mediante Feature Flags

**Estado:** Vigente. **Responsabilidad:** Controlar activación progresiva mediante Feature Flags. **Reglas:** RN-POL-005.
**Origen:** DEC-078, ratificada expresamente por el Product Owner en BATCH 00.4.2. **Dependencia:** diseño de contratos y permisos de BATCH 01; implementación no autorizada por esta entrega.

| Criterio | Escenario y resultado observable | Validación futura |
|---|---|---|
| CA-28.08-P | Una capacidad ya implementada puede habilitarse progresivamente según flag configurado en su ámbito autorizado. | BATCH 04/05 tras diseño BATCH 01; no requiere POC adicional |
| CA-28.08-N | Un flag no crea código inexistente, no amplía permisos y no habilita funcionalidades excluidas del MVP. | BATCH 04/05 tras diseño BATCH 01; no requiere POC adicional |
| CA-28.08-L | Límites de activación y tratamiento de servicios en curso se precisan en BATCH 01; no se altera su condición comercial histórica por alternar un flag. | BATCH 04/05 tras diseño BATCH 01; no requiere POC adicional |

**Concurrencia:** contrato de modificación/configuración simultánea en BATCH 01; se conservan autorización, versiones e historia, sin fijar resolución no acordada.

### RF-28.09 — Auditar modificaciones de políticas

**Estado:** Vigente. **Responsabilidad:** Auditar modificaciones de políticas. **Reglas:** RN-POL-006.
**Origen:** DEC-079, ratificada expresamente por el Product Owner en BATCH 00.4.2. **Dependencia:** diseño de contratos y permisos de BATCH 01; implementación no autorizada por esta entrega.

| Criterio | Escenario y resultado observable | Validación futura |
|---|---|---|
| CA-28.09-P | Cada modificación de política conserva autor, fecha, motivo, valores anteriores/nuevos y vigencia, vinculados a versión y ámbito afectados. | BATCH 04/05 tras diseño BATCH 01; no requiere POC adicional |
| CA-28.09-N | Un cambio no se considera trazable si no permite identificar quién lo realizó y qué valores modificó; no se concede a cualquier rol acceso a la auditoría. | BATCH 04/05 tras diseño BATCH 01; no requiere POC adicional |
| CA-28.09-L | Retención y permisos de consulta siguen BATCH 01/PER-P07; cambios sucesivos deben poder distinguirse sin borrar el rastro anterior. | BATCH 04/05 tras diseño BATCH 01; no requiere POC adicional |

**Concurrencia:** contrato de modificación/configuración simultánea en BATCH 01; se conservan autorización, versiones e historia, sin fijar resolución no acordada.

### RF-28.10 — Aplicar procedimiento formal de gestión de cambios

**Estado:** Vigente. **Responsabilidad:** Aplicar procedimiento formal de gestión de cambios. **Reglas:** RN-POL-007.
**Origen:** DEC-080, ratificada expresamente por el Product Owner en BATCH 00.4.2. **Dependencia:** diseño de contratos y permisos de BATCH 01; implementación no autorizada por esta entrega.

| Criterio | Escenario y resultado observable | Validación futura |
|---|---|---|
| CA-28.10-P | Cambio registra solicitud, impacto, aprobación, plan de aplicación/reversión, validaciones y actualización documental según el procedimiento de 15-GESTION-CAMBIOS.md. | BATCH 04/05 tras diseño BATCH 01; no requiere POC adicional |
| CA-28.10-N | Propuesta no aprobada o edición documental no reemplaza por sí misma una regla de negocio vigente. | BATCH 04/05 tras diseño BATCH 01; no requiere POC adicional |
| CA-28.10-L | Un cambio estructural requiere rama/revisión/pruebas/despliegue en su etapa autorizada; RC3 solo documenta y no ejecuta implementación. | BATCH 04/05 tras diseño BATCH 01; no requiere POC adicional |

**Concurrencia:** contrato de modificación/configuración simultánea en BATCH 01; se conservan autorización, versiones e historia, sin fijar resolución no acordada.

### RF-28.11 — Programar entrada en vigor de políticas

**Estado:** Vigente. **Responsabilidad:** Programar entrada en vigor de políticas. **Reglas:** RN-POL-008.
**Origen:** DEC-081, ratificada expresamente por el Product Owner en BATCH 00.4.2. **Dependencia:** diseño de contratos y permisos de BATCH 01; implementación no autorizada por esta entrega.

| Criterio | Escenario y resultado observable | Validación futura |
|---|---|---|
| CA-28.11-P | Una versión aprobada puede registrar fecha de entrada en vigor; antes de ella no sustituye la vigente y desde ella aplica a nuevas operaciones según contrato temporal. | BATCH 04/05 tras diseño BATCH 01; no requiere POC adicional |
| CA-28.11-N | Programar una versión no altera condiciones históricas de servicios ya adjudicados ni habilita versión no aprobada. | BATCH 04/05 tras diseño BATCH 01; no requiere POC adicional |
| CA-28.11-L | Zona horaria, precisión, cambios simultáneos y operaciones en la frontera temporal se precisan en BATCH 01; negociación abierta permanece PEN-16. | BATCH 04/05 tras diseño BATCH 01; no requiere POC adicional |

**Concurrencia:** contrato de modificación/configuración simultánea en BATCH 01; se conservan autorización, versiones e historia, sin fijar resolución no acordada.

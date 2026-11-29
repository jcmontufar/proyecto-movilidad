# Alcance del producto

**Proyecto:** proyecto-movilidad · **BATCH:** 00.6.4 · **Versión:** v1.0-RC4 candidata para aprobación documental y diseño posterior.
**Fecha:** 27 de noviembre de 2026 (Guatemala). **Estado:** revisión del Product Owner y auditoría técnica de Codex pendientes.

Fuentes: TRANSFERENCIA-BATCH-00.md (27/11/2026, síntesis consolidada) y prototipo.pdf (4 páginas). Última decisión explícita prevalece. Los criterios describen verificaciones futuras; no acreditan implementación ni pruebas ejecutadas.

La lista final sustituye la lista provisional de 24 módulos. Los siguientes criterios son una base de redacción verificable para Work, no pruebas ejecutadas ni decisiones nuevas.

| ID | Módulo | Resultado verificable |
|---|---|---|
| MOD-01 | Autenticación e identidad | Sesión persistente; verificación de identidad según rol; sesión inválida rechazada |
| MOD-02 | Roles y permisos | Acceso no autorizado y acceso cruzado entre flotillas rechazados |
| MOD-03 | Gestión de clientes | Registro y actualización de perfil; restricciones aplicadas en backend |
| MOD-04 | Gestión de conductores | Datos y documentación privada; conductor no aprobado no opera |
| MOD-05 | Gestión de vehículos | Registro y aprobación; capacidad y autorización municipal comprobadas |
| MOD-06 | Asignaciones y jornadas | Sin doble asignación operativa de conductor ni vehículo; desconexión detiene GPS |
| MOD-07 | Municipios y cobertura | Solicitud municipal fuera de territorio autorizado rechazada |
| MOD-08 | Flotillas y afiliaciones | Invitación aceptada; una afiliación activa; historial preservado |
| MOD-09 | Tarifas y precios mínimos | Mínimo por persona/bulto; oferta inferior rechazada; sin recargo automático por distancia |
| MOD-10 | Solicitudes de servicios | Origen, destino, cantidad y oferta válidos; distribución a conductores activos elegibles |
| MOD-11 | Negociación bidireccional | Contraofertas versionadas; expiración validada; ofertas de competidores privadas |
| MOD-12 | Asignación de servicios | Adjudicación exclusiva y reserva financiera atómica |
| MOD-13 | Reservas consecutivas | Un servicio actual y máximo uno siguiente; ETA incluye espera real |
| MOD-14 | Viajes de pasajeros | PIN válido del servicio para iniciar; cierre y comisión sin duplicados |
| MOD-15 | Encomiendas y devoluciones | Pagador acordado; PIN entrega; devolución y costo adicional registrados |
| MOD-16 | Geolocalización y seguimiento | GPS activo; última ubicación identificada como histórica; acceso autorizado |
| MOD-17 | Comunicación y chat | Solo participantes autorizados; voz y llamadas diferidas |
| MOD-18 | Notificaciones | Eventos notificados; recuperación de estado desde API si push falla |
| MOD-19 | Cuentas de saldo | Trazabilidad de procedencia, disponible y reservado; no doble gasto |
| MOD-20 | Recargas y pasarela de pagos | Q25 mínimo individual; confirmación servidor a servidor; webhook idempotente |
| MOD-21 | Transferencias y devolución de fondos | Transferencia conserva total; devolución solo aporte no consumido de flotilla |
| MOD-22 | Comisiones y reservas financieras | Comisión configurada congelada por servicio; cargo/liberación idempotentes |
| MOD-23 | Cancelaciones y penalizaciones | Cliente sin deuda; conductor cancela y se cobra equivalente a comisión |
| MOD-24 | Calificaciones y comportamiento | Estrellas mutuas y eventos verificables; advertencias y suspensiones |
| MOD-25 | Incidentes y soporte | Reporte privado, evidencia y revisión administrativa |
| MOD-26 | Supervisión de flotillas | Activos en vivo, inactivos última posición, estadísticas individuales y generales |
| MOD-27 | Reportes y estadísticas | Filtros por municipio/flotilla/período y exportación con permisos |
| MOD-28 | Administración y auditoría | Solo administrador autorizado modifica políticas; trazabilidad de acciones |

Fuera del MVP: transporte intermunicipal a la carta (autos, microbuses, buses), llamadas IP, notas de voz, compras por encargo, cobro del valor de mercancías, retiros de efectivo, viajes programados para fechas futuras. No confundir reserva consecutiva con viaje programado. Cliente Android/iOS y web/PWA; conductor Android/iOS compilados; encargado y administración web responsiva.

## Límites y aprobación

Los 28 módulos representan capacidades funcionales, no 28 despliegues. Cliente: Android/iOS y web/PWA; conductor: Android/iOS compilados; encargado y administración: web responsiva. No aprobar una funcionalidad por aparecer como propuesta en la fuente. El alcance territorial tuc-tuc es el municipio asignado; la política de rutas que atraviesan otro municipio continúa pendiente.

BATCH 00.4 produce exclusivamente documentación. Diseño detallado en BATCH 01; ejecución de POC en BATCH 02; implementación posterior conforme [roadmap](14-ROADMAP.md).


## Revisión de impacto RC3 — actualiza la nota de BATCH 00.4.1

Se conservan literalmente los 28 IDs/nombres/resultados de la tabla de módulos. RF-MM queda alias histórico; RF-MM.OO identifica operación dentro del mismo módulo. MOD-22 describe comisión conservada por servicio como objetivo consolidado, y su conservación/snapshot DEC-077 está ratificada (RF-22.06). DEC-074–081 ratifican motor, configuración por ámbito, versiones, condiciones históricas, flags, auditoría, cambios y vigencia programada dentro de MOD-22/MOD-28 existentes; no crean módulos ni habilitan funciones fuera del alcance. BATCH 01 define contratos y permisos detallados; la negociación abierta conserva política desde publicación de solicitud vigente por DEC-097; contratos técnicos y condiciones indicados siguen pendientes.


## Precisión RC4 dentro de los 28 módulos existentes

DEC-094–157 no añaden módulos ni aplicaciones: precisan finanzas, cancelación, afiliación, PIN, privacidad, encomiendas y disciplina ya presentes. Capacidad pasajeros: menor entre cuatro y capacidad legal/homologada/segura, piloto excluido. Bloqueo ordinario por proximidad/plazo, llegada real distinta de radio; asistencia y seguridad preservadas. Devolución estándar informada 50% y siete minutos no autoriza cobrar mercancía, deuda automática o retiro de efectivo. Las siete POC siguen pendientes; RC4 candidata no inicia BATCH 01 ni producción.

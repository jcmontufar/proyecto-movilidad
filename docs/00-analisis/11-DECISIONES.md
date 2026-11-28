# Registro de decisiones DEC-001–DEC-093

**Proyecto:** proyecto-movilidad · **BATCH:** 00.4.2 · **Versión:** v1.0-RC3 candidata para auditoría técnica de Codex.
**Fecha:** 27 de noviembre de 2026 (Guatemala). Fuentes: TRANSFERENCIA-BATCH-00.md y prototipo.pdf. No implementado; criterios y metas no son pruebas ejecutadas.

Estados: V = vigente; S = sustituida total o parcialmente; P = pendiente expresamente; C = candidato condicionado; D = definido/propuesto por asistente, no tratar como aprobación individual inequívoca. La numeración se conserva incluso cuando una decisión se refina. Los textos son síntesis fieles, no citas literales.

| ID | Decisión registrada | Estado y precisión |
|---|---|---|
| DEC-001 | PostgreSQL + PostGIS | V |
| DEC-002 | Conductores independientes y afiliados | V |
| DEC-003 | Cuenta de flotilla para distribuir saldo y recargas directas | V |
| DEC-004 | Conductor puede utilizar distintos vehículos mediante asignaciones | V |
| DEC-005 | Vehículo puede ser utilizado por distintos conductores en turnos diferentes | V |
| DEC-006 | Precio sugerido por tarifa base y distancia municipal | S: DEC-082–093 eliminan recargo automático por distancia en tuc-tuc |
| DEC-007 | Negociación bidireccional | V |
| DEC-008 | Encomiendas dentro del MVP | V |
| DEC-009 | Pasarela de pagos desde lanzamiento | V; proveedor condicionado |
| DEC-010 | Comisión inicial 5% configurable | V |
| DEC-011 | Cliente paga en efectivo directamente al conductor | V |
| DEC-012 | Tuc-tuc exclusivamente dentro de municipio asignado | V |
| DEC-013 | Transporte intermunicipal posterior al MVP | V |
| DEC-014 | Seguimiento activo y última ubicación de inactivos | V |
| DEC-015 | Afiliación por invitación del encargado y aceptación del conductor | V |
| DEC-016 | Una flotilla activa por conductor | V |
| DEC-017 | Registro de vehículos por independientes y encargados con aprobación administrativa | V |
| DEC-018 | Inicio de viaje por PIN del pasajero | V |
| DEC-019 | Reserva de comisión al adjudicar y cobro al finalizar | V; excepciones DEC-031,043,044 |
| DEC-020 | Quién absorbe costo pasarela | P: estudio financiero |
| DEC-021 | Recarga mínima individual Q25 | V |
| DEC-022 | Devolver saldo no consumido atribuible a flotilla al desafiliarse | V |
| DEC-023 | Encomienda pagada por remitente o destinatario según acuerdo | V |
| DEC-024 | Entrega de encomienda mediante PIN destinatario | V |
| DEC-025 | Penalizaciones económicas según etapa del servicio | S: refinadas por DEC-029,042–044; no deuda cliente ni cargo extra conductor |
| DEC-026 | Precio mínimo obligatorio configurable por municipio | V; fórmula actual DEC-082–093 |
| DEC-027 | App conductor Android e iOS desde lanzamiento | V |
| DEC-028 | Consumir saldo de flotilla antes que personal | V |
| DEC-029 | Cliente: restricciones de cuenta sin deuda | V |
| DEC-030 | Conductor recibe penalización cliente descontando comisión si existe cobro | S: DEC-042 sin compensación económica MVP |
| DEC-031 | Mantener cobro de comisión ante incumplimiento del conductor | V |
| DEC-032 | Compensación al cliente cuando conductor incumple | P |
| DEC-033 | Montos fijos configurables por municipio y etapa | S parcial: no activar penalización adicional incompatible con DEC-043; posibles políticas futuras pendientes |
| DEC-034 | Período de gracia de 30 segundos configurable | V |
| DEC-035 | Solo administrador general autorizado establece tarifas y comisiones | V |
| DEC-036 | Conductor puede reservar siguiente servicio | V |
| DEC-037 | Destinatario de encomienda no requiere cuenta | V |
| DEC-038 | Remitente comparte PIN; SMS opcional | V |
| DEC-039 | Devolución de encomienda con costo adicional acordado y registrado | V |
| DEC-040 | Calificación mutua y reportes privados | V |
| DEC-041 | Advertencias y suspensiones temporales por reincidencia | V |
| DEC-042 | Cliente cancela injustificadamente: liberar reserva, advertencias/restricciones, sin compensación económica MVP | V |
| DEC-043 | Incumplimiento conductor: cobrar únicamente equivalente a comisión | V |
| DEC-044 | Cancelación conductor por emergencia: cobrar siempre comisión | V; seguridad y revisión jurídica pendientes |
| DEC-045 | Máximo un servicio en ejecución y siguiente reservado | V |
| DEC-046 | Recibir solicitudes consecutivas durante cualquier momento del servicio actual estando activo | V; no umbral de 5 minutos |
| DEC-047 | Suspensiones progresivas automáticas para eventos verificables; revisión administrativa en controversias | V |
| DEC-048 | No mostrar estado ocupado/disponible durante negociación | V; ETA honesto y privacidad |
| DEC-049 | Restringir cancelación ordinaria cliente después del inicio | V en principio; PIN como umbral recomendado por asistente, confirmar formalmente; interrupción segura siempre posible |
| DEC-050 | Apps cliente y conductor React Native + Expo compiladas | V |
| DEC-051 | Web Next.js + React incluyendo PWA cliente | V |
| DEC-052 | Backend NestJS + Node.js + TypeScript | V |
| DEC-053 | Supabase PostgreSQL, PostGIS, Auth, Storage, Realtime | V |
| DEC-054 | Google Maps Platform | C: aprobado sujeto a validación local |
| DEC-055 | Recurrente primer candidato | C: sujeto a aprobación comercial |
| DEC-056 | Monorepo pnpm + Turborepo | V |
| DEC-057 | Municipio piloto Quezaltepeque, Chiquimula | V; sustituye Ipala/Esquipulas |
| DEC-058 | Seis POC obligatorias | V; ampliado por DEC-072 |
| DEC-059 | Monolito modular evolutivo | V |
| DEC-060 | Escalabilidad horizontal con instancias stateless | V |
| DEC-061 | Dominios mediante DDD | V |
| DEC-062 | Arquitectura hexagonal en dominios complejos | V |
| DEC-063 | Comunicación interna por contratos y eventos | V |
| DEC-064 | Transactional Outbox para eventos críticos | V |
| DEC-065 | Workers independientes para tareas asíncronas | V |
| DEC-066 | Segmentación operativa por municipio | V |
| DEC-067 | PostgreSQL centralizado nacional inicialmente | V |
| DEC-068 | Extracción progresiva de microservicios según métricas | V |
| DEC-069 | Redis cuando demanda lo justifique | V; no obligatorio piloto |
| DEC-070 | Docker para backend y workers | V |
| DEC-071 | Adaptadores para integraciones externas | V |
| DEC-072 | POC-07 escalabilidad | V |
| DEC-073 | Nombre provisional proyecto-movilidad | V; nombre comercial posterior |
| DEC-074 | Motor de configuración de políticas de negocio | V: ratificada expresamente por el Product Owner en BATCH 00.4.2 |
| DEC-075 | Configuraciones globales, municipales y tipo de servicio | V: ratificada expresamente por el Product Owner en BATCH 00.4.2 |
| DEC-076 | Versionamiento de políticas y tarifas | V: ratificada expresamente por el Product Owner en BATCH 00.4.2 |
| DEC-077 | Conservación de condiciones comerciales históricas | V: ratificada expresamente por el Product Owner en BATCH 00.4.2 |
| DEC-078 | Feature Flags para activación progresiva | V: ratificada expresamente por el Product Owner en BATCH 00.4.2 |
| DEC-079 | Auditoría de modificaciones de políticas | V: ratificada expresamente por el Product Owner en BATCH 00.4.2 |
| DEC-080 | Procedimiento formal de gestión de cambios | V: ratificada expresamente por el Product Owner en BATCH 00.4.2 |
| DEC-081 | Fechas programadas de entrada en vigor | V: ratificada expresamente por el Product Owner en BATCH 00.4.2 |
| DEC-082 | Tarifa municipal pasajeros por persona | V |
| DEC-083 | Tarifa municipal encomiendas por paquete, bolsa o bulto | V |
| DEC-084 | Tarifa base de referencia Q4 por persona | V como referencia, no tarifa municipal validada |
| DEC-085 | Tarifa base Q4 por bulto | V como referencia configurable |
| DEC-086 | Transporte privado por flete completo | V futuro |
| DEC-087 | Capacidad como criterio de selección de transporte privado | V futuro |
| DEC-088 | Tarifas diferenciadas por categoría de transporte privado | V futuro |
| DEC-089 | Patrón Strategy para modelos tarifarios | V: propuesta ratificada en cierre tarifario |
| DEC-090 | Eliminar recargos automáticos por distancia en mototaxis | V ambos servicios, aprobación final |
| DEC-091 | Negociación libre desde precio mínimo obligatorio | V |
| DEC-092 | Distancia y duración como información de apoyo | V |
| DEC-093 | Tarifas independientes por municipio y tipo de servicio | V |

## Precedencia y alcance del registro

Se conserva el registro completo de identificadores DEC-001–093, los MOD-01–28 y POC-01–07, y lista de 18 archivos. Las decisiones DEC-020 y DEC-032 son pendientes, no aprobaciones de una política concreta. DEC-006 queda sustituida por DEC-082–093. DEC-025/030/033 se refinan por DEC-042–044. La propuesta de mostrar estado ocupado y umbral de 5 minutos para reservas queda sustituida por DEC-046/048. La opción de liberar comisión por emergencia del conductor queda sustituida por DEC-044. Las propuestas Ipala/Esquipulas quedan sustituidas por DEC-057. Next.js como backend inicial queda sustituido por NestJS DEC-052. Las seis POC iniciales se amplían a siete. No se verifica viabilidad jurídica, capacidad productiva, tarifas vigentes ni resultados POC con este documento. Este archivo sintetiza el historial visible y el PDF; no contiene reproducción literal íntegra de todos los mensajes, diagramas o simuladores.

DEC-074–081 cambian de D a V por ratificación expresa del Product Owner en el mandato BATCH 00.4.2. La transferencia y RC2 conservan valor histórico; esta aprobación posterior prevalece únicamente para estas ocho decisiones. DEC-020 y DEC-032 siguen pendientes. DEC-054 y DEC-055 son candidatos condicionados. DEC-084/085 no prueban tarifa real autorizada. DEC-049 aprueba restricción en principio, no literalmente el umbral PIN.

Fuentes no equivalen a exportación textual del historial: la transferencia es una síntesis fiel declarada por su autor. No reconstruir citas ni añadir DEC-094 para cerrar un vacío. Cambios posteriores mediante [gestión de cambios](15-GESTION-CAMBIOS.md).


## Trazabilidad RC2: DEC/T → RN → RF → CA → validación

Cada fila reúne relaciones explícitas; no es un producto cartesiano: el origen de cada RN se consulta en su fila de 05. Las RN citadas por cada RF en 06 y sus CA se usan como fuente única para esta vista. Fuentes T/PDF sin DEC no reciben números inventados. Relación POC es validación técnica parcial según 13; aceptación funcional completa en BATCH 04/05. Una propuesta requiere ratificación antes de aceptación operativa.

| Origen DEC (o T/PDF) | RN relacionadas | RF / estado | CA definidos | POC / validación |
|---|---|---|---|---|
| T §1; PDF p.3 | RN-IAM-001 | RF-01.01 — Vigente | CA-01.01-P, CA-01.01-N, CA-01.01-L | POC-01 parcial; BATCH 04/05 |
| T §3 MOD-01 | RN-IAM-002 | RF-01.02 — Vigente | CA-01.02-P, CA-01.02-N, CA-01.02-L, CA-01.02-C | POC-04 parcial; BATCH 04/05 |
| T §1,3 MOD-02; PDF p.3 | RN-IAM-003 | RF-02.01 — Vigente | CA-02.01-P, CA-02.01-N, CA-02.01-L | POC-04 parcial; BATCH 04/05 |
| T §1,3 MOD-02; PDF p.3; T §4 Flotillas/GPS | RN-IAM-003, RN-SUP-001 | RF-02.02 — Vigente | CA-02.02-P, CA-02.02-N, CA-02.02-L, CA-02.02-C | POC-04 parcial; BATCH 04/05 |
| T §1,3 MOD-03; PDF p.2 | RN-CLI-001 | RF-03.01 — Vigente | CA-03.01-P, CA-03.01-N, CA-03.01-L | Sin POC específica; BATCH 04/05 |
| T §1,3 MOD-03; PDF p.2; T §1,3 MOD-02; PDF p.3 | RN-CLI-001, RN-IAM-003 | RF-03.02 — Vigente | CA-03.02-P, CA-03.02-N, CA-03.02-L | Sin POC específica; BATCH 04/05 |
| DEC-029; T §3 MOD-03 | RN-CLI-002 | RF-03.03 — Vigente | CA-03.03-P, CA-03.03-N, CA-03.03-L, CA-03.03-C | Sin POC específica; BATCH 04/05 |
| T §1,3 MOD-04; PDF pp.1–2 | RN-CON-001 | RF-04.01 — Vigente | CA-04.01-P, CA-04.01-N, CA-04.01-L | Sin POC específica; BATCH 04/05 |
| T §3 MOD-04 | RN-CON-002 | RF-04.02 — Vigente | CA-04.02-P, CA-04.02-N, CA-04.02-L, CA-04.02-C | Sin POC específica; BATCH 04/05 |
| T §1,3 MOD-04; PDF pp.1–2; T §1,3 MOD-02; PDF p.3 | RN-CON-001, RN-IAM-003 | RF-04.03 — Vigente | CA-04.03-P, CA-04.03-N, CA-04.03-L | POC-04 parcial; BATCH 04/05 |
| DEC-017 | RN-VEH-001 | RF-05.01 — Vigente | CA-05.01-P, CA-05.01-N, CA-05.01-L | Sin POC específica; BATCH 04/05 |
| DEC-017 | RN-VEH-002 | RF-05.02 — Vigente | CA-05.02-P, CA-05.02-N, CA-05.02-L | Sin POC específica; BATCH 04/05 |
| T §3 MOD-05; T §4 Solicitudes | RN-VEH-003 | RF-05.03 — Vigente | CA-05.03-P, CA-05.03-N, CA-05.03-L | POC-02 parcial; BATCH 04/05 |
| DEC-004; DEC-005; T §3 MOD-06; T §4 Flotillas | RN-JOR-001, RN-JOR-002, RN-JOR-003 | RF-06.01 — Vigente | CA-06.01-P, CA-06.01-N, CA-06.01-L, CA-06.01-C | POC-06 parcial; BATCH 04/05 |
| T §4 Flotillas | RN-JOR-004 | RF-06.02 — Vigente | CA-06.02-P, CA-06.02-N, CA-06.02-L | Sin POC específica; BATCH 04/05 |
| T §3 MOD-06; T §7 POC-01 | RN-GEO-003 | RF-06.03 — Vigente | CA-06.03-P, CA-06.03-N, CA-06.03-L, CA-06.03-C | POC-01 parcial; BATCH 04/05 |
| T §1; PDF p.2 | RN-TER-002 | RF-07.01 — Vigente | CA-07.01-P, CA-07.01-N, CA-07.01-L | Sin POC específica; BATCH 04/05 |
| DEC-012, DEC-066 | RN-TER-001 | RF-07.02 — Vigente | CA-07.02-P, CA-07.02-N, CA-07.02-L | POC-02, POC-07 parcial; BATCH 04/05 |
| DEC-002 | RN-FLO-001 | RF-08.01 — Vigente | CA-08.01-P, CA-08.01-N, CA-08.01-L | Sin POC específica; BATCH 04/05 |
| DEC-015; T §1,3 MOD-02; PDF p.3 | RN-FLO-002, RN-IAM-003 | RF-08.02 — Vigente | CA-08.02-P, CA-08.02-N, CA-08.02-L | Sin POC específica; BATCH 04/05 |
| DEC-015; DEC-016 | RN-FLO-003, RN-FLO-004 | RF-08.03 — Vigente | CA-08.03-P, CA-08.03-N, CA-08.03-L, CA-08.03-C | POC-06 parcial; BATCH 04/05 |
| T §4 Flotillas | RN-FLO-005 | RF-08.04 — Vigente | CA-08.04-P, CA-08.04-N, CA-08.04-L | Sin POC específica; BATCH 04/05 |
| DEC-026, DEC-082; DEC-084 | RN-TAR-001, RN-TAR-006 | RF-09.01 — Vigente | CA-09.01-P, CA-09.01-N, CA-09.01-L | Sin POC específica; BATCH 04/05 |
| DEC-026, DEC-083; DEC-085 | RN-TAR-002, RN-TAR-007 | RF-09.02 — Vigente | CA-09.02-P, CA-09.02-N, CA-09.02-L | Sin POC específica; BATCH 04/05 |
| DEC-093 | RN-TAR-005 | RF-09.03 — Vigente | CA-09.03-P, CA-09.03-N, CA-09.03-L | Sin POC específica; BATCH 04/05 |
| DEC-091, DEC-026 | RN-TAR-003 | RF-09.04 — Vigente | CA-09.04-P, CA-09.04-N, CA-09.04-L, CA-09.04-C | POC-06 parcial; BATCH 04/05 |
| DEC-090 | RN-TAR-004 | RF-09.05 — Vigente | CA-09.05-P, CA-09.05-N, CA-09.05-L | Sin POC específica; BATCH 04/05 |
| T §1,4 Solicitudes; PDF p.2 | RN-SOL-001 | RF-10.01 — Vigente | CA-10.01-P, CA-10.01-N, CA-10.01-L | Sin POC específica; BATCH 04/05 |
| T §4 Solicitudes | RN-SOL-002 | RF-10.02 — Vigente | CA-10.02-P, CA-10.02-N, CA-10.02-L, CA-10.02-C | POC-02, POC-04, POC-07 parcial; BATCH 04/05 |
| DEC-007, DEC-091; DEC-091, DEC-026 | RN-NEG-001, RN-TAR-003 | RF-11.01 — Vigente | CA-11.01-P, CA-11.01-N, CA-11.01-L, CA-11.01-C | POC-04, POC-07 parcial; BATCH 04/05 |
| DEC-007, DEC-091; DEC-091, DEC-026 | RN-NEG-001, RN-TAR-003 | RF-11.02 — Vigente | CA-11.02-P, CA-11.02-N, CA-11.02-L, CA-11.02-C | POC-04, POC-07 parcial; BATCH 04/05 |
| T §3 MOD-11; T §4 Solicitudes | RN-NEG-002 | RF-11.03 — Vigente | CA-11.03-P, CA-11.03-N, CA-11.03-L, CA-11.03-C | POC-04, POC-07 parcial; BATCH 04/05 |
| T §1,3 MOD-11; PDF p.2 | RN-NEG-003 | RF-11.04 — Vigente | CA-11.04-P, CA-11.04-N, CA-11.04-L, CA-11.04-C | POC-06 parcial; BATCH 04/05 |
| T §3 MOD-11; T §4 Solicitudes | RN-NEG-004 | RF-11.05 — Vigente | CA-11.05-P, CA-11.05-N, CA-11.05-L, CA-11.05-C | POC-04 parcial; BATCH 04/05 |
| T §3 MOD-12; T §4 Solicitudes | RN-ADJ-001 | RF-12.01 — Vigente | CA-12.01-P, CA-12.01-N, CA-12.01-L, CA-12.01-C | POC-06, POC-07 parcial; BATCH 04/05 |
| DEC-019; T §4 Solicitudes; T §5; T §4 Saldo | RN-ADJ-002, RN-SAL-006 | RF-12.02 — Vigente | CA-12.02-P, CA-12.02-N, CA-12.02-L, CA-12.02-C | POC-06, POC-07 parcial; BATCH 04/05 |
| T §4 Solicitudes | RN-ADJ-003 | RF-12.03 — Vigente | CA-12.03-P, CA-12.03-N, CA-12.03-L, CA-12.03-C | POC-04, POC-06, POC-07 parcial; BATCH 04/05 |
| DEC-045 | RN-RES-001 | RF-13.01 — Vigente | CA-13.01-P, CA-13.01-N, CA-13.01-L, CA-13.01-C | POC-06 parcial; BATCH 04/05 |
| DEC-036, DEC-045 | RN-RES-002 | RF-13.02 — Vigente | CA-13.02-P, CA-13.02-N, CA-13.02-L, CA-13.02-C | POC-06, POC-07 parcial; BATCH 04/05 |
| DEC-046 | RN-RES-003 | RF-13.03 — Vigente | CA-13.03-P, CA-13.03-N, CA-13.03-L | POC-04 parcial; BATCH 04/05 |
| T §4 Solicitudes | RN-RES-004 | RF-13.04 — Vigente | CA-13.04-P, CA-13.04-N, CA-13.04-L, CA-13.04-C | POC-06 parcial; BATCH 04/05 |
| DEC-048; T §4 Solicitudes; DEC-092 | RN-RES-005, RN-GEO-005 | RF-13.05 — Vigente | CA-13.05-P, CA-13.05-N, CA-13.05-L | POC-03 parcial; BATCH 04/05 |
| DEC-048; DEC-048; T §4 GPS | RN-RES-006, RN-RES-007 | RF-13.06 — Vigente | CA-13.06-P, CA-13.06-N, CA-13.06-L, CA-13.06-C | POC-04 parcial; BATCH 04/05 |
| DEC-018 | RN-VIA-001 | RF-14.01 — Vigente | CA-14.01-P, CA-14.01-N, CA-14.01-L, CA-14.01-C | POC-06 parcial; BATCH 04/05 |
| T §1,4 Viaje; PDF pp.2–3 | RN-VIA-002 | RF-14.02 — Vigente | CA-14.02-P, CA-14.02-N, CA-14.02-L, CA-14.02-C | POC-06 parcial; BATCH 04/05 |
| T §1,4 Viaje; PDF pp.2–3; DEC-019; T §4 Viaje; T §3 MOD-22; T §7 POC-06 | RN-VIA-002, RN-FIN-003, RN-FIN-004 | RF-14.03 — Vigente | CA-14.03-P, CA-14.03-N, CA-14.03-L, CA-14.03-C | POC-06 parcial; BATCH 04/05 |
| DEC-008; DEC-023; T §4 Encomiendas | RN-ENC-001, RN-ENC-002 | RF-15.01 — Vigente | CA-15.01-P, CA-15.01-N, CA-15.01-L | Sin POC específica; BATCH 04/05 |
| DEC-008; T §1,4 Viaje; PDF pp.2–3 | RN-ENC-001, RN-VIA-002 | RF-15.02 — Vigente | CA-15.02-P, CA-15.02-N, CA-15.02-L, CA-15.02-C | POC-06 parcial; BATCH 04/05 |
| DEC-037 | RN-ENC-003 | RF-15.03 — Vigente | CA-15.03-P, CA-15.03-N, CA-15.03-L | Sin POC específica; BATCH 04/05 |
| DEC-038 | RN-ENC-005 | RF-15.04 — Vigente | CA-15.04-P, CA-15.04-N, CA-15.04-L | Sin POC específica; BATCH 04/05 |
| DEC-024 | RN-ENC-004 | RF-15.05 — Vigente | CA-15.05-P, CA-15.05-N, CA-15.05-L, CA-15.05-C | POC-06 parcial; BATCH 04/05 |
| DEC-039; T §4 Encomiendas | RN-ENC-006, RN-ENC-008 | RF-15.06 — Vigente | CA-15.06-P, CA-15.06-N, CA-15.06-L | Sin POC específica; BATCH 04/05 |
| DEC-039 | RN-ENC-007 | RF-15.07 — Vigente | CA-15.07-P, CA-15.07-N, CA-15.07-L, CA-15.07-C | POC-06 parcial; BATCH 04/05 |
| T §3,4 Encomiendas | RN-ENC-009 | RF-15.08 — Vigente | CA-15.08-P, CA-15.08-N, CA-15.08-L | Sin POC específica; BATCH 04/05 |
| DEC-014; T §4 GPS | RN-GEO-001 | RF-16.01 — Vigente | CA-16.01-P, CA-16.01-N, CA-16.01-L, CA-16.01-C | POC-01, POC-04, POC-07 parcial; BATCH 04/05 |
| DEC-014; T §4 GPS | RN-GEO-002 | RF-16.02 — Vigente | CA-16.02-P, CA-16.02-N, CA-16.02-L, CA-16.02-C | POC-01, POC-04 parcial; BATCH 04/05 |
| T §1,4 GPS; PDF p.1; DEC-048; T §4 GPS | RN-GEO-004, RN-RES-007 | RF-16.03 — Vigente | CA-16.03-P, CA-16.03-N, CA-16.03-L, CA-16.03-C | POC-04 parcial; BATCH 04/05 |
| DEC-092; DEC-090 | RN-GEO-005, RN-TAR-004 | RF-16.04 — Vigente | CA-16.04-P, CA-16.04-N, CA-16.04-L | POC-03 parcial; BATCH 04/05 |
| T §1,3 MOD-17 | RN-COM-001 | RF-17.01 — Vigente | CA-17.01-P, CA-17.01-N, CA-17.01-L | POC-04 parcial; BATCH 04/05 |
| T §1,3 MOD-17 | RN-COM-001 | RF-17.02 — Vigente | CA-17.02-P, CA-17.02-N, CA-17.02-L, CA-17.02-C | POC-04 parcial; BATCH 04/05 |
| T §1,3 MOD-17 | RN-COM-002 | RF-17.03 — Vigente | CA-17.03-P, CA-17.03-N, CA-17.03-L | Sin POC específica; BATCH 04/05 |
| T §3 MOD-18; T §1,3 MOD-02; PDF p.3 | RN-NOT-001, RN-IAM-003 | RF-18.01 — Vigente | CA-18.01-P, CA-18.01-N, CA-18.01-L, CA-18.01-C | POC-04 parcial; BATCH 04/05 |
| T §3 MOD-18 | RN-NOT-002 | RF-18.02 — Vigente | CA-18.02-P, CA-18.02-N, CA-18.02-L, CA-18.02-C | POC-01, POC-04 parcial; BATCH 04/05 |
| DEC-003; T §4 Saldo | RN-SAL-003 | RF-19.01 — Vigente | CA-19.01-P, CA-19.01-N, CA-19.01-L | Sin POC específica; BATCH 04/05 |
| DEC-022, DEC-028; T §4 Saldo | RN-SAL-004 | RF-19.02 — Vigente | CA-19.02-P, CA-19.02-N, CA-19.02-L, CA-19.02-C | POC-06 parcial; BATCH 04/05 |
| DEC-028 | RN-SAL-005 | RF-19.03 — Vigente | CA-19.03-P, CA-19.03-N, CA-19.03-L, CA-19.03-C | POC-06 parcial; BATCH 04/05 |
| T §4 Saldo; T §3 MOD-19; T §7 POC-06 | RN-SAL-006, RN-SAL-007 | RF-19.04 — Vigente | CA-19.04-P, CA-19.04-N, CA-19.04-L, CA-19.04-C | POC-06, POC-07 parcial; BATCH 04/05 |
| DEC-011; DEC-019; T §4 Saldo | RN-SAL-001, RN-SAL-002 | RF-19.05 — Vigente | CA-19.05-P, CA-19.05-N, CA-19.05-L | Sin POC específica; BATCH 04/05 |
| DEC-021; DEC-009, DEC-055 | RN-REC-001, RN-REC-002 | RF-20.01 — Vigente | CA-20.01-P, CA-20.01-N, CA-20.01-L | POC-05 parcial; BATCH 04/05 |
| T §4 Saldo | RN-REC-006 | RF-20.02 — Vigente | CA-20.02-P, CA-20.02-N, CA-20.02-L | POC-05, POC-01 parcial; BATCH 04/05 |
| T §4 Saldo; T §7 POC-05 | RN-REC-003 | RF-20.03 — Vigente | CA-20.03-P, CA-20.03-N, CA-20.03-L, CA-20.03-C | POC-05 parcial; BATCH 04/05 |
| T §3 MOD-20; T §7 POC-05 | RN-REC-004 | RF-20.04 — Vigente | CA-20.04-P, CA-20.04-N, CA-20.04-L, CA-20.04-C | POC-05, POC-06 parcial; BATCH 04/05 |
| T §4 Saldo; T §7 POC-05; T §4 Saldo | RN-REC-003, RN-REC-005 | RF-20.05 — Vigente | CA-20.05-P, CA-20.05-N, CA-20.05-L, CA-20.05-C | POC-05 parcial; BATCH 04/05 |
| DEC-003; T §3 MOD-21; T §7 POC-06 | RN-TRA-001, RN-TRA-002 | RF-21.01 — Vigente | CA-21.01-P, CA-21.01-N, CA-21.01-L, CA-21.01-C | POC-06 parcial; BATCH 04/05 |
| DEC-022; T §4 Saldo | RN-TRA-003, RN-TRA-004, RN-TRA-006 | RF-21.02 — Vigente | CA-21.02-P, CA-21.02-N, CA-21.02-L, CA-21.02-C | POC-06 parcial; BATCH 04/05 |
| T §3 MOD-21; T §7 POC-06; DEC-022; T §4 Saldo | RN-TRA-002, RN-TRA-003, RN-TRA-004, RN-TRA-006 | RF-21.03 — Vigente | CA-21.03-P, CA-21.03-N, CA-21.03-L, CA-21.03-C | POC-06 parcial; BATCH 04/05 |
| DEC-010; T §4 Tarifas | RN-FIN-001 | RF-22.01 — Vigente | CA-22.01-P, CA-22.01-N, CA-22.01-L | Sin POC específica; BATCH 04/05 |
| DEC-019; T §4 Saldo; T §4 Saldo | RN-FIN-002, RN-SAL-006 | RF-22.02 — Vigente | CA-22.02-P, CA-22.02-N, CA-22.02-L, CA-22.02-C | POC-06, POC-07 parcial; BATCH 04/05 |
| DEC-019; T §4 Viaje; T §3 MOD-22; T §7 POC-06 | RN-FIN-003, RN-FIN-004 | RF-22.03 — Vigente | CA-22.03-P, CA-22.03-N, CA-22.03-L, CA-22.03-C | POC-06, POC-07 parcial; BATCH 04/05 |
| T §3 MOD-22; T §7 POC-06; DEC-042 | RN-FIN-004, RN-CAN-002 | RF-22.04 — Vigente | CA-22.04-P, CA-22.04-N, CA-22.04-L, CA-22.04-C | POC-06, POC-07 parcial; BATCH 04/05 |
| T §4 Viaje | RN-FIN-005 | RF-22.05 — Vigente | CA-22.05-P, CA-22.05-N, CA-22.05-L, CA-22.05-C | POC-06 parcial; BATCH 04/05 |
| DEC-077 | RN-POL-004 | RF-22.06 — Vigente | CA-22.06-P, CA-22.06-N, CA-22.06-L, CA-22.06-C | BATCH 04/05 tras BATCH 01; sin POC adicional |
| DEC-029, DEC-042; DEC-042 | RN-CAN-001, RN-CAN-004 | RF-23.01 — Vigente | CA-23.01-P, CA-23.01-N, CA-23.01-L, CA-23.01-C | POC-06 parcial; BATCH 04/05 |
| DEC-042; DEC-041, DEC-047 | RN-CAN-003, RN-CAL-002 | RF-23.02 — Vigente | CA-23.02-P, CA-23.02-N, CA-23.02-L, CA-23.02-C | POC-06 parcial; BATCH 04/05 |
| DEC-042; T §3 MOD-22; T §7 POC-06 | RN-CAN-002, RN-FIN-004 | RF-23.03 — Vigente | CA-23.03-P, CA-23.03-N, CA-23.03-L, CA-23.03-C | POC-06 parcial; BATCH 04/05 |
| DEC-031, DEC-043 | RN-CAN-005 | RF-23.04 — Vigente | CA-23.04-P, CA-23.04-N, CA-23.04-L, CA-23.04-C | POC-06 parcial; BATCH 04/05 |
| DEC-044; DEC-049; T §4 Viaje | RN-CAN-006, RN-CAN-009 | RF-23.05 — Vigente | CA-23.05-P, CA-23.05-N, CA-23.05-L, CA-23.05-C | POC-06 parcial; BATCH 04/05 |
| DEC-034 | RN-CAN-007 | RF-23.06 — Vigente con precisión pendiente | CA-23.06-P, CA-23.06-N, CA-23.06-L, CA-23.06-C | Sin POC específica; BATCH 04/05 |
| DEC-049 | RN-CAN-008 | RF-23.07 — Vigente en principio | CA-23.07-P, CA-23.07-N, CA-23.07-L, CA-23.07-C | Sin POC específica; BATCH 04/05 |
| DEC-049; T §4 Viaje; T §1,4 Viaje; PDF pp.2–3 | RN-CAN-009, RN-VIA-002 | RF-23.08 — Vigente | CA-23.08-P, CA-23.08-N, CA-23.08-L, CA-23.08-C | POC-06 parcial; BATCH 04/05 |
| DEC-040; T §1 PDF p.3 | RN-CAL-001 | RF-24.01 — Vigente | CA-24.01-P, CA-24.01-N, CA-24.01-L | Sin POC específica; BATCH 04/05 |
| DEC-041, DEC-047; DEC-047; T §4 Viaje | RN-CAL-002, RN-CAL-003 | RF-24.02 — Vigente | CA-24.02-P, CA-24.02-N, CA-24.02-L, CA-24.02-C | POC-06 parcial; BATCH 04/05 |
| DEC-040; T §3 MOD-25 | RN-INC-001 | RF-25.01 — Vigente | CA-25.01-P, CA-25.01-N, CA-25.01-L, CA-25.01-C | Sin POC específica; BATCH 04/05 |
| DEC-047; DEC-047; T §4 Viaje | RN-INC-002, RN-CAL-003 | RF-25.02 — Vigente | CA-25.02-P, CA-25.02-N, CA-25.02-L | Sin POC específica; BATCH 04/05 |
| T §4 Flotillas/GPS; DEC-014; T §4 GPS | RN-SUP-001, RN-GEO-001 | RF-26.01 — Vigente | CA-26.01-P, CA-26.01-N, CA-26.01-L, CA-26.01-C | POC-04 parcial; BATCH 04/05 |
| T §4 Flotillas/GPS; DEC-014; T §4 GPS | RN-SUP-001, RN-GEO-002 | RF-26.02 — Vigente | CA-26.02-P, CA-26.02-N, CA-26.02-L | POC-04 parcial; BATCH 04/05 |
| T §1,3 MOD-26; PDF p.1; T §4 Flotillas/GPS | RN-SUP-003, RN-SUP-001 | RF-26.03 — Vigente | CA-26.03-P, CA-26.03-N, CA-26.03-L | Sin POC específica; BATCH 04/05 |
| T §4 GPS; T §4 Flotillas | RN-SUP-002, RN-FLO-005 | RF-26.04 — Vigente | CA-26.04-P, CA-26.04-N, CA-26.04-L, CA-26.04-C | POC-04 parcial; BATCH 04/05 |
| T §1,3 MOD-27; PDF p.1; T §1,3 MOD-02; PDF p.3 | RN-REP-001, RN-IAM-003 | RF-27.01 — Vigente | CA-27.01-P, CA-27.01-N, CA-27.01-L | Sin POC específica; BATCH 04/05 |
| T §1,3 MOD-27; PDF p.1 | RN-REP-002 | RF-27.02 — Vigente | CA-27.02-P, CA-27.02-N, CA-27.02-L, CA-27.02-C | Sin POC específica; BATCH 04/05 |
| DEC-035; DEC-093 | RN-ADM-001, RN-TAR-005 | RF-28.01 — Vigente | CA-28.01-P, CA-28.01-N, CA-28.01-L | Sin POC específica; BATCH 04/05 |
| DEC-035; DEC-010; T §4 Tarifas | RN-ADM-002, RN-FIN-001 | RF-28.02 — Vigente | CA-28.02-P, CA-28.02-N, CA-28.02-L | Sin POC específica; BATCH 04/05 |
| T §3 MOD-28 | RN-ADM-003 | RF-28.03 — Vigente | CA-28.03-P, CA-28.03-N, CA-28.03-L | Sin POC específica; BATCH 04/05 |
| DEC-074 | RN-POL-001 | RF-28.04 — Vigente | CA-28.04-P, CA-28.04-N, CA-28.04-L | BATCH 04/05 tras BATCH 01; sin POC adicional |
| DEC-075 | RN-POL-002 | RF-28.05 — Vigente | CA-28.05-P, CA-28.05-N, CA-28.05-L | BATCH 04/05 tras BATCH 01; sin POC adicional |
| DEC-076 | RN-POL-003 | RF-28.06 — Vigente | CA-28.06-P, CA-28.06-N, CA-28.06-L | BATCH 04/05 tras BATCH 01; sin POC adicional |
| DEC-077 | RN-POL-004 | RF-28.07 — Vigente | CA-28.07-P, CA-28.07-N, CA-28.07-L | BATCH 04/05 tras BATCH 01; sin POC adicional |
| DEC-078 | RN-POL-005 | RF-28.08 — Vigente | CA-28.08-P, CA-28.08-N, CA-28.08-L | BATCH 04/05 tras BATCH 01; sin POC adicional |
| DEC-079 | RN-POL-006 | RF-28.09 — Vigente | CA-28.09-P, CA-28.09-N, CA-28.09-L | BATCH 04/05 tras BATCH 01; sin POC adicional |
| DEC-080 | RN-POL-007 | RF-28.10 — Vigente | CA-28.10-P, CA-28.10-N, CA-28.10-L | BATCH 04/05 tras BATCH 01; sin POC adicional |
| DEC-081 | RN-POL-008 | RF-28.11 — Vigente | CA-28.11-P, CA-28.11-N, CA-28.11-L | BATCH 04/05 tras BATCH 01; sin POC adicional |

## Índice inverso de las 93 decisiones (sin cambiar su registro)

Las decisiones técnicas/de alcance no requieren RN funcional artificial. Las históricas no generan RF ejecutable y las pendientes no se cierran con un CA. Estado exacto en tabla canónica original; esta tabla es un índice derivado.

| DEC | RN de negocio vinculadas / destino documental |
|---|---|
| DEC-001 | Sin RN funcional: ADR-001, RNF y 13-PLAN-POC |
| DEC-002 | RN-FLO-001 |
| DEC-003 | RN-SAL-003, RN-TRA-001 |
| DEC-004 | RN-JOR-001 |
| DEC-005 | RN-JOR-002 |
| DEC-006 | RN-HIS-001 |
| DEC-007 | RN-NEG-001 |
| DEC-008 | RN-ENC-001 |
| DEC-009 | RN-REC-002 |
| DEC-010 | RN-FIN-001 |
| DEC-011 | RN-SAL-001 |
| DEC-012 | RN-TER-001 |
| DEC-013 | Sin RN funcional adicional: ver decisión canónica y 02-ALCANCE |
| DEC-014 | RN-GEO-001, RN-GEO-002 |
| DEC-015 | RN-FLO-002, RN-FLO-003 |
| DEC-016 | RN-FLO-004 |
| DEC-017 | RN-VEH-001, RN-VEH-002 |
| DEC-018 | RN-VIA-001 |
| DEC-019 | RN-ADJ-002, RN-SAL-002, RN-FIN-002, RN-FIN-003 |
| DEC-020 | RN-PEN-001 |
| DEC-021 | RN-REC-001 |
| DEC-022 | RN-SAL-004, RN-TRA-003 |
| DEC-023 | RN-ENC-002 |
| DEC-024 | RN-ENC-004 |
| DEC-025 | RN-HIS-002 |
| DEC-026 | RN-TAR-001, RN-TAR-002, RN-TAR-003 |
| DEC-027 | Sin RN funcional: 09-STACK-TECNOLOGICO / 02-ALCANCE |
| DEC-028 | RN-SAL-004, RN-SAL-005 |
| DEC-029 | RN-CLI-002, RN-CAN-001 |
| DEC-030 | RN-HIS-003 |
| DEC-031 | RN-CAN-005 |
| DEC-032 | RN-PEN-002 |
| DEC-033 | RN-HIS-004 |
| DEC-034 | RN-CAN-007 |
| DEC-035 | RN-ADM-001, RN-ADM-002 |
| DEC-036 | RN-RES-002 |
| DEC-037 | RN-ENC-003 |
| DEC-038 | RN-ENC-005 |
| DEC-039 | RN-ENC-006, RN-ENC-007 |
| DEC-040 | RN-CAL-001, RN-INC-001 |
| DEC-041 | RN-CAL-002 |
| DEC-042 | RN-CAN-001, RN-CAN-002, RN-CAN-003, RN-CAN-004 |
| DEC-043 | RN-CAN-005 |
| DEC-044 | RN-CAN-006 |
| DEC-045 | RN-RES-001, RN-RES-002 |
| DEC-046 | RN-RES-003 |
| DEC-047 | RN-CAL-002, RN-CAL-003, RN-INC-002 |
| DEC-048 | RN-RES-005, RN-RES-006, RN-RES-007 |
| DEC-049 | RN-CAN-008, RN-CAN-009, RN-CAN-010 |
| DEC-050 | Sin RN funcional: 09-STACK-TECNOLOGICO / 02-ALCANCE |
| DEC-051 | Sin RN funcional: 09-STACK-TECNOLOGICO / 02-ALCANCE |
| DEC-052 | Sin RN funcional: 09-STACK-TECNOLOGICO / 02-ALCANCE |
| DEC-053 | Sin RN funcional: 09-STACK-TECNOLOGICO / 02-ALCANCE |
| DEC-054 | Sin RN funcional: 09-STACK-TECNOLOGICO / 02-ALCANCE |
| DEC-055 | RN-REC-002 |
| DEC-056 | Sin RN funcional: 09-STACK-TECNOLOGICO / 02-ALCANCE |
| DEC-057 | Sin RN funcional: 01-VISION / 02-ALCANCE / 10-FACTIBILIDAD |
| DEC-058 | Sin RN funcional: 13-PLAN-POC (ampliación DEC-072) |
| DEC-059 | Sin RN funcional: ADR-001, RNF y 13-PLAN-POC |
| DEC-060 | Sin RN funcional: ADR-001, RNF y 13-PLAN-POC |
| DEC-061 | Sin RN funcional: ADR-001, RNF y 13-PLAN-POC |
| DEC-062 | Sin RN funcional: ADR-001, RNF y 13-PLAN-POC |
| DEC-063 | Sin RN funcional: ADR-001, RNF y 13-PLAN-POC |
| DEC-064 | Sin RN funcional: ADR-001, RNF y 13-PLAN-POC |
| DEC-065 | Sin RN funcional: ADR-001, RNF y 13-PLAN-POC |
| DEC-066 | RN-TER-001 |
| DEC-067 | Sin RN funcional: ADR-001, RNF y 13-PLAN-POC |
| DEC-068 | Sin RN funcional: ADR-001, RNF y 13-PLAN-POC |
| DEC-069 | Sin RN funcional: ADR-001, RNF y 13-PLAN-POC |
| DEC-070 | Sin RN funcional: ADR-001, RNF y 13-PLAN-POC |
| DEC-071 | Sin RN funcional: ADR-001, RNF y 13-PLAN-POC |
| DEC-072 | Sin RN funcional: ADR-001, RNF y 13-PLAN-POC |
| DEC-073 | Sin RN funcional: README / 01-VISION |
| DEC-074 | RN-POL-001 |
| DEC-075 | RN-POL-002 |
| DEC-076 | RN-POL-003 |
| DEC-077 | RN-POL-004 |
| DEC-078 | RN-POL-005 |
| DEC-079 | RN-POL-006 |
| DEC-080 | RN-POL-007 |
| DEC-081 | RN-POL-008 |
| DEC-082 | RN-TAR-001 |
| DEC-083 | RN-TAR-002 |
| DEC-084 | RN-TAR-006 |
| DEC-085 | RN-TAR-007 |
| DEC-086 | RN-FUT-001 |
| DEC-087 | RN-FUT-002 |
| DEC-088 | RN-FUT-003 |
| DEC-089 | Sin RN funcional: 09-STACK-TECNOLOGICO, estrategia tarifaria aprobada |
| DEC-090 | RN-TAR-004 |
| DEC-091 | RN-TAR-003, RN-NEG-001 |
| DEC-092 | RN-GEO-005 |
| DEC-093 | RN-TAR-005 |

## Revisión de impacto RC3 — actualiza la nota de BATCH 00.4.1

Se conservan identificadores y enunciados de las 93 filas canónicas; solo ocho estados cambian por ratificación expresa en RC3. Los índices de trazabilidad son derivados y no son nuevas DEC. DEC-074 a DEC-081 pasan de D (RC2) a V (RC3); DEC-020/032 P; DEC-054/055 condicionados. La revisión no elimina ni renumera IDs.

# Registro de decisiones DEC-001–DEC-157

**Proyecto:** proyecto-movilidad · **BATCH:** 00.6.4 · **Versión:** v1.0-RC4 candidata.
**Fecha:** 28/11/2026, Guatemala. Fuente: mandato aprobado BATCH 00.6.1–00.6.3 y adenda prevalente 00.6.3.1 (DEC-150–157), consolidación 00.6.4. Documentación; sin implementación ni POC ejecutadas.

Estados: V = vigente (puede conservar detalle técnico pendiente); C = aprobación comercial condicionada a validación expresamente indicada; P = pendiente; S = sustituida total/parcialmente e histórica. Se preserva numeración y enunciado histórico donde el estado precisa su sustitución. Adenda 00.6.3.1 prevalece sobre 00.6.2 y RC3.

## Catálogo canónico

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
| DEC-020 | Quién absorbe costo pasarela | C: precisada por DEC-104/105: política configurable; plataforma inicialmente, condicionada a factibilidad/contrato |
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
| DEC-032 | Compensación al cliente cuando conductor incumple | V parcial: precisada por DEC-111: sin compensación monetaria automática de plataforma en MVP; derechos legales y excepciones conservados |
| DEC-033 | Montos fijos configurables por municipio y etapa | S parcial: no activar penalización adicional incompatible con DEC-043; posibles políticas futuras pendientes |
| DEC-034 | Período de gracia de 30 segundos configurable | V: 30 s desde adjudicación y solo fuera del radio; precisión DEC-106/107/150–157 |
| DEC-035 | Solo administrador general autorizado establece tarifas y comisiones | V |
| DEC-036 | Conductor puede reservar siguiente servicio | V |
| DEC-037 | Destinatario de encomienda no requiere cuenta | V |
| DEC-038 | Remitente comparte PIN; SMS opcional | S parcial: SMS opcional y distribución solo por remitente sustituidos por envío directo aprobado DEC-129/131/133; historia conservada |
| DEC-039 | Devolución de encomienda con costo adicional acordado y registrado | S parcial: negociación libre del recargo estándar por incumplimiento destinatario sustituida por DEC-115/116/121–123/147/148 |
| DEC-040 | Calificación mutua y reportes privados | V |
| DEC-041 | Advertencias y suspensiones temporales por reincidencia | V |
| DEC-042 | Cliente cancela injustificadamente: liberar reserva, advertencias/restricciones, sin compensación económica MVP | V |
| DEC-043 | Incumplimiento conductor: cobrar únicamente equivalente a comisión | V |
| DEC-044 | Cancelación conductor por emergencia: cobrar siempre comisión | C: cargo equivalente a comisión por cancelación atribuible al conductor, incluso emergencia; revisión legal/seguridad pendiente; no aplica al cierre por incomparecencia verificada DEC-156 |
| DEC-045 | Máximo un servicio en ejecución y siguiente reservado | V |
| DEC-046 | Recibir solicitudes consecutivas durante cualquier momento del servicio actual estando activo | V; no umbral de 5 minutos |
| DEC-047 | Suspensiones progresivas automáticas para eventos verificables; revisión administrativa en controversias | V |
| DEC-048 | No mostrar estado ocupado/disponible durante negociación | V; ETA honesto y privacidad |
| DEC-049 | Restringir cancelación ordinaria cliente después del inicio | V precisada: bloqueo ordinario por proximidad y plazo DEC-150–157; el PIN formaliza inicio, no el momento de bloqueo previo |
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
| DEC-094 | Importes monetarios con dos decimales y aritmética exacta, sin cálculos financieros mediante punto flotante binario. | V |
| DEC-095 | Redondeo comercial al centavo más cercano, ROUND_HALF_UP. | V |
| DEC-096 | Calcular, redondear y reservar la comisión al adjudicar. Cobrar exactamente el importe reservado en la finalización normal. Reversiones basadas en los importes originales. | V |
| DEC-097 | Congelar las políticas comerciales al publicar la solicitud. Mantener su versión durante negociación, adjudicación y ejecución mientras la solicitud permanezca vigente. | V |
| DEC-098 | Las restricciones de seguridad y suspensiones podrán aplicarse inmediatamente, sin quedar congeladas con las políticas comerciales. | V |
| DEC-099 | Registrar déficits financieros de forma independiente cuando exista un contracargo confirmado. | C: decisión comercial aprobada condicionada a validación contractual y legal; diseño/implementación no ejecutados |
| DEC-100 | Restringir nuevas adjudicaciones mientras exista déficit atribuible al responsable financiero. No impedir la finalización segura de servicios existentes. | C: decisión comercial aprobada condicionada a validación contractual y legal; diseño/implementación no ejecutados |
| DEC-101 | Aplicar prioritariamente las nuevas recargas del responsable financiero a la regularización de su déficit. | C: decisión comercial aprobada condicionada a validación contractual y legal; diseño/implementación no ejecutados |
| DEC-102 | Separar responsabilidades personales y de flotilla. No utilizar automáticamente saldo personal para cubrir contracargos atribuibles a la flotilla. | C: decisión comercial aprobada condicionada a validación contractual y legal; diseño/implementación no ejecutados |
| DEC-103 | Ajustes financieros manuales sujetos a autorización específica, evidencia, justificación y auditoría. Soporte ordinario no puede modificar saldos. | C: decisión comercial aprobada condicionada a validación contractual y legal; diseño/implementación no ejecutados |
| DEC-104 | Política configurable de absorción de costos de pasarela. | V |
| DEC-105 | La plataforma absorberá inicialmente los costos de procesamiento de recargas, sujeto a factibilidad económica y contractual. | C: absorción inicial por plataforma sujeta a factibilidad económica y contractual |
| DEC-106 | Período de gracia de 30 segundos desde la adjudicación registrada por servidor, disponible únicamente mientras el conductor permanezca fuera del radio de protección (inicial 500 m). | V |
| DEC-107 | Antes del inicio, cancelación durante la gracia sin sanción y con liberación de reserva solo fuera del radio; después de la gracia exige plazo de llegada superado y distancia mayor que el radio, simultáneamente. Motivo y reincidencia se evalúan conforme a la política aplicable. | V |
| DEC-108 | Validación del PIN como límite de cancelación ordinaria del viaje de pasajeros. | S: sustituida por DEC-150–157; se conserva la decisión histórica PIN como umbral, sin vigencia operativa |
| DEC-109 | Diferenciar cancelación, interrupción y finalización anticipada acordada. | V |
| DEC-110 | Prioridad de interrupción segura sobre cobros, sanciones y disputas económicas. | V |
| DEC-111 | No establecer compensaciones monetarias automáticas financiadas por la plataforma en el MVP, sin limitar derechos legales. | V |
| DEC-112 | Desafiliación iniciada por conductor o encargado autorizado, sin requerir consentimiento de la contraparte. | V |
| DEC-113 | Estado de desafiliación pendiente mientras se liquidan compromisos existentes. Bloquear nuevas adjudicaciones y transferencias de flotilla durante el proceso. Permitir resolver servicios previamente adjudicados. | V |
| DEC-114 | Devolver fondos no consumidos de flotilla a su cuenta interna, sin retiro de efectivo. Conservar fondos personales y procedencia financiera. Revocar seguimiento en tiempo real al finalizar la afiliación. | V |
| DEC-115 | Devolución obligatoria de encomienda al origen al agotarse las instancias de entrega por ausencia o incumplimiento atribuible al destinatario. | V |
| DEC-116 | Recargo de devolución equivalente inicialmente al 50% del precio original acordado. Sustituye la propuesta de negociar libremente el importe adicional en estos casos. | V |
| DEC-117 | Escalar a soporte los incidentes de entrega o devolución no resueltos. No abandonar paquetes ni simular entregas. | V |
| DEC-118 | Capacidad de carga configurable según vehículo autorizado. | V |
| DEC-119 | Renegociación previa al transporte cuando existan paquetes adicionales no declarados. Recalcular mínimo, obtener aceptación de ambas partes y verificar actualización de reserva. Rechazar carga insegura. | V |
| DEC-120 | Política de mercancías prohibidas, custodia y responsabilidad sujeta a validación legal. | C: mercancías prohibidas, custodia y responsabilidad sujetas a validación legal |
| DEC-121 | Tiempo inicial de espera de siete minutos en el punto de entrega. | V |
| DEC-122 | Notificación obligatoria al remitente e intentos de contacto antes de iniciar devolución por entrega fallida. | V |
| DEC-123 | El remitente será responsable del recargo de devolución. | V |
| DEC-124 | Máximo comercial de cuatro pasajeros por mototaxi, excluyendo al piloto. Distribución planteada de tres pasajeros atrás y uno adelante, exclusivamente cuando la capacidad homologada, normativa y seguridad de la unidad lo permitan. Aplicar siempre el menor límite entre cuatro y la capacidad legal autorizada. | V condicionado a homologación, normativa y seguridad de la unidad; menor entre cuatro y capacidad legal autorizada |
| DEC-125 | PIN de cuatro dígitos generado mediante mecanismo criptográficamente seguro en el servidor. | V |
| DEC-126 | PIN de uso único vinculado a servicio y operación. | V |
| DEC-127 | Cinco intentos fallidos consecutivos y bloqueo temporal inicial de cinco minutos. Diseñar adicionalmente controles acumulativos contra abuso. | V |
| DEC-128 | Validación del PIN exclusivamente en el servidor, almacenamiento protegido y prohibición de exposición anticipada al conductor. | V |
| DEC-129 | Envío del PIN de inicio al teléfono registrado del pasajero solicitante. | V |
| DEC-130 | El pasajero proporciona el PIN al conductor en el punto de recogida; validarlo formaliza el inicio. El PIN no determina el bloqueo previo de cancelación ordinaria, regido por DEC-150–157. | V |
| DEC-131 | Envío mediante SMS del PIN de entrega de encomienda al teléfono declarado del destinatario. | V |
| DEC-132 | El destinatario no requiere cuenta registrada ni aplicación instalada. | V |
| DEC-133 | PIN independiente de devolución enviado al teléfono registrado del remitente. | V |
| DEC-134 | Invalidar PIN de entrega al autorizar devolución. | V |
| DEC-135 | Formulario de encomiendas con nombre, teléfono y ubicación del destinatario. Incluir origen, responsable de pago, oferta económica y aceptación informada de condiciones. | V |
| DEC-136 | Declaración obligatoria de cantidad, descripción general y tamaño aproximado de paquetes, bolsas o bultos. Peso, fotografías e indicaciones especiales opcionales. | V |
| DEC-137 | Principio de mínimo privilegio y autorización por recurso, operación y fase. | V |
| DEC-138 | Aislamiento de información entre flotillas, incluyendo prohibición de consultar fondos personales de conductores sin facultad específica. | V |
| DEC-139 | Políticas de retención sujetas a revisión legal. Referencias iniciales: GPS detallado 30 días, rutas resumidas 90 días, conversaciones 90 días, evidencias de incidentes un año o hasta resolver el caso. No tratar estas referencias como plazos legales certificados. Definir retención contable y fiscal conforme a normativa. | C: referencias de retención sujetas a revisión legal; no plazos legales certificados |
| DEC-140 | Sanciones progresivas por incumplimientos verificados, con deduplicación de eventos y posibilidad de revisión. | V |
| DEC-141 | Ventana inicial configurable de reincidencia de 30 días. | V |
| DEC-142 | Escala ordinaria: primera falta advertencia informativa; segunda advertencia formal; tercera suspensión 2 horas; cuarta 24 horas; quinta 72 horas; sexta suspensión pendiente de revisión administrativa. | V |
| DEC-143 | Administrador autorizado puede imponer suspensión indefinida, sin recorrer necesariamente los niveles ordinarios, con motivo, evidencia, notificación y auditoría. | V |
| DEC-144 | Revisión administrativa y posibilidad de levantar sanciones. No eliminar automáticamente cuentas, historial ni saldos. Las restricciones no impiden completar operaciones de seguridad. | V |
| DEC-145 | Cronómetro de siete minutos controlado por servidor desde llegada válida al destino, considerando proximidad y precisión GPS. | V |
| DEC-146 | Evidencia de llegada, espera e intentos de comunicación con destinatario y remitente. | V |
| DEC-147 | Recargo de devolución configurable por municipio y tipo de servicio, informado al remitente antes de contratar. Aplicar la política comercial correspondiente a la solicitud. | V |
| DEC-148 | Comisión de plataforma sobre importe total del servicio, incluyendo recargo autorizado de devolución. | V |
| DEC-149 | Insuficiencia de saldo no impedirá devolución segura del paquete. Registrar incidencia financiera; liquidación excepcional sigue pendiente. | V para devolución segura; liquidación financiera excepcional pendiente |
| DEC-150 | Bloqueo de cancelación ordinaria cuando el conductor se encuentra dentro del radio de proximidad. | V |
| DEC-151 | Finalizado el período de gracia, la cancelación ordinaria únicamente se permite cuando se ha superado el tiempo límite de llegada y el conductor permanece fuera del radio de proximidad. | V |
| DEC-152 | Radio inicial de proximidad de 500 metros, configurable por municipio y tipo de servicio. | V |
| DEC-153 | Tiempo límite de llegada establecido al adjudicar el servicio, independiente del ETA dinámico. No se amplía automáticamente. | V |
| DEC-154 | Verificación de proximidad y llegada efectiva mediante GPS y servidor. | V |
| DEC-155 | Período de espera de siete minutos ante incomparecencia del pasajero, contado desde la llegada efectiva verificada. | V |
| DEC-156 | Liberación de la comisión reservada ante incomparecencia verificada del cliente. | V |
| DEC-157 | Mecanismo excepcional de asistencia ante bloqueos injustificados, fallos de GPS, emergencias o riesgos de seguridad. | V |

## Historial de referencias afectadas

No se borra el origen RC3 ni la política anterior aprobada de 00.6.2; esta tabla explica el cambio de vigencia. El commit de base conserva íntegros todos los documentos anteriores.

| DEC | Enunciado/estado anterior | Precisión o sustitución RC4 |
|---|---|---|
| DEC-020 | Quién absorbe costo pasarela — P: estudio financiero | C: precisada por DEC-104/105: política configurable; plataforma inicialmente, condicionada a factibilidad/contrato |
| DEC-032 | Compensación al cliente cuando conductor incumple — P | V parcial: precisada por DEC-111: sin compensación monetaria automática de plataforma en MVP; derechos legales y excepciones conservados |
| DEC-034 | Período de gracia de 30 segundos configurable — V | V: 30 s desde adjudicación y solo fuera del radio; precisión DEC-106/107/150–157 |
| DEC-038 | Remitente comparte PIN; SMS opcional — V | S parcial: SMS opcional y distribución solo por remitente sustituidos por envío directo aprobado DEC-129/131/133; historia conservada |
| DEC-039 | Devolución de encomienda con costo adicional acordado y registrado — V | S parcial: negociación libre del recargo estándar por incumplimiento destinatario sustituida por DEC-115/116/121–123/147/148 |
| DEC-044 | Cancelación conductor por emergencia: cobrar siempre comisión — V; seguridad y revisión jurídica pendientes | C: cargo equivalente a comisión por cancelación atribuible al conductor, incluso emergencia; revisión legal/seguridad pendiente; no aplica al cierre por incomparecencia verificada DEC-156 |
| DEC-049 | Restringir cancelación ordinaria cliente después del inicio — V en principio; PIN como umbral recomendado por asistente, confirmar formalmente; interrupción segura siempre posible | V precisada: bloqueo ordinario por proximidad y plazo DEC-150–157; el PIN formaliza inicio, no el momento de bloqueo previo |
| DEC-106 | Gracia 30 s desde adjudicación servidor | Se conserva origen y duración; solo fuera del radio inicial 500 m. |
| DEC-107 | Gracia antes de inicio y evaluación posterior de motivo/reincidencia | Solo fuera del radio; agotada gracia exige retraso y distancia simultáneos. |
| DEC-108 | Validación del PIN como límite de cancelación ordinaria del viaje de pasajeros. | Sustituida por DEC-150–157; PIN ya no origina bloqueo ordinario previo. |
| DEC-130 | Pasajero comunica PIN cuando llega conductor, formaliza inicio | Se mantiene; no condiciona bloqueo por radio/plazo. |

## Trazabilidad DEC/T → RN → RF → CA → validación RC4

Cada fila es una unión de referencias del RF, no un producto cartesiano: cada RN conserva su fuente propia. Técnicas/alcance/históricas no necesitan una RN funcional artificial.

| Origen | RN | RF / estado | CA | Validación futura |
|---|---|---|---|---|
| T §1; PDF p.3 | RN-IAM-001 | RF-01.01 — Vigente | CA-01.01-P, CA-01.01-N, CA-01.01-L | POC-01 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| T §3 MOD-01 | RN-IAM-002 | RF-01.02 — Vigente | CA-01.02-P, CA-01.02-N, CA-01.02-L, CA-01.02-C | POC-04 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| DEC-125; DEC-126; DEC-127; DEC-128; DEC-129; DEC-130; DEC-131; DEC-132; DEC-133; DEC-134 | RN-IAM-005, RN-IAM-006, RN-IAM-007, RN-IAM-008, RN-VIA-003, RN-VIA-004, RN-ENC-018, RN-ENC-019, RN-ENC-020, RN-ENC-021 | RF-01.03 — Vigente | CA-01.03-P, CA-01.03-N, CA-01.03-L, CA-01.03-C | POC-04, POC-06 aporte técnico parcial; BATCH 04/05 tras diseño BATCH 01 y validaciones condicionantes; no POC adicional |
| T §1,3 MOD-02; PDF p.3; DEC-137, DEC-138; DEC-137 | RN-IAM-003, RN-IAM-009 | RF-02.01 — Vigente | CA-02.01-P, CA-02.01-N, CA-02.01-L | POC-04 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| T §1,3 MOD-02; PDF p.3; DEC-137, DEC-138; T §4 Flotillas/GPS; DEC-137; DEC-138 | RN-IAM-003, RN-SUP-001, RN-IAM-009, RN-IAM-010 | RF-02.02 — Vigente | CA-02.02-P, CA-02.02-N, CA-02.02-L, CA-02.02-C | POC-04 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| DEC-137; DEC-138 | RN-IAM-009, RN-IAM-010 | RF-02.03 — Vigente | CA-02.03-P, CA-02.03-N, CA-02.03-L, CA-02.03-C | POC-04 aporte técnico parcial; BATCH 04/05 tras diseño BATCH 01 y validaciones condicionantes; no POC adicional |
| T §1,3 MOD-03; PDF p.2 | RN-CLI-001 | RF-03.01 — Vigente | CA-03.01-P, CA-03.01-N, CA-03.01-L | BATCH 04/05; no requiere POC específica |
| T §1,3 MOD-03; PDF p.2; T §1,3 MOD-02; PDF p.3; DEC-137, DEC-138 | RN-CLI-001, RN-IAM-003 | RF-03.02 — Vigente | CA-03.02-P, CA-03.02-N, CA-03.02-L | BATCH 04/05; no requiere POC específica |
| DEC-029; T §3 MOD-03; DEC-098; DEC-140 | RN-CLI-002, RN-IAM-004, RN-CAL-006 | RF-03.03 — Vigente | CA-03.03-P, CA-03.03-N, CA-03.03-L, CA-03.03-C | BATCH 04/05; no requiere POC específica |
| T §1,3 MOD-04; PDF pp.1–2 | RN-CON-001 | RF-04.01 — Vigente | CA-04.01-P, CA-04.01-N, CA-04.01-L | BATCH 04/05; no requiere POC específica |
| T §3 MOD-04 | RN-CON-002 | RF-04.02 — Vigente | CA-04.02-P, CA-04.02-N, CA-04.02-L, CA-04.02-C | BATCH 04/05; no requiere POC específica |
| T §1,3 MOD-04; PDF pp.1–2; T §1,3 MOD-02; PDF p.3; DEC-137, DEC-138; DEC-137 | RN-CON-001, RN-IAM-003, RN-IAM-009 | RF-04.03 — Vigente | CA-04.03-P, CA-04.03-N, CA-04.03-L | POC-04 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| DEC-017 | RN-VEH-001 | RF-05.01 — Vigente | CA-05.01-P, CA-05.01-N, CA-05.01-L | BATCH 04/05; no requiere POC específica |
| DEC-017 | RN-VEH-002 | RF-05.02 — Vigente | CA-05.02-P, CA-05.02-N, CA-05.02-L | BATCH 04/05; no requiere POC específica |
| T §3 MOD-05; DEC-118, DEC-124; DEC-118; DEC-124 | RN-VEH-003, RN-VEH-005, RN-VEH-006 | RF-05.03 — Vigente | CA-05.03-P, CA-05.03-N, CA-05.03-L | POC-02 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| DEC-004; DEC-005; T §3 MOD-06; T §4 Flotillas | RN-JOR-001, RN-JOR-002, RN-JOR-003 | RF-06.01 — Vigente | CA-06.01-P, CA-06.01-N, CA-06.01-L, CA-06.01-C | POC-06 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| T §4 Flotillas | RN-JOR-004 | RF-06.02 — Vigente | CA-06.02-P, CA-06.02-N, CA-06.02-L | BATCH 04/05; no requiere POC específica |
| T §3 MOD-06; T §7 POC-01 | RN-GEO-003 | RF-06.03 — Vigente | CA-06.03-P, CA-06.03-N, CA-06.03-L, CA-06.03-C | POC-01 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| T §1; PDF p.2; DEC-137; T §1,3 MOD-02; PDF p.3; DEC-137, DEC-138 | RN-TER-002, RN-IAM-009, RN-IAM-003 | RF-07.01 — Vigente | CA-07.01-P, CA-07.01-N, CA-07.01-L | BATCH 04/05; no requiere POC específica |
| DEC-012, DEC-066 | RN-TER-001 | RF-07.02 — Vigente | CA-07.02-P, CA-07.02-N, CA-07.02-L | POC-02, POC-07 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| DEC-002 | RN-FLO-001 | RF-08.01 — Vigente | CA-08.01-P, CA-08.01-N, CA-08.01-L | BATCH 04/05; no requiere POC específica |
| DEC-015; T §1,3 MOD-02; PDF p.3; DEC-137, DEC-138 | RN-FLO-002, RN-IAM-003 | RF-08.02 — Vigente | CA-08.02-P, CA-08.02-N, CA-08.02-L | BATCH 04/05; no requiere POC específica |
| DEC-015; DEC-016 | RN-FLO-003, RN-FLO-004 | RF-08.03 — Vigente | CA-08.03-P, CA-08.03-N, CA-08.03-L, CA-08.03-C | POC-06 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| T §4 Flotillas; DEC-112 | RN-FLO-005, RN-FLO-007 | RF-08.04 — Vigente | CA-08.04-P, CA-08.04-N, CA-08.04-L | BATCH 04/05; no requiere POC específica |
| DEC-112; DEC-113; DEC-114 | RN-FLO-007, RN-FLO-008, RN-TRA-007 | RF-08.05 — Vigente | CA-08.05-P, CA-08.05-N, CA-08.05-L, CA-08.05-C | POC-06 aporte técnico parcial; BATCH 04/05 tras diseño BATCH 01 y validaciones condicionantes; no POC adicional |
| DEC-026, DEC-082; DEC-084; DEC-124 | RN-TAR-001, RN-TAR-006, RN-VEH-006 | RF-09.01 — Vigente | CA-09.01-P, CA-09.01-N, CA-09.01-L | BATCH 04/05; no requiere POC específica |
| DEC-026, DEC-083; DEC-085 | RN-TAR-002, RN-TAR-007 | RF-09.02 — Vigente | CA-09.02-P, CA-09.02-N, CA-09.02-L | BATCH 04/05; no requiere POC específica |
| DEC-093 | RN-TAR-005 | RF-09.03 — Vigente | CA-09.03-P, CA-09.03-N, CA-09.03-L | BATCH 04/05; no requiere POC específica |
| DEC-091, DEC-026 | RN-TAR-003 | RF-09.04 — Vigente | CA-09.04-P, CA-09.04-N, CA-09.04-L, CA-09.04-C | POC-06 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| DEC-090 | RN-TAR-004 | RF-09.05 — Vigente | CA-09.05-P, CA-09.05-N, CA-09.05-L | BATCH 04/05; no requiere POC específica |
| T §1,4 Solicitudes; PDF p.2; DEC-119 | RN-SOL-001, RN-ENC-013 | RF-10.01 — Vigente | CA-10.01-P, CA-10.01-N, CA-10.01-L | BATCH 04/05; no requiere POC específica |
| T §4 Solicitudes; DEC-098; DEC-100; DEC-113 | RN-SOL-002, RN-IAM-004, RN-SAL-013, RN-FLO-008 | RF-10.02 — Vigente | CA-10.02-P, CA-10.02-N, CA-10.02-L, CA-10.02-C | POC-02, POC-04, POC-07 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| DEC-007, DEC-091; DEC-091, DEC-026 | RN-NEG-001, RN-TAR-003 | RF-11.01 — Vigente | CA-11.01-P, CA-11.01-N, CA-11.01-L, CA-11.01-C | POC-04, POC-07 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| DEC-007, DEC-091; DEC-091, DEC-026 | RN-NEG-001, RN-TAR-003 | RF-11.02 — Vigente | CA-11.02-P, CA-11.02-N, CA-11.02-L, CA-11.02-C | POC-04, POC-07 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| T §3 MOD-11; T §4 Solicitudes; DEC-097 | RN-NEG-002, RN-POL-009 | RF-11.03 — Vigente | CA-11.03-P, CA-11.03-N, CA-11.03-L, CA-11.03-C | POC-04, POC-07 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| T §1,3 MOD-11; PDF p.2 | RN-NEG-003 | RF-11.04 — Vigente | CA-11.04-P, CA-11.04-N, CA-11.04-L, CA-11.04-C | POC-06 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| T §3 MOD-11; T §4 Solicitudes | RN-NEG-004 | RF-11.05 — Vigente | CA-11.05-P, CA-11.05-N, CA-11.05-L, CA-11.05-C | POC-04 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| T §3 MOD-12; T §4 Solicitudes | RN-ADJ-001 | RF-12.01 — Vigente | CA-12.01-P, CA-12.01-N, CA-12.01-L, CA-12.01-C | POC-06, POC-07 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| DEC-019; T §4 Solicitudes; T §5; T §4 Saldo; DEC-096 | RN-ADJ-002, RN-SAL-006, RN-FIN-008 | RF-12.02 — Vigente | CA-12.02-P, CA-12.02-N, CA-12.02-L, CA-12.02-C | POC-06, POC-07 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| T §4 Solicitudes | RN-ADJ-003 | RF-12.03 — Vigente | CA-12.03-P, CA-12.03-N, CA-12.03-L, CA-12.03-C | POC-04, POC-06, POC-07 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| DEC-153 | RN-RES-009 | RF-12.04 — Vigente | CA-12.04-P, CA-12.04-N, CA-12.04-L, CA-12.04-C | POC-06 aporte técnico parcial; BATCH 04/05 tras diseño BATCH 01 y validaciones condicionantes; no POC adicional |
| DEC-045 | RN-RES-001 | RF-13.01 — Vigente | CA-13.01-P, CA-13.01-N, CA-13.01-L, CA-13.01-C | POC-06 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| DEC-036, DEC-045 | RN-RES-002 | RF-13.02 — Vigente | CA-13.02-P, CA-13.02-N, CA-13.02-L, CA-13.02-C | POC-06, POC-07 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| DEC-046 | RN-RES-003 | RF-13.03 — Vigente | CA-13.03-P, CA-13.03-N, CA-13.03-L | POC-04 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| T §4 Solicitudes | RN-RES-004 | RF-13.04 — Vigente | CA-13.04-P, CA-13.04-N, CA-13.04-L, CA-13.04-C | POC-06 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| DEC-048; T §4 Solicitudes; DEC-092; DEC-153 | RN-RES-005, RN-GEO-005, RN-RES-009 | RF-13.05 — Vigente | CA-13.05-P, CA-13.05-N, CA-13.05-L | POC-03 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| DEC-048; DEC-048; T §4 GPS | RN-RES-006, RN-RES-007 | RF-13.06 — Vigente | CA-13.06-P, CA-13.06-N, CA-13.06-L, CA-13.06-C | POC-04 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| DEC-018; DEC-125; DEC-126; DEC-127; DEC-128; DEC-129; DEC-130 | RN-VIA-001, RN-IAM-005, RN-IAM-006, RN-IAM-007, RN-IAM-008, RN-VIA-003, RN-VIA-004 | RF-14.01 — Vigente | CA-14.01-P, CA-14.01-N, CA-14.01-L, CA-14.01-C | POC-06 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| T §1,4 Viaje; PDF pp.2–3 | RN-VIA-002 | RF-14.02 — Vigente | CA-14.02-P, CA-14.02-N, CA-14.02-L, CA-14.02-C | POC-06 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| T §1,4 Viaje; PDF pp.2–3; DEC-019, DEC-096, DEC-156; T §3 MOD-22; T §7 POC-06; DEC-109 | RN-VIA-002, RN-FIN-003, RN-FIN-004, RN-CAN-016 | RF-14.03 — Vigente | CA-14.03-P, CA-14.03-N, CA-14.03-L, CA-14.03-C | POC-06 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| DEC-008; DEC-023; T §4 Encomiendas; DEC-119; DEC-120; DEC-135; DEC-136 | RN-ENC-001, RN-ENC-002, RN-ENC-013, RN-ENC-014, RN-ENC-022, RN-ENC-023 | RF-15.01 — Vigente | CA-15.01-P, CA-15.01-N, CA-15.01-L | BATCH 04/05; no requiere POC específica |
| DEC-008; T §1,4 Viaje; PDF pp.2–3 | RN-ENC-001, RN-VIA-002 | RF-15.02 — Vigente | CA-15.02-P, CA-15.02-N, CA-15.02-L, CA-15.02-C | POC-06 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| DEC-037; DEC-132 | RN-ENC-003, RN-ENC-019 | RF-15.03 — Vigente | CA-15.03-P, CA-15.03-N, CA-15.03-L | BATCH 04/05; no requiere POC específica |
| DEC-131, DEC-132, DEC-135; DEC-131 | RN-ENC-005, RN-ENC-018 | RF-15.04 — Vigente | CA-15.04-P, CA-15.04-N, CA-15.04-L | BATCH 04/05; no requiere POC específica |
| DEC-024; DEC-125; DEC-126; DEC-127; DEC-128; DEC-134 | RN-ENC-004, RN-IAM-005, RN-IAM-006, RN-IAM-007, RN-IAM-008, RN-ENC-021 | RF-15.05 — Vigente | CA-15.05-P, CA-15.05-N, CA-15.05-L, CA-15.05-C | POC-06 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| DEC-115, DEC-116, DEC-121, DEC-122, DEC-123, DEC-147; T §4 Encomiendas; DEC-115; DEC-116; DEC-117; DEC-121; DEC-122; DEC-145; DEC-146; DEC-147; DEC-149 | RN-ENC-006, RN-ENC-008, RN-ENC-011, RN-ENC-012, RN-INC-003, RN-ENC-015, RN-ENC-016, RN-ENC-024, RN-ENC-025, RN-ENC-026, RN-FIN-011 | RF-15.06 — Vigente | CA-15.06-P, CA-15.06-N, CA-15.06-L | BATCH 04/05; no requiere POC específica |
| DEC-123, DEC-147, DEC-148, DEC-149; DEC-116; DEC-123; DEC-133; DEC-147; DEC-148 | RN-ENC-007, RN-ENC-012, RN-ENC-017, RN-ENC-020, RN-ENC-026, RN-FIN-010 | RF-15.07 — Vigente | CA-15.07-P, CA-15.07-N, CA-15.07-L, CA-15.07-C | POC-06 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| T §3,4 Encomiendas | RN-ENC-009 | RF-15.08 — Vigente | CA-15.08-P, CA-15.08-N, CA-15.08-L | BATCH 04/05; no requiere POC específica |
| DEC-115; DEC-117; DEC-121; DEC-122; DEC-145; DEC-146 | RN-ENC-011, RN-INC-003, RN-ENC-015, RN-ENC-016, RN-ENC-024, RN-ENC-025 | RF-15.09 — Vigente | CA-15.09-P, CA-15.09-N, CA-15.09-L, CA-15.09-C | POC-06 aporte técnico parcial; BATCH 04/05 tras diseño BATCH 01 y validaciones condicionantes; no POC adicional |
| DEC-133; DEC-134 | RN-ENC-020, RN-ENC-021 | RF-15.10 — Vigente | CA-15.10-P, CA-15.10-N, CA-15.10-L, CA-15.10-C | POC-06 aporte técnico parcial; BATCH 04/05 tras diseño BATCH 01 y validaciones condicionantes; no POC adicional |
| DEC-118; DEC-119; DEC-135; DEC-136 | RN-VEH-005, RN-ENC-013, RN-ENC-022, RN-ENC-023 | RF-15.11 — Vigente | CA-15.11-P, CA-15.11-N, CA-15.11-L, CA-15.11-C | POC-06 aporte técnico parcial; BATCH 04/05 tras diseño BATCH 01 y validaciones condicionantes; no POC adicional |
| DEC-014; T §4 GPS; DEC-154 | RN-GEO-001, RN-GEO-007 | RF-16.01 — Vigente | CA-16.01-P, CA-16.01-N, CA-16.01-L, CA-16.01-C | POC-01, POC-04, POC-07 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| DEC-014; T §4 GPS; DEC-139 | RN-GEO-002, RN-IAM-011 | RF-16.02 — Vigente | CA-16.02-P, CA-16.02-N, CA-16.02-L, CA-16.02-C | POC-01, POC-04 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| T §1,4 GPS; PDF p.1; DEC-048; T §4 GPS; DEC-137 | RN-GEO-004, RN-RES-007, RN-IAM-009 | RF-16.03 — Vigente | CA-16.03-P, CA-16.03-N, CA-16.03-L, CA-16.03-C | POC-04 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| DEC-092; DEC-090 | RN-GEO-005, RN-TAR-004 | RF-16.04 — Vigente | CA-16.04-P, CA-16.04-N, CA-16.04-L | POC-03 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| T §1,3 MOD-17 | RN-COM-001 | RF-17.01 — Vigente | CA-17.01-P, CA-17.01-N, CA-17.01-L | POC-04 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| T §1,3 MOD-17; DEC-139 | RN-COM-001, RN-IAM-011 | RF-17.02 — Vigente | CA-17.02-P, CA-17.02-N, CA-17.02-L, CA-17.02-C | POC-04 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| T §1,3 MOD-17 | RN-COM-002 | RF-17.03 — Vigente | CA-17.03-P, CA-17.03-N, CA-17.03-L | BATCH 04/05; no requiere POC específica |
| T §3 MOD-18; T §1,3 MOD-02; PDF p.3; DEC-137, DEC-138 | RN-NOT-001, RN-IAM-003 | RF-18.01 — Vigente | CA-18.01-P, CA-18.01-N, CA-18.01-L, CA-18.01-C | POC-04 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| T §3 MOD-18 | RN-NOT-002 | RF-18.02 — Vigente | CA-18.02-P, CA-18.02-N, CA-18.02-L, CA-18.02-C | POC-01, POC-04 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| DEC-003; T §4 Saldo; DEC-138 | RN-SAL-003, RN-IAM-010 | RF-19.01 — Vigente | CA-19.01-P, CA-19.01-N, CA-19.01-L | BATCH 04/05; no requiere POC específica |
| DEC-022, DEC-028; T §4 Saldo; DEC-102 | RN-SAL-004, RN-SAL-014 | RF-19.02 — Vigente | CA-19.02-P, CA-19.02-N, CA-19.02-L, CA-19.02-C | POC-06 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| DEC-028 | RN-SAL-005 | RF-19.03 — Vigente | CA-19.03-P, CA-19.03-N, CA-19.03-L, CA-19.03-C | POC-06 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| T §4 Saldo; T §3 MOD-19; T §7 POC-06; DEC-100 | RN-SAL-006, RN-SAL-007, RN-SAL-013 | RF-19.04 — Vigente | CA-19.04-P, CA-19.04-N, CA-19.04-L, CA-19.04-C | POC-06, POC-07 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| DEC-011; DEC-019; T §4 Saldo | RN-SAL-001, RN-SAL-002 | RF-19.05 — Vigente | CA-19.05-P, CA-19.05-N, CA-19.05-L | BATCH 04/05; no requiere POC específica |
| DEC-099; DEC-102 | RN-SAL-012, RN-SAL-014 | RF-19.06 — Condicionado a validación contractual y legal | CA-19.06-P, CA-19.06-N, CA-19.06-L, CA-19.06-C | POC-05, POC-06 aporte técnico parcial; BATCH 04/05 tras diseño BATCH 01 y validaciones condicionantes; no POC adicional |
| DEC-100; DEC-102 | RN-SAL-013, RN-SAL-014 | RF-19.07 — Condicionado a validación contractual y legal | CA-19.07-P, CA-19.07-N, CA-19.07-L, CA-19.07-C | POC-06 aporte técnico parcial; BATCH 04/05 tras diseño BATCH 01 y validaciones condicionantes; no POC adicional |
| DEC-021; DEC-009, DEC-055; DEC-104 | RN-REC-001, RN-REC-002, RN-REC-008 | RF-20.01 — Vigente | CA-20.01-P, CA-20.01-N, CA-20.01-L | POC-05 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| T §4 Saldo | RN-REC-006 | RF-20.02 — Vigente | CA-20.02-P, CA-20.02-N, CA-20.02-L | POC-05, POC-01 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| T §4 Saldo; T §7 POC-05 | RN-REC-003 | RF-20.03 — Vigente | CA-20.03-P, CA-20.03-N, CA-20.03-L, CA-20.03-C | POC-05 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| T §3 MOD-20; T §7 POC-05; DEC-101; DEC-105 | RN-REC-004, RN-REC-007, RN-REC-009 | RF-20.04 — Vigente | CA-20.04-P, CA-20.04-N, CA-20.04-L, CA-20.04-C | POC-05, POC-06 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| T §4 Saldo; T §7 POC-05; T §4 Saldo; DEC-099 | RN-REC-003, RN-REC-005, RN-SAL-012 | RF-20.05 — Vigente | CA-20.05-P, CA-20.05-N, CA-20.05-L, CA-20.05-C | POC-05 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| DEC-101; DEC-102 | RN-REC-007, RN-SAL-014 | RF-20.06 — Condicionado a validación contractual y legal | CA-20.06-P, CA-20.06-N, CA-20.06-L, CA-20.06-C | POC-05, POC-06 aporte técnico parcial; BATCH 04/05 tras diseño BATCH 01 y validaciones condicionantes; no POC adicional |
| DEC-104; DEC-105 | RN-REC-008, RN-REC-009 | RF-20.07 — Capacidad vigente; absorción inicial condicionada a factibilidad y contrato | CA-20.07-P, CA-20.07-N, CA-20.07-L, CA-20.07-C | POC-05 aporte técnico parcial; BATCH 04/05 tras diseño BATCH 01 y validaciones condicionantes; no POC adicional |
| DEC-003; T §3 MOD-21; T §7 POC-06; DEC-102; DEC-113 | RN-TRA-001, RN-TRA-002, RN-SAL-014, RN-FLO-008 | RF-21.01 — Vigente | CA-21.01-P, CA-21.01-N, CA-21.01-L, CA-21.01-C | POC-06 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| DEC-022; T §4 Saldo; T §4 Saldo; DEC-114 | RN-TRA-003, RN-TRA-004, RN-TRA-006, RN-TRA-007 | RF-21.02 — Vigente | CA-21.02-P, CA-21.02-N, CA-21.02-L, CA-21.02-C | POC-06 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| T §3 MOD-21; T §7 POC-06; DEC-022; T §4 Saldo; T §4 Saldo; DEC-114; DEC-114 | RN-TRA-002, RN-TRA-003, RN-TRA-004, RN-TRA-006, RN-TRA-007, RN-TRA-005 | RF-21.03 — Vigente | CA-21.03-P, CA-21.03-N, CA-21.03-L, CA-21.03-C | POC-06 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| DEC-010; T §4 Tarifas; DEC-094; DEC-095; DEC-096; DEC-148 | RN-FIN-001, RN-FIN-006, RN-FIN-007, RN-FIN-008, RN-FIN-010 | RF-22.01 — Vigente | CA-22.01-P, CA-22.01-N, CA-22.01-L | BATCH 04/05; no requiere POC específica |
| DEC-019; T §4 Saldo; T §4 Saldo; DEC-096 | RN-FIN-002, RN-SAL-006, RN-FIN-008 | RF-22.02 — Vigente | CA-22.02-P, CA-22.02-N, CA-22.02-L, CA-22.02-C | POC-06, POC-07 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| DEC-019, DEC-096, DEC-156; T §3 MOD-22; T §7 POC-06; DEC-096 | RN-FIN-003, RN-FIN-004, RN-FIN-008 | RF-22.03 — Vigente | CA-22.03-P, CA-22.03-N, CA-22.03-L, CA-22.03-C | POC-06, POC-07 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| T §3 MOD-22; T §7 POC-06; DEC-042; DEC-156 | RN-FIN-004, RN-CAN-002, RN-CAN-023 | RF-22.04 — Vigente | CA-22.04-P, CA-22.04-N, CA-22.04-L, CA-22.04-C | POC-06, POC-07 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| T §4 Viaje | RN-FIN-005 | RF-22.05 — Vigente | CA-22.05-P, CA-22.05-N, CA-22.05-L, CA-22.05-C | POC-06 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| DEC-077; DEC-097 | RN-POL-004, RN-POL-009 | RF-22.06 — Vigente | CA-22.06-P, CA-22.06-N, CA-22.06-L, CA-22.06-C | BATCH 04/05 tras diseño BATCH 01; no requiere POC adicional |
| DEC-094; DEC-095; DEC-096 | RN-FIN-006, RN-FIN-007, RN-FIN-008 | RF-22.07 — Vigente | CA-22.07-P, CA-22.07-N, CA-22.07-L, CA-22.07-C | POC-06 aporte técnico parcial; BATCH 04/05 tras diseño BATCH 01 y validaciones condicionantes; no POC adicional |
| DEC-116; DEC-123; DEC-147; DEC-148 | RN-ENC-012, RN-ENC-017, RN-ENC-026, RN-FIN-010 | RF-22.08 — Vigente | CA-22.08-P, CA-22.08-N, CA-22.08-L, CA-22.08-C | POC-06 aporte técnico parcial; BATCH 04/05 tras diseño BATCH 01 y validaciones condicionantes; no POC adicional |
| DEC-149 | RN-FIN-011 | RF-22.09 — Vigente para seguridad; liquidación excepcional pendiente | CA-22.09-P, CA-22.09-N, CA-22.09-L, CA-22.09-C | POC-06 aporte técnico parcial; BATCH 04/05 tras diseño BATCH 01 y validaciones condicionantes; no POC adicional |
| DEC-103 | RN-FIN-009 | RF-22.10 — Condicionado a validación contractual y legal | CA-22.10-P, CA-22.10-N, CA-22.10-L, CA-22.10-C | POC-06 aporte técnico parcial; BATCH 04/05 tras diseño BATCH 01 y validaciones condicionantes; no POC adicional |
| DEC-029, DEC-042; DEC-042; DEC-107; DEC-111 | RN-CAN-001, RN-CAN-004, RN-CAN-014, RN-CAN-018 | RF-23.01 — Vigente | CA-23.01-P, CA-23.01-N, CA-23.01-L, CA-23.01-C | POC-06 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| DEC-042; DEC-041, DEC-047, DEC-140, DEC-141, DEC-142; DEC-140 | RN-CAN-003, RN-CAL-002, RN-CAL-006 | RF-23.02 — Vigente | CA-23.02-P, CA-23.02-N, CA-23.02-L, CA-23.02-C | POC-06 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| DEC-042; T §3 MOD-22; T §7 POC-06; DEC-107; DEC-155; DEC-156 | RN-CAN-002, RN-FIN-004, RN-CAN-014, RN-CAN-022, RN-CAN-023 | RF-23.03 — Vigente | CA-23.03-P, CA-23.03-N, CA-23.03-L, CA-23.03-C | POC-06 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| DEC-031, DEC-043 | RN-CAN-005 | RF-23.04 — Vigente | CA-23.04-P, CA-23.04-N, CA-23.04-L, CA-23.04-C | POC-06 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| DEC-044; DEC-110, DEC-156; DEC-049, DEC-109, DEC-110, DEC-157; DEC-110 | RN-CAN-006, RN-CAN-009, RN-CAN-017 | RF-23.05 — Condicionado a revisión legal y de seguridad | CA-23.05-P, CA-23.05-N, CA-23.05-L, CA-23.05-C | POC-06 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| DEC-034, DEC-106, DEC-107, DEC-150, DEC-152; DEC-106; DEC-107; DEC-150; DEC-106, DEC-107, DEC-150, DEC-152 | RN-CAN-007, RN-CAN-013, RN-CAN-014, RN-CAN-019, RN-CAN-011 | RF-23.06 — Vigente | CA-23.06-P, CA-23.06-N, CA-23.06-L, CA-23.06-C | BATCH 04/05; no requiere POC específica |
| DEC-049, DEC-150, DEC-151, DEC-152, DEC-153, DEC-154; DEC-150; DEC-151; DEC-152; DEC-153; DEC-154 | RN-CAN-008, RN-CAN-019, RN-CAN-020, RN-CAN-021, RN-RES-009, RN-GEO-007 | RF-23.07 — Vigente | CA-23.07-P, CA-23.07-N, CA-23.07-L, CA-23.07-C | BATCH 04/05; no requiere POC específica |
| DEC-049, DEC-109, DEC-110, DEC-157; T §1,4 Viaje; PDF pp.2–3; DEC-109; DEC-110; DEC-157 | RN-CAN-009, RN-VIA-002, RN-CAN-016, RN-CAN-017, RN-CAN-024 | RF-23.08 — Vigente | CA-23.08-P, CA-23.08-N, CA-23.08-L, CA-23.08-C | POC-06 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| DEC-150; DEC-152; DEC-154 | RN-CAN-019, RN-CAN-021, RN-GEO-007 | RF-23.09 — Vigente | CA-23.09-P, CA-23.09-N, CA-23.09-L, CA-23.09-C | POC-01, POC-02, POC-04 aporte técnico parcial; BATCH 04/05 tras diseño BATCH 01 y validaciones condicionantes; no POC adicional |
| DEC-155; DEC-156 | RN-CAN-022, RN-CAN-023 | RF-23.10 — Vigente | CA-23.10-P, CA-23.10-N, CA-23.10-L, CA-23.10-C | POC-06 aporte técnico parcial; BATCH 04/05 tras diseño BATCH 01 y validaciones condicionantes; no POC adicional |
| DEC-109; DEC-110; DEC-157 | RN-CAN-016, RN-CAN-017, RN-CAN-024 | RF-23.11 — Vigente | CA-23.11-P, CA-23.11-N, CA-23.11-L, CA-23.11-C | POC-06 aporte técnico parcial; BATCH 04/05 tras diseño BATCH 01 y validaciones condicionantes; no POC adicional |
| DEC-040; T §1 PDF p.3 | RN-CAL-001 | RF-24.01 — Vigente | CA-24.01-P, CA-24.01-N, CA-24.01-L | BATCH 04/05; no requiere POC específica |
| DEC-041, DEC-047, DEC-140, DEC-141, DEC-142; DEC-047; T §4 Viaje; DEC-140; DEC-141; DEC-142; DEC-143; DEC-144 | RN-CAL-002, RN-CAL-003, RN-CAL-006, RN-CAL-007, RN-CAL-008, RN-CAL-009, RN-CAL-010 | RF-24.02 — Vigente | CA-24.02-P, CA-24.02-N, CA-24.02-L, CA-24.02-C | POC-06 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| DEC-140; DEC-141; DEC-142; DEC-143; DEC-144 | RN-CAL-006, RN-CAL-007, RN-CAL-008, RN-CAL-009, RN-CAL-010 | RF-24.03 — Vigente | CA-24.03-P, CA-24.03-N, CA-24.03-L, CA-24.03-C | POC-04, POC-06 aporte técnico parcial; BATCH 04/05 tras diseño BATCH 01 y validaciones condicionantes; no POC adicional |
| DEC-040; T §3 MOD-25; DEC-139 | RN-INC-001, RN-IAM-011 | RF-25.01 — Vigente | CA-25.01-P, CA-25.01-N, CA-25.01-L, CA-25.01-C | BATCH 04/05; no requiere POC específica |
| DEC-047; DEC-047; T §4 Viaje; DEC-103; DEC-117; DEC-144 | RN-INC-002, RN-CAL-003, RN-FIN-009, RN-INC-003, RN-CAL-010 | RF-25.02 — Vigente | CA-25.02-P, CA-25.02-N, CA-25.02-L | BATCH 04/05; no requiere POC específica |
| T §4 Flotillas/GPS; DEC-014; T §4 GPS | RN-SUP-001, RN-GEO-001 | RF-26.01 — Vigente | CA-26.01-P, CA-26.01-N, CA-26.01-L, CA-26.01-C | POC-04 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| T §4 Flotillas/GPS; DEC-014; T §4 GPS | RN-SUP-001, RN-GEO-002 | RF-26.02 — Vigente | CA-26.02-P, CA-26.02-N, CA-26.02-L | POC-04 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| T §1,3 MOD-26; PDF p.1; T §4 Flotillas/GPS; DEC-138 | RN-SUP-003, RN-SUP-001, RN-IAM-010 | RF-26.03 — Vigente | CA-26.03-P, CA-26.03-N, CA-26.03-L | BATCH 04/05; no requiere POC específica |
| T §4 GPS; T §4 Flotillas; DEC-114 | RN-SUP-002, RN-FLO-005, RN-TRA-007 | RF-26.04 — Vigente | CA-26.04-P, CA-26.04-N, CA-26.04-L, CA-26.04-C | POC-04 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional |
| T §1,3 MOD-27; PDF p.1; T §1,3 MOD-02; PDF p.3; DEC-137, DEC-138 | RN-REP-001, RN-IAM-003 | RF-27.01 — Vigente | CA-27.01-P, CA-27.01-N, CA-27.01-L | BATCH 04/05; no requiere POC específica |
| T §1,3 MOD-27; PDF p.1; DEC-137 | RN-REP-002, RN-IAM-009 | RF-27.02 — Vigente | CA-27.02-P, CA-27.02-N, CA-27.02-L, CA-27.02-C | BATCH 04/05; no requiere POC específica |
| DEC-035; DEC-093 | RN-ADM-001, RN-TAR-005 | RF-28.01 — Vigente | CA-28.01-P, CA-28.01-N, CA-28.01-L | BATCH 04/05; no requiere POC específica |
| DEC-035; DEC-010; T §4 Tarifas | RN-ADM-002, RN-FIN-001 | RF-28.02 — Vigente | CA-28.02-P, CA-28.02-N, CA-28.02-L | BATCH 04/05; no requiere POC específica |
| T §3 MOD-28 | RN-ADM-003 | RF-28.03 — Vigente | CA-28.03-P, CA-28.03-N, CA-28.03-L | BATCH 04/05; no requiere POC específica |
| DEC-074 | RN-POL-001 | RF-28.04 — Vigente | CA-28.04-P, CA-28.04-N, CA-28.04-L | BATCH 04/05 tras diseño BATCH 01; no requiere POC adicional |
| DEC-075 | RN-POL-002 | RF-28.05 — Vigente | CA-28.05-P, CA-28.05-N, CA-28.05-L | BATCH 04/05 tras diseño BATCH 01; no requiere POC adicional |
| DEC-076 | RN-POL-003 | RF-28.06 — Vigente | CA-28.06-P, CA-28.06-N, CA-28.06-L | BATCH 04/05 tras diseño BATCH 01; no requiere POC adicional |
| DEC-077; DEC-097 | RN-POL-004, RN-POL-009 | RF-28.07 — Vigente | CA-28.07-P, CA-28.07-N, CA-28.07-L | BATCH 04/05 tras diseño BATCH 01; no requiere POC adicional |
| DEC-078; DEC-098 | RN-POL-005, RN-IAM-004 | RF-28.08 — Vigente | CA-28.08-P, CA-28.08-N, CA-28.08-L | BATCH 04/05 tras diseño BATCH 01; no requiere POC adicional |
| DEC-079; DEC-139 | RN-POL-006, RN-IAM-011 | RF-28.09 — Vigente | CA-28.09-P, CA-28.09-N, CA-28.09-L | BATCH 04/05 tras diseño BATCH 01; no requiere POC adicional |
| DEC-080 | RN-POL-007 | RF-28.10 — Vigente | CA-28.10-P, CA-28.10-N, CA-28.10-L | BATCH 04/05 tras diseño BATCH 01; no requiere POC adicional |
| DEC-081 | RN-POL-008 | RF-28.11 — Vigente | CA-28.11-P, CA-28.11-N, CA-28.11-L | BATCH 04/05 tras diseño BATCH 01; no requiere POC adicional |
| DEC-097; DEC-098 | RN-POL-009, RN-IAM-004 | RF-28.12 — Vigente | CA-28.12-P, CA-28.12-N, CA-28.12-L, CA-28.12-C | POC-06, POC-07 aporte técnico parcial; BATCH 04/05 tras diseño BATCH 01 y validaciones condicionantes; no POC adicional |
| DEC-139 | RN-IAM-011 | RF-28.13 — Condicionado a revisión legal de retención | CA-28.13-P, CA-28.13-N, CA-28.13-L, CA-28.13-C | BATCH 04/05 tras diseño BATCH 01 y validaciones condicionantes; no POC adicional |

## Índice inverso de 157 decisiones

| DEC | RN vinculadas o destino documental |
|---|---|
| DEC-001 | ADR-001 / stack / RNF / POC para decisión técnica; visión/alcance/README para decisiones territoriales, de nombre o fuera MVP; no RF artificial. |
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
| DEC-013 | ADR-001 / stack / RNF / POC para decisión técnica; visión/alcance/README para decisiones territoriales, de nombre o fuera MVP; no RF artificial. |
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
| DEC-027 | ADR-001 / stack / RNF / POC para decisión técnica; visión/alcance/README para decisiones territoriales, de nombre o fuera MVP; no RF artificial. |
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
| DEC-038 | ADR-001 / stack / RNF / POC para decisión técnica; visión/alcance/README para decisiones territoriales, de nombre o fuera MVP; no RF artificial. |
| DEC-039 | ADR-001 / stack / RNF / POC para decisión técnica; visión/alcance/README para decisiones territoriales, de nombre o fuera MVP; no RF artificial. |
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
| DEC-050 | ADR-001 / stack / RNF / POC para decisión técnica; visión/alcance/README para decisiones territoriales, de nombre o fuera MVP; no RF artificial. |
| DEC-051 | ADR-001 / stack / RNF / POC para decisión técnica; visión/alcance/README para decisiones territoriales, de nombre o fuera MVP; no RF artificial. |
| DEC-052 | ADR-001 / stack / RNF / POC para decisión técnica; visión/alcance/README para decisiones territoriales, de nombre o fuera MVP; no RF artificial. |
| DEC-053 | ADR-001 / stack / RNF / POC para decisión técnica; visión/alcance/README para decisiones territoriales, de nombre o fuera MVP; no RF artificial. |
| DEC-054 | ADR-001 / stack / RNF / POC para decisión técnica; visión/alcance/README para decisiones territoriales, de nombre o fuera MVP; no RF artificial. |
| DEC-055 | RN-REC-002 |
| DEC-056 | ADR-001 / stack / RNF / POC para decisión técnica; visión/alcance/README para decisiones territoriales, de nombre o fuera MVP; no RF artificial. |
| DEC-057 | ADR-001 / stack / RNF / POC para decisión técnica; visión/alcance/README para decisiones territoriales, de nombre o fuera MVP; no RF artificial. |
| DEC-058 | ADR-001 / stack / RNF / POC para decisión técnica; visión/alcance/README para decisiones territoriales, de nombre o fuera MVP; no RF artificial. |
| DEC-059 | ADR-001 / stack / RNF / POC para decisión técnica; visión/alcance/README para decisiones territoriales, de nombre o fuera MVP; no RF artificial. |
| DEC-060 | ADR-001 / stack / RNF / POC para decisión técnica; visión/alcance/README para decisiones territoriales, de nombre o fuera MVP; no RF artificial. |
| DEC-061 | ADR-001 / stack / RNF / POC para decisión técnica; visión/alcance/README para decisiones territoriales, de nombre o fuera MVP; no RF artificial. |
| DEC-062 | ADR-001 / stack / RNF / POC para decisión técnica; visión/alcance/README para decisiones territoriales, de nombre o fuera MVP; no RF artificial. |
| DEC-063 | ADR-001 / stack / RNF / POC para decisión técnica; visión/alcance/README para decisiones territoriales, de nombre o fuera MVP; no RF artificial. |
| DEC-064 | ADR-001 / stack / RNF / POC para decisión técnica; visión/alcance/README para decisiones territoriales, de nombre o fuera MVP; no RF artificial. |
| DEC-065 | ADR-001 / stack / RNF / POC para decisión técnica; visión/alcance/README para decisiones territoriales, de nombre o fuera MVP; no RF artificial. |
| DEC-066 | RN-TER-001 |
| DEC-067 | ADR-001 / stack / RNF / POC para decisión técnica; visión/alcance/README para decisiones territoriales, de nombre o fuera MVP; no RF artificial. |
| DEC-068 | ADR-001 / stack / RNF / POC para decisión técnica; visión/alcance/README para decisiones territoriales, de nombre o fuera MVP; no RF artificial. |
| DEC-069 | ADR-001 / stack / RNF / POC para decisión técnica; visión/alcance/README para decisiones territoriales, de nombre o fuera MVP; no RF artificial. |
| DEC-070 | ADR-001 / stack / RNF / POC para decisión técnica; visión/alcance/README para decisiones territoriales, de nombre o fuera MVP; no RF artificial. |
| DEC-071 | ADR-001 / stack / RNF / POC para decisión técnica; visión/alcance/README para decisiones territoriales, de nombre o fuera MVP; no RF artificial. |
| DEC-072 | ADR-001 / stack / RNF / POC para decisión técnica; visión/alcance/README para decisiones territoriales, de nombre o fuera MVP; no RF artificial. |
| DEC-073 | ADR-001 / stack / RNF / POC para decisión técnica; visión/alcance/README para decisiones territoriales, de nombre o fuera MVP; no RF artificial. |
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
| DEC-089 | ADR-001 / stack / RNF / POC para decisión técnica; visión/alcance/README para decisiones territoriales, de nombre o fuera MVP; no RF artificial. |
| DEC-090 | RN-TAR-004 |
| DEC-091 | RN-TAR-003, RN-NEG-001 |
| DEC-092 | RN-GEO-005 |
| DEC-093 | RN-TAR-005 |
| DEC-094 | RN-PEN-003, RN-FIN-006 |
| DEC-095 | RN-PEN-003, RN-FIN-007 |
| DEC-096 | RN-FIN-003, RN-PEN-003, RN-FIN-008 |
| DEC-097 | RN-PEN-008, RN-POL-009 |
| DEC-098 | RN-PEN-008, RN-IAM-004 |
| DEC-099 | RN-PEN-005, RN-PEN-016, RN-SAL-012 |
| DEC-100 | RN-PEN-005, RN-PEN-016, RN-SAL-013 |
| DEC-101 | RN-PEN-005, RN-PEN-016, RN-REC-007 |
| DEC-102 | RN-PEN-005, RN-PEN-016, RN-SAL-014 |
| DEC-103 | RN-PEN-005, RN-PEN-016, RN-FIN-009 |
| DEC-104 | RN-PEN-001, RN-REC-008 |
| DEC-105 | RN-PEN-001, RN-REC-009 |
| DEC-106 | RN-CAN-007, RN-CAN-011, RN-CAN-013 |
| DEC-107 | RN-CAN-007, RN-CAN-011, RN-CAN-014 |
| DEC-108 | RN-CAN-010, RN-CAN-015 |
| DEC-109 | RN-CAN-009, RN-CAN-016 |
| DEC-110 | RN-CAN-006, RN-CAN-009, RN-CAN-017 |
| DEC-111 | RN-PEN-002, RN-CAN-018 |
| DEC-112 | RN-FLO-007 |
| DEC-113 | RN-FLO-008 |
| DEC-114 | RN-TRA-005, RN-TRA-007 |
| DEC-115 | RN-ENC-006, RN-ENC-011 |
| DEC-116 | RN-ENC-006, RN-ENC-012 |
| DEC-117 | RN-INC-003 |
| DEC-118 | RN-VEH-003, RN-VEH-005 |
| DEC-119 | RN-ENC-013 |
| DEC-120 | RN-ENC-014 |
| DEC-121 | RN-ENC-006, RN-ENC-015 |
| DEC-122 | RN-ENC-006, RN-ENC-016 |
| DEC-123 | RN-ENC-006, RN-ENC-007, RN-ENC-017 |
| DEC-124 | RN-VEH-003, RN-VEH-006 |
| DEC-125 | RN-IAM-005 |
| DEC-126 | RN-IAM-006 |
| DEC-127 | RN-IAM-007 |
| DEC-128 | RN-IAM-008 |
| DEC-129 | RN-VIA-003 |
| DEC-130 | RN-CAN-010, RN-VIA-004 |
| DEC-131 | RN-ENC-005, RN-ENC-018 |
| DEC-132 | RN-ENC-005, RN-ENC-019 |
| DEC-133 | RN-ENC-020 |
| DEC-134 | RN-ENC-021 |
| DEC-135 | RN-ENC-005, RN-ENC-022 |
| DEC-136 | RN-ENC-023 |
| DEC-137 | RN-IAM-003, RN-IAM-009 |
| DEC-138 | RN-IAM-003, RN-IAM-010 |
| DEC-139 | RN-IAM-011 |
| DEC-140 | RN-CAL-002, RN-CAL-006 |
| DEC-141 | RN-CAL-002, RN-CAL-007 |
| DEC-142 | RN-CAL-002, RN-CAL-008 |
| DEC-143 | RN-CAL-009 |
| DEC-144 | RN-CAL-010 |
| DEC-145 | RN-ENC-024 |
| DEC-146 | RN-ENC-025 |
| DEC-147 | RN-ENC-006, RN-ENC-007, RN-ENC-026 |
| DEC-148 | RN-ENC-007, RN-ENC-010, RN-FIN-010 |
| DEC-149 | RN-ENC-007, RN-ENC-010, RN-FIN-011 |
| DEC-150 | RN-CAN-007, RN-CAN-008, RN-CAN-010, RN-CAN-011, RN-CAN-019 |
| DEC-151 | RN-CAN-008, RN-CAN-010, RN-CAN-020 |
| DEC-152 | RN-CAN-007, RN-CAN-008, RN-CAN-011, RN-CAN-021 |
| DEC-153 | RN-CAN-008, RN-RES-009 |
| DEC-154 | RN-CAN-008, RN-GEO-007 |
| DEC-155 | RN-CAN-022 |
| DEC-156 | RN-FIN-003, RN-CAN-006, RN-CAN-023 |
| DEC-157 | RN-CAN-009, RN-CAN-024 |

## Precedencia y límites

157 identificadores = 93 históricos conservados + 64 incorporaciones. DEC-108 es histórica sustituida; DEC-099–103, DEC-105, DEC-120 y DEC-139 mantienen condiciones. No se cierra revisión legal de DEC-044 ni se aprueban pesos/dimensiones, proveedor SMS o liquidación excepcional. No POC ejecutadas, producción ni BATCH 01 iniciado.

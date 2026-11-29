# Matriz de hallazgos — BATCH 00.5

Fecha: 27/11/2026, Guatemala. Línea base: `acb864b7e37a69f3c2e7df3e60c467170cd0ae00`. Estado: auditoría documental independiente de la implementación; no pruebas de software.

Los identificadores HALL de esta matriz pertenecen a BATCH 00.5; no renumeran ni reabren automáticamente los HALL históricos de BATCH 00.4.1/00.4.2. «Omisión reconocida» confirma un pendiente explícito; «riesgo potencial» no afirma un defecto ejecutado. Ningún hallazgo se clasifica CRÍTICO porque no se demostró impedimento para iniciar el diseño; los ALTO bloquean la implementación del dominio afectado, no todo BATCH 01.

Conteos: 0 CRÍTICO, 12 ALTO, 7 MEDIO, 1 BAJO y 1 INFORMATIVO; 21 total. No se identificó contradicción normativa irreconciliable. HALL-014 demuestra la diferencia entre CA numerado y caso funcional ejecutable; HALL-020 es una referencia contextual incompleta con respaldo transversal existente.

| Hallazgo | Severidad | Categoría | Asunto |
|---|---|---|---|
| [HALL-001](#hall-001) | ALTO | Omisión reconocida / finanzas | Contrato monetario y redondeo sin resolver |
| [HALL-002](#hall-002) | ALTO | Omisión reconocida / políticas | Negociación abierta y cambio de versión sin contrato temporal |
| [HALL-003](#hall-003) | ALTO | Ambigüedad reconocida / cancelación | Gracia y bloqueo ordinario carecen de frontera y precedencia |
| [HALL-004](#hall-004) | ALTO | Pendiente jurídico-comercial / finanzas | Interrupción segura y cargo por emergencia no tienen liquidación integral |
| [HALL-005](#hall-005) | ALTO | Omisión reconocida / pagos | Contracargos, reversión y déficit sin política ni permisos |
| [HALL-006](#hall-006) | ALTO | Omisión reconocida / afiliación y fondos | Desafiliación y compromisos concurrentes sin flujo completo |
| [HALL-007](#hall-007) | ALTO | Omisión técnica / seguridad PIN | PIN identifica servicio pero no tiene contrato contra abuso |
| [HALL-008](#hall-008) | ALTO | Omisión reconocida / seguridad y privacidad | RBAC, seguimiento por fase y conservación requieren decisiones de acceso |
| [HALL-009](#hall-009) | ALTO | Omisión reconocida / encomiendas | Devolución sin acuerdo o saldo no tiene desenlace operativo |
| [HALL-010](#hall-010) | MEDIO | Omisión de diseño prevista / operación | Máquinas de estados y recuperación aún no formalizadas |
| [HALL-011](#hall-011) | MEDIO | Omisión de protocolo / POC | Las siete POC requieren contratos de medición y decisión previos |
| [HALL-012](#hall-012) | MEDIO | Omisión reconocida / RNF | RNF de recuperación, accesibilidad y costo no tienen umbrales finales |
| [HALL-013](#hall-013) | MEDIO | Riesgo potencial / arquitectura | Límites transaccionales, eventos y recursos necesitan diseño explícito |
| [HALL-014](#hall-014) | MEDIO | Deficiencia documental / criterios | Algunos CA son notas de diseño o revisión editorial, no oráculos completos |
| [HALL-015](#hall-015) | MEDIO | Ambigüedad reconocida / territorio | Fronteras municipales, GPS impreciso y tránsito externo pendientes |
| [HALL-016](#hall-016) | ALTO | Omisión reconocida / conducta | Restricciones y sanciones no tienen política ejecutable aprobada |
| [HALL-017](#hall-017) | ALTO | Omisión reconocida / encomiendas y capacidad | Capacidad, carga discrepante y custodia sin definición operativa |
| [HALL-018](#hall-018) | MEDIO | Ambigüedad reconocida / analítica | Ventas, horas y agregados carecen de definición de cálculo |
| [HALL-019](#hall-019) | INFORMATIVO | Limitación de evidencia / fuentes | Fuentes primarias ausentes en las ubicaciones inspeccionadas |
| [HALL-020](#hall-020) | BAJO | Trazabilidad contextual / requerimientos | Control de acceso territorial no aparece como RN directa del RF |
| [HALL-021](#hall-021) | ALTO | Pendiente comercial / recargas | Costo de pasarela y monto neto a acreditar requieren decisión |

<a id="hall-001"></a>

## HALL-001 — Contrato monetario y redondeo sin resolver

- Severidad: **ALTO**. Categoría: Omisión reconocida / finanzas.
- Documento y ubicación exacta / evidencia verificable:
  - [docs/00-analisis/06-REQUERIMIENTOS-FUNCIONALES.md:1033](../../../docs/00-analisis/06-REQUERIMIENTOS-FUNCIONALES.md#L1033):  /  CA-22.01-L  /  Redondeo en fracciones distintas requiere PEN-06; no se fija regla nueva.  /  BATCH 04/05; no requiere POC específica  /
  - [docs/00-analisis/12-RIESGOS.md:32](../../../docs/00-analisis/12-RIESGOS.md#L32):  /  PEN-06  /  Redondeo monetario final  /  Especificar regla antes de liquidaciones reales  /
- Referencias DEC: DEC-010, DEC-019.
- Referencias RN: RN-ADJ-002, RN-FIN-001, RN-SAL-006, RN-SAL-007.
- RF: RF-12.02, RF-19.04, RF-22.01.
- CA aplicables (la dependencia no significa defecto en cada uno): CA-12.02-P, CA-12.02-N, CA-12.02-L, CA-12.02-C, CA-19.04-P, CA-19.04-N, CA-19.04-L, CA-19.04-C, CA-22.01-P, CA-22.01-N, CA-22.01-L.
- Descripción: La fórmula y el ejemplo exacto Q15 × 5% están definidos; no lo están escala monetaria, precisión intermedia, método y momento del redondeo ni su relación con reservar y liquidar. No se afirma un error en el ejemplo.
- Impacto: La suficiencia exacta de saldo y la conciliación admiten resultados distintos en fracciones no exactas.
- Recomendación: Presentar al PO opciones de precisión/redondeo y ejemplos de frontera; documentar una única política y el contrato de reserva/cargo, sin elegirla en esta auditoría.
- Dependencias: PEN-06; POC-06; diseño de Finance.
- Decisión del Product Owner: Sí: política monetaria; equipo técnico: representación exacta.
- Etapa recomendada: Antes de implementar Finance y de aprobar los casos monetarios completos de POC-06.

<a id="hall-002"></a>

## HALL-002 — Negociación abierta y cambio de versión sin contrato temporal

- Severidad: **ALTO**. Categoría: Omisión reconocida / políticas.
- Documento y ubicación exacta / evidencia verificable:
  - [docs/00-analisis/06-REQUERIMIENTOS-FUNCIONALES.md:1094](../../../docs/00-analisis/06-REQUERIMIENTOS-FUNCIONALES.md#L1094):  /  CA-22.06-C  /  Cambio de política y adjudicación concurrentes deben conservar una única versión comercial por servicio; orden y contrato de frontera se precisan en BATCH 01.  /  BATCH 04/05 tras diseño BATCH 01; no requiere POC adicional  /
  - [docs/00-analisis/12-RIESGOS.md:42](../../../docs/00-analisis/12-RIESGOS.md#L42):  /  PEN-16  /  Negociación abierta al cambiar tarifa: momento de congelación y tratamiento del cambio aún pendientes  /  Ratificación DEC-074–081 resuelta en BATCH 00.4.2; permanece precisión de negociación abierta en BATCH 01  /
  - [docs/00-analisis/15-GESTION-CAMBIOS.md:20](../../../docs/00-analisis/15-GESTION-CAMBIOS.md#L20): Las versiones aprobadas pueden programar entrada en vigor. Antes de la fecha programada no sustituyen la versión vigente; desde ella se resuelven nuevas operaciones conforme al contrato temporal que se precisará en BATCH 01. Zona horaria, precisión y conflictos simultáneos son detalles de diseño aún no fijados. El momento de congelación y tratamiento de negociaciones abiertas permanece pendiente en PEN-16; no se infiere de la ratificación.
- Referencias DEC: DEC-075, DEC-076, DEC-077, DEC-078, DEC-081, DEC-093.
- Referencias RN: RN-NEG-003, RN-POL-002, RN-POL-003, RN-POL-004, RN-POL-005, RN-POL-008, RN-TAR-005.
- RF: RF-09.03, RF-11.04, RF-22.06, RF-28.05, RF-28.06, RF-28.07, RF-28.08, RF-28.11.
- CA aplicables (la dependencia no significa defecto en cada uno): CA-09.03-P, CA-09.03-N, CA-09.03-L, CA-11.04-P, CA-11.04-N, CA-11.04-L, CA-11.04-C, CA-22.06-P, CA-22.06-N, CA-22.06-L, CA-22.06-C, CA-28.05-P, CA-28.05-N, CA-28.05-L, CA-28.06-P, CA-28.06-N, CA-28.06-L, CA-28.07-P, CA-28.07-N, CA-28.07-L, CA-28.08-P, CA-28.08-N, CA-28.08-L, CA-28.11-P, CA-28.11-N, CA-28.11-L.
- Descripción: DEC-074–081 están ratificadas. La historia de servicios adjudicados es obligatoria; sigue sin decidirse qué versión usar para una negociación abierta cuando cambia la política, ni el orden en la frontera adjudicación/vigencia.
- Impacto: Una oferta que era válida puede cambiar de mínimo o comisión al aceptarse; dos instancias pueden aplicar contratos diferentes si el diseño no fija un orden. Es riesgo de diseño, no fallo observado.
- Recomendación: PO decide tratamiento de negociación abierta; BATCH 01 define tiempo autoritativo, precisión, precedencia, configuración ausente/incompatible y resolución concurrente, conservando una sola versión por servicio.
- Dependencias: PEN-16; PER-P10; HALL-001; POC-06/07 en escenarios que incluyan políticas.
- Decisión del Product Owner: Sí para negociación abierta; detalles temporales por revisión técnica.
- Etapa recomendada: Resolver durante BATCH 01, antes de implementar Pricing/Marketplace/Finance.

<a id="hall-003"></a>

## HALL-003 — Gracia y bloqueo ordinario carecen de frontera y precedencia

- Severidad: **ALTO**. Categoría: Ambigüedad reconocida / cancelación.
- Documento y ubicación exacta / evidencia verificable:
  - [docs/00-analisis/06-REQUERIMIENTOS-FUNCIONALES.md:1167](../../../docs/00-analisis/06-REQUERIMIENTOS-FUNCIONALES.md#L1167):  /  CA-23.06-L  /  Origen del cronómetro y frontera exacta pendientes BATCH 01; casos completos condicionados.  /  BATCH 04/05; no requiere POC específica  /
  - [docs/00-analisis/06-REQUERIMIENTOS-FUNCIONALES.md:1180](../../../docs/00-analisis/06-REQUERIMIENTOS-FUNCIONALES.md#L1180):  /  CA-23.07-C  /  Resolución inicio/cancelación simultáneos pendiente de umbral.  /  BATCH 04/05; no requiere POC específica  /
  - [docs/00-analisis/05-REGLAS-NEGOCIO.md:127](../../../docs/00-analisis/05-REGLAS-NEGOCIO.md#L127):  /  RN-CAN-011  /  Liberación en gracia sin responsabilidad conductor según matriz propuesta  /  Propuesta  /  T §4 Viaje  /  Sin RF exigible: propuesta no ratificada  /  No habilitar sin decisión/diseño aprobado.  /
- Referencias DEC: DEC-029, DEC-034, DEC-042, DEC-049.
- Referencias RN: RN-CAN-001, RN-CAN-002, RN-CAN-004, RN-CAN-007, RN-CAN-008, RN-FIN-004.
- RF: RF-23.01, RF-23.03, RF-23.06, RF-23.07.
- CA aplicables (la dependencia no significa defecto en cada uno): CA-23.01-P, CA-23.01-N, CA-23.01-L, CA-23.01-C, CA-23.03-P, CA-23.03-N, CA-23.03-L, CA-23.03-C, CA-23.06-P, CA-23.06-N, CA-23.06-L, CA-23.06-C, CA-23.07-P, CA-23.07-N, CA-23.07-L, CA-23.07-C.
- Descripción: Los 30 s de referencia están aprobados; el evento de inicio del cronómetro, la inclusión de la frontera y el conflicto con inicio/cancelación no. PIN como umbral ordinario y la matriz de gracia siguen propuestos.
- Impacto: No existe oráculo completo para inicio y cancelación simultáneos ni para responsabilidad financiera en la frontera.
- Recomendación: PO ratifica umbral y efectos de gracia; especificar matriz por actor/etapa/motivo y orden autoritativo. Mantener interrupción segura habilitada.
- Dependencias: DEC-034/049; PEN-07/13; HALL-010; no adoptar propuestas de 180/30 s de expiración.
- Decisión del Product Owner: Sí para umbral y efectos; diseño del reloj por equipo técnico.
- Etapa recomendada: Durante BATCH 01; antes de implementación de cancelaciones y validación dependiente de POC-06.

<a id="hall-004"></a>

## HALL-004 — Interrupción segura y cargo por emergencia no tienen liquidación integral

- Severidad: **ALTO**. Categoría: Pendiente jurídico-comercial / finanzas.
- Documento y ubicación exacta / evidencia verificable:
  - [docs/00-analisis/06-REQUERIMIENTOS-FUNCIONALES.md:1155](../../../docs/00-analisis/06-REQUERIMIENTOS-FUNCIONALES.md#L1155):  /  CA-23.05-L  /  Revisión jurídica/seguridad PEN-08; registro no resuelve exigibilidad legal.  /  POC-06 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional  /
  - [docs/00-analisis/06-REQUERIMIENTOS-FUNCIONALES.md:1191](../../../docs/00-analisis/06-REQUERIMIENTOS-FUNCIONALES.md#L1191):  /  CA-23.08-L  /  Precio íntegro/comisión de interrupción siguen contrato/legal pendientes.  /  POC-06 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional  /
  - [docs/00-analisis/12-RIESGOS.md:28](../../../docs/00-analisis/12-RIESGOS.md#L28):  /  PEN-02  /  Compensación al cliente ante incumplimiento conductor  /  DEC-032; decisión y revisión legal  /
- Referencias DEC: DEC-019, DEC-031, DEC-043, DEC-044, DEC-049.
- Referencias RN: RN-CAN-005, RN-CAN-006, RN-CAN-009, RN-FIN-003, RN-FIN-004, RN-VIA-002.
- RF: RF-14.03, RF-22.03, RF-23.04, RF-23.05, RF-23.08.
- CA aplicables (la dependencia no significa defecto en cada uno): CA-14.03-P, CA-14.03-N, CA-14.03-L, CA-14.03-C, CA-22.03-P, CA-22.03-N, CA-22.03-L, CA-22.03-C, CA-23.04-P, CA-23.04-N, CA-23.04-L, CA-23.04-C, CA-23.05-P, CA-23.05-N, CA-23.05-L, CA-23.05-C, CA-23.08-P, CA-23.08-N, CA-23.08-L, CA-23.08-C.
- Descripción: DEC-044 mantiene equivalente a comisión ante emergencia; RC3 reconoce exigibilidad/clasificación pendientes y no fija precio/comisión de toda interrupción. DEC-032 no autoriza compensación concreta al cliente.
- Impacto: La implementación podría equiparar interrupción con finalización normal o inventar devolución/compensación. El incentivo inseguro ya figura como R-10; no se determina legalidad.
- Recomendación: Revisión profesional y decisión PO sobre matriz completa de interrupción/atribución/cobro y clasificación; separar registro seguro, disputa y liquidación. No modificar DEC-044 unilateralmente.
- Dependencias: PEN-02/07/08/18; RN-CAN-012 propuesta; HALL-003.
- Decisión del Product Owner: Sí, con asesoría jurídica/contable.
- Etapa recomendada: Antes de implementar cobros excepcionales y antes de piloto; diseño puede continuar con dependencias explícitas.

<a id="hall-005"></a>

## HALL-005 — Contracargos, reversión y déficit sin política ni permisos

- Severidad: **ALTO**. Categoría: Omisión reconocida / pagos.
- Documento y ubicación exacta / evidencia verificable:
  - [docs/00-analisis/06-REQUERIMIENTOS-FUNCIONALES.md:979](../../../docs/00-analisis/06-REQUERIMIENTOS-FUNCIONALES.md#L979):  /  CA-20.05-L  /  Contracargo/recuperación déficit permanecen PEN-11.  /  POC-05 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional  /
  - [docs/00-analisis/03-ACTORES.md:53](../../../docs/00-analisis/03-ACTORES.md#L53):  /  PER-P04  /  Ajustar saldo, reversar cobros o resolver contracargos manualmente  /  Integridad financiera y controversias  /  Requiere decisión PO/contrato y BATCH 01; no concedido a soporte  /
  - [docs/00-analisis/12-RIESGOS.md:37](../../../docs/00-analisis/12-RIESGOS.md#L37):  /  PEN-11  /  Contracargos y recuperación de déficit  /  Política financiera/contractual  /
- Referencias DEC: DEC-003.
- Referencias RN: RN-REC-003, RN-REC-004, RN-REC-005, RN-SAL-006, RN-SAL-007, RN-TRA-001, RN-TRA-002.
- RF: RF-19.04, RF-20.03, RF-20.04, RF-20.05, RF-21.01.
- CA aplicables (la dependencia no significa defecto en cada uno): CA-19.04-P, CA-19.04-N, CA-19.04-L, CA-19.04-C, CA-20.03-P, CA-20.03-N, CA-20.03-L, CA-20.03-C, CA-20.04-P, CA-20.04-N, CA-20.04-L, CA-20.04-C, CA-20.05-P, CA-20.05-N, CA-20.05-L, CA-20.05-C, CA-21.01-P, CA-21.01-N, CA-21.01-L, CA-21.01-C.
- Descripción: Los callbacks duplicados y abonos únicos están cubiertos; no hay política aprobada para pago previamente confirmado luego revertido, fondos ya distribuidos/consumidos o ajuste administrativo.
- Impacto: El proveedor y el saldo interno podrían divergir; prohibir negativos por concurrencia no resuelve déficit por reversión económica.
- Recomendación: Acordar política PO/proveedor para reversos, déficit, conciliación y facultades; diseñar estados y registros auditables. No dar a soporte permiso de mover fondos ni aprobar automáticamente ledger/compensatorios candidatos.
- Dependencias: PEN-11; PER-P04; contrato pasarela; POC-05/06; HALL-021.
- Decisión del Product Owner: Sí.
- Etapa recomendada: Antes de implementar reversión/conciliación completa y aprobar alcance de pagos de POC-05.

<a id="hall-006"></a>

## HALL-006 — Desafiliación y compromisos concurrentes sin flujo completo

- Severidad: **ALTO**. Categoría: Omisión reconocida / afiliación y fondos.
- Documento y ubicación exacta / evidencia verificable:
  - [docs/00-analisis/03-ACTORES.md:58](../../../docs/00-analisis/03-ACTORES.md#L58):  /  PER-P09  /  Iniciar desafiliación y resolver reservas durante ella  /  Devolución aporte no consumido y retiro de seguimiento  /  BATCH 01 define iniciador/flujo sin autorizar retiro de efectivo  /
  - [docs/00-analisis/06-REQUERIMIENTOS-FUNCIONALES.md:1018](../../../docs/00-analisis/06-REQUERIMIENTOS-FUNCIONALES.md#L1018):  /  CA-21.03-L  /  Modalidad retorno interno RN-TRA-005 sigue propuesta; no implica retiro efectivo.  /  POC-06 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional  /
  - [docs/00-analisis/05-REGLAS-NEGOCIO.md:31](../../../docs/00-analisis/05-REGLAS-NEGOCIO.md#L31):  /  RN-JOR-005  /  No cambiar vehículo o afiliación durante servicio activo  /  Propuesta  /  T §4 Flotillas  /  Sin RF exigible: propuesta no ratificada  /  No habilitar sin decisión/diseño aprobado.  /
- Referencias DEC: DEC-015, DEC-016, DEC-022.
- Referencias RN: RN-FLO-003, RN-FLO-004, RN-FLO-005, RN-JOR-004, RN-SUP-002, RN-TRA-002, RN-TRA-003, RN-TRA-004, RN-TRA-006.
- RF: RF-06.02, RF-08.03, RF-08.04, RF-21.02, RF-21.03, RF-26.04.
- CA aplicables (la dependencia no significa defecto en cada uno): CA-06.02-P, CA-06.02-N, CA-06.02-L, CA-08.03-P, CA-08.03-N, CA-08.03-L, CA-08.03-C, CA-08.04-P, CA-08.04-N, CA-08.04-L, CA-21.02-P, CA-21.02-N, CA-21.02-L, CA-21.02-C, CA-21.03-P, CA-21.03-N, CA-21.03-L, CA-21.03-C, CA-26.04-P, CA-26.04-N, CA-26.04-L, CA-26.04-C.
- Descripción: Está acordado preservar personal, devolver aporte libre y retirar seguimiento. Iniciador, modalidad de retorno y cambios de vehículo/afiliación durante servicio son pendientes o propuestas. No se define qué ocurre al liquidar una reserva después de iniciar desafiliación.
- Impacto: Fondos comprometidos pueden quedar sin destino o un cambio de contexto puede atribuir movimiento a una flotilla distinta; riesgo de implementación futura.
- Recomendación: PO define facultades y cambios admitidos; BATCH 01 modela desafiliación pendiente/final, resolución de compromisos y retorno con origen histórico, incluyendo carrera nueva afiliación/cobro/revocación. No imponer retorno interno como ya aprobado.
- Dependencias: PEN-19; PER-P09; RN-TRA-005; HALL-008/010; POC-06.
- Decisión del Product Owner: Sí en flujo/facultades y cambios en servicio.
- Etapa recomendada: Durante BATCH 01; antes de implementar afiliación/desafiliación financiera.

<a id="hall-007"></a>

## HALL-007 — PIN identifica servicio pero no tiene contrato contra abuso

- Severidad: **ALTO**. Categoría: Omisión técnica / seguridad PIN.
- Documento y ubicación exacta / evidencia verificable:
  - [docs/00-analisis/06-REQUERIMIENTOS-FUNCIONALES.md:612](../../../docs/00-analisis/06-REQUERIMIENTOS-FUNCIONALES.md#L612):  /  CA-14.01-N  /  PIN incorrecto/ajeno no inicia.  /  POC-06 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional  /
  - [docs/00-analisis/06-REQUERIMIENTOS-FUNCIONALES.md:699](../../../docs/00-analisis/06-REQUERIMIENTOS-FUNCIONALES.md#L699):  /  CA-15.05-N  /  PIN incorrecto/ajeno no confirma entrega.  /  POC-06 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional  /
  - [docs/00-analisis/03-ACTORES.md:22](../../../docs/00-analisis/03-ACTORES.md#L22):  /  PER-11  /  Destinatario  /  Recibir mediante PIN válido sin cuenta  /  Entrega de su encomienda  /  RF-15.03, RF-15.05  /  DEC-024, DEC-037  /  No acceso general a historial/chat/mapas.  /
- Referencias DEC: DEC-018, DEC-024, DEC-037, DEC-038.
- Referencias RN: RN-ENC-003, RN-ENC-004, RN-ENC-005, RN-VIA-001.
- RF: RF-14.01, RF-15.03, RF-15.04, RF-15.05.
- CA aplicables (la dependencia no significa defecto en cada uno): CA-14.01-P, CA-14.01-N, CA-14.01-L, CA-14.01-C, CA-15.03-P, CA-15.03-N, CA-15.03-L, CA-15.04-P, CA-15.04-N, CA-15.04-L, CA-15.05-P, CA-15.05-N, CA-15.05-L, CA-15.05-C.
- Descripción: Se exige PIN correcto del servicio y reintento sin doble efecto; los 18 documentos no fijan generación/custodia, vigencia, límites de intentos, regeneración, revocación y recuperación. No existe un esquema explícito de verificación del destinatario sin cuenta más allá del PIN.
- Impacto: Adivinación, reutilización o filtración del PIN son amenazas hipotéticas no probadas; el control mínimo no se puede auditar como diseño completo.
- Recomendación: Diseñar ciclo de vida de PIN, protección de secretos y autorización por recurso/estado; proponer al PO expiración, recuperación y bloqueos que afecten operación. Distinguir PIN de inicio de pasajeros del PIN de entrega.
- Dependencias: DEC-018/024/037/038; PER-P02/P03; HALL-010; pruebas de seguridad futuras.
- Decisión del Product Owner: Solo para reglas de expiración/bloqueo/recuperación con impacto de negocio.
- Etapa recomendada: BATCH 01, antes de implementar inicio y entrega; no se fijan longitud ni número de intentos aquí.

<a id="hall-008"></a>

## HALL-008 — RBAC, seguimiento por fase y conservación requieren decisiones de acceso

- Severidad: **ALTO**. Categoría: Omisión reconocida / seguridad y privacidad.
- Documento y ubicación exacta / evidencia verificable:
  - [docs/00-analisis/03-ACTORES.md:51](../../../docs/00-analisis/03-ACTORES.md#L51):  /  PER-P02  /  Consulta/edición completa de DPI, licencias y documentos  /  Datos privados y conductor aprobado  /  BATCH 01 minimización/campos/flujo; no acceso administrativo universal  /
  - [docs/00-analisis/03-ACTORES.md:56](../../../docs/00-analisis/03-ACTORES.md#L56):  /  PER-P07  /  Consulta de auditoría y conservación histórica de ubicación/chat  /  Trazabilidad y privacidad por ámbito  /  BATCH 01/PO definen alcance/retención PEN-14  /
  - [docs/00-analisis/06-REQUERIMIENTOS-FUNCIONALES.md:775](../../../docs/00-analisis/06-REQUERIMIENTOS-FUNCIONALES.md#L775):  /  CA-16.03-L  /  Detalle de fase y privacidad del siguiente se diseña en BATCH 01.  /  POC-04 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional  /
  - [docs/00-analisis/06-REQUERIMIENTOS-FUNCIONALES.md:1297](../../../docs/00-analisis/06-REQUERIMIENTOS-FUNCIONALES.md#L1297):  /  CA-26.04-C  /  Desafiliación y lectura/suscripción simultáneas no mantienen acceso en vivo.  /  POC-04 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional  /
- Referencias DEC: DEC-040, DEC-047, DEC-048, DEC-079.
- Referencias RN: RN-ADM-003, RN-CAL-003, RN-COM-001, RN-CON-001, RN-FLO-005, RN-GEO-004, RN-IAM-001, RN-IAM-003, RN-INC-001, RN-INC-002, RN-POL-006, RN-REP-002, RN-RES-007, RN-SUP-001, RN-SUP-002.
- RF: RF-01.01, RF-02.01, RF-02.02, RF-04.03, RF-16.03, RF-17.02, RF-25.01, RF-25.02, RF-26.04, RF-27.02, RF-28.03, RF-28.09.
- CA aplicables (la dependencia no significa defecto en cada uno): CA-01.01-P, CA-01.01-N, CA-01.01-L, CA-02.01-P, CA-02.01-N, CA-02.01-L, CA-02.02-P, CA-02.02-N, CA-02.02-L, CA-02.02-C, CA-04.03-P, CA-04.03-N, CA-04.03-L, CA-16.03-P, CA-16.03-N, CA-16.03-L, CA-16.03-C, CA-17.02-P, CA-17.02-N, CA-17.02-L, CA-17.02-C, CA-25.01-P, CA-25.01-N, CA-25.01-L, CA-25.01-C, CA-25.02-P, CA-25.02-N, CA-25.02-L, CA-26.04-P, CA-26.04-N, CA-26.04-L, CA-26.04-C, CA-27.02-P, CA-27.02-N, CA-27.02-L, CA-27.02-C, CA-28.03-P, CA-28.03-N, CA-28.03-L, CA-28.09-P, CA-28.09-N, CA-28.09-L.
- Descripción: Las facultades generales están explícitas y no conceden acceso universal. Faltan matriz acción/recurso/campo/fase, permisos históricos, retención/eliminación y contrato de revocación en sesiones, suscripciones y exportaciones ya abiertas.
- Impacto: Un filtro de interfaz no garantiza aislamiento; persistencia de suscripciones o copias exportadas podría prolongar acceso. Son escenarios de amenaza, no filtraciones verificadas.
- Recomendación: Diseñar mínimo privilegio en API/Storage/Realtime y casos de revocación; PO confirma facultades y políticas de datos con asesoría pertinente. Precisar vista del siguiente sin exponer pasajero previo; auditar push y exportación con las mismas restricciones.
- Dependencias: PER-P01–P07/P10/P11; PEN-14/18; RNF-01/02/12; POC-04.
- Decisión del Product Owner: Sí para facultades y conservación; mecanismos técnicos durante BATCH 01.
- Etapa recomendada: Antes de implementar dominios con documentos, ubicación, soporte o exportación; diseño de autorización en BATCH 01.

<a id="hall-009"></a>

## HALL-009 — Devolución sin acuerdo o saldo no tiene desenlace operativo

- Severidad: **ALTO**. Categoría: Omisión reconocida / encomiendas.
- Documento y ubicación exacta / evidencia verificable:
  - [docs/00-analisis/06-REQUERIMIENTOS-FUNCIONALES.md:712](../../../docs/00-analisis/06-REQUERIMIENTOS-FUNCIONALES.md#L712):  /  CA-15.06-L  /  Sin acuerdo/saldo requiere soporte; PEN-10 sigue pendiente.  /  BATCH 04/05; no requiere POC específica  /
  - [docs/00-analisis/06-REQUERIMIENTOS-FUNCIONALES.md:724](../../../docs/00-analisis/06-REQUERIMIENTOS-FUNCIONALES.md#L724):  /  CA-15.07-L  /  Reserva adicional y liquidación conjunta RN-ENC-010 siguen propuestas.  /  POC-06 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional  /
  - [docs/00-analisis/12-RIESGOS.md:36](../../../docs/00-analisis/12-RIESGOS.md#L36):  /  PEN-10  /  Devolución sin acuerdo/saldo y comisión adicional  /  Procedimiento de soporte; diseño candidato  /
- Referencias DEC: DEC-039.
- Referencias RN: RN-ENC-006, RN-ENC-007, RN-ENC-008.
- RF: RF-15.06, RF-15.07.
- CA aplicables (la dependencia no significa defecto en cada uno): CA-15.06-P, CA-15.06-N, CA-15.06-L, CA-15.07-P, CA-15.07-N, CA-15.07-L, CA-15.07-C.
- Descripción: El adicional debe acordarse y registrarse, sin abandono. Reserva adicional/liquidación conjunta son propuestas; escalar a soporte no define acción autorizada, custodia ni resolución si el pagador no responde.
- Impacto: Encomienda y conductor pueden quedar en estado abierto con fondos insuficientes y sin cierre legítimo; no existe oráculo de excepción.
- Recomendación: PO define desenlaces y facultades de soporte; documentar estados, acuerdo verificable, protección de la encomienda y efectos financieros sin inventar adicional o retirar fondos arbitrariamente.
- Dependencias: PEN-09/10; PER-P03/P04; RN-ENC-010 propuesta; HALL-004/010/017.
- Decisión del Product Owner: Sí.
- Etapa recomendada: Durante BATCH 01 para flujo; antes de implementar devolución o probar liquidación adicional en POC-06.

<a id="hall-010"></a>

## HALL-010 — Máquinas de estados y recuperación aún no formalizadas

- Severidad: **MEDIO**. Categoría: Omisión de diseño prevista / operación.
- Documento y ubicación exacta / evidencia verificable:
  - [docs/00-analisis/06-REQUERIMIENTOS-FUNCIONALES.md:625](../../../docs/00-analisis/06-REQUERIMIENTOS-FUNCIONALES.md#L625):  /  CA-14.02-L  /  Diagrama definitivo de transiciones se define en BATCH 01.  /  POC-06 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional  /
  - [docs/00-analisis/06-REQUERIMIENTOS-FUNCIONALES.md:664](../../../docs/00-analisis/06-REQUERIMIENTOS-FUNCIONALES.md#L664):  /  CA-15.02-L  /  Nombres/transiciones exactos se diseñan en BATCH 01.  /  POC-06 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional  /
  - [docs/00-analisis/08-FLUJOS-OPERATIVOS.md:18](../../../docs/00-analisis/08-FLUJOS-OPERATIVOS.md#L18): Adjudicado → hacia recogida → espera → PIN válido → en curso → finalizado. Conductor tiene máximo un actual y un siguiente; puede recibir y negociar siguiente en cualquier momento activo del actual, sin iniciar el siguiente antes del cierre actual. ETA siguiente incluye tiempo restante, traslado y transición. No mostrar ocupado/disponible ni destino/ubicación del pasajero anterior. Evitar interacción al conducir.
- Referencias DEC: DEC-004, DEC-005, DEC-008, DEC-017, DEC-036, DEC-045.
- Referencias RN: RN-ADJ-001, RN-CON-002, RN-ENC-001, RN-GEO-003, RN-JOR-001, RN-JOR-002, RN-JOR-003, RN-NEG-002, RN-NEG-003, RN-NOT-002, RN-RES-001, RN-RES-002, RN-RES-004, RN-SOL-002, RN-VEH-002, RN-VIA-002.
- RF: RF-04.02, RF-05.02, RF-06.01, RF-06.03, RF-10.02, RF-11.03, RF-11.04, RF-12.01, RF-13.01, RF-13.02, RF-13.04, RF-14.02, RF-15.02, RF-18.02.
- CA aplicables (la dependencia no significa defecto en cada uno): CA-04.02-P, CA-04.02-N, CA-04.02-L, CA-04.02-C, CA-05.02-P, CA-05.02-N, CA-05.02-L, CA-06.01-P, CA-06.01-N, CA-06.01-L, CA-06.01-C, CA-06.03-P, CA-06.03-N, CA-06.03-L, CA-06.03-C, CA-10.02-P, CA-10.02-N, CA-10.02-L, CA-10.02-C, CA-11.03-P, CA-11.03-N, CA-11.03-L, CA-11.03-C, CA-11.04-P, CA-11.04-N, CA-11.04-L, CA-11.04-C, CA-12.01-P, CA-12.01-N, CA-12.01-L, CA-12.01-C, CA-13.01-P, CA-13.01-N, CA-13.01-L, CA-13.01-C, CA-13.02-P, CA-13.02-N, CA-13.02-L, CA-13.02-C, CA-13.04-P, CA-13.04-N, CA-13.04-L, CA-13.04-C, CA-14.02-P, CA-14.02-N, CA-14.02-L, CA-14.02-C, CA-15.02-P, CA-15.02-N, CA-15.02-L, CA-15.02-C, CA-18.02-P, CA-18.02-N, CA-18.02-L, CA-18.02-C.
- Descripción: Los flujos e invariantes existen, pero no una tabla total de estados/eventos/guardas/actores/efectos/error y recuperación para todas las entidades. CA-13.04-P dice PIN genérico, mientras el PIN acordado para encomiendas es de entrega: se necesita tipado por servicio, sin inferir PIN de recogida.
- Impacto: Carreras suspensión/adjudicación, desconexión/inicio, expiración/aceptación y entrega/devolución admiten implementaciones incompatibles sin contrato. No se prueba una contradicción general del modelo.
- Recomendación: BATCH 01 formaliza estados de conductores, vehículos, jornada, invitación/afiliación, solicitud, oferta, servicio, reserva y disputa; incluye mensajes tardíos, reinicio, confirmación perdida, transición terminal y operaciones simultáneas.
- Dependencias: HALL-002/003/006/007/009; POC-01/04/06; permisos sin definir.
- Decisión del Product Owner: Cuando el diagrama revele una regla de negocio no acordada; no para mera notación UML.
- Etapa recomendada: Durante BATCH 01 antes de su aprobación.

<a id="hall-011"></a>

## HALL-011 — Las siete POC requieren contratos de medición y decisión previos

- Severidad: **MEDIO**. Categoría: Omisión de protocolo / POC.
- Documento y ubicación exacta / evidencia verificable:
  - [docs/00-analisis/13-PLAN-POC.md:10](../../../docs/00-analisis/13-PLAN-POC.md#L10):  /  POC-01 GPS Android/iOS  /  Aplicaciones compiladas en dispositivos reales, pantalla abierta/minimizada/bloqueada, ahorro batería, pérdida internet, cierre forzado, reconexión, detención GPS al desconectar, push/mapas/retorno checkout. Propuesta: 60 min/dispositivo; latencia entrega posición p95 <5 s en conexión estable; detectar ubicación obsoleta <=60 s según estado; medir batería/hora; acceso no autorizado rechazado. No exigir reactivación tras cierre forzado si SO no lo permite.  /
  - [docs/00-analisis/13-PLAN-POC.md:12](../../../docs/00-analisis/13-PLAN-POC.md#L12):  /  POC-03 Google Maps  /  Probar cobertura y rutas reales en Quezaltepeque, geocoding/Places, ETA/distancia de recogida y servicio, calles restringidas; modo DRIVE como candidato para tuc-tuc (no asumir modo motocicleta equivalente). Comparar con recorridos reales y fijar umbrales de error antes de aceptación.  /
  - [docs/00-analisis/13-PLAN-POC.md:16](../../../docs/00-analisis/13-PLAN-POC.md#L16):  /  POC-07 Escalabilidad horizontal y modular  /  k6 con 100, 1,000, 5,000, 17,000 y 50,000 conductores simultáneos como escenarios sintéticos; mezclar GPS, solicitudes, ofertas, reservas y finanzas; comparar una y múltiples instancias, CPU/RAM, conexiones, escrituras, colas, Realtime, latencia y errores; fallar instancia y verificar estado persistido. Metas candidatas: API ordinaria p95 <500 ms, crítica <300 ms bajo carga definida; errores internos <0.1%; cero adjudicaciones incompatibles, duplicados, saldos negativos por concurrencia, pérdida de eventos financieros; disponibilidad objetivo 99.9% (medir separadamente durante ventana definida). Documentar infraestructura, carga, duración, cuello de botella y costo. No exigir alcanzar 50k en infraestructura piloto sin dimensionamiento.  /
- Referencias DEC: DEC-012, DEC-019, DEC-048, DEC-066, DEC-090, DEC-092.
- Referencias RN: RN-FIN-002, RN-GEO-005, RN-REC-003, RN-RES-005, RN-SAL-006, RN-TAR-004, RN-TER-001, RN-VEH-003.
- RF: RF-05.03, RF-07.02, RF-13.05, RF-16.04, RF-20.03, RF-22.02.
- CA aplicables (la dependencia no significa defecto en cada uno): CA-05.03-P, CA-05.03-N, CA-05.03-L, CA-07.02-P, CA-07.02-N, CA-07.02-L, CA-13.05-P, CA-13.05-N, CA-13.05-L, CA-16.04-P, CA-16.04-N, CA-16.04-L, CA-20.03-P, CA-20.03-N, CA-20.03-L, CA-20.03-C, CA-22.02-P, CA-22.02-N, CA-22.02-L, CA-22.02-C.
- Descripción: Hay objetivos, escenarios y evidencia transversal, pero faltan muestras/duración por POC, oráculos de fronteras, límites de batería/ETA/fanout, matriz de fallos y aceptación formal de metas candidatas. La disponibilidad 99.9% no se demuestra con una corrida corta.
- Impacto: No se podría emitir aprobación/rechazo reproducible de toda la POC solo con una demo exitosa o un percentil sin población definida.
- Recomendación: BATCH 01 propone protocolos medibles por POC; PO/equipo aprueban metas y alcance antes de ejecución. Registrar incertidumbre/rechazo/repetición, sin ejecutar ni agregar POC.
- Dependencias: PEN-03/04/13/15/20; HALL-001/002/005/007/008/010/012/015/021.
- Decisión del Product Owner: Sí para metas de producto y proveedor; revisión técnica de protocolo.
- Etapa recomendada: Antes de la POC específica en BATCH 02; puede prepararse durante BATCH 01.

<a id="hall-012"></a>

## HALL-012 — RNF de recuperación, accesibilidad y costo no tienen umbrales finales

- Severidad: **MEDIO**. Categoría: Omisión reconocida / RNF.
- Documento y ubicación exacta / evidencia verificable:
  - [docs/00-analisis/07-REQUERIMIENTOS-NO-FUNCIONALES.md:16](../../../docs/00-analisis/07-REQUERIMIENTOS-NO-FUNCIONALES.md#L16):  /  RNF-07  /  Recuperación y disponibilidad operativa continua  /  Medir disponibilidad en ventana definida; restauración y fallos documentados  /  24/7 intención del PDF; 99.9% meta candidata; RPO/RTO pendientes  /
  - [docs/00-analisis/07-REQUERIMIENTOS-NO-FUNCIONALES.md:20](../../../docs/00-analisis/07-REQUERIMIENTOS-NO-FUNCIONALES.md#L20):  /  RNF-11  /  Accesibilidad  /  Verificar lectores de pantalla, foco, texto escalable, contraste y alternativas a color en flujos críticos  /  Estándar/versión y umbral pendientes; no afirmar certificación  /
  - [docs/00-analisis/12-RIESGOS.md:46](../../../docs/00-analisis/12-RIESGOS.md#L46):  /  PEN-20  /  Métricas/SLA, RPO/RTO, accesibilidad y presupuesto real  /  Acordar umbrales y validar infraestructura  /
- Referencias DEC: DEC-014.
- Referencias RN: RN-GEO-001, RN-IAM-001, RN-NOT-002.
- RF: RF-01.01, RF-16.01, RF-18.02.
- CA aplicables (la dependencia no significa defecto en cada uno): CA-01.01-P, CA-01.01-N, CA-01.01-L, CA-16.01-P, CA-16.01-N, CA-16.01-L, CA-16.01-C, CA-18.02-P, CA-18.02-N, CA-18.02-L, CA-18.02-C.
- Descripción: RNF-07–11/14/16 identifican metas o pendientes: ventana de disponibilidad, RPO/RTO, muestra de UX, estándar de accesibilidad, retención operativa y presupuesto. No constituyen SLA verificable ni restauración demostrada.
- Impacto: La salida de diseño/POC/lanzamiento carecería de límites acordados y podría aceptar resultados no comparables.
- Recomendación: Definir escenarios de recuperación y evidencia de restauración, objetivos medibles y presupuesto con PO; no prometer disponibilidad o accesibilidad certificada.
- Dependencias: PEN-14/20; RNF-07–11/14/16; HALL-011/013.
- Decisión del Product Owner: Sí para objetivos y presupuesto; especialistas para diseño.
- Etapa recomendada: Durante BATCH 01 para contratos; antes de aceptar POC/lanzamiento para metas aplicables.

<a id="hall-013"></a>

## HALL-013 — Límites transaccionales, eventos y recursos necesitan diseño explícito

- Severidad: **MEDIO**. Categoría: Riesgo potencial / arquitectura.
- Documento y ubicación exacta / evidencia verificable:
  - [docs/decisiones/ADR-001.md:42](../../../docs/decisiones/ADR-001.md#L42):  /  RA-006  /  Sin ciclos  /  Análisis de dependencias  /
  - [docs/decisiones/ADR-001.md:44](../../../docs/decisiones/ADR-001.md#L44):  /  RA-008  /  Eventos persistentes  /  Commit de negocio y Outbox juntos  /
  - [docs/decisiones/ADR-001.md:57](../../../docs/decisiones/ADR-001.md#L57):  /  RA-021  /  Límites de recursos municipales  /  Medir consumo y diseñar aislamiento; valores pendientes  /
  - [docs/00-analisis/09-STACK-TECNOLOGICO.md:6](../../../docs/00-analisis/09-STACK-TECNOLOGICO.md#L6): Monolito modular evolutivo NestJS/Node/TypeScript, DDD, arquitectura hexagonal en dominios complejos, contratos internos sin ciclos, eventos persistentes y Transactional Outbox en misma transacción de negocio. API REST stateless, instancias replicables y balanceador; workers independientes, Docker, adaptadores externos. PostgreSQL centralizado con PostGIS, contexto municipal, índices compuestos/geoespaciales. Operaciones de adjudicación y reserva/cobro de comisión atómicas; efectos secundarios asíncronos, consumidores idempotentes, reintentos y reconciliación. Supabase Auth, Storage, Realtime. No base independiente por municipio inicialmente. Segmentación municipal para solicitudes y canales privados por servicio, usuario, flotilla; autorización en backend y políticas de acceso. Redis, réplicas, particiones, GPS especializado y Realtime alternativo solo según mediciones. Finanzas y viajes permanecen juntos mientras sea útil la consistencia transaccional. No imponer Kafka/Kubernetes/microservicios desde piloto. Dominios: Identity & Access, Territory, Fleet Management, Driver Operations, Marketplace, Service Operations, Location, Pricing, Finance, Communication, Trust & Safety, Analytics. 28 módulos funcionales no implican 28 servicios independientes.
- Referencias DEC: DEC-019.
- Referencias RN: RN-ADJ-002, RN-FIN-003, RN-FIN-004, RN-IAM-003, RN-NOT-001, RN-SAL-006, RN-SAL-007.
- RF: RF-12.02, RF-18.01, RF-19.04, RF-22.03.
- CA aplicables (la dependencia no significa defecto en cada uno): CA-12.02-P, CA-12.02-N, CA-12.02-L, CA-12.02-C, CA-18.01-P, CA-18.01-N, CA-18.01-L, CA-18.01-C, CA-19.04-P, CA-19.04-N, CA-19.04-L, CA-19.04-C, CA-22.03-P, CA-22.03-N, CA-22.03-L, CA-22.03-C.
- Descripción: La arquitectura define contratos sin ciclos, Outbox en la transacción y workers; no contiene aún mapa MOD→dominio/propietario de datos, dependencias permitidas, esquema de eventos, orden/deduplicación, ni presupuesto por municipio. Es trabajo previsto de BATCH 01.
- Impacto: Compartir PostgreSQL con GPS, finanzas, reportes y workers puede producir contención; callbacks/eventos reintentados pueden repetir efectos si el diseño no concreta invariantes. No se ha medido saturación ni probado un ciclo real.
- Recomendación: Conservar stack; formalizar módulos/puertos, transacción financiera+Outbox, contratos de consumidor y reconciliación, aislamiento de cargas y capacidad por municipio. Medir antes de extraer microservicios o imponer complementos candidatos.
- Dependencias: DEC-059–072; RA-001–022; RNF-03–06/13–16; POC-02/04/06/07; PEN-17/20.
- Decisión del Product Owner: No para detallar la arquitectura aprobada; sí si se propone cambio estructural/proveedor.
- Etapa recomendada: Durante BATCH 01; validar capacidad luego en POC-07.

<a id="hall-014"></a>

## HALL-014 — Algunos CA son notas de diseño o revisión editorial, no oráculos completos

- Severidad: **MEDIO**. Categoría: Deficiencia documental / criterios.
- Documento y ubicación exacta / evidencia verificable:
  - [docs/00-analisis/06-REQUERIMIENTOS-FUNCIONALES.md:58](../../../docs/00-analisis/06-REQUERIMIENTOS-FUNCIONALES.md#L58):  /  CA-01.01-L  /  Caducidad exacta depende del contrato Auth de BATCH 01.  /  POC-01 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional  /
  - [docs/00-analisis/06-REQUERIMIENTOS-FUNCIONALES.md:1168](../../../docs/00-analisis/06-REQUERIMIENTOS-FUNCIONALES.md#L1168):  /  CA-23.06-C  /  Carrera temporizador/cancelación requiere contrato antes de implementar.  /  BATCH 04/05; no requiere POC específica  /
  - [docs/00-analisis/06-REQUERIMIENTOS-FUNCIONALES.md:826](../../../docs/00-analisis/06-REQUERIMIENTOS-FUNCIONALES.md#L826):  /  CA-17.03-L  /  Conserva alcance original del PDF como antecedente sustituido.  /  BATCH 04/05; no requiere POC específica  /
- Referencias DEC: DEC-034, DEC-049, DEC-080.
- Referencias RN: RN-CAN-007, RN-CAN-008, RN-CLI-001, RN-COM-002, RN-IAM-001, RN-NEG-003, RN-POL-007.
- RF: RF-01.01, RF-03.01, RF-11.04, RF-17.03, RF-23.06, RF-23.07, RF-28.10.
- CA aplicables (la dependencia no significa defecto en cada uno): CA-01.01-P, CA-01.01-N, CA-01.01-L, CA-03.01-P, CA-03.01-N, CA-03.01-L, CA-11.04-P, CA-11.04-N, CA-11.04-L, CA-11.04-C, CA-17.03-P, CA-17.03-N, CA-17.03-L, CA-23.06-P, CA-23.06-N, CA-23.06-L, CA-23.06-C, CA-23.07-P, CA-23.07-N, CA-23.07-L, CA-23.07-C, CA-28.10-P, CA-28.10-N, CA-28.10-L.
- Descripción: La convención dice que cada CA tiene resultado observable; varios solo remiten a diseño/ratificación o describen conservación del PDF/etapa documental. Su existencia es útil para trazabilidad, pero no acredita 393 casos funcionales listos para ejecutar.
- Impacto: Una métrica de cobertura por cantidad puede ocultar criterios sin fixture, frontera o salida comprobable.
- Recomendación: Mantener IDs; en BATCH posterior autorizado completar escenarios, datos y oráculos de P/C; separar comprobación editorial de prueba funcional sin borrar historia. La matriz individual distingue V, P, C y M.
- Dependencias: TRAZABILIDAD.md; HALL-001–013/015–018/021 según fila.
- Decisión del Product Owner: Solo cuando el oráculo dependa de una decisión de negocio pendiente.
- Etapa recomendada: Durante BATCH 01; antes de aceptación funcional BATCH 04/05.

<a id="hall-015"></a>

## HALL-015 — Fronteras municipales, GPS impreciso y tránsito externo pendientes

- Severidad: **MEDIO**. Categoría: Ambigüedad reconocida / territorio.
- Documento y ubicación exacta / evidencia verificable:
  - [docs/00-analisis/06-REQUERIMIENTOS-FUNCIONALES.md:280](../../../docs/00-analisis/06-REQUERIMIENTOS-FUNCIONALES.md#L280):  /  CA-07.02-L  /  Frontera y GPS impreciso requieren POC-02; ruta intermedia externa PEN-15.  /  POC-02, POC-07 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional  /
  - [docs/00-analisis/12-RIESGOS.md:41](../../../docs/00-analisis/12-RIESGOS.md#L41):  /  PEN-15  /  Ruta que atraviesa otro municipio  /  Política de tránsito pendiente  /
- Referencias DEC: DEC-012, DEC-066.
- Referencias RN: RN-SOL-002, RN-TER-001, RN-VEH-003.
- RF: RF-05.03, RF-07.02, RF-10.02.
- CA aplicables (la dependencia no significa defecto en cada uno): CA-05.03-P, CA-05.03-N, CA-05.03-L, CA-07.02-P, CA-07.02-N, CA-07.02-L, CA-10.02-P, CA-10.02-N, CA-10.02-L, CA-10.02-C.
- Descripción: Origen/destino deben estar dentro del municipio autorizado; no se ha acordado tratamiento de trayecto intermedio que sale del municipio ni tolerancia de frontera/edad de GPS.
- Impacto: Un mismo trayecto podría aceptarse/rechazarse de modo distinto y POC-02/03 no tendrían oráculo territorial completo.
- Recomendación: PO decide tránsito externo y requisitos de datos autorizados; diseño define geometría, versión, incertidumbre y validación de origen/destino. Medir rutas locales sin asumir equivalencia de modos de transporte.
- Dependencias: DEC-012/054/057/066; PEN-04/13/15; POC-02/03.
- Decisión del Product Owner: Sí para tránsito y umbrales operativos; datos/tolerancia se revisan técnicamente.
- Etapa recomendada: Durante BATCH 01; antes de aprobar escenarios territoriales de POC-02/03.

<a id="hall-016"></a>

## HALL-016 — Restricciones y sanciones no tienen política ejecutable aprobada

- Severidad: **ALTO**. Categoría: Omisión reconocida / conducta.
- Documento y ubicación exacta / evidencia verificable:
  - [docs/00-analisis/06-REQUERIMIENTOS-FUNCIONALES.md:136](../../../docs/00-analisis/06-REQUERIMIENTOS-FUNCIONALES.md#L136):  /  CA-03.03-L  /  Escala y causales definitivas pendientes de PEN-12.  /  BATCH 04/05; no requiere POC específica  /
  - [docs/00-analisis/06-REQUERIMIENTOS-FUNCIONALES.md:1218](../../../docs/00-analisis/06-REQUERIMIENTOS-FUNCIONALES.md#L1218):  /  CA-24.02-L  /  Escala definitiva depende de PEN-12, no inventar umbrales.  /  POC-06 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional  /
  - [docs/00-analisis/03-ACTORES.md:60](../../../docs/00-analisis/03-ACTORES.md#L60):  /  PER-P11  /  Revisión/apelación y ejecución manual de sanciones  /  Automatización de verificables y revisión de controversias  /  BATCH 01/PO fijan causales, escala y facultades; PEN-12  /
- Referencias DEC: DEC-029, DEC-041, DEC-042, DEC-047.
- Referencias RN: RN-CAL-002, RN-CAL-003, RN-CAN-003, RN-CLI-002, RN-INC-002.
- RF: RF-03.03, RF-23.02, RF-24.02, RF-25.02.
- CA aplicables (la dependencia no significa defecto en cada uno): CA-03.03-P, CA-03.03-N, CA-03.03-L, CA-03.03-C, CA-23.02-P, CA-23.02-N, CA-23.02-L, CA-23.02-C, CA-24.02-P, CA-24.02-N, CA-24.02-L, CA-24.02-C, CA-25.02-P, CA-25.02-N, CA-25.02-L.
- Descripción: Están aprobadas restricciones backend, eventos verificables, revisión humana y no duplicar reincidencia. Causales, escala, ventanas, apelación y facultades manuales permanecen pendientes.
- Impacto: Automatizar una escala ilustrativa sancionaría sin política ratificada; un reporte unilateral no demuestra infracción.
- Recomendación: PO ratifica política y facultades; definir evidencia mínima, deduplicación, revisión y comunicación sin inventar 2–72 h o 30 días.
- Dependencias: DEC-029/041/047; PEN-12; PER-P11; POC-06 solo deduplicación/consistencia.
- Decisión del Product Owner: Sí.
- Etapa recomendada: Antes de implementar restricciones/suspensiones; diseño de mecanismos en BATCH 01.

<a id="hall-017"></a>

## HALL-017 — Capacidad, carga discrepante y custodia sin definición operativa

- Severidad: **ALTO**. Categoría: Omisión reconocida / encomiendas y capacidad.
- Documento y ubicación exacta / evidencia verificable:
  - [docs/00-analisis/06-REQUERIMIENTOS-FUNCIONALES.md:214](../../../docs/00-analisis/06-REQUERIMIENTOS-FUNCIONALES.md#L214):  /  CA-05.03-L  /  Igualdad con capacidad permitida; capacidades reales requieren validación.  /  POC-02 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional  /
  - [docs/00-analisis/06-REQUERIMIENTOS-FUNCIONALES.md:358](../../../docs/00-analisis/06-REQUERIMIENTOS-FUNCIONALES.md#L358):  /  CA-09.02-L  /  Un bulto usa una base; peso/dimensiones siguen PEN-09.  /  BATCH 04/05; no requiere POC específica  /
  - [docs/00-analisis/12-RIESGOS.md:35](../../../docs/00-analisis/12-RIESGOS.md#L35):  /  PEN-09  /  Peso, dimensiones, diferencias y prohibidos encomiendas  /  Custodia/responsabilidad y límites antes de operar  /
- Referencias DEC: DEC-008, DEC-023, DEC-026, DEC-083, DEC-085.
- Referencias RN: RN-ENC-001, RN-ENC-002, RN-SOL-001, RN-TAR-002, RN-TAR-007, RN-VEH-003.
- RF: RF-05.03, RF-09.02, RF-10.01, RF-15.01.
- CA aplicables (la dependencia no significa defecto en cada uno): CA-05.03-P, CA-05.03-N, CA-05.03-L, CA-09.02-P, CA-09.02-N, CA-09.02-L, CA-10.01-P, CA-10.01-N, CA-10.01-L, CA-15.01-P, CA-15.01-N, CA-15.01-L.
- Descripción: La cantidad por bulto y mínimo están definidos, pero peso/dimensiones, artículos prohibidos, custodia/responsabilidad y diferencia entre carga declarada y real no. La capacidad autorizada se menciona sin datos reales validados.
- Impacto: Contar bultos no determina por sí solo capacidad segura ni permite resolver cambio de carga/precio sin inventar reglas.
- Recomendación: PO con revisión local define límites y desenlaces; diseño representa unidades y capacidad sin convertir referencia Q4 en tarifa municipal validada.
- Dependencias: PEN-05/09/18; RN-VEH-003; RN-PEN-004/009–013; HALL-009/015.
- Decisión del Product Owner: Sí.
- Etapa recomendada: Antes de implementar aceptación operativa de encomiendas y antes del lanzamiento; preparar esquema en BATCH 01.

<a id="hall-018"></a>

## HALL-018 — Ventas, horas y agregados carecen de definición de cálculo

- Severidad: **MEDIO**. Categoría: Ambigüedad reconocida / analítica.
- Documento y ubicación exacta / evidencia verificable:
  - [docs/00-analisis/06-REQUERIMIENTOS-FUNCIONALES.md:1284](../../../docs/00-analisis/06-REQUERIMIENTOS-FUNCIONALES.md#L1284):  /  CA-26.03-L  /  Definición de horas/ventas se precisa en BATCH 01 sin inventar fórmula.  /  BATCH 04/05; no requiere POC específica  /
  - [docs/00-analisis/06-REQUERIMIENTOS-FUNCIONALES.md:1311](../../../docs/00-analisis/06-REQUERIMIENTOS-FUNCIONALES.md#L1311):  /  CA-27.01-L  /  Período sin datos no inventa viajes/ventas; desglose de perfiles pendiente.  /  BATCH 04/05; no requiere POC específica  /
- Referencias DEC: No aplica: limitación de fuentes, sin regla nueva.
- Referencias RN: RN-IAM-003, RN-REP-001, RN-REP-002, RN-SUP-001, RN-SUP-003.
- RF: RF-26.03, RF-27.01, RF-27.02.
- CA aplicables (la dependencia no significa defecto en cada uno): CA-26.03-P, CA-26.03-N, CA-26.03-L, CA-27.01-P, CA-27.01-N, CA-27.01-L, CA-27.02-P, CA-27.02-N, CA-27.02-L, CA-27.02-C.
- Descripción: Las vistas y filtros están acordados; no las fórmulas de horas/ventas, tratamiento de cancelados/devoluciones, zona de corte, datos históricos por flotilla ni columnas por perfil.
- Impacto: Dos reportes pueden discrepar sin que exista oráculo para decidir cuál cumple, o sumar ingresos del conductor como comisión de plataforma.
- Recomendación: Definir diccionario de métricas y fixtures con origen, período, estado, unidad y ámbito; PO valida significado de negocio; no expandir acceso del encargado.
- Dependencias: PER-P06/P07; HALL-001/004/008; RN-REP-001/002.
- Decisión del Product Owner: Sí para significado de ventas/horas y facultades; implementación de consulta por diseño.
- Etapa recomendada: Durante BATCH 01; antes de implementar reportes/exportaciones.

<a id="hall-019"></a>

## HALL-019 — Fuentes primarias ausentes en las ubicaciones inspeccionadas

- Severidad: **INFORMATIVO**. Categoría: Limitación de evidencia / fuentes.
- Documento y ubicación exacta / evidencia verificable:
  - [README.md:9](../../../README.md#L9): Fuentes: paquete proyecto-movilidad-BATCH-00.4.1-v1.0-RC2.zip, SHA-256 `523ed282370facf856c386f5e392a500c8b6d81be9a6787313c77f67f20695b6`, y mandato explícito de ratificación del PO. La transferencia y prototipo.pdf mantienen su papel de antecedentes incorporados en RC2. Las fuentes no se duplican en el ZIP de 18 Markdown. RC1 y RC2 permanecen como antecedentes; sus auditorías describen el estado de cada revisión, no prueban implementación.
  - [docs/00-analisis/11-DECISIONES.md:110](../../../docs/00-analisis/11-DECISIONES.md#L110): Fuentes no equivalen a exportación textual del historial: la transferencia es una síntesis fiel declarada por su autor. No reconstruir citas ni añadir DEC-094 para cerrar un vacío. Cambios posteriores mediante [gestión de cambios](../../../docs/00-analisis/15-GESTION-CAMBIOS.md).
- Referencias DEC: No aplica: limitación de fuentes, sin regla nueva.
- Referencias RN: No aplica; fuente ausente afecta verificación de origen.
- RF: No aplica a un RF individual.
- CA aplicables (la dependencia no significa defecto en cada uno): No aplica.
- Descripción: No se localizaron prototipo.pdf ni TRANSFERENCIA-BATCH-00.md en el espacio de trabajo. Se auditó la consistencia interna de RC3 y sus antecedentes ZIP locales; no se pudo confirmar literalidad de la síntesis frente al historial/PDF.
- Impacto: Limita la independencia de confirmación del origen de facultades/campos sin DEC numerada. No demuestra que RC3 sea incorrecta ni reabre DEC-074–081 ratificadas en el mandato visible.
- Recomendación: Si se requiere certificar fidelidad a fuentes originales, incorporarlas por canal autorizado tras revisión de datos sensibles; no inventarlas ni reproducir conversaciones privadas.
- Dependencias: BATCH 00.4.3; inventario SHA-256; fuentes fuera del repositorio.
- Decisión del Product Owner: Solo para aportar/autorizar fuentes; no bloquea diseño con alcance explícito.
- Etapa recomendada: Antes de una declaración de fidelidad completa a fuentes; recomendación documental.

<a id="hall-020"></a>

## HALL-020 — Control de acceso territorial no aparece como RN directa del RF

- Severidad: **BAJO**. Categoría: Trazabilidad contextual / requerimientos.
- Documento y ubicación exacta / evidencia verificable:
  - [docs/00-analisis/06-REQUERIMIENTOS-FUNCIONALES.md:261](../../../docs/00-analisis/06-REQUERIMIENTOS-FUNCIONALES.md#L261): **Estado:** Vigente. **Responsabilidad:** Gestionar identificación territorial. **Reglas:** RN-TER-002.
  - [docs/00-analisis/06-REQUERIMIENTOS-FUNCIONALES.md:267](../../../docs/00-analisis/06-REQUERIMIENTOS-FUNCIONALES.md#L267):  /  CA-07.01-N  /  Datos territoriales ajenos no se exponen por falta de permiso.  /  BATCH 04/05; no requiere POC específica  /
  - [docs/00-analisis/05-REGLAS-NEGOCIO.md:18](../../../docs/00-analisis/05-REGLAS-NEGOCIO.md#L18):  /  RN-IAM-003  /  Cada operación exige autorización según rol y ámbito de datos.  /  Vigente  /  T §1,3 MOD-02; PDF p.3  /  RF-02.01, RF-02.02, RF-03.02, RF-04.03, RF-08.02, RF-18.01, RF-27.01  /  —  /
- Referencias DEC: No aplica: limitación de fuentes, sin regla nueva.
- Referencias RN: RN-TER-002.
- RF: RF-07.01.
- CA aplicables (la dependencia no significa defecto en cada uno): CA-07.01-P, CA-07.01-N, CA-07.01-L.
- Descripción: CA-07.01-N exige permiso para datos territoriales, mientras RF-07.01 cita solo RN-TER-002 (identificación de municipio). RN-IAM-003 sí exige autorización transversal de cada operación: hay respaldo global, pero la cadena local del RF no lo muestra.
- Impacto: Un lector de la cadena aislada puede omitir el control transversal; no es permiso nuevo ni requerimiento sin respaldo normativo global.
- Recomendación: En un BATCH de corrección autorizado, añadir referencia transversal o explicitar herencia de seguridad y mantener coherente la relación inversa RN↔RF. No editar RC3 en esta auditoría.
- Dependencias: RN-IAM-003; PER-P05; HALL-008.
- Decisión del Product Owner: No para corregir una referencia; sí si se propone facultad nueva.
- Etapa recomendada: Mejora documental durante BATCH 01 o corrección autorizada.

<a id="hall-021"></a>

## HALL-021 — Costo de pasarela y monto neto a acreditar requieren decisión

- Severidad: **ALTO**. Categoría: Pendiente comercial / recargas.
- Documento y ubicación exacta / evidencia verificable:
  - [docs/00-analisis/12-RIESGOS.md:27](../../../docs/00-analisis/12-RIESGOS.md#L27):  /  PEN-01  /  Quién absorbe costo pasarela  /  DEC-020; estudio financiero y decisión PO  /
  - [docs/00-analisis/06-REQUERIMIENTOS-FUNCIONALES.md:965](../../../docs/00-analisis/06-REQUERIMIENTOS-FUNCIONALES.md#L965):  /  CA-20.04-P  /  Pago confirmado acredita el importe correspondiente una vez.  /  POC-05, POC-06 (aporte parcial según alcance); BATCH 04/05 para aceptación funcional  /
  - [docs/00-analisis/10-FACTIBILIDAD.md:8](../../../docs/00-analisis/10-FACTIBILIDAD.md#L8): Supuestos históricos de presupuesto (no cotizaciones actuales verificadas en esta transferencia): Q7.70/USD, Supabase $25/mes, Vercel $20, Expo EAS $19, backend/worker $15 estimado, dominio $1.50, Apple $8.25 prorrateado; total $88.75/Q683.38 mensual base. Excluye consumo, soporte, impuestos, inversión y otros cargos. Google Routes Essentials supuesto 10k eventos gratuitos/SKU y $5/1k primer tramo adicional; matriz factura elementos; Realtime supuesto 5 M mensajes incluidos y $2.50/M extra, excluye conexiones y otros cargos; Recurrente supuesto 4.5%+Q2 por recarga, Q25 cuesta Q3.125 antes de redondeo, Q50 Q4.25, Q100 Q6.50. Verificar precios/contratos actuales antes de contratar. No confundir comisión sobre viaje con costo de pasarela sobre recarga. Ejemplo Q1,000 en viajes -> Q50 comisión, si financiada por una recarga Q50 y plataforma absorbe costo -> Q45.75 antes de otros gastos. Recarga flotilla Q500 en una operación Q24.50 frente a 20 × Q25 Q62.50 antes de redondeos. Costos a confirmar: SMS, mapa, hosting, almacenamiento, transferencia, soporte, contracargos y facturación. Referencias para verificar (no evidencia de consulta actual): https://developers.google.com/maps/billing-and-pricing/pricing ; https://supabase.com/pricing ; https://www.recurrente.com/precios ; https://docs.recurrente.com/ .
- Referencias DEC: DEC-009, DEC-021, DEC-055.
- Referencias RN: RN-REC-001, RN-REC-002, RN-REC-003, RN-REC-004, RN-REC-005.
- RF: RF-20.01, RF-20.03, RF-20.04, RF-20.05.
- CA aplicables (la dependencia no significa defecto en cada uno): CA-20.01-P, CA-20.01-N, CA-20.01-L, CA-20.03-P, CA-20.03-N, CA-20.03-L, CA-20.03-C, CA-20.04-P, CA-20.04-N, CA-20.04-L, CA-20.04-C, CA-20.05-P, CA-20.05-N, CA-20.05-L, CA-20.05-C.
- Descripción: Q25 es mínimo individual; quién absorbe el costo de pasarela y la aceptación contractual del modelo saldo/transferencias siguen pendientes. «Importe correspondiente» no fija monto bruto/neto acreditable frente a comisión del proveedor. Los costos citados son históricos.
- Impacto: Un abono puede conciliar con cobro bruto y no con liquidación neta; el presupuesto no demuestra viabilidad ni aprobación contractual.
- Recomendación: PO define tratamiento de costos/monto acreditable con proveedor aprobado; diseño distingue pago, fondos acreditados, comisión de proveedor y comisión devengada por viaje. Verificar precios/condiciones al contratar; esta auditoría no cotiza ni contrata.
- Dependencias: DEC-020/055; PEN-01/03/11; HALL-001/005; POC-05.
- Decisión del Product Owner: Sí, con confirmación contractual.
- Etapa recomendada: Antes de implementar recargas productivas y de aprobar protocolo económico de POC-05; contrato antes del piloto.

# Auditoría técnica de la especificación RC3 — BATCH 00.5

Fecha: 27/11/2026, Guatemala. Repositorio: jcmontufar/proyecto-movilidad (PRIVATE). Base inicial de auditoría: `acb864b7e37a69f3c2e7df3e60c467170cd0ae00`. Rama: `docs/batch-00.5-auditoria`. Piloto: Quezaltepeque, Chiquimula.

## Dictamen ejecutivo

**APTO CON CONDICIONES PARA BATCH 01.** La especificación permite iniciar diseño detallado: conserva reglas principales y arquitectura coherentes y distingue acuerdos, propuestas, sustituciones y pendientes. No se demostró contradicción normativa irreconciliable ni impedimento global para comenzar diseño. No está lista para implementar todos los dominios ni para aprobar POC sin completar sus contratos.

Se registran **21 hallazgos: 0 CRÍTICO, 12 ALTO, 7 MEDIO, 1 BAJO y 1 INFORMATIVO**. Los altos bloquean implementación del dominio afectado; varios confirman pendientes reconocidos por RC3 y concretan sus consecuencias. No se confunde impacto con bloqueo de toda la fase de diseño.

Condiciones de continuación propuestas al PO, pendientes de aprobación:

1. BATCH 01 debe entregar contratos de estados, dinero, políticas, autorización y eventos, con decisión PO cuando falte regla; no completar vacíos mediante supuestos en código.
2. No implementar cobros, sanciones, devoluciones/contracargos, acceso sensible o aceptación de carga dependientes de ALTO hasta resolver la puerta correspondiente.
3. Aprobar hipótesis, protocolo, datos y oráculos de cada POC antes de ejecutarla; las siete siguen pendientes. No prometer capacidad, seguridad o rentabilidad sin evidencia.
4. Conservar línea base e historial; toda corrección posterior requiere alcance autorizado. Esta auditoría no modifica los 18 documentos ni AGENTS.
5. Revisar y aprobar el PR antes de integrarlo. El dictamen no inicia BATCH 01, no ratifica políticas nuevas y no aprueba producción.

Documentos asociados: [matriz de hallazgos](MATRIZ-HALLAZGOS.md), [trazabilidad individual](TRAZABILIDAD.md), [decisiones y puertas](DECISIONES-PENDIENTES.md), [cierre](INFORME-CIERRE.md).

## Alcance, fuentes y método

Lectura íntegra de README, AGENTS, 15 documentos de análisis y ADR-001. Revisión de inventarios canónicos, estado normativo, relaciones directas/inversas, los 393 escenarios CA, flujos, excepciones, finanzas, arquitectura, seguridad y siete POC. La extracción automatizada comprueba definiciones, conjuntos y bytes; la evaluación semántica de cada escenario distingue observabilidad y decisiones pendientes.

Inventario independiente: 93 DEC, 28 MOD, 159 RN individuales, 111 encabezados RF, 393 filas CA, 16 RNF, siete definiciones POC, 12 riesgos y 20 PEN. Menciones históricas no cuentan como nuevas definiciones. Ningún módulo carece de RF/CA; todos los CA tienen destino de validación futura, que no siempre es una POC.

Las RN son 116 vigentes, una vigente en principio, 19 propuestas, 16 pendientes, tres sustituidas, una parcialmente sustituida y tres futuras. RF: 109 vigentes, uno con precisión pendiente y uno vigente en principio. Se comprobaron referencias RN/RF existentes, simetría RN↔RF y coincidencia de catálogo con matriz de DEC; sin enlaces de archivo rotos ni escenarios CA textualmente idénticos. HALL-020 es herencia contextual incompleta, no referencia inexistente.

CA evaluados: 312 V, 32 P, 38 C y 11 M; RF: 42 V, 36 P y 33 C. En TRAZABILIDAD, V significa oráculo básico de invariante, P parcial, C condicionado y M comprobación metadocumental. Ningún estado acredita implementación o prueba aprobada. Una fila V puede conservar dependencias transversales de diseño.

No se localizaron prototipo.pdf ni TRANSFERENCIA-BATCH-00.md en el espacio local inspeccionado; los ZIP RC1/RC2/RC3 son antecedentes disponibles, no sustitutos de las fuentes primarias. La ausencia limita confirmación literal frente a PDF/historial (HALL-019); no demuestra que la síntesis sea incorrecta. No se certifica cumplimiento legal, tarifas actuales, disponibilidad productiva ni seguridad implementada.

## Consistencia y cobertura de requerimientos

DEC-074–081 están ratificadas, relacionadas con RN-POL-001–008 y RF-22.06/RF-28.04–11. Coinciden README, decisiones, reglas y gestión de cambios. Las menciones RC2 de falta de ratificación están etiquetadas como historia. Ratificar motor no ratifica radios, expiraciones, FIFO, ledger, lotes, múltiples encargados, ajustes o permisos no concedidos.

Se conservan personas × base municipal y bultos × base, Q4 como referencia, comisión inicial 5% y mínimo individual Q25. No se extiende Q25 a flotilla; no se reactivan recargo por km, compensación económica al conductor por cancelación cliente ni sanción extra fija al conductor. DEC-006/025/030/033 y RN-HIS son historia sustituida; RN-FUT y transporte intermunicipal/flete siguen fuera MVP. Quezaltepeque sustituye ubicaciones históricas, sin demostrar capacidad nacional.

Los 28 módulos tienen responsabilidades individuales y escenarios P/N/L, y C donde se declaró una invariante específica. La ausencia de C no exime de autorización o concurrencia transversal. No se detectó propuesta convertida indebidamente en regla operativa por RC3. Sí faltan contratos finales de dinero, estados, excepciones, permisos, métricas y proveedores. La matriz registra estos pendientes sin fabricar contradicciones.

Superposición revisada: RF-12.02 coordina adjudicación/reserva y RF-22.02 realiza compromiso; RF-14.03 cierra viaje y RF-22.03 liquida; RF-23.03 solicita liberación y RF-22.04 la realiza; RF-22.06/RF-28.07 conservan historia financiera/administrativa. Son responsabilidades relacionadas, no autorización para repetir efectos: el diseño debe fijar propietario transaccional/idempotencia (HALL-013).

HALL-014: varios CA solo remiten a diseño, ratificación o historia documental. Son trazables pero no 393 casos funcionales listos. Deben completarse datos/oráculos conservando IDs mediante BATCH autorizado. CA-07.01-N exige permisos respaldados transversalmente por RN-IAM-003, ausente de la lista local de su RF (HALL-020).

## Finanzas e invariantes que deben preservarse

Son derivaciones de acuerdos existentes, no nuevas reglas ni selección unilateral del modelo contable. «Disponible» se refiere a fondos confirmados no comprometidos; contracargo económico no se resuelve suponiendo la prohibición de negativos por concurrencia.

| Invariante vigente | Respaldo | Frontera y validación futura |
|---|---|---|
| Cliente paga efectivo al conductor; plataforma cobra prepago | DEC-011/019; RF-19.05 | No mezclar pasaje, recarga, comisión o retiro |
| Oferta/contraoferta >= mínimo por persona/bulto, sin recargo por distancia | DEC-026/082/083/090/091; RN-TAR-001–007 | Cantidad/capacidad y diferencias de carga pendientes |
| Reserva solo con adjudicación; ambas atómicas | RN-ADJ-002; RN-FIN-002/005; RF-12.02/22.02/22.05 | Rollback no deja reserva huérfana ni adjudicación sin fondos; POC-06 |
| Reservado no se consume como disponible ni dos veces | RN-SAL-006/007; RF-19.02/19.04 | Adjudicación/transferencia/devolución simultáneas; POC-06/07 |
| Flotilla antes que personal disponible para cargo | DEC-028; RF-19.03 | Conservar procedencia concreta; FIFO/lotes no ratificados |
| Transferencia conserva total y origen | RN-TRA-002; RF-21.01/21.03 | Ningún lado aplica aislado; reintento no crea fondos |
| Desafiliación devuelve solo aporte libre de flotilla, preserva personal | DEC-022; RN-TRA-003/004/006 | Compromisos se resuelven antes de devolver; modalidad/iniciador pendientes |
| Pago confirmado autenticado y monto/referencia válidos acreditan una vez | RN-REC-003/004; RF-20.03/20.04 | Callback duplicado/desorden/retorno visual/conciliación no generan abono extra |
| Mínimo individual Q25 | DEC-021; RF-20.01 | Bruto/neto/costo y mínimo flotilla no se inventan |
| Recarga y reserva no son comisión devengada automáticamente | RN-REC-005; CA-22.02-L | Separar fondos recibidos/disponibles/reservados y comisión |
| Cargo y liberación son idempotentes y mutuamente consistentes | RN-FIN-003/004; RF-22.03/22.04/23.03 | Cancelación/cierre/reintento no consumen y devuelven el mismo compromiso |
| Cancelación cliente injustificada: sin deuda/compensación económica MVP | DEC-029/042; RF-23.01/23.03 | Conducta separada de dinero; gracia/atribución por completar |
| Cancelación conductor tras adjudicar: equivalente a comisión, sin extra | DEC-031/043/044; RF-23.04/23.05 | Exigibilidad/clasificación pendientes; interrupción segura siempre |
| Servicio adjudicado conserva versión/condiciones históricas | DEC-076/077; RF-22.06/28.06/28.07 | Administración no recalcula pasado; negociación abierta PEN-16 |
| Negocio y evento crítico durable se confirman coherentemente | DEC-064/065; RNF-03/06; RA-007/008/015 | Outbox en misma transacción; consumidor repetido no repite cargo |

HALL-001/002/003/004/005/006/009/021 delimitan contratos pendientes. No se aprueba ledger doble partida, FIFO ni compensatorios candidatos. Se exige que cualquier diseño satisfaga integridad vigente y presente decisiones cuando corresponda. Ejemplo Q15 al 5% produce Q0.75; no define redondeo de otras fracciones.

Se revisa la aritmética ilustrativa con decimales: 1,700 posiciones/s; 48,960,000 en 8 h; 1,468,800,000 en 30 días; dos mensajes por posición = 2,937,600,000; USD88.75 × Q7.70 = Q683.375; equilibrio redondeado hacia arriba = 9,161 servicios y 45 conductores equivalentes. No valida precios actuales, demanda, rentabilidad ni redondeo transaccional. Los presupuestos se conservan como supuestos históricos, sin contratar.

## Operación por ciclo de vida

La tabla identifica entregas de diseño y escenarios futuros, no impone estados definitivos o reglas nuevas.

| Ciclo | Acuerdo y riesgo/ambigüedad | Recuperación o contrato por concretar | Hallazgos |
|---|---|---|---|
| Conductores | Datos privados/aprobación antes de operar; aprobación/suspensión frente a activación/adjudicación | Revalidar habilitación y permisos de revisión; conservar contexto previo | 008,010,016 |
| Vehículos | Registro y aprobación separados/capacidad; doble turno, cambio durante servicio y vencimiento no ratificados | No solapar asignación; conservar vehículo original del servicio | 006,010,017 |
| Jornadas/asignaciones | Conductor/vehículo exclusivos; desconexión detiene GPS; muestras en vuelo y doble activación | Mensajes tardíos no reactivan jornada; API reconstruye estado confirmado | 010,012 |
| Afiliaciones | Invitación+aceptación, máximo una activa; aceptación doble/desafiliación mientras cobra/reserva | Historia, procedencia y revocación sin borrar fondos/contexto | 006,008 |
| Solicitudes | Datos/cobertura/oferta antes de negociar; saldo/cupo/GPS pueden cambiar | Revalidar al adjudicar, separar recibir y reservar, expiración sin valores inventados | 002,010,015,017 |
| Ofertas/contraofertas | Bilaterales/versionadas/privadas; aceptación cruzada, política o expiración en frontera | Preservar confirmadas e historial; respuesta tardía no reasigna | 002,003,010 |
| Adjudicaciones | Exclusividad+reserva atómica; dos conductores o dos servicios compiten | Resultado persistido único, rollback total y reintento sin duplicar reserva | 001,010,013 |
| Pasajeros | Recogida/espera/PIN inicio/en curso/final; inicio/cancelación/cierre simultáneos | No segundo actual/doble cargo; separar interrupción y cierre normal | 003,004,007,010 |
| Encomiendas | Pagador/recogida/tránsito/PIN entrega sin cuenta; entrega/devolución, ausencia de pagador/saldo | Custodia y evidencia, sin abandono/adicional unilateral; desenlace pendiente | 007,009,010,017 |
| Reserva consecutiva | Un actual y un siguiente; recepción en cualquier momento activo; dos siguientes/paso a actual | No inicio anticipado; liberar cupo según terminalidad, incluso interrupción/cancelación | 003,004,010 |
| Cancelaciones | Cliente sin deuda, conductor comisión, gracia 30 s referencia | Actor/motivo/reloj/PIN y orden; efecto único sin cobrar/liberar mismos fondos | 003,004,016 |
| Incidentes/reclamaciones | Privado/evidencia/revisión humana; incidente con cierre y resolución económica | Reclamo no borra comisión/evidencia; soporte sin permiso financiero implícito | 004,005,008,016 |

ETA siguiente debe incluir restante actual, traslado y transición (RF-13.05), no solo distancia de recogida. No mostrar ocupado/disponible ni ubicación/destino del pasajero previo en mapa/API/chat/push. Ubicación exacta del proveedor durante el servicio anterior podría revelar ese contexto: el diseño por fase debe preservar privacidad sin anular seguimiento autorizado. GPS obsoleto/desconexión/desorden no autorizan mostrarlo en vivo. POC-01/03/04 validarán porciones técnicas con metas acordadas (HALL-008/011/015).

## Arquitectura aprobada y escala territorial

Se conserva NestJS/Node/TypeScript, monolito modular, DDD/hexagonal en dominios complejos, PostgreSQL/PostGIS nacional, Supabase Auth/Storage/Realtime, React Native/Expo compiladas, Next/React/PWA, pnpm/Turborepo, Docker, Outbox, workers, adaptadores y API stateless horizontal. Maps y Recurrente siguen condicionados; no se elige versión, ORM, cola, hosting o complemento.

| Área | Evaluación | Entrega de diseño / evidencia posterior |
|---|---|---|
| Monolito/DDD/hexagonal | Compatible documentalmente con transacciones compartidas; no código para comprobar acoplamiento | MOD→dominio, propietarios de datos, agregados, puertos y dependencias permitidas sin ciclos |
| PostgreSQL/PostGIS/Finance/Service | Fuente transaccional compartida, bloqueo no definido | Límites/índices/restricciones/concurrencia; POC-02/06 |
| Outbox y workers | Durable como decisión, sin entrega exactamente una vez demostrada | Negocio+Outbox juntos, identidad/orden/deduplicación/reintento/reconciliación; no repetir efecto |
| Stateless/horizontal | No afinidad local como requisito; sin capacidad probada | Estado autoritativo común, recuperación API e instancias alternas/caída POC-07 |
| Supabase | Capacidades sujetas a ámbito de objeto/canal/fase | Sesión/revocación/Storage/Realtime por permisos servidor; POC-04 |
| RN/Expo y Next/PWA | Plataformas delimitadas, GPS real aún por validar | Dispositivos reales, fondo/batería/reconexión y compatibilidad con versiones móviles/API |
| Monorepo | pnpm/Turborepo aprobado, estructura final propuesta | Evitar shared que importe todos los dominios; contratos versionables |
| Adaptadores | Desacoplamiento como intención, ningún SDK probado | Puertos de negocio, traducción de errores y confirmación; cambios por proceso formal |
| Políticas/flags | Ratificados pero acotados, sin motor universal ni permiso irrestricto | Tiempo, historia, validación/rollback/auditoría; no alterar actual+siguiente o pasado con flag |
| 340 municipios | Horizonte de expansión, no benchmark | Polígonos/configuración/habilitación, observabilidad y límites de recursos por municipio |
| Microservicios futuros | Extracción por métricas, no arquitectura inicial | Medir GPS/finanzas/reportes, fanout, conexiones y costo antes de separar |

HALL-013 describe riesgos potenciales: GPS frecuente, historial, reportes, API y workers comparten recursos y pueden competir por escrituras/índices/conexiones. No se observó saturación ni ciclos reales. Municipio no equivale a unidad de carga; distinguir registrados y simultáneos. POC-07 debe medir punto de saturación/costo antes de Redis, particiones, réplicas o extracción. Verdad financiera no puede depender de caché o entrega push.

## Seguridad y privacidad

No se ejecutaron pentest, auditoría criptográfica ni pruebas sobre software inexistente. La evidencia es documental; las amenazas de esta tabla son hipótesis futuras, no explotación demostrada.

| Control | Evidencia / pendiente documental | Amenaza y validación futura | Hallazgos |
|---|---|---|---|
| Autenticación | Sesión válida persistente y rechazo de inválida; renovación/revocación sin contrato final | Tokens caducados/revocados, varios dispositivos, recuperación sin datos privados | 008,012 |
| Roles/recurso | RN-IAM-003, 31 PER y 11 PER-P; no superusuario implícito | ID ajeno/escalada/API directa; matriz negativa acción/campo | 008,020 |
| Territorio/flotilla | Aislamiento vigente, facultad edición pendiente | Alterar municipio/flotilla en petición/canal; validar ámbito en servidor | 008,015 |
| DPI/licencias/documentos | Privados y cifrados RNF-02; custodia/edición/retención por diseñar | Objeto público, URL, exportación/log; comprobar acceso directo/ciclo de enlaces | 008 |
| Ubicación | Privacidad por fase y retiro desconexión/desafiliación | Suscripción/push tardío y datos de pasajero previo; revocación en vuelo | 008,010 |
| Realtime | Canales privados/API autoritativa; expulsión/topología por definir | Canal ajeno, reconexión con permisos cambiados; probar aislamiento | 008,011,013 |
| PIN | Correcto/del servicio y reintento único; custodia/intentos no definidos | Adivinación/reutilización/log; definir vida y recuperación sin arbitrar umbrales | 007 |
| Fraude | Idempotencia/monto/referencia/atomicidad; reversos/ajustes pendientes | Repetir webhook/cambiar monto/gastar fondos revertidos; POC-05/06 | 001,005,021 |
| Auditoría | Autor/fecha/motivo/valores/ámbito/versión ratificados | Borrar rastro o leer en exceso; permisos y conservación | 008,013 |
| Pagos | Checkout alojado, sin tarjeta en formulario, proveedor condicionado | Retorno visual falso/callback inválido/retorno móvil perdido; confirmar backend | 005,021 |
| Secretos | Prohibidos en AGENTS/.gitignore, sin implementación productiva | Log/configuración/artefacto/móvil; gestión fuera del repositorio y minimización | 008,013 |
| Retención/eliminación | PEN-14/18 y PER-P07 sin períodos/permiso histórico finales | Retener indefinidamente o destruir historia necesaria; política PO/especialistas | 008,012 |
| Sanciones/incidentes | Privado/verificación/revisión humana; escala/roles pendientes | Acusación/GPS aislado como infracción; apelación y pruebas negativas | 016 |
| Push/exportación | Mismo ámbito, payload/columnas por definir | Datos en pantalla bloqueada/exportación indebida; minimizar y verificar alcance | 008,018 |

## Auditoría de las siete POC, sin ejecución

El documento 13 exige versión, hipótesis, infraestructura/configuración/dispositivos, datos sintéticos, carga/duración/pasos, resultados crudos, métricas/fallos/costos y decisión continuar/corregir/repetir. Se comprobó ese protocolo transversal; no hay actas ni resultados. Las hipótesis en esta tabla son inferencias de los objetivos escritos para explicitarlas en diseño, no acuerdos nuevos ya ratificados.

| POC | Objetivo/hipótesis y alcance | Dependencias | Escenarios, métricas y aceptación escrita | Evidencia y aprobación/rechazo propuestos para protocolo |
|---|---|---|---|---|
| 01 GPS | Viabilidad móvil real de GPS/sesión/reconexión, sin exigir reactivar tras cierre forzado | Build/dispositivos/SO, permisos/fases, PEN-14/20; batería/obsolescencia por acordar | Abierta/fondo/bloqueo/ahorro/sin red/cierre, desconexión, push/mapa/checkout; 60 min, p95 <5 s y obsoleto <=60 s son propuestas | Trazas/batería/errores/configuración; aprobar metas acordadas, rechazar transmisión indebida, repetir muestra insuficiente; emulador/demo no bastan |
| 02 PostGIS | Cobertura/elegibilidad y proximidad con índices sobre polígonos validados | Polígono/versionado, frontera/GPS PEN-15, capacidad/datos, consultas | Dentro/fuera/borde/impreciso/cercanía/capacidad; faltan tolerancias, verdad-terreno y objetivo temporal de consulta | Fixture/planes/resultados; rechazar elegibilidad fuera de regla; no aprobar casos sin oráculo territorial |
| 03 Maps | Cobertura/rutas/ETA locales; DRIVE no equivale automáticamente a tuc-tuc | Candidato/acceso, recorridos referencia, PEN-04/15, umbral previo | Geocoding/Places, distancias, calles restringidas, ETA actual+traslado+transición; faltan muestra/error máximo/repeticiones | Referencias de campo anonimizadas/error/costo por SKU; aprobar umbrales previos; rechazar cobertura incompatible y decidir candidato formalmente |
| 04 Realtime | Canales privados/difusión/reconexión aislados con API verdadera | Matriz permisos/canales/revocación, mensaje/conexión/carga/latencia | GPS/ofertas/chat, cambios afiliación/fase; evaluar Broadcast/Changes; medir fanout/latencia/límites sin techo aprobado | Trazas suscripción/expulsión/ID ajeno/desorden/API; acceso indebido rechaza control; capacidad válida solo para carga/ventana medida |
| 05 Recargas | Confirmación autenticada y abono único en sandbox aprobado | Modelo comercial, bruto/neto, firma/referencia/estados, PEN-01/03/11 | Checkout, webhook/monto/referencia válidos e inválidos, pendiente/fallido, duplicado/reintento/desorden/conciliación; reversión incompleta | Eventos y movimientos sintéticos conciliados; rechazar abono sin confirmación o duplicado; política antes de aceptar reversos; sandbox no demuestra contrato comercial |
| 06 Concurrencia | Invariantes de adjudicación/cupo/fondos bajo simultaneidad/fallos | Estados/transacción, dinero, gracia, desafiliación, versión, devolución para casos dependientes | Aceptaciones/reservas competidoras, personal/flotilla, insuficiente, cobro/transferencia/desafiliación/rollback; cero doble gasto/duplicado/negativo concurrente/adjudicación incompatible; faltan carga/repetición/fallos | Intercalados reproducibles y saldos/eventos antes/después; cualquier invariante violada rechaza; pruebas secuenciales no prueban concurrencia ni cierran reglas pendientes |
| 07 Escala | Capacidad/costo/recuperación con una y varias instancias, sin probar 340 municipios por enumerarlos | Resultados previos, presupuesto/infraestructura/carga/metas, RNF-07 | 100/1k/5k/17k/50k simultáneos; GPS/ofertas/finanzas, CPU/RAM/conexiones/escrituras/colas/Realtime y caída; p95 <500/<300 ms y errores <0.1% propuestos; 99.9% ventana separada | Scripts/configuración/resultados/costo; rechazar pérdida financiera; reportar máximo y saturación medidos; no exigir 50k al piloto sin recursos ni inferir disponibilidad de corrida corta |

Las siete tienen objetivo/alcance y ruta de evidencia, pero ninguna permite aprobación experimental completa reproducible sin protocolo detallado y decisiones aplicables (HALL-011). POC-01–05 preparan capacidades; POC-06 depende de transacción y POC-07 integra resultados previos. Falta de umbral final es puerta previa a ejecutar, no motivo para sustituir stack o crear una octava POC.

## Conclusión

La línea base es consistente para diseño bajo las condiciones anteriores. BATCH 01 debe transformar pendientes en contratos verificables y elevar decisiones al PO cuando cambie significado comercial o facultades. Se conservan 93 decisiones, 28 módulos, MVP y siete POC. Corresponden revisión del PO y mandato posterior; no se inicia BATCH 01 ni se integra este PR automáticamente.

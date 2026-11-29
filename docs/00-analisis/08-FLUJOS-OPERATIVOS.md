# Flujos operativos, cancelaciones y excepciones

**Proyecto:** proyecto-movilidad · **BATCH:** 00.6.4 · **Versión:** v1.0-RC4 candidata.
**Fecha:** 28/11/2026, Guatemala. Fuente: mandato aprobado BATCH 00.6.1–00.6.3 y adenda prevalente 00.6.3.1 (DEC-150–157), consolidación 00.6.4. Documentación; sin implementación ni POC ejecutadas.

## Solicitud, políticas y adjudicación

1. Capturar origen/destino acordados, personas/bultos/oferta y datos obligatorios según tipo; validar mínimo/capacidad y autorización.
2. Al publicar solicitud vigente, congelar versión comercial. Contraofertas bilaterales privadas/versionadas; expiración se valida, sin aprobar ejemplos 180/30 s como duraciones.
3. Revalidar elegibilidad, cupo, fondos, seguridad inmediata y restricciones condicionadas aplicables. Adjudicar exclusivamente y reservar comisión exacta redondeada en la misma transacción.
4. Al adjudicar registrar plazo de llegada comprometido y origen servidor de gracia; para siguiente considerar restante actual+transición+traslado. ETA dinámico posterior no amplía plazo.
5. Outbox y negocio se confirman juntos; efectos asíncronos y reintentos no duplican adjudicación/reserva. Fallo financiero/conflicto: rollback completo.

## Pasajeros, PIN y siguiente servicio

Adjudicado → hacia recogida → llegada efectiva verificada/espera → PIN válido → en curso → finalizado. Máximo un actual y un siguiente; recibir/negociar siguiente en cualquier momento activo sin umbral de cinco minutos, sin iniciarlo antes del cierre permitido del actual. ETA incluye espera real; no ocupado/disponible ni datos de cliente anterior. Evitar interacción insegura al conducir.

PIN de inicio se envía al teléfono registrado del pasajero; este lo comunica en recogida y servidor valida para formalizar inicio. No determina bloqueo previo de ordinaria. PIN seguro de cuatro dígitos, único por servicio/operación; cinco fallos/bloqueo inicial cinco minutos; no código al conductor anticipadamente, texto plano ni logs. Recuperación/expiración/reenvío/controles acumulativos/cambio número en BATCH 01; no proveedor SMS elegido.

## Cancelación ordinaria: contrato vigente DEC-150–157

Radio inicial R=500 m, configurable por municipio/tipo, medido frente al punto de recogida acordado, no teléfono cambiante del cliente. Servidor verifica ubicación reciente/suficientemente precisa; sin esos datos no inventar cercanía, lejanía o llegada. Tolerancia geográfica de llegada y umbrales GPS pendientes BATCH 01.

| Estado antes de inicio | Condiciones verificadas | Resultado ordinario |
|---|---|---|
| Gracia no agotada (menos de 30 s completos desde adjudicación) | Distancia > R | Permitida, sin sanción y libera reserva |
| Cualquier instante | Distancia <= R | Bloqueada, incluso durante gracia |
| Gracia agotada | Plazo de llegada aún no superado, incluida igualdad | Bloqueada |
| Gracia agotada | Tiempo > límite comprometido Y distancia > R | Permitida; registrar motivo y evaluación de conducta aplicable |
| Plazo superado | Distancia <= R | Bloqueada |
| Llegada efectiva/espera | Conductor en recogida verificada | Bloqueada |
| Viaje iniciado por PIN | Cualquier distancia | Bloqueada; interrupción segura disponible |
| GPS inválido/obsoleto/impreciso, bloqueo injustificado, emergencia o riesgo | Verificación ordinaria incompleta o seguridad afectada | Asistencia excepcional disponible; no inventar llegada ni forzar conducción |

Fronteras: 500.000 m pertenece al radio; 500.001 m está fuera solo con lectura válida. A 30.000 s han transcurrido los 30 s de gracia. Igualdad con límite de llegada no equivale a superarlo. La precisión física/GPS no se infiere de estos ejemplos decimales sintéticos. Los mecanismos de desempate de eventos se diseñan en BATCH 01 respetando estas invariantes.

## Incomparecencia del pasajero (no confundir con entrega de encomienda)

Llegada efectiva verificada por servidor → notificar pasajero → iniciar reloj de siete minutos → registrar intentos de comunicación → verificar ausencia → finalizar compromiso por incumplimiento cliente → liberar reserva sin comisión conductor → registrar evento disciplinario verificable. Sin deuda monetaria automática cliente.

Entrada a R=500 m no inicia el reloj ni demuestra llegada. A 6:59.999 falta tiempo; a 7:00.000 se cumple duración, pero sigue exigiendo llegada/aviso/contactos/ausencia verificados. Tiempo por sí solo no confirma falta. PIN/inicio concurrente con ausencia debe resolver un solo estado; no cobrar y liberar mismos fondos ni duplicar reincidencia.

## Encomiendas y devolución

Formulario completo/pagador/condiciones → publicar y congelar política → negociar/adjudicar/reservar → recoger → transportar → llegada válida destino → PIN destinatario por SMS → entregar/liquidar. Destinatario sin cuenta/app; PIN al teléfono declarado, nunca anticipadamente al conductor. Nuevos paquetes: acuerdo antes de transportar, mínimo y reserva actualizados, capacidad segura.

Sin recepción por incumplimiento destinatario: llegada válida destino + espera >=7 min de servidor + contactos + notificación remitente + instancias agotadas + sin entrega + sin culpa conductor → devolución obligatoria al origen. Radio de protección no prueba llegada destino. Recargo estándar inicial 50% precio original, informado antes de contratar, configurable según política de solicitud, a cargo remitente; no nueva negociación obligatoria.

Al autorizar retorno invalidar PIN de entrega y generar PIN independiente al teléfono registrado remitente. Validación de retorno confirma recepción efectiva; si remitente no recibe, soporte. No abandono/entrega simulada. Total comercial separado de efectivo recibido: Q20+Q10=Q30 y, con cobro íntegro al 5%, Q1.50 de comisión. Saldo insuficiente no bloquea devolución segura; incidencia financiera sin inventar deuda, coerción o liquidación excepcional.

## Recargas, déficit y desafiliación

Checkout alojado → proveedor → confirmación autenticada/monto/referencia → abono único → conciliación. Retorno visual no acredita. Política de absorción configurable, plataforma inicialmente sujeta a factibilidad/contrato. Contracargos/atribución de déficit/regularización/ajustes DEC-099–103 condicionados legal/contractualmente; no confundirlos con sobregiro concurrente ni usar personal por responsabilidad flotilla.

Desafiliación por conductor o encargado autorizado, sin consentimiento contraparte → pendiente si compromisos → bloquear nuevas adjudicaciones/transferencias de flotilla → resolver previos preservando seguridad → retorno interno de aporte libre sin tocar personal → finalizar afiliación/revocar seguimiento actual, conservar historia. No retiro de efectivo ni devolución de fondos comprometidos.

## Cancelación atribuible al conductor, incidentes y disciplina

Conductor cancela tras adjudicar incluso emergencia: equivalente a comisión sin extra conforme DEC-044, condicionada a revisión legal/seguridad. No aplicar a ausencia cliente verificada que libera reserva. Distinguir cancelación/interrupción/finalización anticipada acordada; seguridad prevalece. No compensación automática financiada por plataforma, sin limitar derechos legales; liquidación excepcional pendiente.

Reporte privado/evidencia → verificar evento y deduplicar → evaluar escala inicial de 30 días: advertencia informativa, formal, 2 h, 24 h, 72 h, sexta pendiente de revisión. Administrador autorizado puede indefinida motivada/evidenciada/notificada/auditada con revisión/levantamiento. No GPS aislado ni reporte unilateral como infracción probada; sanción no borra cuenta/saldos/historia ni impide resolver seguridad. Soporte ordinario no modifica saldos.

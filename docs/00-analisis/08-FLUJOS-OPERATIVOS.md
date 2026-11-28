# Flujos operativos y excepciones

**Proyecto:** proyecto-movilidad · **BATCH:** 00.4.1 · **Versión:** v1.0-RC2 candidata a aprobación
**Fecha:** 27 de noviembre de 2026 (Guatemala). Fuentes: TRANSFERENCIA-BATCH-00.md y prototipo.pdf. No implementado; criterios y metas no son pruebas ejecutadas.

## Solicitud y adjudicación

1. Cliente declara origen, destino, personas o bultos y oferta no menor al mínimo municipal.
2. Backend valida cuenta, cobertura y datos; distribuye a conductores activos elegibles.
3. Cliente y conductores negocian de manera bidireccional en conversaciones privadas e independientes; servidor controla versión y expiración.
4. Aceptación válida adjudica exclusivamente y reserva comisión/fondos concretos en una transacción. Cierra negociaciones competidoras.
5. Outbox publica efectos posteriores. Reintentos no repiten adjudicación ni reserva.

Fallo financiero o conflicto: rollback completo. Sin adjudicación: no comisión ni reserva. Expiración 180/30 s y radios siguen siendo propuestas.

## Pasajeros y siguiente servicio

Adjudicado → hacia recogida → espera → PIN válido → en curso → finalizado. Conductor tiene máximo un actual y un siguiente; puede recibir y negociar siguiente en cualquier momento activo del actual, sin iniciar el siguiente antes del cierre actual. ETA siguiente incluye tiempo restante, traslado y transición. No mostrar ocupado/disponible ni destino/ubicación del pasajero anterior. Evitar interacción al conducir.

Cierre válido: cargo único de comisión pactada y liberación de excedentes según diseño financiero. Reclamo independiente no borra comisión. Estados físicos y transiciones definitivos se diseñan en BATCH 01.

## Encomienda

Declarar bultos, remitente/destinatario y pagador → negociar → adjudicar/reservar → ir a remitente → recoger → transportar → PIN destinatario → entregar/liquidar. Destinatario sin cuenta; remitente comparte PIN, SMS opcional. Imposibilidad de entrega: acordar y registrar devolución y adicional; sin abandono. Reserva de comisión adicional es propuesta; si falta acuerdo o saldo, escalar soporte, procedimiento pendiente.

## Recarga y fondos

Checkout alojado → proveedor procesa → webhook autenticado llega a backend → comprobar pago/monto/referencia → acreditar una sola vez → conciliación. Reintento o desorden no crea saldo extra. Pendiente/fallido no acredita. Desafiliación: resolver compromisos, determinar aporte de flotilla no consumido y devolverlo preservando personal e historia; detalle operativo candidato.

## Cancelaciones

| Evento | Efecto vigente | Precisión pendiente |
|---|---|---|
| Cliente injustificado antes de inicio | Liberar reserva, conducta/restricciones; sin deuda/compensación MVP | Causalidad y escala verificable |
| Conductor tras adjudicación incluso emergencia | Cargo equivalente comisión, sin extra | Revisión jurídica/seguridad y clasificación contable |
| Cliente dentro gracia 30 s | Sin sanción; liberación sin responsabilidad conductor es matriz propuesta | Resolución exacta de conflictos y frontera |
| Interrupción tras inicio | Siempre disponible por seguridad, emergencia o desacuerdo | Exigibilidad de precio, comisión y umbral bloqueo ordinario |

PIN inicia viaje; su uso como umbral de bloqueo ordinario del cliente es recomendado y requiere confirmación. Ninguna regla autoriza coerción o continuar una conducción insegura. Véanse RN-VIA-001, RN-ENC-004, RN-CAN-001 a RN-CAN-012 y DEC-049.

## Incidentes y supervisión

Registrar reporte privado/evidencia → distinguir evento verificable de controversia → automatizar solo conducta verificable según política aprobada → revisión humana de controversia. No sancionar por GPS aislado ni reporte unilateral. Encargado observa activos propios y posición histórica fechada de inactivos; desvinculación retira seguimiento operativo.


## Revisión de impacto BATCH 00.4.1

Flujos sin cambio de negocio. Solicitud/negociación: RF-10.01/02 y RF-11.01 a RF-11.05; adjudicación RF-12.01/02/03; siguiente RF-13.01 a RF-13.06; pasajeros RF-14.01/02/03; encomiendas RF-15.01 a RF-15.08; recarga RF-20.01 a RF-20.05; cancelación RF-23.01 a RF-23.08. No se asume PIN como umbral definitivo del bloqueo ordinario.


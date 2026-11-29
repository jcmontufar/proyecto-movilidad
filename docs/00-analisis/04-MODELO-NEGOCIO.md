# Modelo de negocio y procedencia financiera

**Proyecto:** proyecto-movilidad · **BATCH:** 00.6.4 · **Versión:** v1.0-RC4 candidata.
**Fecha:** 28/11/2026, Guatemala. Fuente: mandato aprobado BATCH 00.6.1–00.6.3 y adenda prevalente 00.6.3.1 (DEC-150–157), consolidación 00.6.4. Documentación; sin implementación ni POC ejecutadas.

## Precios y cobros vigentes

Cliente paga efectivo directamente al conductor; plataforma obtiene comisión del saldo prepago (DEC-011/019). Mínimo pasajeros = personas × base municipal por persona; encomiendas = bultos × base municipal por bulto. Negociación >= mínimo; sin recargo automático por distancia. Q4 por unidad es referencia, no tarifa local validada. Comisión inicial 5% configurable y mínimo individual de recarga Q25; no extender Q25 a flotilla sin decisión.

DEC-094–096: importes a dos decimales y aritmética exacta, sin punto flotante binario; ROUND_HALF_UP. Calcular/redondear/reservar comisión al adjudicar y cobrar exactamente esa reserva al finalizar normalmente. Reversiones usan importes originales. Q10.10 al 5% = Q0.505 intermedio → Q0.51 reservado. No redondear sucesivamente cambiando el compromiso.

DEC-097 congela versión comercial al publicar solicitud mientras esté vigente; negociación/adjudicación/ejecución la conservan. Seguridad y suspensiones inmediatas no se congelan. Capacidad pasajeros menor entre cuatro y capacidad legal/homologada/segura, sin piloto; no se autorizan asientos ilegales.

## Fondos y desafiliación

Prioridad de consumo flotilla antes que personal disponible; distinguir origen, disponible y reservado. Adjudicación y reserva atómicas, sin doble gasto ni sobregiro por concurrencia. Recarga y reserva no son comisión devengada automáticamente.

Conductor o encargado autorizado inicia desafiliación sin consentimiento de contraparte. Con compromisos queda pendiente: bloquea nuevas adjudicaciones y transferencias de flotilla, pero permite resolver servicios previos. Luego retorna aporte libre no consumido/comprometido a cuenta interna de flotilla, sin efectivo, preservando personal, procedencia e historia; seguimiento en tiempo real revocado al finalizar afiliación. Ledger doble partida, FIFO y lotes siguen candidatos no ratificados por esta consolidación.

## Contracargos y costo de pasarela: condiciones

DEC-099–103 aprobadas comercialmente, condicionadas a validación contractual/legal: déficit confirmado separado, atribución a responsable, restringir nuevas adjudicaciones sin impedir seguridad, nuevas recargas del responsable prioritarias para regularizar y sin cubrir automáticamente contracargo flotilla con personal. Ajuste manual solo bajo autorización específica/evidencia/justificación/auditoría; soporte ordinario no toca saldos. No convertir condición en facultad productiva ya validada.

Absorción de costo configurable DEC-104; plataforma inicialmente DEC-105, sujeta a factibilidad y contrato. Separar recarga, costo proveedor y comisión por servicio; no descuento unilateral del costo al saldo. Recurrente sigue candidato condicionado; precios/cobertura SMS y proveedor no aprobados.

## Encomiendas y devolución

Formulario identifica remitente de cuenta, origen/destino, nombre/teléfono destinatario, cantidad/descripción/tamaño, pagador/oferta y aceptación informada. Peso/fotos/indicaciones opcionales. Paquetes extra: renegociación previa al transporte, mínimo recalculado, doble aceptación, reserva actualizada y rechazo de carga insegura.

Por incumplimiento destinatario, devolución obligatoria al origen tras llegada válida, >=7 min, contactos, notificación remitente, instancias agotadas, sin entrega confirmada ni incumplimiento conductor. Recargo estándar inicial 50% del precio original, configurable por municipio/tipo, informado antes de contratar y a cargo remitente; no renegociación obligatoria de ese recargo. Q20 + Q10 = Q30 comercial; comisión 5% Q1.50 solo en ejemplo de cobro íntegro. Total exigible no es efectivo cobrado.

Comisión incluye recargo autorizado. Sin saldo no bloquear retorno seguro: registrar incidencia, no inventar deuda automática cliente, sobregiro, cobro coercitivo o ajuste por soporte. Liquidación adicional, pagadores diferentes, negativa de pago/custodia máxima/responsabilidad pendientes. Si remitente no recibe al origen: soporte; no abandono ni entrega simulada.

## Cancelación y seguridad

Gracia 30 s desde adjudicación solo antes de inicio y fuera del radio inicial 500 m. Dentro (<=500 m) bloqueada ordinaria aun en gracia; agotada exige plazo de llegada superado y fuera del radio simultáneamente. Plazo se fija al adjudicar, independiente de ETA dinámico; siguiente incluye restante actual/transición/traslado. Asistencia e interrupción segura disponibles.

Siete minutos de incomparecencia pasajero parten de llegada efectiva verificada, notificación y contactos, no de entrar en radio. Ausencia verificada finaliza compromiso y libera reserva sin comisión al conductor ni deuda automática cliente, con evento disciplinario verificable. Cancelación atribuible al conductor mantiene DEC-044 condicionada a revisión legal/seguridad; no equiparar ambos casos.

No compensaciones monetarias automáticas financiadas por plataforma en MVP, sin limitar derechos legales. Diferenciar cancelación, interrupción y finalización anticipada acordada. No se inventa regla económica de excepción pendiente.

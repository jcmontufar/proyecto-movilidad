# Plan de siete pruebas de concepto

**Proyecto:** proyecto-movilidad · **BATCH:** 00.6.4 · **Versión:** v1.0-RC4 candidata para aprobación documental y diseño posterior.
**Fecha:** 27 de noviembre de 2026 (Guatemala). Fuentes: TRANSFERENCIA-BATCH-00.md y prototipo.pdf. Sin implementación ni pruebas ejecutadas.

Todas pendientes de ejecución. Criterios numéricos son metas propuestas, no resultados ni SLA demostrados.

| POC | Alcance y aceptación |
|---|---|
| POC-01 GPS Android/iOS | Aplicaciones compiladas en dispositivos reales, pantalla abierta/minimizada/bloqueada, ahorro batería, pérdida internet, cierre forzado, reconexión, detención GPS al desconectar, push/mapas/retorno checkout. Propuesta: 60 min/dispositivo; latencia entrega posición p95 <5 s en conexión estable; detectar ubicación obsoleta <=60 s según estado; medir batería/hora; acceso no autorizado rechazado. No exigir reactivación tras cierre forzado si SO no lo permite. |
| POC-02 PostGIS | Polígonos municipales validados, origen/destino, distancia/proximidad con índices, conductor elegible por municipio y posición reciente; casos frontera, fuera de zona, GPS impreciso; política de ruta que atraviesa otro municipio pendiente. |
| POC-03 Google Maps | Probar cobertura y rutas reales en Quezaltepeque, geocoding/Places, ETA/distancia de recogida y servicio, calles restringidas; modo DRIVE como candidato para tuc-tuc (no asumir modo motocicleta equivalente). Comparar con recorridos reales y fijar umbrales de error antes de aceptación. |
| POC-04 Realtime | Canales privados, difusión de ubicaciones, solicitudes/ofertas y chat, reconexión y sincronización con API, impedir filtraciones entre flotillas/servicios; medir fanout, latencia y límites. Evaluar Broadcast frente a Postgres Changes para GPS. |
| POC-05 Recargas | Sandbox Recurrente o proveedor aprobado; checkout alojado, webhook autenticado, monto/referencia, duplicados/reintentos/desorden, estados fallidos, conciliación. Un pago confirmado acredita una sola vez; pago no confirmado no acredita. |
| POC-06 Concurrencia | Clientes simultáneos, exclusión de adjudicaciones incompatibles, máximo actual+reserva, fondos por procedencia, saldo insuficiente, doble cobro, transferencias y desafiliación. Cero doble gasto, cobro duplicado, saldo negativo por concurrencia o adjudicación incompatible; rollback ante fallo. |
| POC-07 Escalabilidad horizontal y modular | k6 con 100, 1,000, 5,000, 17,000 y 50,000 conductores simultáneos como escenarios sintéticos; mezclar GPS, solicitudes, ofertas, reservas y finanzas; comparar una y múltiples instancias, CPU/RAM, conexiones, escrituras, colas, Realtime, latencia y errores; fallar instancia y verificar estado persistido. Metas candidatas: API ordinaria p95 <500 ms, crítica <300 ms bajo carga definida; errores internos <0.1%; cero adjudicaciones incompatibles, duplicados, saldos negativos por concurrencia, pérdida de eventos financieros; disponibilidad objetivo 99.9% (medir separadamente durante ventana definida). Documentar infraestructura, carga, duración, cuello de botella y costo. No exigir alcanzar 50k en infraestructura piloto sin dimensionamiento. |

## Protocolo de evidencia y cierre

Para cada POC registrar versión del candidato, hipótesis, infraestructura, configuración, dispositivos, conjunto de datos sintéticos, carga, duración, pasos, resultados sin editar, métricas, fallos, costos y decisión de continuar/corregir/repetir. No usar datos personales reales innecesarios. Adjuntar scripts y trazas solo cuando se ejecuten en BATCH 02; este paquete no los contiene.

## Trazabilidad RC2 de las siete POC (sin ampliar alcance)

| POC | RF que aportan escenarios técnicos | Límite de cobertura |
|---|---|---|
| POC-01 | RF-01.01, RF-06.03, RF-16.01, RF-16.02, RF-18.02, RF-20.02 | Solo comportamiento móvil, sesión/reconexión y GPS según protocolo original; no prueba de seguridad completa. |
| POC-02 | RF-05.03, RF-07.02, RF-10.02 | Solo capacidad/territorio/posición y fronteras dentro del protocolo PostGIS. |
| POC-03 | RF-13.05, RF-16.04 | Solo distancias, rutas y ETA; no calcula ni valida precio por distancia. |
| POC-04 | RF-01.02, RF-02.01, RF-02.02, RF-04.03, RF-10.02, RF-11.01, RF-11.02, RF-11.03, RF-11.05, RF-12.03, RF-13.03, RF-13.06, RF-16.01, RF-16.02, RF-16.03, RF-17.01, RF-17.02, RF-18.01, RF-18.02, RF-26.01, RF-26.02, RF-26.04 | Solo permisos de canales, ofertas/chat/ubicaciones y sincronización; no habilita nuevos permisos. |
| POC-05 | RF-20.01, RF-20.02, RF-20.03, RF-20.04, RF-20.05 | Solo checkout, confirmación, acreditación y conciliación del sandbox aprobado. |
| POC-06 | RF-06.01, RF-08.03, RF-09.04, RF-11.04, RF-12.01, RF-12.02, RF-12.03, RF-13.01, RF-13.02, RF-13.04, RF-14.01, RF-14.02, RF-14.03, RF-15.02, RF-15.05, RF-15.07, RF-19.02, RF-19.03, RF-19.04, RF-20.04, RF-21.01, RF-21.02, RF-21.03, RF-22.02, RF-22.03, RF-22.04, RF-22.05, RF-23.01, RF-23.02, RF-23.03, RF-23.04, RF-23.05, RF-23.08, RF-24.02 | Solo carreras e invariantes de adjudicación, cupos, fondos y efectos duplicados del protocolo original; no ratifica sanciones. |
| POC-07 | RF-07.02, RF-10.02, RF-11.01, RF-11.02, RF-11.03, RF-12.01, RF-12.02, RF-12.03, RF-13.02, RF-16.01, RF-19.04, RF-22.02, RF-22.03, RF-22.04 | Solo cargas sintéticas, instancias, colas, persistencia y costos; no demuestra cobertura nacional ni sustituye pruebas funcionales. |

Los CA identificados por cada RF están en 06-REQUERIMIENTOS-FUNCIONALES.md y la cadena de origen en 11-DECISIONES.md. Una relación RF–POC significa aporte parcial dentro del alcance técnico de la POC, no aceptación integral de todos los CA. Los CA de perfiles, operaciones administrativas o reportes sin POC específica se verifican en BATCH 04/05. No se creó POC-08 ni se ejecutó alguna POC.

## Orden y puertas

Diseño y contratos BATCH 01 antes de ejecutar. POC-01–05 validan capacidades e integraciones; POC-06 depende del diseño transaccional; POC-07 integra cargas representativas con resultados previos. No sustituir pruebas de concurrencia por demostraciones secuenciales. No aprobar POC-03 sin umbrales de campo acordados. POC-07 documentará capacidad alcanzada y costos, aunque no alcance el escenario máximo con recursos de piloto. Cambiar proveedor condicionado requiere registrar decisión y actualizar impactos.

Estado de las siete: **PENDIENTE DE EJECUCIÓN**. No existen actas de aprobación ni resultados en este BATCH.


## Revisión de impacto BATCH 00.4.1

Las siete definiciones de alcance/aceptación de la transferencia permanecen literalmente iguales a RC1. Solo cambia la matriz RF–POC. Relación significa aporte técnico parcial; no que todos los CA se acepten en esa POC. No hay POC adicional ni ejecutada.

## Aporte de RF RC4 dentro de las mismas siete POC

Se conservan literalmente las siete definiciones de objetivo/alcance/aceptación anteriores. Esta matriz agrega vínculos de escenarios técnicos dentro de su alcance; no autoriza ejecución, no crea POC, no convierte cobertura parcial en aceptación de todo CA ni cambia metas propuestas. Los casos comerciales/legales requieren su validación antes de aceptar escenarios dependientes.

| POC | RF adicionales RC4 con aporte técnico parcial | Límite |
|---|---|---|
| POC-01 | RF-23.09 | Solo aislamiento/GPS/reintento/invariantes del alcance original según caso; BATCH 04/05 cubre aceptación funcional restante. |
| POC-02 | RF-23.09 | Solo aislamiento/GPS/reintento/invariantes del alcance original según caso; BATCH 04/05 cubre aceptación funcional restante. |
| POC-03 | Sin RF nuevo adicional | Solo aislamiento/GPS/reintento/invariantes del alcance original según caso; BATCH 04/05 cubre aceptación funcional restante. |
| POC-04 | RF-01.03, RF-02.03, RF-23.09, RF-24.03 | Solo aislamiento/GPS/reintento/invariantes del alcance original según caso; BATCH 04/05 cubre aceptación funcional restante. |
| POC-05 | RF-19.06, RF-20.06, RF-20.07 | Solo aislamiento/GPS/reintento/invariantes del alcance original según caso; BATCH 04/05 cubre aceptación funcional restante. |
| POC-06 | RF-01.03, RF-08.05, RF-12.04, RF-15.09, RF-15.10, RF-15.11, RF-19.06, RF-19.07, RF-20.06, RF-22.07, RF-22.08, RF-22.09, RF-22.10, RF-23.10, RF-23.11, RF-24.03, RF-28.12 | Solo aislamiento/GPS/reintento/invariantes del alcance original según caso; BATCH 04/05 cubre aceptación funcional restante. |
| POC-07 | RF-28.12 | Solo aislamiento/GPS/reintento/invariantes del alcance original según caso; BATCH 04/05 cubre aceptación funcional restante. |

Los 20 casos de frontera de cancelación se conservan en TRAZABILIDAD-ACTUALIZADA del BATCH. Su revisión es documental; llegada efectiva/precisión GPS y recuperación requieren diseño y POC posterior.

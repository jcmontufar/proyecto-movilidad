# Factibilidad preliminar

**Proyecto:** proyecto-movilidad · **BATCH:** 00.6.4 · **Versión:** v1.0-RC4 candidata para aprobación documental y diseño posterior.
**Fecha:** 27 de noviembre de 2026 (Guatemala). Fuentes: TRANSFERENCIA-BATCH-00.md y prototipo.pdf. No implementado; criterios y metas no son pruebas ejecutadas.

Piloto Quezaltepeque; expansión gradual a 340 municipios. Hipótesis de dimensionamiento: 100/1,000/5,000/34,000/100,000 registrados y 50/500/2,500/17,000/50,000 simultáneos. A 17k activos y GPS cada 10 s: 1,700 actualizaciones/s, 48.96 millones en 8 h, 1,468.8 millones en 30 días. Escenarios sintéticos no demanda real. GPS y fanout serán cargas dominantes probables. Evitar persistir todas las posiciones indefinidamente y recalcular rutas en cada GPS. Separar cargas y medir antes de extraer servicios. Si dos mensajes facturables por actualización, 2,937.6 millones mensuales en ese escenario; evaluar límites y costos reales.

Supuestos históricos de presupuesto (no cotizaciones actuales verificadas en esta transferencia): Q7.70/USD, Supabase $25/mes, Vercel $20, Expo EAS $19, backend/worker $15 estimado, dominio $1.50, Apple $8.25 prorrateado; total $88.75/Q683.38 mensual base. Excluye consumo, soporte, impuestos, inversión y otros cargos. Google Routes Essentials supuesto 10k eventos gratuitos/SKU y $5/1k primer tramo adicional; matriz factura elementos; Realtime supuesto 5 M mensajes incluidos y $2.50/M extra, excluye conexiones y otros cargos; Recurrente supuesto 4.5%+Q2 por recarga, Q25 cuesta Q3.125 antes de redondeo, Q50 Q4.25, Q100 Q6.50. Verificar precios/contratos actuales antes de contratar. No confundir comisión sobre viaje con costo de pasarela sobre recarga. Ejemplo Q1,000 en viajes -> Q50 comisión, si financiada por una recarga Q50 y plataforma absorbe costo -> Q45.75 antes de otros gastos. Recarga flotilla Q500 en una operación Q24.50 frente a 20 × Q25 Q62.50 antes de redondeos. Costos a confirmar: SMS, mapa, hosting, almacenamiento, transferencia, soporte, contracargos y facturación. Referencias para verificar (no evidencia de consulta actual): https://developers.google.com/maps/billing-and-pricing/pricing ; https://supabase.com/pricing ; https://www.recurrente.com/precios ; https://docs.recurrente.com/ .

Escenarios comerciales ilustrativos (26 días, Q10 promedio, 5%): 30 conductores ×5 viajes/día -> Q1,950 bruto/mes; 100×10 -> Q13,000; 300×15 -> Q58,500. Punto equilibrio ejemplo: Q0.50 comisión - Q0.0425 pasarela - Q0.10 mapas - Q0.03 otros = Q0.3275 contribución; Q3,000 fijos -> 9,161 servicios/mes (redondeo hacia arriba), 45 conductores a 8 servicios diarios y 26 días. No confundir con viajes fuera de app ni utilidad neta. Incorporar solicitudes no convertidas y costos por SKU en modelo final. No concluir rentabilidad sin datos reales.

Riesgos y pendientes: GPS SO y batería (POC01); cartografía local (POC03); costos mapas/Realtime (medición y límites); pasarela no acepta saldo/transferencias (confirmación contractual); fraude/contracargos (conciliación, política pendiente); concurrencia financiera (POC06); adopción y conectividad (piloto y capacitación); normativa municipal Quezaltepeque, licencias/seguros, intermediación, impuestos/facturación, privacidad, saldo prepago, cláusulas cancelación y encomiendas (consulta profesional); sin compensación monetaria automática plataforma (derechos legales preservados); absorción inicial plataforma condicionada a factibilidad/contrato; tarifas reales, límites de carga, contratos técnicos de sanciones aprobadas, tiempos/radios de distribución pendientes; redondeo ROUND_HALF_UP aprobado; radio de cancelación 500 m y asistencia excepcional aprobados, retención GPS condicionada y contratos técnicos pendientes. Estudiar cantidad de unidades autorizadas/activas, agrupaciones, tarifas, demanda, dispositivos, conectividad, aceptación del 5%, interés en encomiendas y supervisión. No usar reglamento Esquipulas como prueba normativa de Quezaltepeque.

## Cálculos reproducibles y alcance de evidencia

| Cálculo | Resultado |
|---|---|
| 17,000 / 10 s | 1,700 posiciones/s |
| 1,700 × 3,600 × 8 | 48,960,000 posiciones/día de 8 h |
| 48,960,000 × 30 | 1,468,800,000 posiciones/mes |
| 2 mensajes por posición | 2,937,600,000 mensajes/mes |
| USD 88.75 × Q7.70 | Q683.375, mostrado Q683.38 solo en simulación |
| Q3,000 / Q0.3275 | 9,160.305… → 9,161 servicios/mes |
| 9,161 / (8 × 26) | 44.043… → 45 conductores equivalentes |

Las tarifas de proveedores son supuestos históricos de la transferencia y no se han consultado ni validado para contratación en este BATCH. La convención de presentación de estos cálculos no aprueba el redondeo transaccional del producto.

## Dictamen preliminar

**Técnica:** arquitectura razonable como hipótesis; factibilidad condicionada a POC-01–07 y dimensionamiento. **Operativa:** validar unidades, conectividad, capacitación, demanda y soporte de Quezaltepeque. **Económica:** modelos ilustrativos no acreditan rentabilidad; medir conversión y consumo por SKU, incorporar inversión, impuestos, soporte y riesgos. **Legal:** sin dictamen de cumplimiento; validar normativa local y contratos antes del piloto. **Calendario:** sin fechas comprometidas; etapas sujetas a evidencias.

## Puertas de decisión

Continuar al diseño documental; no aprobar lanzamiento hasta resolver proveedor de cobro/costos, viabilidad normativa, tarifas reales y resultados POC. Escalar a nivel nacional solo mediante medición, presupuesto y habilitación territorial gradual. No es autorización de inversión o contratación.


## Revisión de impacto RC3 — actualiza la nota de BATCH 00.4.1

Cálculos y supuestos históricos sin cambios ni nuevas cotizaciones. Descomponer RF no demuestra adopción, rentabilidad o capacidad. DEC-074–081 están ratificadas; sus contratos técnicos y permisos detallados siguen sujetos a BATCH 01. Las restantes propuestas y pendientes conservan sus dependencias de decisión/diseño.


## Revisión de factibilidad RC4

Las cifras anteriores son supuestos históricos y cálculos ilustrativos, no cotización actual ni contrato. Absorción inicial de costos por plataforma condicionada; proveedor de pagos y SMS, cobertura/costos y validación legal siguen abiertos. DEC-094–096 fijan aritmética exacta a dos decimales ROUND_HALF_UP; no confundir presupuesto ilustrativo con evidencia de procesamiento real. Capacidad de pasajeros menor entre cuatro y legal/homologada/segura; peso/dimensiones de carga sin números no validados. No se afirma rentabilidad, capacidad nacional o legalidad por consolidar documentos.

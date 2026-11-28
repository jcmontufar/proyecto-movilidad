# Riesgos y asuntos pendientes

**Proyecto:** proyecto-movilidad · **BATCH:** 00.4.2 · **Versión:** v1.0-RC3 candidata para auditoría técnica de Codex.
**Fecha:** 27 de noviembre de 2026 (Guatemala). Fuentes: TRANSFERENCIA-BATCH-00.md y prototipo.pdf. Sin implementación ni pruebas ejecutadas.

No se asignan probabilidades, responsables nominales ni plazos como si hubieran sido acordados. Las mitigaciones son acciones de validación propuestas. El Product Owner resolverá reglas; especialistas y POC aportarán evidencia.

| ID | Riesgo | Consecuencia | Mitigación / evidencia |
|---|---|---|---|
| R-01 | GPS limitado por SO y batería | Seguimiento interrumpido | POC-01 reales; estado obsoleto y reconexión |
| R-02 | Cartografía/rutas inadecuadas | Cobertura y ETA incorrectos | POC-02/03, recorridos locales |
| R-03 | Fanout y frecuencia GPS costosos | Costos o límites inviables | POC-04/07; medición sin ruta por cada GPS |
| R-04 | Pasarela no admite modelo de saldo/transferencia | Bloqueo comercial | Confirmación contractual y POC-05 |
| R-05 | Fraude/contracargos | Pérdida y déficit | Conciliación; política de recuperación pendiente |
| R-06 | Carrera en adjudicación/fondos | Doble gasto o servicio incompatible | POC-06; transacción, idempotencia y rollback |
| R-07 | Baja adopción/conectividad | Baja conversión | Investigación/piloto y capacitación |
| R-08 | Incumplimiento municipal/legal/tributario | Operación restringida | Revisión profesional específica Quezaltepeque |
| R-09 | Exposición de ubicación/documentos | Daño de privacidad | RBAC/ámbitos, canales privados y retención por definir |
| R-10 | Comisión emergencia incentiva conducta insegura | Daño a personas/controversia | Interrupción segura siempre; revisión jurídica DEC-044 |
| R-11 | Políticas ambiguas o cambiantes | Cargos y sanciones disputados | Ratificación y versionamiento candidato |
| R-12 | Dependencia proveedor y límites de infraestructura | Fallos/costos de expansión | Adaptadores, POC-07 y extracción por métricas |

## Registro de pendientes preservados

| ID | Asunto sin definición final | Origen / condición de cierre |
|---|---|---|
| PEN-01 | Quién absorbe costo pasarela | DEC-020; estudio financiero y decisión PO |
| PEN-02 | Compensación al cliente ante incumplimiento conductor | DEC-032; decisión y revisión legal |
| PEN-03 | Proveedor pasarela y aceptación del modelo | DEC-055; aprobación comercial/POC-05 |
| PEN-04 | Cobertura y umbrales de Google Maps | DEC-054; POC-03 |
| PEN-05 | Tarifas municipales reales | Q4 referencia; investigación local y autorización |
| PEN-06 | Redondeo monetario final | Especificar regla antes de liquidaciones reales |
| PEN-07 | PIN como umbral de cancelación ordinaria y precio en interrupción | DEC-049; ratificación contractual/legal |
| PEN-08 | Comisión por emergencia y clasificación contable sin servicio | DEC-044; revisión jurídica/seguridad |
| PEN-09 | Peso, dimensiones, diferencias y prohibidos encomiendas | Custodia/responsabilidad y límites antes de operar |
| PEN-10 | Devolución sin acuerdo/saldo y comisión adicional | Procedimiento de soporte; diseño candidato |
| PEN-11 | Contracargos y recuperación de déficit | Política financiera/contractual |
| PEN-12 | Escalas, ventanas, umbrales y apelaciones de sanciones | No adoptar ejemplo 30 días/2–72 h |
| PEN-13 | Expiraciones, radios, ampliación y retraso relevante | 180/30 s y cancelación por retraso son propuestas |
| PEN-14 | Frecuencia GPS, retención, detalle UX proximidad y soporte emergencia | Medición POC y política de privacidad |
| PEN-15 | Ruta que atraviesa otro municipio | Política de tránsito pendiente |
| PEN-16 | Negociación abierta al cambiar tarifa: momento de congelación y tratamiento del cambio aún pendientes | Ratificación DEC-074–081 resuelta en BATCH 00.4.2; permanece precisión de negociación abierta en BATCH 01 |
| PEN-17 | Hosting backend, complementos/ORM geoespacial y estructura final | BATCH 01/POC; no proveedor asumido |
| PEN-18 | Normativa, permisos, seguros, impuestos, facturación, saldo y privacidad | Validación profesional local; no usar Esquipulas como prueba |
| PEN-19 | Múltiples encargados, vencimiento documental y cambios durante servicio | Propuestas sin aprobación individual |
| PEN-20 | Métricas/SLA, RPO/RTO, accesibilidad y presupuesto real | Acordar umbrales y validar infraestructura |

Estos PEN agrupan vacíos de las fuentes y del diseño verificable; no agregan decisiones aprobadas. Un pendiente no impide documentar lo conocido, pero su funcionalidad dependiente no debe implementarse suponiendo una solución.


## Revisión de impacto RC3 — actualiza la nota de BATCH 00.4.1

R-01 a R-12 y PEN-01 a PEN-20 se preservan. PER-P01 a PER-P11 en 03 identifican detalles de permisos a diseñar, no nuevos acuerdos. PEN-16 conserva el ID: la ratificación expresa DEC-074–081 queda resuelta por el PO en BATCH 00.4.2; el momento de congelación/tratamiento de negociación abierta permanece pendiente. PEN-07, PEN-12 y PEN-14 mantienen umbral, sanciones y retención pendientes.


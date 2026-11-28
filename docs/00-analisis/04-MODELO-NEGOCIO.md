# Modelo de negocio

**Proyecto:** proyecto-movilidad · **BATCH:** 00.4.2 · **Versión:** v1.0-RC3 candidata para auditoría técnica de Codex.
**Fecha:** 27 de noviembre de 2026 (Guatemala). **Estado:** revisión del Product Owner y auditoría técnica de Codex pendientes.

Fuentes: TRANSFERENCIA-BATCH-00.md (27/11/2026, síntesis consolidada) y prototipo.pdf (4 páginas). Última decisión explícita prevalece. Los criterios describen verificaciones futuras; no acreditan implementación ni pruebas ejecutadas.

## Intercambio económico

El cliente paga efectivo directamente al conductor (DEC-011). La plataforma cobra comisión de saldo prepago, no procesa cada pasaje. Comisión inicial 5% configurable (DEC-010); recarga mínima individual Q25 (DEC-021). Recargas son fondos recibidos y no comisión devengada automáticamente. Encargados pueden recargar y distribuir saldo de flotilla.

| Servicio | Precio mínimo | Distancia | Estado |
|---|---|---|---|
| Pasajeros tuc-tuc | Personas × base municipal/persona | Informativa; sin recargo automático | MVP |
| Encomiendas tuc-tuc | Bultos × base municipal/bulto | Informativa; sin recargo automático | MVP |
| Transporte privado | Flete completo por categoría/capacidad | Modelo futuro, sin tarifa fijada | Fuera MVP |

Q4/persona y Q4/bulto son referencias configurables, no tarifas municipales verificadas. Tres personas a Q4: mínimo Q12; precio pactado Q15: comisión Q0.75. Precio igual al mínimo es válido. Cantidad debe declararse antes de negociar; regla ante diferencias de carga sigue pendiente.

## Procedencia y liquidación

Consumir flotilla antes de personal (DEC-028). Reservar fondos concretos al adjudicar; cobrar al finalizar y liberar cuando corresponde. Saldo insuficiente impide adjudicación. Desafiliación devuelve aporte de flotilla no consumido ni comprometido; no fondos personales. Ledger doble partida, FIFO por procedencia y retorno interno son diseños candidatos, no aprobaciones independientes.

## Pendientes comerciales

Responsable del costo de pasarela DEC-020; compensación cliente DEC-032; aprobación contractual de Recurrente; redondeo final, contracargos y déficit. No implementar retiros, compras por encargo ni cobro de mercancías. Véase [factibilidad](10-FACTIBILIDAD.md).


## Revisión de impacto RC3 — actualiza la nota de BATCH 00.4.1

Sin cambios de fórmula, efectivo, mínimo individual Q25, 5%, prioridad flotilla ni referencia Q4. Reglas individuales RN-TAR-001 a RN-TAR-007, RN-SAL-001 a RN-SAL-007, RN-FIN-001 a RN-FIN-005 y RN-TRA-001 a RN-TRA-004 y RN-TRA-006. Quién absorbe pasarela y redondeo continúan pendientes; conservación/snapshot comercial DEC-077 ratificado; ledger y demás propuestas financieras siguen sin ratificar.


# Riesgos y asuntos pendientes RC4

**Proyecto:** proyecto-movilidad · **BATCH:** 00.6.4 · **Versión:** v1.0-RC4 candidata.
**Fecha:** 28/11/2026, Guatemala. Fuente: mandato aprobado BATCH 00.6.1–00.6.3 y adenda prevalente 00.6.3.1 (DEC-150–157), consolidación 00.6.4. Documentación; sin implementación ni POC ejecutadas.

Los 12 riesgos y 20 PEN conservan identificadores; la aprobación comercial no cierra diseño, POC o validación legal/contractual. No se asignan probabilidades, nombres ni fechas comerciales sin decisión.

| ID | Riesgo | Consecuencia | Mitigación / evidencia futura |
|---|---|---|---|
| R-01 | GPS limitado por SO y batería | Seguimiento interrumpido | POC-01 reales; estado obsoleto y reconexión |
| R-02 | Cartografía/rutas inadecuadas | Cobertura y ETA incorrectos | POC-02/03, recorridos locales |
| R-03 | Fanout y frecuencia GPS costosos | Costos o límites inviables | POC-04/07; medición sin ruta por cada GPS |
| R-04 | Pasarela no admite modelo de saldo/transferencia | Bloqueo comercial | Confirmación contractual y POC-05 |
| R-05 | Fraude/contracargos | Pérdida y déficit | Conciliación y política de déficit aprobada condicionada; validación contractual/legal pendiente DEC-099–103. |
| R-06 | Carrera en adjudicación/fondos | Doble gasto o servicio incompatible | POC-06; transacción, idempotencia y rollback |
| R-07 | Baja adopción/conectividad | Baja conversión | Investigación/piloto y capacitación |
| R-08 | Incumplimiento municipal/legal/tributario | Operación restringida | Revisión profesional específica Quezaltepeque |
| R-09 | Exposición de ubicación/documentos | Daño de privacidad | RBAC/ámbitos, canales privados y retención por definir |
| R-10 | Comisión emergencia incentiva conducta insegura | Daño a personas/controversia | Interrupción segura siempre; revisión jurídica DEC-044 |
| R-11 | Políticas ambiguas o cambiantes | Cargos y sanciones disputados | Versionado/congelación ratificados; completar contratos de tiempo/estados y verificar escenarios concurrentes. |
| R-12 | Dependencia proveedor y límites de infraestructura | Fallos/costos de expansión | Adaptadores, POC-07 y extracción por métricas |

## Registro de pendientes preservados y estado actualizado

| ID | Asunto / estado RC4 | Origen / condición de cierre |
|---|---|---|
| PEN-01 | Absorción inicial de costos decidida, factibilidad/contrato pendientes | DEC-104/105; capacidad configurable vigente, operación productiva no validada. |
| PEN-02 | Sin compensaciones automáticas plataforma en MVP; derechos/compensación excepcional sujetos a revisión | DEC-111 precisa DEC-032; no limitar derechos legales ni inventar montos. |
| PEN-03 | Proveedor pasarela y aceptación contractual del modelo | DEC-055; contrato y POC-05 pendientes. |
| PEN-04 | Cobertura/umbrales Google Maps | DEC-054; POC-03 y validación local pendientes. |
| PEN-05 | Tarifas municipales reales | Q4 referencia; investigación y aprobación local pendientes. |
| PEN-06 | Redondeo resuelto comercialmente; diseño/validación pendientes | DEC-094–096: dos decimales exactos ROUND_HALF_UP, comisión calculada/redondeada/reservada al adjudicar; no pendiente de elegir regla. |
| PEN-07 | Bloqueo ordinario resuelto por proximidad/plazo; liquidación excepcional e implementación pendientes | DEC-150–157 sustituyen DEC-108: gracia de 30 s fuera de radio, R = 500 m, plazo fijo superado; PIN inicia. Precio de interrupción y revisión legal no inferidos. |
| PEN-08 | Cargo equivalente comisión por emergencia y clasificación/exigibilidad | DEC-044 condicionada a revisión legal/seguridad; no impide interrupción y no se aplica a incomparecencia verificada cliente. |
| PEN-09 | Carga real, mercancías prohibidas, custodia y responsabilidad | DEC-118–124/136: pasajeros menor entre cuatro y capacidad legal, extra renegociado antes de transportar; pesos/dimensiones/norma real y DEC-120 condicionados. |
| PEN-10 | Devolución estándar decidida; liquidación/negativa/custodia excepcional pendiente | DEC-115–123/145–149: siete minutos/contactos/aviso/ausencia/no culpa conductor, recargo50%, remitente paga; no bloquear por saldo; sin deuda automática. |
| PEN-11 | Política de contracargos/déficit aprobada condicionada | DEC-099–103 requieren validación legal/contractual, atribución separada y ajustes específicos; no cierre técnico. |
| PEN-12 | Escala y ventana decididas; contratos de sanción/revisión por diseñar | DEC-140–144: 30 días, dos advertencias, 2/24/72 h, sexta revisión; indefinida autorizada/evidenciada/auditada; sin borrar historia/saldos o impedir seguridad. |
| PEN-13 | Expiraciones/radios de distribución aún pendientes; protección de cancelación decidida | No adoptar 180/30 s de expiración; DEC-152 radio de 500 m solo protección, DEC-153 plazo fijo adjudicación independiente ETA. |
| PEN-14 | GPS y privacidad: contrato de llegada, retención y recuperación | DEC-137–139/154/157: mínimo privilegio y referencias de conservación condicionadas; precisión/antigüedad/tolerancia GPS BATCH 01, sin cifras inventadas. |
| PEN-15 | Tránsito intermedio fuera del municipio | Política aún pendiente; radio de protección no modifica territorio autorizado. |
| PEN-16 | Congelación resuelta al publicar solicitud vigente; orden/contrato técnico pendiente | DEC-097/098: comercio se conserva durante negociación/adjudicación/ejecución, seguridad inmediata separada. |
| PEN-17 | Hosting, complementos, ORM geoespacial y estructura final | BATCH 01/POC, sin proveedores/versiones nuevos asumidos. |
| PEN-18 | Normativa municipal, permisos, seguros, impuestos, saldo y privacidad | Validación profesional local pendiente; no dictamen de cumplimiento ni precios actuales. |
| PEN-19 | Desafiliación decidida; otros cambios y propuestas aún pendientes | DEC-112–114: iniciador cualquiera de las partes, pendiente con compromisos, retorno interno; múltiples encargados, vencimiento y cambio de vehículo no ratificados. |
| PEN-20 | Metas de rendimiento/recuperación/accesibilidad y presupuesto | Métricas/SLA/RPO/RTO y evidencia experimental pendientes; 340municipios horizonte, no capacidad demostrada. |

## Dependencias adicionales de precisión

Proveedor SMS/costo/cobertura y contratos de PIN (reenvío/expiración/recuperación/controles acumulativos/cambio número); tolerancia/precisión/antigüedad GPS de llegada y no-show; orden de cancelación/inicio/ausencia; período exacto de vigencia de solicitud; liquidación adicional con fondos insuficientes, negativa de pago/pagadores distintos/custodia máxima; retención contable/fiscal y caso abierto. No se inventan parámetros para desbloquear implementación. Véase [matriz de resolución](../batches/BATCH-00.6.4/MATRIZ-RESOLUCION-HALLAZGOS.md).

# proyecto-movilidad — BATCH 00.4.2 · v1.0-RC3

**Estado:** candidata para auditoría técnica de Codex; no versión definitiva de producción. **Línea base:** v1.0-RC2. **Fecha de referencia documental:** 27 de noviembre de 2026, Guatemala.

## Ratificación expresa y límites

El Product Owner, en el mandato BATCH 00.4.2 de esta conversación, ratificó expresamente DEC-074 (motor), DEC-075 (ámbitos de configuración), DEC-076 (versionamiento), DEC-077 (condiciones comerciales históricas), DEC-078 (Feature Flags), DEC-079 (auditoría de políticas), DEC-080 (gestión formal de cambios) y DEC-081 (fechas de entrada en vigor). Esta aprobación posterior prevalece sobre el estado D de la transferencia y RC2. Se registra D→V sin crear, borrar o renumerar decisiones.

Fuentes: paquete proyecto-movilidad-BATCH-00.4.1-v1.0-RC2.zip, SHA-256 `523ed282370facf856c386f5e392a500c8b6d81be9a6787313c77f67f20695b6`, y mandato explícito de ratificación del PO. La transferencia y prototipo.pdf mantienen su papel de antecedentes incorporados en RC2. Las fuentes no se duplican en el ZIP de 18 Markdown. RC1 y RC2 permanecen como antecedentes; sus auditorías describen el estado de cada revisión, no prueban implementación.

Solo se actualizan documentos y contenido afectados por la ratificación. Se conservan 18 documentos, 93 decisiones, 28 módulos, siete POC, 159 RN, 111 RF individuales y los 393 identificadores CA. No se modifica arquitectura, stack, alcance, modelo comercial ni fórmulas tarifarias. No se implementa código, no se ejecuta POC, no se despliega ni se publica en GitHub.

## Inventario

| Archivo | Acceso |
|---|---|
| README.md | [Auditoría y registro RC3](README.md) |
| AGENTS.md | [Instrucciones Codex](AGENTS.md) |
| 01-VISION.md | [Documento](docs/00-analisis/01-VISION.md) |
| 02-ALCANCE.md | [Documento](docs/00-analisis/02-ALCANCE.md) |
| 03-ACTORES.md | [Documento](docs/00-analisis/03-ACTORES.md) |
| 04-MODELO-NEGOCIO.md | [Documento](docs/00-analisis/04-MODELO-NEGOCIO.md) |
| 05-REGLAS-NEGOCIO.md | [Documento](docs/00-analisis/05-REGLAS-NEGOCIO.md) |
| 06-REQUERIMIENTOS-FUNCIONALES.md | [Documento](docs/00-analisis/06-REQUERIMIENTOS-FUNCIONALES.md) |
| 07-REQUERIMIENTOS-NO-FUNCIONALES.md | [Documento](docs/00-analisis/07-REQUERIMIENTOS-NO-FUNCIONALES.md) |
| 08-FLUJOS-OPERATIVOS.md | [Documento](docs/00-analisis/08-FLUJOS-OPERATIVOS.md) |
| 09-STACK-TECNOLOGICO.md | [Documento](docs/00-analisis/09-STACK-TECNOLOGICO.md) |
| 10-FACTIBILIDAD.md | [Documento](docs/00-analisis/10-FACTIBILIDAD.md) |
| 11-DECISIONES.md | [Documento](docs/00-analisis/11-DECISIONES.md) |
| 12-RIESGOS.md | [Documento](docs/00-analisis/12-RIESGOS.md) |
| 13-PLAN-POC.md | [Documento](docs/00-analisis/13-PLAN-POC.md) |
| 14-ROADMAP.md | [Documento](docs/00-analisis/14-ROADMAP.md) |
| 15-GESTION-CAMBIOS.md | [Documento](docs/00-analisis/15-GESTION-CAMBIOS.md) |
| ADR-001.md | [Documento](docs/decisiones/ADR-001.md) |

## Registro de modificaciones RC2 → RC3

| Documento afectado | Modificación y justificación |
|---|---|
| AGENTS.md | Actualiza estado de políticas a ratificadas; conserva restricciones de código y pendientes de diseño. |
| 02-ALCANCE.md | Actualiza precisión MOD-22/MOD-28: conservación histórica/motor ratificados, sin cambiar tabla de módulos o exclusiones. |
| 03-ACTORES.md | Actualiza PER-26 y PER-P10; capacidad ratificada, roles/acciones detallados aún BATCH 01; no concede acceso irrestricto. |
| 04-MODELO-NEGOCIO.md | Separa conservación comercial ya ratificada del ledger y otras propuestas que siguen pendientes; fórmula y cobros intactos. |
| 05-REGLAS-NEGOCIO.md | RN-POL-001 a RN-POL-008 pasan Propuesta→Vigente; se actualizan notas/referencias afectadas. |
| 06-REQUERIMIENTOS-FUNCIONALES.md | RF-22.06 y RF-28.04–11 pasan a vigentes; 28 CA conservan IDs y se reformulan por ratificación; tres CA relacionados se precisan. |
| 10-FACTIBILIDAD.md | Actualiza solo nota de dependencia de ratificación; cifras, hipótesis y evaluación sin cambio. |
| 11-DECISIONES.md | Ocho estados D→V por aprobación expresa; enunciados/93 IDs intactos; nueve filas de trazabilidad actualizadas. |
| 12-RIESGOS.md | PEN-16 resuelve exclusivamente ratificación; mantiene pendiente tratamiento de negociación abierta y todos los demás PEN. |
| 15-GESTION-CAMBIOS.md | Procedimiento/configuración/versiones/flags/auditoría/vigencia se documentan ratificados; conserva registro RC2 como histórico. |
| README.md | Registra mandato, cambios, comparación y auditoría RC3; candidata de auditoría técnica, no producción. |

Los siete documentos siguientes se conservan **byte a byte** respecto del ZIP RC2, porque no contienen un estado de estas ocho políticas que requiera actualización: 01-VISION.md, 07-REQUERIMIENTOS-NO-FUNCIONALES.md, 08-FLUJOS-OPERATIVOS.md, 09-STACK-TECNOLOGICO.md, 13-PLAN-POC.md, 14-ROADMAP.md, ADR-001.md. Sus encabezados de origen RC2 se conservan por fidelidad; la versión del paquete y esta auditoría son RC3. No se interpreta su conservación como una revisión adicional de arquitectura, stack, RNF o POC.

### Cambios de estado y criterios

| Elemento | RC2 | RC3 |
|---|---|---|
| DEC-074–081 (8 IDs) | D, propuestas sin ratificación | V, ratificadas expresamente por PO |
| RN-POL-001–008 (8 IDs) | Propuestas | Vigentes |
| RF-22.06 y RF-28.04–11 (9 IDs) | Propuestas/documentación condicional | Vigentes, capacidades ratificadas con diseño BATCH 01 pendiente |
| 28 CA de esos nueve RF | Condicionales a ratificación / revisión documental | Escenarios observables de las capacidades ratificadas |
| CA-09.03-L | Herencia no ratificada | Precedencia ratificada; caso sin configuración requiere diseño |
| CA-28.01-L | Ratificación y vigencia pendientes | Vigencia programada ratificada; contrato temporal/negociación abierta pendientes |
| CA-28.03-L | Auditoría no ratificada | Auditoría de políticas ratificada; permisos/retención técnicos pendientes |
| PEN-16 | Ratificación + negociación abierta pendientes | Ratificación resuelta; congelación/tratamiento de negociación abierta pendientes |
| PER-P10 | Capacidad motor pendiente de ratificar | Capacidad ratificada; RBAC detallado pendiente de BATCH 01 |

No se eliminó ningún RF ni CA. Los 31 CA modificados conservan sus IDs; se justifican por el paso de condición documental/propuesta a capacidad ratificada o por sus referencias directas. Los demás 362 CA conservan su contenido. No se crean porcentajes, tarifas, radios, cronómetros o sanciones nuevos. La comisión 7% en un ejemplo de historia sigue siendo ilustrativa, no un cambio de la comisión inicial 5%.

Distribución RC3: 159 RN = 116 vigentes, una vigente en principio, 19 propuestas, 16 pendientes, tres sustituidas, una parcialmente sustituida y tres futuras fuera MVP. Los 111 RF = 109 vigentes, uno con precisión de gracia pendiente y uno vigente en principio de bloqueo ordinario. “Vigente” describe el acuerdo del PO, no implementación probada ni aprobación definitiva del paquete.

## Auditoría documental RC3

**Método:** comparación con el ZIP RC2, revisión de todas las referencias a las ocho políticas, comprobación de identidad/cobertura de DEC/MOD/RN/RF/CA/POC, cadenas afectadas y enlaces; comparación de partes no autorizadas a cambiar; integridad del ZIP. Son verificaciones documentales, no pruebas del producto ni ejecución de POC.

| Control | Resultado |
|---|---|
| Archivos | 18 Markdown, mismas rutas relativas; 11 documentos afectados, siete idénticos a RC2 |
| Decisiones | 93 IDs/enunciados conservados; solo los ocho estados DEC-074–081 cambian D→V |
| Reglas | 159 IDs conservados; solo ocho RN-POL pasan a Vigente; demás estados conservados |
| Requerimientos | 111 IDs conservados; nueve estados/responsabilidades actualizados por ratificación |
| Criterios | 393 IDs conservados; 31 textos justificados, 362 intactos; sin bajas ni renumeración |
| Trazabilidad | DEC→RN→RF→CA de políticas vigente y referencias relacionadas actualizadas; no se fuerza una POC nueva |
| Módulos y alcance | 28 filas MOD intactas y exclusiones conservadas |
| Arquitectura/stack/RNF | Documentos ADR-001, 09 y 07 idénticos a RC2 |
| POC | Documento 13 íntegramente idéntico; siete POC, todas pendientes, ningún resultado añadido |
| Política comercial | Efectivo, mínimos por persona/bulto, Q4 referencia, 5% inicial y recarga Q25 sin cambios |
| Otros pendientes | R-01–R-12 y PEN-01–PEN-20 conservados; solo PEN-16 registra cierre parcial autorizado |
| Permisos | No se concede gestión del motor a roles no definidos; PER-P10 conserva dependencia BATCH 01 |
| Historia | Estados anteriores y registro RC2 se identifican como históricos; no se interpretan como pendientes actuales |
| Enlaces/ZIP | Referencias internas resolubles; archivo ZIP de 18 Markdown con verificación de integridad |

### Pendientes que continúan

Negociaciones abiertas al cambiar política (PEN-16); redondeo (PEN-06); umbral PIN/bloqueo ordinario y precio en interrupción (PEN-07); revisión jurídica/seguridad de comisión por emergencia (PEN-08); sanciones (PEN-12); retención/frecuencia GPS/UX (PEN-14); costos/pasarela/compensación/límites de encomiendas/contracargos y demás PEN. Conservan estado también las propuestas de ledger, FIFO, lotes, múltiples encargados, vencimiento documental y otras ajenas a DEC-074–081.

BATCH 01 precisará contrato temporal (zona horaria/precisión/conflictos), configuración ausente o incompatible, permisos de operación/lectura, y demás detalles identificados; no se resuelven silenciosamente. Flags no crean funciones fuera de MVP ni alteran condiciones históricas; versionamiento no autoriza cambiar reglas comerciales por sí solo.

**Dictamen:** ratificación incorporada de manera acotada y trazable; HALL-004 queda resuelto respecto de aprobación de DEC-074–081. Los demás pendientes de producto/diseño permanecen. RC3 se entrega para auditoría técnica de Codex y revisión del Product Owner; no constituye aprobación definitiva de producción ni evidencia de cumplimiento legal, rendimiento o rentabilidad.

# Requerimientos no funcionales

**Proyecto:** proyecto-movilidad · **BATCH:** 00.6.4 · **Versión:** v1.0-RC4 candidata para aprobación documental y diseño posterior.
**Fecha:** 27 de noviembre de 2026 (Guatemala). Fuentes: TRANSFERENCIA-BATCH-00.md y prototipo.pdf. No implementado; criterios y metas no son pruebas ejecutadas.

## Catálogo verificable

| ID | Requerimiento | Verificación y evidencia futura | Estado/meta |
|---|---|---|---|
| RNF-01 | Autenticación persistente y autorización por rol/ámbito | Token inválido, flotilla ajena, exafiliado y servicio ajeno rechazados; POC-04 | Acordado; detalle BATCH 01 |
| RNF-02 | Datos sensibles privados y cifrados | Revisar transporte, almacenamiento y secretos; documentos no públicos, pruebas acceso negativo | PDF; diseño criptográfico pendiente |
| RNF-03 | Consistencia financiera exacta y dos decimales ROUND_HALF_UP (DEC-094–096); condiciones DEC-099–103 | POC-06: cero doble gasto, duplicado o saldo negativo por concurrencia; rollback | Obligatorio |
| RNF-04 | Instancias stateless y escalabilidad horizontal | POC-07 compara 1 y varias instancias y caída de una | DEC-060 |
| RNF-05 | Segmentar por municipio | POC-02/04/07: filtros territoriales e aislamiento de canales | 340 municipios como horizonte, no capacidad probada |
| RNF-06 | Eventos críticos durables e idempotentes | Fallo tras commit, reintento consumidor y reconciliación sin pérdida financiera | DEC-064–065 |
| RNF-07 | Recuperación y disponibilidad operativa continua | Medir disponibilidad en ventana definida; restauración y fallos documentados | 24/7 intención del PDF; 99.9% meta candidata; RPO/RTO pendientes |
| RNF-08 | Rendimiento medible | k6 con carga/duración/infraestructura; p95 API ordinaria <500 ms y crítica <300 ms; errores internos <0.1% | Metas propuestas POC-07; no SLA |
| RNF-09 | GPS viable en Android/iOS | POC-01: reales, fondo/bloqueo, batería, internet y cierre forzado | p95 <5 s estable y obsolescencia <=60 s propuestos |
| RNF-10 | Usabilidad e interfaz simple | Usuarios del piloto completan solicitud, negociación y PIN; registrar errores/abandono | Muestra y umbral pendientes |
| RNF-11 | Accesibilidad | Verificar lectores de pantalla, foco, texto escalable, contraste y alternativas a color en flujos críticos | Estándar/versión y umbral pendientes; no afirmar certificación |
| RNF-12 | Privacidad geográfica | No exponer cliente anterior; última posición con fecha; cese GPS al desconectar | DEC-014,048; retención pendiente |
| RNF-13 | Modularidad y reemplazabilidad | Revisar contratos sin ciclos, adaptadores y transacciones en arquitectura | ADR-001; Realtime sustituible |
| RNF-14 | Observabilidad | Correlacionar solicitud, servicio, evento y movimiento; medir latencia, errores, colas y costo municipal | No registrar secretos ni datos innecesarios; retención pendiente |
| RNF-15 | Reconexión | API reconstruye estado tras falla push/Realtime; sin duplicar operaciones | POC-01,04–06 |
| RNF-16 | Sostenibilidad de costos | Medir mensajes, escrituras, rutas, conexiones y costo por servicio | Factibilidad preliminar; sin presupuesto aprobado |

## Límites de afirmación

No hay benchmark, POC ni auditoría de seguridad ejecutados. Ninguna cifra sintética demuestra que el piloto pueda atender 50,000 conductores simultáneos. Criterios legales y contractuales requieren revisión profesional; no se define una política nueva de conservación o sanciones.


## Revisión de impacto BATCH 00.4.1

RNF-01 a RNF-16 conservan contenido y metas candidatas. Su verificación funcional se apoya en RF-02.01/02 (autorización), RF-12.01/02 (adjudicación), RF-19.04 y RF-22.02/03/04 (finanzas), RF-16.01/02/03 (GPS) y RF-18.02 (recuperación). En referencias con barra, el sufijo pertenece al mismo módulo; la tabla de trazabilidad usa IDs completos. Ninguna POC ni SLA se da por ejecutado o demostrado.


## Precisiones RC4 sin alterar metas no validadas

PIN seguro cuatro dígitos/uso único/servidor, cinco fallos consecutivos y bloqueo inicial cinco minutos; sin texto plano/logs/exposición al conductor. Autorización por recurso/operación/fase, aislamiento de flotillas y de fondos personales; revocación conforme desafiliación. Referencias GPS 30 días, rutas/chats 90 días y evidencias un año o caso abierto sujetas a revisión legal, no certificadas; contabilidad/fiscalidad por definir. Proximidad y llegada distintas: precisión, antigüedad y tolerancia GPS se concretan en BATCH 01. No se inventan números. Los objetivos de rendimiento/batería/RPO/RTO/accesibilidad siguen candidatos y no pruebas ejecutadas.

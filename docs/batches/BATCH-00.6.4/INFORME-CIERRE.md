# Informe de cierre — BATCH 00.6.4

Fecha: 28/11/2026, America/Guatemala. Versión: **v1.0-RC4 candidata a aprobación documental y diseño posterior**. No es aprobación de producción ni autorización para implementar o iniciar BATCH 01.

## Resumen ejecutivo y dictamen

Se consolidan las decisiones DEC-094–157, con precedencia de la adenda 00.6.3.1 sobre cancelaciones: radio inicial 500 m, gracia de 30 s desde adjudicación solo fuera del radio, cancelación posterior únicamente con plazo de llegada superado y distancia fuera del radio simultáneos. PIN formaliza inicio, no el umbral previo; DEC-108 queda histórica sustituida. Llegada efectiva no equivale a entrar al radio; no-show verificado tras llegada, notificación, siete minutos y contactos libera reserva sin comisión al conductor ni deuda automática cliente. Asistencia e interrupción segura permanecen disponibles.

**Dictamen: APTO CON CONDICIONES para preparar BATCH 01, previa revisión/aprobación documental de RC4 y mandato específico posterior.** Las decisiones comerciales no cierran contratos técnicos, pruebas ni validaciones legales/contractuales/económicas. BATCH 01 no iniciado.

## Línea base, fuentes y preparación conservada

- Repositorio: `jcmontufar/proyecto-movilidad`, PUBLIC por decisión expresa PO; visibilidad no modificada.
- Origin: `https://github.com/jcmontufar/proyecto-movilidad.git`.
- Base integrada de PR #1: `f52f8bc90b3a9c20d35217e6d370463be6ead210`.
- Rama: `docs/batch-00.6.4-consolidacion`, reutilizada sin reiniciar el BATCH. Preparación y 20 casos de frontera conservados, revisados con la continuación completa.
- Fuentes: DEC-094–132 recuperadas del mandato original en el chat de planificación; continuación explícita DEC-133–149 y adenda DEC-150–157 suministradas por PO. Se publican decisiones normalizadas, no conversaciones privadas ni archivos originales no revisados.
- Los 18 documentos RC3 y cinco históricos de auditoría se leyeron/contrastaron con la base. No se encontraron prototipo.pdf ni TRANSFERENCIA-BATCH-00.md en las ubicaciones locales inspeccionadas; no se inventan fuentes ni se afirma fidelidad íntegra a ellas.
- Auxiliares de extracción/generación/validación y preparación se mantienen fuera de la raíz Git, en herramientas locales existentes. No son aplicación ni código funcional del producto y no se publican.

## Inventarios y cambios trazados

| Elemento | Anterior RC3 | RC4 | Resultado |
|---|---:|---:|---|
| Decisiones identificadas | 93 | 157 | 64 nuevas; 93 originales conservadas históricamente; estados diferenciados |
| Reglas individuales | 159 | 223 | 64 nuevas con fuente DEC; sin pérdida de IDs originales |
| RF individuales | 111 | 132 | 21 nuevos; 55 originales con referencias, estado, título o contrato actualizado |
| CA | 393 | 477 | 84 nuevos; 86 originales con texto sustituido justificadamente, todos los IDs conservados |
| Módulos | 28 | 28 | IDs, nombres y resultados de la tabla de alcance conservados |
| POC | 7 | 7 | Definiciones de alcance/aceptación originales conservadas; ninguna ejecutada |
| Hallazgos históricos | 21 | 21 | Mismos IDs y severidades; no nuevos HALL ni cierres técnicos ficticios |

Se actualizan únicamente 15 documentos base afectados: README.md, AGENTS.md, 02, 03, 04, 05, 06, 07, 08, 10, 11, 12, 13, 14 y 15. Visión (01), stack (09) y ADR-001 permanecen byte a byte; sus encabezados de origen son históricos. El protocolo Git/GitHub conserva instrucciones y se ajusta la parte normativa afectada de AGENTS. Los cinco documentos de auditoría 00.5, `.gitignore` e informe 00.4.3 permanecen sin modificación.

Se crean los cinco entregables autorizados:

1. [DECISIONES-APROBADAS.md](DECISIONES-APROBADAS.md).
2. [MATRIZ-RESOLUCION-HALLAZGOS.md](MATRIZ-RESOLUCION-HALLAZGOS.md).
3. [IMPACTO-DOCUMENTAL.md](IMPACTO-DOCUMENTAL.md).
4. [TRAZABILIDAD-ACTUALIZADA.md](TRAZABILIDAD-ACTUALIZADA.md).
5. Este INFORME-CIERRE.md.

IMPACTO conserva textos anteriores/sustitutos de las reglas y CA modificados, fuentes y justificación; TRAZABILIDAD incluye las 223 RN, 132 RF, 477 CA, 20 fronteras preparatorias y 22 casos complementarios. No son 477 pruebas funcionales ejecutadas.

## Precedencia y sustituciones

- DEC-034/049/106/107/130 actualizadas por la política de proximidad/plazo; DEC-108 histórica sustituida por DEC-150–157. No se usan radios antiguos de 100 o 300 m como valor vigente.
- Redondeo pendiente RC3 sustituido por dos decimales exactos ROUND_HALF_UP, reserva calculada/redondeada al adjudicar y reversión de originales DEC-094–096.
- Congelación de comercio al publicar solicitud vigente DEC-097; seguridad/suspensiones inmediatas separadas DEC-098.
- Retorno interno de fondos de flotilla y desafiliación pendiente ratificados DEC-112–114; sin retiro de efectivo ni devolución de reservas comprometidas.
- SMS opcional de entrega y dependencia solo del remitente sustituidos por SMS al destinatario declarado DEC-131; PIN de retorno independiente e invalidación del original DEC-133/134.
- Recargo libremente renegociado sustituido por estándar inicialmente 50%, informado previamente y configurable, para devolución por incumplimiento destinatario que reúna las condiciones. No implica deuda automática, coerción o efectivo cobrado.
- Referencia HALL-020 corregida: RF-07.01 incluye RN-IAM-003 y relación inversa; no amplía facultades.
- FIFO, ledger, lotes, múltiples encargados, vencimiento y prohibición general de cambiar vehículo no se ratifican por extensión. Expiraciones de ejemplos, precisión/antigüedad GPS y tolerancia de llegada no se fijan unilateralmente.

## Estado de los 21 hallazgos

Las severidades originales se conservan: 12 ALTO, 7 MEDIO, 1 BAJO y 1 INFORMATIVO. Ninguno de los 12 ALTO se declara técnicamente cerrado.

- Decisión comercial resuelta con diseño/validación pendientes: HALL-001, 002, 003, 006, 007 y 016.
- Decisión condicionada o resolución parcial: HALL-004, 005, 008, 009, 017 y 021; contratos técnicos y condiciones legales/comerciales siguen abiertos.
- HALL-010, 011, 012, 013, 014, 015 y 018 conservan pendientes de diseño/medición/documentación; RC4 precisa lo aprobado sin simular cierre experimental.
- HALL-020: corrección documental de referencia aplicada y comprobada; no prueba de seguridad ejecutada.
- HALL-019: limitación de fuentes primarias conservada.

## Validaciones documentales y evidencia

La comprobación independiente valida inventarios canónicos, unicidad y secuencias DEC-001–157; conservación de 159 RN/111 RF/393 CA y adiciones; matriz RN↔RF y DEC→RN→RF→CA; destinos POC/prueba futura; correspondencia de los 21 HALL; enlaces/ubicaciones y alcance exclusivo de Markdown autorizado. Se comparan hashes y contenido histórico contra la base, incluyendo las siete definiciones POC y 28 filas de módulos.

Los 20 casos FR conservados cubren 30 s, 500 m, igualdad/superación de plazo, siete minutos, GPS inválido/impreciso/obsoleto, proximidad distinta de llegada, cancelación/inicio, liberación no-show, consecutivos y asistencia. Los 22 adicionales cubren redondeo y reservas, total comercial/efectivo, uno a cuatro pasajeros y exceso/capacidad legal inferior, PIN inválido/reutilizado/quinto fallo, retorno seguro con insuficiencia, desafiliación con reservas y sanciones/revocación.

Resultado ejecutado del validador independiente: **157 DEC, 223 RN, 132 RF, 477 CA, 28 módulos y siete POC**; todos los IDs originales presentes; 86 cambios de texto CA coinciden con el registro de impacto; 20 casos preparatorios conservados y 22 complementarios; 21 HALL conservados. **1.038 enlaces/ubicaciones locales válidos** y diez archivos históricos/no afectados byte a byte contra base. Los hashes de los 18 documentos base coinciden con IMPACTO-DOCUMENTAL. Las decisiones condicionadas se verificaron como tales; sin patrones de credenciales o correos personales en los documentos revisados. `git diff --check` sin errores. Main conserva el commit base.

Cálculos exactos de referencia: Q10.09 × 5% → Q0.50; Q10.10 × 5% → Q0.51; Q10.11 × 5% → Q0.51 por ROUND_HALF_UP. Q20 + 50% = Q30 comercial y Q1.50 al 5% presupone cobro íntegro. Revisiones por Decimal y tablas documentales, no ejecución del sistema.

Se revisa el diff completo antes de commit, whitespace, fuentes de cada regla/criterio cambiado y ausencia de tokens/claves/URL con credenciales o datos personales reales. Los detalles de resultados finales y publicación se consignan al verificar la rama y el PR; no se declara un push exitoso antes de ejecutarlo.

## Condiciones pendientes y continuación

Contracargos/déficits/ajustes DEC-099–103 sujetos a validación legal/contractual; absorción inicial plataforma DEC-105 a factibilidad/contrato; mercancías/custodia DEC-120 y retención DEC-139 a revisión legal. DEC-044 no es dictamen de exigibilidad o seguridad. Referencias GPS 30 días, rutas/chats 90 días y evidencia un año o caso abierto no son plazos legales certificados; contabilidad/fiscalidad por definir.

Proveedor SMS/cobertura/costos y contratos PIN de reenvío/expiración/recuperación/intentos acumulativos/concurrencia/desconexión/cambio número; tolerancia de llegada y precisión/antigüedad GPS; estados/orden de eventos; liquidación adicional, negativa de pago, pagadores distintos, custodia máxima y remitente ausente al retorno permanecen pendientes. No se inventan parámetros para desbloquear implementación.

No se ejecutaron POC, pruebas del producto, despliegues, instalaciones, bases de datos o aplicaciones. No cambios de arquitectura/MVP ni force push/eliminación de ramas. RC4 se entrega en PR sin fusionar y sin auto-merge, a la espera de aprobación expresa PO. BATCH 01 no iniciado.

## Publicación comprobada

- Commit de consolidación: `a4b7571736ea3da7dc24f033fe23f3b9bd25e163`, mensaje `docs: consolidate approved BATCH 00.6 decisions into RC4`.
- `git push -u origin docs/batch-00.6.4-consolidacion` ejecutado correctamente; rama local con seguimiento de su rama remota.
- [Pull Request #2 — BATCH 00.6.4 — Consolidación de decisiones y especificación RC4](https://github.com/jcmontufar/proyecto-movilidad/pull/2) creado hacia main con inventarios, precedencia, cambios, validaciones, condiciones y limitaciones.
- Comprobación posterior al push mediante fetch y GitHub: HEAD local y rama remota coinciden en el commit de consolidación; directorio limpio. PR OPEN, `mergedAt=null` y `autoMergeRequest=null`. GitHub muestra exactamente 15 documentos base modificados y cinco entregables añadidos; ningún documento de auditoría histórica modificado.
- Main local y origin/main siguen en `f52f8bc90b3a9c20d35217e6d370463be6ead210`. Repositorio PUBLIC, sin cambio de visibilidad.
- Este registro se incorpora como commit documental adicional en la misma rama y PR; conserva el commit inicial. Tras publicarlo se comprueban nuevamente HEAD/origin/GitHub, árbol de archivos, PR sin merge y main intacta. El hash final se comunica en el resumen del chat, evitando hash autorreferente dentro del propio commit.
- No hay bloqueo técnico para entregar RC4; quedan revisión/aprobación documental PO y las condiciones legales/técnicas/comerciales/experimentales descritas. No iniciar BATCH 01 por el mero cierre de esta entrega.

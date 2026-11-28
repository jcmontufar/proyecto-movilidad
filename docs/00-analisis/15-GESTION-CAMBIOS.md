# Gestión de cambios y políticas versionadas

**Proyecto:** proyecto-movilidad · **BATCH:** 00.4.2 · **Versión:** v1.0-RC3 candidata para auditoría técnica de Codex.
**Fuente de actualización:** ratificación expresa del Product Owner en el mandato BATCH 00.4.2 sobre la línea base v1.0-RC2. No es versión definitiva de producción ni evidencia de implementación.

## Ratificación y precedencia

DEC-074, DEC-075, DEC-076, DEC-077, DEC-078, DEC-079, DEC-080 y DEC-081 pasan de D a V. Sus enunciados e identificadores se conservan. La aprobación posterior prevalece sobre el estado de propuesta consignado en la transferencia y RC2. No ratifica otras propuestas ni resuelve por extensión los demás pendientes.

## Configuración ratificada

Motor de configuración de políticas de negocio, limitado a capacidades y parámetros soportados. Jerarquía: municipio+tipo de servicio > municipio > global. Se conserva máximo un siguiente reservado en MVP; un motor o flag no puede cambiar límites estructurales sin diseño y cambio autorizado. Las tarifas/comisiones configurables por administrador general autorizado mantienen la facultad de DEC-035; la ratificación no asigna automáticamente todos los permisos del motor a ese rol ni a soporte/encargados.

La configurabilidad no aprueba valores que siguen propuestos: radios, expiraciones, escala de sanciones o frecuencia GPS no adquieren validación por DEC-074/075. No hay motor universal de código arbitrario.

## Versiones, historia y vigencia

Toda política/tarifa modificada dispone de versión identificable y trazabilidad. Conservar condiciones comerciales históricas y su referencia de versión para servicios adjudicados. Ejemplo ilustrativo: servicio Q20 adjudicado bajo 5% conserva Q1 aunque entre en vigor una nueva versión de 7%; esto no autoriza cambiar la comisión inicial vigente.

Las versiones aprobadas pueden programar entrada en vigor. Antes de la fecha programada no sustituyen la versión vigente; desde ella se resuelven nuevas operaciones conforme al contrato temporal que se precisará en BATCH 01. Zona horaria, precisión y conflictos simultáneos son detalles de diseño aún no fijados. El momento de congelación y tratamiento de negociaciones abiertas permanece pendiente en PEN-16; no se infiere de la ratificación.

Registro de modificación: autor, fecha, motivo, valores anteriores/nuevos, versión, ámbito y vigencia; vincular DEC/RN/RF afectados. Campos técnicos, permisos de consulta y retención se diseñan en BATCH 01. La auditoría ratificada no concede acceso universal a información sensible.

## Feature Flags ratificados

Permiten activación progresiva de capacidades ya implementadas en ámbitos autorizados. No crean código, no amplían permisos ni incorporan servicios excluidos. El diseño de activación y cambios durante servicios en curso debe preservar condiciones históricas y se precisará en BATCH 01.

## Procedimiento formal ratificado de gestión de cambios

1. Registrar solicitud, motivo y referencia a decisión/regla/requerimiento afectado.
2. Analizar impactos de negocio, datos, contratos, seguridad, costos, clientes móviles y operaciones abiertas.
3. Obtener aprobación del Product Owner y revisión técnica/jurídica pertinente.
4. Definir vigencia, compatibilidad y plan de aplicación/reversión, preservando historia y movimientos financieros.
5. En etapas de implementación autorizadas, usar rama, revisión, pruebas/regresión, evidencias y despliegue. Para configuración, aplicar autorización/validación dentro de límites aprobados.
6. Actualizar versión, documentos, trazabilidad y registro de aprobación/efecto.

En BATCH 00.4.2 solo se ejecuta la parte documental: fuente de aprobación es el mandato explícito del PO; impacto y revisión se registran en README. No se ejecutan cambios de configuración reales, código, pruebas del producto, POC ni despliegues.

## Correspondencia de políticas vigentes RC3

| DEC ratificada | RN vigente | RF vigente |
|---|---|---|
| DEC-074 | RN-POL-001 | RF-28.04 |
| DEC-075 | RN-POL-002 | RF-28.05 |
| DEC-076 | RN-POL-003 | RF-28.06 |
| DEC-077 | RN-POL-004 | RF-22.06, RF-28.07 |
| DEC-078 | RN-POL-005 | RF-28.08 |
| DEC-079 | RN-POL-006 | RF-28.09 |
| DEC-080 | RN-POL-007 | RF-28.10 |
| DEC-081 | RN-POL-008 | RF-28.11 |

RF-22.06 expresa conservación financiera histórica; RF-28.07 expresa su vinculación administrativa a versión/condiciones. Ambos conservan IDs. Los 28 CA de estos nueve RF se actualizan de condicionales/documentales a resultados verificables de capacidades ratificadas, sin eliminar identificadores. También se precisan CA-09.03-L, CA-28.01-L y CA-28.03-L por el cambio de estado de configuración/vigencia/auditoría. Detalles de diseño no definidos permanecen explícitos.

## Historial RC2 conservado

El registro siguiente describe lo ocurrido en BATCH 00.4.1, cuando las ocho políticas aún eran propuestas. Sus menciones de falta de ratificación son históricas, no el estado vigente de RC3. La ratificación posterior y el registro de cambios RC2→RC3 están en README.

## Registro de modificaciones v1.0 candidata → v1.0-RC2

Línea base: ZIP proyecto-movilidad-BATCH-00.4-v1.0-candidata.zip, SHA-256 `f93bbc00960dd4b83682664aa34cade94f8bd57855c3ec01ea2e067e99c675c0`. Documento maestro: TRANSFERENCIA-BATCH-00.md. Mandato: BATCH 00.4.1, HALL-001–005. No cambia ninguna fila DEC, módulo, fórmula tarifaria, stack, arquitectura o alcance de POC. Los nuevos IDs son descomposición documental de contenido existente.

| Archivo | Modificación / revisión de impacto | HALL atendido |
|---|---|---|
| README.md | Nueva auditoría, resultados, limitaciones e inventario RC2 | 001–005 |
| AGENTS.md | Instrucciones de IDs jerárquicos y propuestas sin ratificar | 001–005 |
| 01-VISION.md | Revisión de impacto, objetivos y piloto conservados | 001 |
| 02-ALCANCE.md | 28 módulos intactos; aclaración MOD-22/28 y aliases RF | 001,004 |
| 03-ACTORES.md | 31 filas de facultades y 11 detalles pendientes de permisos | 005 |
| 04-MODELO-NEGOCIO.md | Reglas individuales referenciadas; fórmula/efectivo intactos | 002,003,004 |
| 05-REGLAS-NEGOCIO.md | 159 reglas clasificadas y equivalencias de 16 aliases; corrección de enlaces | 002,003,004 |
| 06-REQUERIMIENTOS-FUNCIONALES.md | 111 RF individuales y 393 CA; estados y dependencias explícitos | 001,002,004 |
| 07-REQUERIMIENTOS-NO-FUNCIONALES.md | Referencias de RF concretos; metas candidatas intactas | 001,002 |
| 08-FLUJOS-OPERATIVOS.md | Sustituye referencia RN antigua y vincula operaciones | 002,003 |
| 09-STACK-TECNOLOGICO.md | Revisión de impacto sin cambiar stack ni candidatos | 002 |
| 10-FACTIBILIDAD.md | Revisión de impacto sin alterar supuestos/cálculos | 004,005 |
| 11-DECISIONES.md | 93 filas intactas; cadena por RF e índice inverso DEC | 002,004 |
| 12-RIESGOS.md | Pendientes conservados y relación con permisos BATCH 01 | 004,005 |
| 13-PLAN-POC.md | Solo matriz de trazabilidad actualizada; siete alcances intactos | 002 |
| 14-ROADMAP.md | Incorpora revisión documental 00.4.1; sin fechas ni desarrollo | 001–005 |
| 15-GESTION-CAMBIOS.md | Ratificación explícita requerida y registro de modificaciones | 004 |
| ADR-001.md | Revisión de impacto; arquitectura y RA intactos | 002 |

La numeración RF general se conserva mediante equivalencia en 06; la RN agrupada mediante equivalencia en 05. Los CA anteriores CA-MM-P/N/L/C se retiran como criterios de módulo y se reemplazan por CA-MM.OO-P/N/L/C de sus operaciones; no hay correspondencia uno a uno, porque un criterio agrupaba varias conductas. Las siete POC continúan pendientes. Este registro documenta modificaciones editoriales/técnicas y no ratifica el procedimiento de políticas DEC-080.



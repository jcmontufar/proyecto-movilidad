# Gestión de cambios y políticas versionadas

**Proyecto:** proyecto-movilidad · **BATCH:** 00.6.4 · **Versión:** v1.0-RC4 candidata.
**Fecha:** 28/11/2026, Guatemala. Fuente: mandato aprobado BATCH 00.6.1–00.6.3 y adenda prevalente 00.6.3.1 (DEC-150–157), consolidación 00.6.4. Documentación; sin implementación ni POC ejecutadas.

## Autoridad, historia y configuración

DEC-074–081 ratificadas en RC3 se conservan. RC4 agrega DEC-094–157 con las condiciones indicadas; la adenda 00.6.3.1 prevalece sobre PIN como bloqueo ordinario de DEC-108. No interpreta todas las 157 como vigentes simultáneas. El gobierno de cambios requiere solicitud, impacto, aprobación PO, ámbito/vigencia y evidencia, sin cambiar alcance/arquitectura/MVP por un parámetro.

Motor acotado a capacidades implementadas, no código arbitrario; jerarquía municipio+tipo de servicio > municipio > global. Radio inicial de protección de 500 m configurable por municipio/tipo; recargo inicial de devolución de 50% según política aplicable a solicitud. No usar radio de protección como radio de distribución o tolerancia de llegada. Configurabilidad no ratifica expiraciones, precisión/antigüedad GPS o límites de peso/dimensiones pendientes.

## Congelación comercial y seguridad inmediata

DEC-097: al publicar solicitud vigente congelar versión comercial durante negociación, adjudicación y ejecución. Cambios posteriores de tarifa/comisión/recargo no sustituyen esa versión mientras siga vigente. DEC-098: seguridad/suspensiones pueden aplicar inmediatamente; no se congelan con el precio. Publicación concurrente con cambio necesita orden autoritativo de servidor a diseñar; duración de vigencia no se inventa.

Calcular/redondear/reservar comisión al adjudicar con dos decimales exactos ROUND_HALF_UP; finalización normal cobra exactamente lo reservado y reversos usan originales. Congelación de política no impide renegociación aprobada de paquetes extra antes de transportar, con mínimo, aceptación bilateral y reserva actualizada; no cambia versión comercial por otra silenciosamente.

## Plazos y fronteras

Servidor fija límite de llegada al adjudicar, considerando actual/transición/traslado en consecutivos; ETA dinámico no lo amplía. Gracia de 30 s desde adjudicación, solo antes de inicio y fuera del radio; después exige tiempo estrictamente mayor al comprometido y distancia mayor que el radio simultáneamente. Igualdad con 500 m está dentro. Llegada efectiva distinta de proximidad; esperas de siete minutos de incomparecencia y entrega parten de llegada válida de cada operación, no de entrar al radio. Sin ubicación reciente/precisa no asumir llegada; contratos GPS en BATCH 01. Asistencia/interrupción segura permanecen disponibles.

## Condiciones no cerradas por publicación

DEC-099–103: contracargos/déficits/ajustes condicionados legal/contractualmente. DEC-105: absorción inicial por plataforma condicionada a factibilidad/contrato. DEC-120/139: mercancías/custodia/retención con revisión legal. DEC-044: emergencia atribuible conductor condicionada; no equivale a no-show cliente verificado que libera sin cargo. DEC-149: retorno seguro pese a insuficiencia vigente, liquidación adicional excepcional pendiente. PIN/SMS tienen canales aprobados pero proveedor/cobertura/costos/recuperación aún por definir.

## Auditoría, flags y proceso formal

Toda modificación conserva autor/fecha/motivo/valores/versiones/ámbito/vigencia y vínculo DEC/RN/RF/CA. Mínimo privilegio por recurso/operación/fase; no acceso universal a auditoría o fondos personales. Flags no crean código, amplían permisos/MVP ni alteran pasado o máximo actual+siguiente. Retención de rastro/contable/fiscal requiere contrato y revisión legal.

1. Registrar solicitud y decisión/regla/requerimiento afectado.
2. Analizar negocio/datos/contratos/seguridad/costos/móviles/operaciones abiertas.
3. Obtener aprobación PO y revisión técnica/legal pertinente.
4. Definir versión, ámbito, vigencia, compatibilidad/aplicación/reversión conservando historia/fondos.
5. Implementar solo en etapa autorizada con rama/revisión/pruebas/evidencias; este BATCH solo consolida documentación.
6. Actualizar documentación, trazabilidad y acta de aprobación/efecto. No marcar cierre técnico o experimental por ratificación comercial.

## Historial documental preservado

El catálogo de decisiones conserva enunciados históricos y sustituciones, y el registro de impacto detalla los cambios RC3→RC4. La auditoría BATCH 00.5 permanece byte a byte como estado RC3. Los registros RC2/RC3 originales se conservan completos en Git, commit base `f52f8bc90b3a9c20d35217e6d370463be6ead210`, sin reescritura o descarte de historia. No se ejecutan configuraciones reales, código, POC o despliegues, ni se inicia BATCH 01.

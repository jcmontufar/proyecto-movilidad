# Instrucciones para Codex — proyecto-movilidad

BATCH 00.6.4 · v1.0-RC4 candidata · 28/11/2026 Guatemala; consolida DEC-094–157 y adenda prevalente 00.6.3.1.

## Autoridad y estado

Leer README.md, docs/00-analisis/11-DECISIONES.md, 05-REGLAS-NEGOCIO.md y 12-RIESGOS.md antes de actuar. Fuentes: TRANSFERENCIA-BATCH-00.md y prototipo.pdf. Última decisión explícita del Product Owner prevalece; mantener DEC-001–157 identificados, incluidos sustituidos, condicionados y pendientes; 157 no significa todos vigentes. No convertir propuestas, candidatos condicionados ni ejemplos en reglas aprobadas.

El usuario aprueba reglas; ChatGPT analiza/revisa; Work consolida documentos; Codex implementa y audita después de autorización del BATCH correspondiente. Esta entrega es documentación candidata, no aprobación final. No desarrollar código, instalar dependencias del producto, ejecutar POC, desplegar ni iniciar BATCH 01. La documentación RC4 se publica en rama y PR autorizado, sin merge hasta aprobación PO. No añadir secretos, credenciales o datos personales reales.

## Invariantes que preservar

- Piloto Quezaltepeque, Chiquimula; horizonte 340 municipios, sin afirmar capacidad validada.
- Mínimo pasajeros = personas × base municipal; encomiendas = bultos × base. Q4 referencia. Negociación >= mínimo. Sin recargo automático por distancia; distancia/ETA informativas.
- Cliente paga efectivo; comisión inicial 5% de precio pactado con saldo prepago. Recarga mínima individual Q25. Reserva al adjudicar y cargo/liquidación idempotentes.
- Fondos de flotilla antes que personales; devolver solo aporte de flotilla no consumido ni comprometido al desafiliarse. No confundir recarga con ingreso devengado.
- Máximo un servicio actual y uno siguiente; recibir siguiente durante cualquier momento activo; no iniciar antes de terminar actual. No mostrar ocupado/disponible ni datos de pasajero previo.
- PIN inicia pasajeros; PIN destinatario entrega encomienda, sin exigirle cuenta. Cancelación ordinaria se bloquea dentro de radio inicial 500 m; gracia 30 s desde adjudicación solo fuera; agotada exige plazo comprometido superado y fuera de radio. PIN inicia viaje, no origina bloqueo previo.
- Cliente cancela injustificadamente: liberar reserva, sin deuda/compensación MVP. Conductor cancela tras adjudicar incluso emergencia: equivalente a comisión, sin extra. Siempre permitir interrupción segura; conservar revisión jurídica pendiente.
- Aplicar dos decimales exactos ROUND_HALF_UP y reserva congelada al adjudicar; comercio congelado al publicar solicitud vigente. Escala de sanciones y radio 500 m ratificados; retenciones/contracargos/absorción de costos mantienen condiciones. No inventar expiraciones, precisión/antigüedad GPS, límites de carga, facultades o compensaciones no aprobadas. DEC-074–081 están ratificadas expresamente por el Product Owner en BATCH 00.4.2; no constituyen implementación.

## Arquitectura y trabajo posterior

Monolito modular NestJS/Node/TypeScript, DDD, hexagonal en dominios complejos; API stateless; PostgreSQL/PostGIS central nacional; Outbox y workers; Docker y adaptadores. Apps React Native/Expo compiladas, web Next.js/React/PWA, Supabase y monorepo pnpm/Turborepo. Google Maps y Recurrente condicionados. No inventar versiones ni adoptar complementos propuestos como acuerdos.

BATCH 01 define ER/UML/API/seguridad/estructura. BATCH 02 ejecuta siete POC; todas están pendientes. Para implementación posterior trabajar por RF/CA/DEC/RN, preservar cambios ajenos, revisar instrucciones locales y permisos, documentar evidencias y ejecutar pruebas pertinentes. No afirmar pruebas ejecutadas sin resultados. No inventar acuerdos pendientes para desbloquear código.

Antes de cerrar un BATCH: revisar trazabilidad, cambios de reglas, concurrencia financiera, privacidad por ámbitos y estados; registrar limitaciones y pendientes. Cambios comerciales requieren decisión PO y actualización documental conforme docs/00-analisis/15-GESTION-CAMBIOS.md. No ampliar alcance silenciosamente.


## Revisión de impacto RC3 — actualiza la nota de BATCH 00.4.1

Usar RF-MM.OO y RN-DOM-NNN vigentes para trabajo posterior. RF-MM y RN-001 a RN-016 son aliases históricos, no bases para deducir facultades. Revisar propuestas/pendientes y PER-P01 a PER-P11 antes de implementar; DEC-074–081 ratificadas; permisos detallados y negociación abierta aún pendientes. BATCH 00.4.2 es documental: no ejecutar código del producto ni POC.


## Instrucciones vigentes RC4

DEC-150–157 prevalecen sobre DEC-108 histórica. Radio de protección no es llegada: no inicia espera de siete minutos. Llegada efectiva, ubicación reciente/precisa y ausencia se verifican en servidor; no inventar tolerancias GPS. Plazo de llegada se fija al adjudicar y ETA dinámico no lo amplía. Al verificar incomparecencia del pasajero liberar comisión sin cargo al conductor ni deuda automática cliente; registrar evento disciplinario verificable. Asistencia excepcional/interrupción segura disponibles siempre.

Máximo pasajeros = menor entre cuatro y capacidad legal/homologada/segura de unidad, sin piloto; asiento delantero solo si autorizado. Devolución estándar por incumplimiento destinatario: llegada válida, >=7 min, contactos/notificación, instancias agotadas, sin entrega ni culpa conductor; recargo inicial 50% informado previamente, a cargo remitente. Comisión incluye recargo; cobro real no equivale a total comercial. Saldo insuficiente no bloquea retorno seguro; liquidación excepcional pendiente.

PIN seguro 4 dígitos/uso único/servidor; cinco fallos consecutivos y bloqueo inicial cinco minutos. Teléfono pasajero y remitente registrados, destinatario por SMS al declarado. No PIN al conductor anticipadamente ni en texto plano/logs. Contratos de recuperación/expiración, proveedor SMS y costos pendientes BATCH 01.

Mantener cinco documentos de auditoría 00.5 byte a byte históricos y sus 21 HALL; aprobación comercial no es cierre técnico. Repositorio PUBLIC por decisión expresa PO; no cambiar visibilidad. No fusionar RC4 ni iniciar BATCH 01 por este mandato.

## PROTOCOLO OPERATIVO GIT Y GITHUB

Incorporado por autorización expresa del Product Owner en BATCH 00.4.3, sobre BATCH 00.4.2 — v1.0-RC3. Se conserva íntegro el contenido anterior. La restricción histórica de publicar en GitHub por BATCH 00.4.2 se conserva como antecedente; BATCH 00.4.3 autoriza exclusivamente inicialización y publicación inicial privada. No autoriza implementación ni inicio de BATCH 00.5.

### A. Inicio de cada BATCH

1. Leer AGENTS.md y README.md.
2. Leer la documentación relevante.
3. Verificar el repositorio y origin.
4. Consultar git status.
5. Actualizar las referencias remotas.
6. Identificar cambios locales ajenos al BATCH.
7. Verificar la línea base requerida.
8. Crear o reutilizar la rama específica del BATCH cuando corresponda.
9. No modificar ramas o cambios ajenos al trabajo autorizado.

### B. Ejecución

1. Respetar el alcance autorizado.
2. Administrar directamente los archivos locales.
3. Crear la documentación técnica necesaria.
4. Ejecutar las pruebas autorizadas.
5. Registrar resultados reales.
6. Mantener trazabilidad con decisiones, reglas y requerimientos.
7. No inventar acuerdos comerciales.
8. No realizar cambios estructurales no autorizados.
9. No incorporar secretos ni información sensible al repositorio.

### C. Convención de ramas

Utilizar:

- docs/batch-XX-descripcion
- feature/batch-XX-descripcion
- poc/batch-XX-descripcion
- fix/batch-XX-descripcion
- chore/batch-XX-descripcion

La rama main representa la línea base integrada. No trabajar directamente sobre main después de la inicialización, salvo autorización expresa.

### D. Convención de commits

Utilizar Conventional Commits:

- feat:
- fix:
- docs:
- test:
- refactor:
- chore:
- ci:
- perf:
- build:

Incluir una descripción específica y relacionar el cambio con el BATCH correspondiente. No utilizar mensajes genéricos como update, changes o final. Revisar los archivos staged antes de cada commit. No incluir cambios ajenos al BATCH.

### E. Cierre de cada BATCH

1. Revisar todos los cambios mediante Git.
2. Verificar los criterios de aceptación.
3. Ejecutar las pruebas aplicables y autorizadas.
4. Registrar resultados y limitaciones.
5. Revisar posibles secretos.
6. Actualizar documentación del BATCH.
7. Crear los commits correspondientes.
8. Publicar la rama del BATCH en origin.
9. Crear un Pull Request hacia main, cuando corresponda.
10. Presentar resumen ejecutivo y enlaces.
11. Esperar aprobación para fusionar hacia main.

La publicación inicial de main en BATCH 00.4.3 está expresamente autorizada; no equivale a autorizar merges posteriores.

### F. Autorizaciones permanentes

La autorización de un BATCH permite:

- Leer archivos.
- Crear y modificar archivos dentro del alcance.
- Crear su rama.
- Ejecutar validaciones autorizadas.
- Realizar commits de los cambios correspondientes.
- Realizar push a la rama del BATCH.
- Crear Pull Requests.

Los permisos técnicos del entorno y las restricciones específicas de cada BATCH prevalecen sobre esta autorización general.

Requieren autorización expresa adicional:

- Merge hacia main.
- Publicación de versiones oficiales.
- Modificación de reglas de negocio.
- Ampliación del alcance.
- Cambios arquitectónicos estructurales.
- Eliminación de ramas remotas.
- Despliegues a producción.
- Operaciones irreversibles.

Queda prohibido por defecto:

- Force push.
- Reescritura de historial compartido.
- Descartar cambios locales ajenos.
- Publicar credenciales.
- Cambiar la visibilidad del repositorio.
- Fusionar BATCH no aprobados.

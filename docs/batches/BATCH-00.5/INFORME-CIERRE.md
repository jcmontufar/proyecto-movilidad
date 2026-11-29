# Informe de cierre — BATCH 00.5

Fecha: 27/11/2026, America/Guatemala. Proyecto: proyecto-movilidad. Estado documental: auditoría terminada; integración pendiente de aprobación del Product Owner.

## Resumen y dictamen

**APTO CON CONDICIONES PARA BATCH 01.** La línea base permite comenzar diseño detallado; no autoriza implementación, ejecución de POC ni inicio automático de BATCH 01. Hay 21 hallazgos: **0 CRÍTICO, 12 ALTO, 7 MEDIO, 1 BAJO y 1 INFORMATIVO**. Los altos bloquean implementación de los dominios afectados; no se demostró impedimento global para comenzar diseño.

Las condiciones y puertas propuestas están en [auditoría](AUDITORIA-TECNICA.md) y [decisiones pendientes](DECISIONES-PENDIENTES.md). Requieren revisión PO; ninguna recomendación se convierte en acuerdo por estar en este informe.

## Preparación Git y evidencia inicial

- Repositorio local: `D:/JCMONTUFAR DOCUMENTOS/TAXIAPP/proyecto-movilidad-RC3`.
- Origin: `https://github.com/jcmontufar/proyecto-movilidad.git`.
- Cuenta CLI comprobada: `jcmontufar`. Repositorio PRIVATE y rama principal main confirmados por GitHub CLI/API.
- Git 2.55.0.windows.5 y GitHub CLI 2.106.0 existentes; Python 3.12 se utilizó para comprobaciones documentales, sin instalar dependencias.
- `git fetch origin` completado antes de trabajar. HEAD, main y origin/main coincidían en `acb864b7e37a69f3c2e7df3e60c467170cd0ae00`; no había cambios posteriores, divergencia o trabajo local ajeno.
- Commit de inicio/referencia de esta auditoría: `acb864b7e37a69f3c2e7df3e60c467170cd0ae00` (base v1.0-RC3 con protocolo 00.4.3). Se creó `docs/batch-00.5-auditoria` directamente desde él; no se alteró main.
- La publicación de la rama y apertura de PR están autorizadas por el mandato BATCH 00.5; se ejecutaron y comprobaron como se registra a continuación. El hash final del propio commit se comunica en el resumen del chat para evitar una referencia circular.

## Entregables y alcance de revisión

Únicamente se crean estos cinco Markdown dentro de `docs/batches/BATCH-00.5/`:

1. [AUDITORIA-TECNICA.md](AUDITORIA-TECNICA.md): requerimientos, finanzas, operación, arquitectura, seguridad, RNF, siete POC y dictamen.
2. [MATRIZ-HALLAZGOS.md](MATRIZ-HALLAZGOS.md): 21 hallazgos con severidad, categoría, ubicación/evidencia, referencias, impacto, recomendación, dependencias, decisión PO y etapa.
3. [TRAZABILIDAD.md](TRAZABILIDAD.md): 93 DEC, 159 RN, 28 módulos, evaluación individual de 111 RF y 393 CA, 16 RNF, 12 riesgos y 20 pendientes; inventario/hashes de los 18 originales.
4. [DECISIONES-PENDIENTES.md](DECISIONES-PENDIENTES.md): los 20 PEN en las cinco etapas solicitadas y contratos técnicos/facultades por concretar.
5. Este INFORME-CIERRE.md.

Los 18 documentos originales y el informe BATCH 00.4.3 se conservan íntegros. AGENTS no se modifica. Los auxiliares de extracción/generación/validación y el cuerpo del PR se mantienen fuera de la raíz Git, en la carpeta de herramientas local existente; no se incorporan al repositorio ni son código del producto.

## Cobertura y resultados

Inventarios extraídos de definiciones canónicas, no del README: 93 DEC, 28 MOD, 159 RN, 111 RF, 393 CA, 16 RNF, siete POC, 12 R y 20 PEN. Ratificación DEC-074–081 confirmada en catálogo y relaciones RN-POL/RF correspondientes.

- RN: 116 vigentes, una vigente en principio, 19 propuestas, 16 pendientes, tres sustituidas, una parcialmente sustituida y tres futuras fuera MVP.
- RF: 109 vigentes, uno con precisión pendiente y uno vigente en principio; 111/111 evaluados (42 V, 36 P y 33 C según la rúbrica de auditoría).
- CA: 393/393 evaluados individualmente, sin muestreo: **312 V, 32 P, 38 C y 11 M**. V expresa una invariante básica verificable; P parcial; C condicionado; M comprobación metadocumental. No son resultados de pruebas de software ni 393 casos listos.
- Sin IDs duplicados o huecos en las series canónicas comprobadas; cada RF tiene CA P/N/L; C donde se definió escenario específico. Los 28 módulos tienen RF/CA.
- Las referencias RN↔RF, la matriz DEC/T→RN→RF→CA y los conjuntos POC↔RF coinciden con el catálogo. No se detectó RF sin RN existente ni CA sin validación futura declarada. HALL-020 precisa una herencia de autorización transversal no mostrada directamente en RF-07.01.
- Sin textos CA exactamente duplicados. La superposición de coordinación/efecto financiero se documenta como responsabilidad por diseñar, no como contradicción normativa demostrada.

## Hallazgos altos y decisiones requeridas

HALL-001: precisión/redondeo; 002: política/negociación abierta; 003: gracia/umbral de cancelación; 004: emergencia/interrupción/compensación; 005: contracargos/déficit; 006: desafiliación y compromisos; 007: seguridad/ciclo de PIN; 008: permisos/privacidad/retención; 009: devolución de encomienda sin acuerdo/saldo; 016: sanciones; 017: carga/custodia/capacidad; 021: costo pasarela/monto acreditable.

PO debe ratificar las reglas y facultades pendientes, con revisión profesional cuando corresponda. Equipo técnico debe entregar contratos de dinero, estados, tiempo, autorización, eventos, límites de recursos y protocolos de POC. No se vuelve a solicitar la existencia de las capacidades DEC-074–081 ya ratificadas. Los altos no quedan resueltos al publicar esta auditoría.

## Validaciones documentales ejecutadas

- Lectura íntegra de los 18 documentos y revisión de los 393 escenarios; clasificación individual conservada con texto, ubicación y dependencia.
- Comparación binaria de los 18 originales contra el commit de referencia; hashes SHA-256 registrados. Comprobación adicional de que todos los archivos previamente versionados permanecen sin modificación.
- Extracción de filas/encabezados únicos y contraste de secuencias, estados, cobertura por módulo y correspondencia de CA con su RF.
- Contraste de RN↔RF en ambos sentidos, matriz de decisiones y relaciones RF↔POC por conjuntos; revisión de respaldo de las RN citadas por RF como vigentes/en principio, sin promover propuestas.
- Aritmética histórica reproducida con Decimal: posiciones/mensajes, conversión ilustrativa Q683.375 y equilibrio ilustrativo de 9,161 servicios/45 conductores. Sin cotizar ni validar precios/proveedores actuales.
- Validación de enlaces de archivo y ubicaciones de evidencia; los enlaces de código `#L` apuntan a líneas existentes de fuentes conservadas.
- Comprobación de 111 filas RF y 393 filas CA en la matriz de auditoría, correspondencia exacta con el catálogo y suma de los estados; validación de IDs de hallazgos y estadísticas entre documentos.
- Revisión completa de cambios y comprobación de whitespace antes del commit; solo los cinco documentos autorizados se incorporan.
- Revisión de patrones de tokens GitHub, claves privadas, claves AWS y URL con credenciales en las incorporaciones, más inventario de archivos; sin coincidencias. No se reproducen códigos de autenticación, tokens ni correo del autor en los entregables.

Estas comprobaciones verifican documentación; no constituyen pruebas funcionales, de concurrencia, rendimiento, seguridad, recuperación o POC del producto.

## Limitaciones y continuación

No se localizaron prototipo.pdf ni TRANSFERENCIA-BATCH-00.md en las ubicaciones locales inspeccionadas. No se crean sustitutos ni se publican antecedentes no revisados. La auditoría puede comprobar consistencia interna de RC3, no certificar literalidad frente al historial/PDF ausentes.

No hay código funcional implementado ni evidencia experimental de capacidad nacional, seguridad, cumplimiento legal, rentabilidad o contratos comerciales. Los costos conservados son supuestos históricos; las amenazas se distinguen de incidentes y los pendientes de defectos demostrados.

No se desarrolló código funcional, creó aplicación/paquete/base de datos, instaló dependencia, desplegó infraestructura, ejecutó POC, amplió MVP o modificó reglas. No se inicia BATCH 01. No se fusionará el PR ni se activará auto-merge; se espera aprobación expresa PO.

El próximo paso recomendado es revisar el PR y decidir sobre el dictamen/puertas; después, emitir un mandato específico de BATCH 01 que permita concretar contratos sin suponer decisiones comerciales.

## Publicación y verificación en GitHub

- Commit de auditoría creado con el mensaje recomendado: `5e663f962f9d4c8f0bddae7875a75328494c38ae` — `docs: complete BATCH 00.5 technical specification audit`.
- `git push -u origin docs/batch-00.5-auditoria` ejecutado correctamente; rama local configurada para seguir `origin/docs/batch-00.5-auditoria`.
- [Pull Request #1 — BATCH 00.5 — Auditoría técnica de la especificación RC3](https://github.com/jcmontufar/proyecto-movilidad/pull/1), abierto hacia main con resumen, estadísticas, riesgos, validaciones, decisiones, archivos y limitaciones.
- Tras publicar, `git fetch origin` y `git rev-parse` confirmaron HEAD local y rama remota en el commit de auditoría, con directorio limpio. Main local y origin/main conservaron `acb864b7e37a69f3c2e7df3e60c467170cd0ae00`.
- GitHub confirmó cinco archivos ADDED, ninguna eliminación; PR OPEN, `mergedAt=null` y `autoMergeRequest=null`. Repositorio PRIVATE y rama principal main reconfirmados.
- Este apartado se incorpora como commit documental adicional en la misma rama del BATCH, conservando el commit de auditoría. Después se vuelve a publicar y verificar sincronización, árbol remoto, estado del PR y main sin modificaciones.
- Los altos siguen abiertos para decisión/diseño. No hay bloqueo técnico para entregar la auditoría; queda pendiente la revisión y aprobación expresa del PO. No se fusiona ni se habilita auto-merge.

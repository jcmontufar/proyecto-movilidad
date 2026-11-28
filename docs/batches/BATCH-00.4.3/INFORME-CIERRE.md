# INFORME DE CIERRE — BATCH 00.4.3

Fecha: 27 de noviembre de 2026, America/Guatemala.
Línea base: BATCH 00.4.2 — v1.0-RC3, candidata documental; no aprobación de producción.

## Estado del entorno

- Windows 11 Home, 64 bits, versión 10.0.26200.
- Directorio inicial: `D:/JCMONTUFAR DOCUMENTOS/TAXIAPP`.
- Repositorio local elegido: `D:/JCMONTUFAR DOCUMENTOS/TAXIAPP/proyecto-movilidad-RC3`.
- Git: 2.55.0.windows.5. GitHub CLI: 2.106.0 (2026-11-25).
- GitHub CLI no estaba instalado; se extrajo la distribución oficial Windows amd64 en LocalAppData/Programs/GitHubCLI, fuera del proyecto, tras verificar SHA-256 con los checksums oficiales. Sin instalación de dependencias del sistema futuro.
- Integración GitHub autenticada como `jcmontufar`. GitHub CLI: autenticación completada y cuenta `jcmontufar` confirmada mediante API. Git HTTPS configurado con el helper oficial de GitHub CLI, sin credenciales en el proyecto.
- Identidad Git: nombre y correo recuperados de configuración global existente y fijados localmente; no se inventaron datos. El correo no se reproduce aquí; constará en la autoría del commit.
- No existían directorios .git en el espacio de trabajo, historial, ramas previas ni cambios versionados. Se inicializó main y se configuró origin; sin descarte de archivos.

## Repositorio remoto y publicación

- Destino: https://github.com/jcmontufar/proyecto-movilidad
- Origin: https://github.com/jcmontufar/proyecto-movilidad.git
- La consulta inicial con integración devolvió 404; se conservó como diagnóstico provisional, sin asumir inexistencia.
- Tras autenticar GitHub CLI, el repositorio ya existía y estaba vacío (`isEmpty=true`), bajo `jcmontufar/proyecto-movilidad`, con visibilidad PRIVATE. No fue necesario crearlo ni cambiar su visibilidad.
- `git fetch origin` y `git ls-remote origin` confirmaron ausencia de referencias e historial remoto previo; no hubo divergencia ni contenido incompatible.
- Publicación inicial ejecutada correctamente: `git push -u origin main`. La rama principal remota quedó en main y el repositorio dejó de estar vacío.
- Commit inicial conservado y publicado: `cd59a434ad1c95d984196f3f69a4f4b774f67e1a`, mensaje `docs: establish specification v1.0-RC3 and repository workflow`.
- Verificación posterior al push: HEAD y origin/main coincidieron en el commit inicial; directorio limpio. API de GitHub confirmó commit, propietario/nombre, PRIVATE y main, y los 20 blobs remotos coincidieron con el árbol local.
- Este informe se actualiza en un commit adicional de cierre de BATCH 00.4.3, sin reescribir el commit inicial. La autorización expresa de continuar publicando main cubre este cierre de la inicialización. El hash final se obtiene mediante `git log -1 --format=%H` y se comunica en el informe final del chat, evitando un hash autorreferente dentro del commit.

## Archivos incorporados y originales conservados

Se conservan los 18 Markdown RC3 en sus rutas originales: README.md, AGENTS.md, 15 documentos de docs/00-analisis/ y docs/decisiones/ADR-001.md. Los 17 documentos distintos de AGENTS.md permanecen byte a byte idénticos al ZIP RC3. AGENTS.md conserva íntegros sus bytes originales y añade exclusivamente la sección PROTOCOLO OPERATIVO GIT Y GITHUB, con sus apartados A–F.

La sección registra inicio, ejecución y cierre de cada BATCH, convenciones de ramas/commits, autorización de commit/push/PR y límites de merge/operaciones sensibles. Aclara la autorización específica de publicación inicial de este BATCH y el alcance histórico de la prohibición anterior, sin borrar instrucciones. No se modificaron las decisiones, módulos, reglas, requerimientos ni criterios de aceptación.

Creados: .gitignore y este informe. README.md se conserva sin modificación como evidencia de la línea base histórica RC3. El estado operativo posterior se registra aquí.

Se conservaron sin alteraciones las carpetas hermanas proyecto-movilidad (candidata original) y proyecto-movilidad-RC2, así como los tres ZIP originales. No se sobreescribió la candidata anterior. La carpeta RC3 es la única raíz Git inicializada.

## Exclusiones y antecedentes

- ZIP RC1/RC2/RC3 y .transfer-tools quedan fuera de la raíz Git; no se incorporan paquetes duplicados, herramientas ni temporales.
- .gitignore excluye variables de entorno privadas, claves, credenciales, configuración local, dependencias y artefactos generados.
- No se localizaron prototipo.pdf ni TRANSFERENCIA-BATCH-00.md al buscar por nombre en el espacio de trabajo y recursivamente en D:/JCMONTUFAR DOCUMENTOS. No se incorporaron ni se crearon sustitutos en docs/fuentes/. No fue posible revisar contenido sensible de antecedentes ausentes. Su mención documental histórica no acredita disponibilidad actual.

## Validaciones ejecutadas

- ZIP RC3: 18 entradas, comprobación CRC sin errores; SHA-256: `dba01096f8b87f729d7133cc8d7467047af0ddc29687323f3ac59e03113bd99a`.
- Comparación byte a byte de los 18 originales contra el ZIP antes de editar; 17 archivos idénticos después y prefijo original íntegro de AGENTS.md.
- Conteos documentales: 93 DEC, 28 MOD, 159 RN, 111 RF individuales, 393 CA y siete POC definidas en filas del catálogo. La mención textual «No se creó POC-08» no es una octava POC.
- Enlaces Markdown relativos de los 18 documentos resolubles.
- Revisión de patrones de tokens GitHub, claves privadas, claves AWS, URL con credenciales y correos en los Markdown de la línea base: sin coincidencias; revisión complementada con inventario de archivos. No garantiza ausencia universal de secretos.
- Revisión de `.gitignore`: se confirmó exclusión efectiva de .env, .env.local, credentials.json, private.key, node_modules, dist y ZIP.
- `git diff --cached --check` detectó CRLF y líneas vacías finales heredadas; se conserva la línea base byte a byte. Se normalizan solo los dos archivos nuevos a LF. La comprobación con `core.whitespace=cr-at-eol,-blank-at-eof` evalúa espacios accidentales sin confundir los finales originales.
- Sin código funcional, dependencias del producto, bases de datos, infraestructura ni POC ejecutadas. No corresponde ejecutar pruebas funcionales en este BATCH documental.

## Incidencias, limitaciones y preparación

El primer código de dispositivo expiró sin guardar sesión CLI. En la continuación se emitió un nuevo código, el usuario completó la autorización y GitHub CLI confirmó `jcmontufar`. La integración carecía de creación de repositorios; CLI permitió inspeccionar y publicar. El remoto ya existía privado y vacío, por lo que no se ejecutó creación ni cambio de visibilidad.

Los 20 archivos staged se revisaron por inventario, integridad y patrones de secretos; la comprobación de espacios ajustada para respetar la línea base terminó sin errores. No se usaron force push, reescritura de historial, merges, releases ni despliegues. El commit inicial y los antecedentes locales se conservaron. La única modificación posterior al commit inicial es este informe de cierre.

Limitación documental conservada: prototipo.pdf y TRANSFERENCIA-BATCH-00.md no estaban disponibles en las ubicaciones inspeccionadas; no se publicaron fuentes no revisadas. Los pendientes de negocio/diseño de RC3 siguen vigentes y no se resuelven con este BATCH.

Dictamen: APTO PARA BATCH 00.5 desde la preparación operativa del repositorio: línea base RC3 preservada, protocolo instalado, publicación privada inicial y sincronización verificadas. Este dictamen no aprueba producción ni implementaciones y no inicia BATCH 00.5, que requiere su mandato específico.

## Manifiesto SHA-256 de originales RC3

Para AGENTS.md el hash corresponde al contenido original conservado como prefijo; los demás corresponden al archivo completo incorporado.

| Ruta original | SHA-256 |
|---|---|
| AGENTS.md | `98eaec46f4575cd8c000847078515a7cb27a4f878f72eec2af61220993e85887` |
| docs/00-analisis/01-VISION.md | `4c47449b910d8ce73495d41e13990a859d17d400b1d1272f3aa1db425295f546` |
| docs/00-analisis/02-ALCANCE.md | `dac68d3b4234fbeee970d599def153f1975b455ea2444a42cb984a6e4360eb1c` |
| docs/00-analisis/03-ACTORES.md | `4a602038d2d6bb44ad7a347028e9fd66fda49964ab73f129aef2b64ac63a2b0f` |
| docs/00-analisis/04-MODELO-NEGOCIO.md | `87ed41f1ac98c694fb7157a49edf0ada5f0b86e678e28515c474dd46f9d24607` |
| docs/00-analisis/05-REGLAS-NEGOCIO.md | `b67ae3e557a7690c0adcb7fb1f91c3dc43ae8c22aa1ae18d7c35ddba74e12610` |
| docs/00-analisis/06-REQUERIMIENTOS-FUNCIONALES.md | `89238ef607d88add39b0a68e240bdd7a213c83585d4f7d62599cfe595f6db533` |
| docs/00-analisis/07-REQUERIMIENTOS-NO-FUNCIONALES.md | `7014f122c32f013aef9f7ac5d90f2342819cfd06e0b1362a506d809398eb95cc` |
| docs/00-analisis/08-FLUJOS-OPERATIVOS.md | `9ac9c0d3d0847abaa6c705b2fafe66fee4cb775c117e6da8276c872de9d3e034` |
| docs/00-analisis/09-STACK-TECNOLOGICO.md | `d7ba7c604f41e7675e680a741be6287b59b120585ed809b363f82c5bbe699740` |
| docs/00-analisis/10-FACTIBILIDAD.md | `7843498605dca34c610e508201dc90dfb84b07462eb1f6b79d0ab1f073dbada4` |
| docs/00-analisis/11-DECISIONES.md | `9e86b6bc448f1a5882b180e95beb3b1c2df8359d7e637748b494b2f3a61770fb` |
| docs/00-analisis/12-RIESGOS.md | `c968d401b5e19e4e6898da8d762599c8e8cb415a1c1568edd2eb37ab0a13f969` |
| docs/00-analisis/13-PLAN-POC.md | `606905aac717c2c0aa7661e0a86142b4b24ab48cef11f5d24bd7a178f3b46945` |
| docs/00-analisis/14-ROADMAP.md | `4c020ae116e1da087093566b121991ac7b5d85635abe4d65f2024accccbb3d85` |
| docs/00-analisis/15-GESTION-CAMBIOS.md | `11cf2bd4d2124c67416ed338570cc97ce8aa6dfe4999cdd6404ddaef762b520c` |
| docs/decisiones/ADR-001.md | `a6c5c6b0c36413ce84da64e2565f75de63e150e8f9342961f5f1251ddb5f5c1d` |
| README.md | `236a515118527bffcf4ee336b4c507beb8ab80293f50b3adc23e8ea55c7f65da` |

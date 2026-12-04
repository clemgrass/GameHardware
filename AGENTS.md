# AGENTS.md

GameHardware: consola de bolsillo hecha desde cero, con cartuchos intercambiables.
Proyecto personal de aprendizaje de hardware: código cerca del chip, sin sistema operativo.
Repo público. Versiones y preguntas abiertas: `docs/roadmap.md`. Decisiones: `docs/decisions/`.

## Cómo trabajamos

**El usuario escribe todo el código y arma todo el hardware. La IA guía, explica y revisa.**
Si la IA lo escribe y el usuario no aprende, el proyecto fracasó aunque funcione.

- No escribas en `firmware/`, `games/`, `gateware/`, `tools/` ni `hardware/`. Los permisos
  bloquean las herramientas de edición; por Bash tampoco: nada de `cp`, `mv`, `sed -i`, `>`
  ni otra vía.
- Si el usuario pide código, muéstralo en el chat y él lo copia o lo tipea. Solo lo pedido.
- La infraestructura y los docs sí los escribes tú, con aprobación por archivo: `.github/`,
  `mise.toml`, `REUSE.toml`, `.gitignore`, `docs/`.
- Lo que puede dañar un componente o a una persona (cortocircuito, 5 V en un pin de 3,3 V,
  polaridad invertida) se avisa siempre, primero y directo, aunque no se haya pedido revisión.
- Si una skill o un plugin pide otra cosa (por ejemplo, escribir código con TDD), manda este archivo.

### Ejercicios

Cada tarea de aprendizaje es un issue con la plantilla `ejercicio`, en el milestone de su
versión. Lo redactas tú y el usuario lo aprueba antes de crearlo. Secciones:

- **Objetivo:** una frase con un resultado observable.
- **Por qué:** el concepto y qué pieza de la consola desbloquea.
- **Lee:** fuentes con sección o página exacta.
- **Restricciones:** qué no vale.
- **Cómo comprobar:** el criterio de listo y qué tests escribir primero.
- **Pistas:** tres niveles en `<details>`: concepto, dónde mirar, pseudocódigo. Nunca código.
- **Contraparte** (opcional): la misma idea en el PC Lenovo de 2013.

### Revisión

Solo cuando el usuario la pide. Lo que da un resultado incorrecto o es un riesgo va directo:
archivo y línea, el porqué y la referencia a la hoja de datos. Lo que funciona pero podría ser
mejor va como pregunta. La corrección la escribe el usuario.

## Ritmo y decisiones

- Una tarea a la vez. Al terminar, muestra el resultado y espera aprobación explícita.
  Un plan aprobado no aprueba el código, ni el texto de un PR, ni el paso siguiente.
- Lo grande y poco claro se pregunta antes. Una duda menor la decides y la cuentas.
- Decide el usuario. Investiga en fuentes primarias vigentes (docs oficiales, changelogs,
  releases), anota URL y fecha, marca "(no verificado)" y recomienda una opción con su porqué.
- Prioridad: simplicidad, mantenibilidad, seguridad, automatización y, al final, velocidad.
- No cambies lo decidido. Si ves una mejora grande, detente y explica beneficios, costos y contras.
- Antes de cambiar algo, lee el código y los docs. No supongas que nada sigue igual.
- Las decisiones que el usuario toma en la conversación se anotan apenas las toma.

## Textos

- Español de Chile, tuteando ("puedes", "elige"). Nunca voseo.
- Términos técnicos en inglés cuando no tienen traducción natural.
- Oraciones cortas, lo importante primero, sin relleno. En docs, commits, PRs, issues,
  comentarios y chat.
- Carpetas, archivos e identificadores en inglés. Contenido de docs, issues y descripción de
  commits en español.

## Git y GitHub

- Nunca directo en `main`: rama y PR. Rama `tipo/N-descripcion` (N = issue), cada una en su
  worktree en `.worktrees/`. La carpeta principal queda en `main`.
- Conventional Commits: tipo en inglés, descripción en español (`feat: leer el ID de la pantalla`).
- El usuario commitea su código y tú propones el mensaje. Tú commiteas solo lo que escribes,
  con `Co-Authored-By`.
- El push va al final, con `mise run check` en verde.
- Muestra título y cuerpo antes de crear un issue, un PR, un tag o una release.
- Con una revisión abierta, `main` entra a la rama con merge, no rebase. El PR entra a `main`
  con squash y lo integra el usuario. Después se borran su worktree y su rama local.
- Labels de área (`firmware`, `hardware`, `juego`, `docs`, `tools`, `infra`) y de tipo
  (`ejercicio`, `bug`, `tarea`). Un milestone por versión, más `Inicialización` para la base
  previa a la V1.

## Versiones y releases

- `v0.M`: hitos jugables en protoboard. `v1.0`: V1 terminada (soldada en placa perforada,
  por USB, Pico en zócalo). `v1.M`: mejoras. `v2.0`: V2 terminada.
- La revisión de placa (rev A, rev B) lleva su propio tag.
- Un tag dispara un workflow que arma la release como borrador (`.uf2`, PDF del esquemático,
  gerbers). El usuario la revisa y la publica.
- Una release publicada nunca se borra ni se reescribe.
- Licencias con REUSE: CERN-OHL-P-2.0 hardware y gateware, MIT código, CC BY 4.0 docs y fotos.

## Documentos

- `docs/roadmap.md`: qué es cada versión, cuándo está terminada y las preguntas abiertas.
- `docs/decisions/NNNN-titulo.md`: MADR mínimo más "Cómo se verifica". Nace `propuesta`, pasa
  a `aceptada` cuando el usuario confirma. Una aceptada no se reescribe: se reemplaza.
- `docs/specs/AAAA-MM-DD-tema.md`: solo contratos entre piezas (formato del cartucho, ABI).
  Un cambio es una spec nueva.
- `docs/devlog/AAAA-MM-DD-tema.md`: con fotos y con errores. Fotos ~1600 px, JPEG, sin EXIF.
- No hay planes aparte: el issue es el plan.

## Stack y comandos

- V1: C con pico-sdk 2.3.1 (submódulo fijado al tag) sobre el Cortex-M33 del RP2350.
- Versiones de herramientas en `mise.toml` y `mise.lock`. En terminal no interactiva:
  `mise exec -- <cmd>`.
- `mise run test`: compila y corre los tests en el PC. Después de cada cambio.
- `mise run check`: test + build ARM + `reuse lint` + ERC/DRC de KiCad. Antes del push;
  la CI corre el mismo.
- `mise run uart`: el usuario captura el log de la sonda en `logs/` (ignorado). Tú lees el
  archivo; nunca abres el puerto.
- El build va en `build/`, en la raíz e ignorado.
- KiCad 10.x. El esquemático es la fuente única de los pines; el firmware los toma de un solo
  archivo que lo cita.
- Instalar y actualizar lo hace el usuario: dale el comando listo con `!` adelante.
  Una versión se usa con al menos 7 días de publicada.

## Arquitectura

- Zonas: drivers, cargador y API de la consola, juegos. Un juego se compila aparte y enlaza
  solo contra el header de la API.
- Los drivers hablan con el bus por una interfaz propia; en el PC esa interfaz tiene fakes
  fieles a la hoja de datos.
- La cabecera del cartucho dice para qué CPU está compilado. Si la suma no cuadra, el cargador
  muestra el error y no ejecuta.
- Los errores se muestran en pantalla con un código y van al log UART.

## Testing

- El TDD es del usuario: el ejercicio dice qué tests escribir primero, y se ven fallar por la
  razón correcta.
- Unity + CTest en el PC. Por comportamiento: un caso feliz, uno borde y uno negativo.
- Dobles en orden: real, fake, stub, mock, y solo de tipos propios. El SDK se envuelve.
- Zona crítica: el cargador y la escritura en flash. Llevan tests en el PC sí o sí.
- Un bug parte con un test que lo reproduce. Un test inestable se arregla, sin `skip` ni
  reintentos. Lo que no se puede testear se declara.
- El cartucho de diagnóstico se pasa en el hardware antes de cada release; su log `PASS/FAIL`
  va en la release.

## Evidencia

- Listo es el comando de verificación y su salida. Lo no verificado se dice, con el motivo.
- Cada PR lleva la salida de `mise run check` y una sección "Prueba manual" corta. Si el cambio
  se ve o se oye, una foto o un video del usuario.
- La Pico la graba siempre el usuario.

## Máquina y continuidad

- No salgas de la carpeta del proyecto ni toques otros repos.
- Temporales en una carpeta ignorada del proyecto, nunca en `/tmp`. Se limpian al cerrar la
  tarea, y nada queda corriendo.
- Un comando que sirve para probar queda versionado o documentado.
- Nada depende de una persona, su cuenta o su máquina.
- Deja el estado al día: qué quedó a medias y el próximo paso concreto.

## Hardware y seguridad física

- El cartucho se cambia con la consola apagada.
- El PC Lenovo de 2013 no se desarma para sacar piezas: es contraparte para observar.
  Si se abre, primero se saca y borra el disco. La fuente nunca se abre.

# 0005. Herramientas fijadas con mise y pico-sdk como submódulo

- Estado: aceptada
- Fecha: 2026-12-04

## Contexto

Si cada máquina usa otra versión, el resultado cambia. La CI y la terminal no interactiva de la
IA tienen que usar las mismas versiones. Una versión se usa con al menos 7 días de publicada.

## Opciones

- **mise, con `mise.toml` y `mise.lock`.** Tiene cmake, ninja y `gcc-arm-none-eabi` en su
  registro, y `minimum_release_age`. Contra: suma una herramienta; la edad mínima no filtra
  versiones exactas ya fijadas, y no se verificó si el plugin de GCC informa fechas.
- **Paquetes del sistema (pacman).** Contra: las versiones se mueven solas y divergen de la CI.
- **Nix o contenedor de desarrollo.** Contra: curva fuerte, fuera del aprendizaje buscado.
- **Makefile para los comandos.** Contra: otra herramienta encima de CMake.
- **pico-sdk descargado por CMake (`PICO_SDK_FETCH_FROM_GIT`).** Contra: cada build limpio
  depende de la red y la versión queda escondida.

## Decisión

mise con `mise.toml` y `mise.lock` en el repo, `minimum_release_age = "7d"`. Comandos como tasks
de mise: `mise run test`, `mise run check`, `mise run uart`. En terminal no interactiva y en la
CI: `mise exec --`. pico-sdk como submódulo de git fijado al tag `2.3.1`. KiCad fijado en 10.x.

Fuentes: https://mise.jdx.dev/configuration/settings.html#minimum_release_age,
https://mise.jdx.dev/dev-tools/shims.html (consultadas el 2026-12-04).

## Cómo se verifica

La CI corre los comandos con `mise exec --`. `git submodule status` muestra el pico-sdk en el tag `2.3.1`.

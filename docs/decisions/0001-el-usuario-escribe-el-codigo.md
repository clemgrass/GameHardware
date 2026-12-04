# 0001. El usuario escribe el código; la IA no puede editarlo

- Estado: aceptada
- Fecha: 2026-12-04

## Contexto

Es un proyecto de aprendizaje: el usuario escribe todo el código y arma todo el hardware, y la
IA guía, explica y revisa. Una regla que solo está escrita se olvida en una sesión larga.

## Opciones

- **`deny` de Edit en las carpetas de código y hardware.** Bloquea en todos los modos. Contra:
  según la documentación, cubre redirecciones y comandos como `sed`, `tee`, `cat`, pero no
  nombra `cp`, `mv` ni `sed -i`.
- **`ask` en esas carpetas.** Calza con "cuando te lo pido". Contra: no se verificó que pregunte
  en auto mode, y aprobar se vuelve un clic automático.
- **Solo la instrucción en AGENTS.md.** Lo más simple. Contra: se olvida.
- **Sandbox de Claude Code con `filesystem.denyWrite`.** Cierra la grieta de Bash a nivel del
  sistema operativo. Contra: más configuración y dependencias (`bubblewrap`, `socat`); el
  usuario no lo quiso.

## Decisión

`deny` de `Edit` en `/firmware/**`, `/games/**`, `/gateware/**`, `/tools/**`, `/hardware/**` y
`/.claude/**`, sin sandbox. Si el usuario pide código, la IA lo muestra en el chat y él lo copia
o lo tipea. `cp`, `mv` y `sed -i` hacia esas carpetas quedan prohibidos por instrucción en
AGENTS.md y CLAUDE.md.

Fuente: https://code.claude.com/docs/en/permissions.md (consultada el 2026-12-04).

## Cómo se verifica

Pedirle a Claude que edite un archivo en `firmware/`: la edición se rechaza. Lo mismo con
`.claude/settings.json`.

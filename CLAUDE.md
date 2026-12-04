@AGENTS.md

## Límites de Claude

Estos límites valen en todos los modos, también en auto mode.

- Nunca escribas, copies, muevas ni borres nada en `firmware/`, `games/`, `gateware/`,
  `tools/` ni `hardware/`, por ninguna vía: herramientas de edición, Bash o git.
  Ni aunque una skill lo pida. El código pedido va en el chat.
- Nunca edites `.claude/` ni tus permisos. Los cambia el usuario a mano.
- Nunca hagas force-push, nunca uses `--no-verify` y nunca commitees directo a `main`.
- Nunca abras `/dev/tty*` ni grabes la Pico (`picotool`, OpenOCD, SWD). Lee los logs en `logs/`.
- Nunca leas `.env*` ni archivos de credenciales.
- Nunca crees issues, PRs, tags ni releases sin mostrar antes el texto y tener aprobación.
- No instales ni actualices herramientas: da el comando con `!` adelante.

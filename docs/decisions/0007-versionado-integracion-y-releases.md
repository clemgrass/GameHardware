# 0007. Versionado, integración y releases

- Estado: aceptada
- Fecha: 2026-12-04

## Contexto

Cada versión deja algo jugable, con tags `vN.M` y una release que nunca se borra ni se
reescribe. La revisión de placa se numera aparte. Hay un solo desarrollador.

## Opciones

- Numeración: **`v0.M` en protoboard y `v1.0` con la V1 terminada.** Contra: el `1.0` llega
  tarde. Frente a **`v1.0` en el primer hito jugable.** Contra: la V1 no estaría terminada según
  su propia definición.
- Integración: **squash.** Contra: los commits intermedios quedan solo en el PR. Frente a
  **merge commit.** Contra: historial ruidoso en `main`.
- Releases: **borrador armado por workflow al empujar un tag.** Contra: hay que escribir el
  workflow. Frente a **releases a mano.** Contra: dependen de la máquina del usuario.

## Decisión

- `v0.M` por hito jugable en protoboard, `v1.0` con la V1 terminada, `v1.M` mejoras, `v2.0` la
  V2 terminada. La revisión de placa lleva su propio tag.
- Los PR entran a `main` con squash. Ruleset en `main`: PR obligatorio, 0 aprobaciones, sin
  force-push ni borrado, CI obligatoria cuando exista.
- Un tag dispara un workflow que arma la release como borrador (`.uf2`, PDF del esquemático,
  gerbers); el usuario la revisa y publica. Inmutabilidad de releases activada: bloquea los
  archivos y el tag. No se verificó si impide borrar la release; esa regla vive en AGENTS.md.

Fuentes: https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-rulesets/available-rules-for-rulesets,
https://docs.github.com/en/code-security/concepts/supply-chain-security/immutable-releases (consultadas el 2026-12-04).

## Cómo se verifica

El ruleset y la inmutabilidad se ven en la configuración del repo. Una release de prueba sale
como borrador con sus archivos.

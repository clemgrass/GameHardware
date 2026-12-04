# 0010. Hardware en KiCad, también la placa perforada

- Estado: aceptada
- Fecha: 2026-12-04

## Contexto

La V1 se suelda en placa perforada. Hay una idea futura de PCB propio. Los pines tienen que
coincidir entre el hardware y el firmware.

## Opciones

- **Esquemático y layout en KiCad, el layout sobre una grilla de 2,54 mm que imita la placa
  perforada.** Practica el flujo de PCB, se versiona y `kicad-cli` exporta para la release.
  Contra: uso no oficial de KiCad y más trabajo.
- **Esquemático en KiCad y layout en papel cuadriculado.** Contra: no se versiona bien y no
  practica PCB.
- **Solo el esquemático.** Contra: sin plan de placa, cables cruzados.

## Decisión

Esquemático y layout en KiCad 10.x, el layout sobre una grilla de 2,54 mm. El esquemático es la
fuente única de los pines; el firmware los toma de un solo archivo que lo cita. En git se ignoran
`*.kicad_prl`, `fp-info-cache`, `.history/` y `*-backups/`.

## Cómo se verifica

ERC y DRC con `kicad-cli` en `mise run check`. En la revisión, el archivo de pines del firmware
coincide con el esquemático.

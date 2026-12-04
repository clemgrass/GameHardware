# 0003. El cartucho trae el juego completo y la consola es un cargador

- Estado: aceptada
- Fecha: 2026-12-04

## Contexto

Los cartuchos son flash SPI W25Q128 que comparten el bus con la pantalla. El RP2350 tiene
520 KB de SRAM; dos framebuffers de 320×240 a 16 bits ocupan unos 300 KB.

## Opciones

- **El cartucho trae el juego completo, código incluido.** El cargador lee la cabecera, verifica
  la suma, copia a SRAM y ejecuta. Contra: el juego tiene que caber en la SRAM libre (unos 210 KB
  con dos framebuffers).
- **Ejecutar desde la flash del cartucho por XIP** (no discutida). Contra: la Pico 2 no saca los
  pines QSPI al exterior.
- **El cartucho trae solo datos y el código vive en la consola** (no discutida). Contra: no
  permite cambiar de juego cambiando el cartucho.

## Decisión

El cartucho trae el juego completo. La cabecera indica para qué CPU está compilado (Cortex-M33,
Hazard3 o el CPU propio). Si la suma no cuadra, el cargador muestra el error y no ejecuta. Los
cartuchos se graban desde la consola en modo grabación por USB; el diagnóstico escribe solo en
un sector reservado. El formato exacto va en una spec en `docs/specs/`.

## Cómo se verifica

Tests en el PC de la lectura de la cabecera y de la suma. El cartucho de diagnóstico se carga
desde un cartucho real.

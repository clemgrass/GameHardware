# 0002. C con pico-sdk para la V1

- Estado: aceptada
- Fecha: 2026-12-04

## Contexto

La V1 corre en el RP2350 de la Pico 2. El objetivo es aprender código cerca del chip, sin
sistema operativo. En la V2 viene un CPU propio, quizás con instrucciones inventadas.

## Opciones

- **C con pico-sdk 2.3.1.** SDK oficial; los ejemplos de la hoja de datos del RP2350 están en C;
  se ve cada registro. Un compilador de C chico se adapta a una ISA propia. Contra: los errores
  de memoria los atrapa el usuario, no el compilador.
- **Rust con `rp235x-hal` 0.4.0 o `embassy-rp` 0.10.0.** El compilador atrapa errores de memoria;
  `probe-rs` soporta el RP2350. Contra: el HAL y el async esconden el chip; una ISA propia exige
  un backend de LLVM.

## Decisión

C con pico-sdk 2.3.1 (publicado el 2026-09-04) sobre el Cortex-M33.

Fuentes: https://github.com/raspberrypi/pico-sdk/releases/tag/2.3.1,
https://crates.io/crates/rp235x-hal, https://crates.io/crates/embassy-rp (consultadas el 2026-12-04).

## Cómo se verifica

La CI compila el firmware con CMake y el pico-sdk.

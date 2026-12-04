# 0006. Tests con Unity y fakes de bus

- Estado: aceptada
- Fecha: 2026-12-04

## Contexto

El usuario escribe el código con TDD. Un error en el cargador o en la escritura de flash borra
cartuchos o ejecuta basura, y descubrirlo ya soldado es caro.

## Opciones

- **Unity + CTest.** Framework clásico de C embebido, un `.c` y su header; marca los tests
  ignorados. CTest viene con CMake. Contra: una dependencia más.
- **CTest con asserts propios.** Contra: termina reinventando Unity a medias.
- **CppUTest** (no discutida). Contra: los tests se escriben en C++.
- Para los drivers: **interfaz de bus propia con fakes en el PC.** Contra: más diseño al
  principio. Frente a **probar los drivers solo en el hardware.** Contra: los errores aparecen
  soldados.

## Decisión

Unity + CTest en el PC (último tag v2.7.0, del 2026-07-16; la página de releases todavía marca
v2.6.1: no verificado del todo). Los drivers hablan con el bus por una interfaz propia; en el PC
esa interfaz tiene fakes fieles a la hoja de datos (por ejemplo, una W25Q128 en RAM que borra de
a 4 KB, escribe de a 256 bytes y solo pasa bits de 1 a 0). Zona crítica: cargador y escritura en
flash. El cartucho de diagnóstico es el test sobre el hardware e imprime `PASS/FAIL` por UART.

Fuente: https://github.com/ThrowTheSwitch/Unity/tags (consultada el 2026-12-04).

## Cómo se verifica

`mise run test` corre en la CI. El cargador y el driver de flash tienen tests en el PC.

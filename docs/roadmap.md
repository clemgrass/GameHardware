# Roadmap

Nombre: **GameHardware**. Revisado el 2026-12-04: sin marca exacta en EE.UU. ni repos
relevantes en GitHub; WIPO e INAPI no verificados.

Cada versión deja algo jugable. Cada CPU tiene su cartucho de diagnóstico, y cada versión nueva lo pasa.

## Inicialización

Herramientas, soldadura y primeros periféricos (milestone `Inicialización`). Terminada cuando
sus issues están cerrados. Al cerrarla se planifican los ejercicios, issues y hitos `v0.M` de la V1.

Pendiente de planificar para la V1: pantalla (dibujo), botones, sonido I2S, flash del cartucho,
EEPROM, specs del cartucho y la ABI, cargador, modo grabación USB, cartucho de diagnóstico,
el juego y el armado final.

## V1: consola clásica con cartuchos (Raspberry Pi Pico 2)

Un cargador en la Pico 2 lee el cartucho (flash SPI), verifica su suma, copia el juego a SRAM
y lo ejecuta. Los cartuchos se graban desde la misma consola, en modo grabación por USB.

**Terminada (`v1.0`) cuando:**

- todo está soldado en placa perforada, alimentado por USB, con la Pico 2 en tiras de pines hembra;
- el cartucho de diagnóstico pasa completo: pantalla (colores, bordes, su ID leído por SPI),
  cada botón, barrido de sonido, lectura y escritura del cartucho con suma (solo en el sector
  reservado), EEPROM y tiempo por cuadro;
- un cartucho se graba en modo grabación por USB (propuesto);
- un juego corre desde su cartucho (propuesto).

La protoboard es el paso intermedio. Sus hitos jugables son `v0.M`; se definen al crear los
ejercicios.

**Primer hito: MVP** (decidido el 2026-12-10). El juego corre en protoboard con lo mínimo:
Pico 2 W con headers soldados (MCI, $11.990), pantalla ILI9341 y los botones, la protoboard y los
cables del starter kit de Arduino. Sin audio, cartucho, EEPROM, sonda ni soldadura: el juego vive
en la flash de la Pico y se graba arrastrando el `.uf2` en modo BOOTSEL. Con la W, pico-sdk compila
con `PICO_BOARD=pico2_w` y el LED de la placa va por el chip inalámbrico. El resto del hardware se
compra cuando toque.

**Hardware (~$50.654 CLP, cómodo cerca de $50.000):**

- Kit Pico 2 (MCI): placa, cable y pines.
- Kit Inicial Raspberry Pi Pico (Afel): su Pico 1 queda como sonda `debugprobe`; trae protoboard,
  cables, LCD 1602 I2C, WS2812, buzzer y otros.
- Cautín de 60 W y estaño.
- Desde AliExpress: pantalla ILI9341 2,8" SPI con pin SDO, 25 pulsadores de 12 mm, MAX98357A
  (I2S) y dos parlantes de 28 mm, 3 flash SPI W25Q128 (los cartuchos), EEPROM AT24C256, placas
  perforadas y tiras de pines.

Precios del 2026-12-04. No se verificó si los de AliExpress incluyen el 19 % de IVA.

## V2: CPU propio en FPGA

Mi CPU en una FPGA, con el juego de la V1 reescrito para él. Puede ser otro aparato o usar el
mismo cuerpo.

**Terminada (`v2.0`) cuando** (propuesto): el juego reescrito corre en el CPU propio y su
cartucho de diagnóstico pasa.

## V3: capa común de juegos

Una capa común para que un juego corra en los dos procesadores.

**Terminada cuando** (propuesto): el mismo juego, desde la misma fuente, corre en la Pico 2 y
en el CPU propio.

## V4: emulador del CPU propio

**Terminada cuando** (propuesto): el juego de la V2 corre en el emulador.

## Ideas futuras (sin número)

- Pantalla transflectiva con detección al iniciar.
- Partidas guardadas en el cartucho.
- Dos consolas enlazadas.
- Carcasa con batería.
- Grabador de cartuchos por USB.
- Herramientas para que otros hagan juegos.
- Video o sonido propio en la FPGA.
- Un PCB propio con conectores de borde.

## Preguntas abiertas

- **Qué juego** se hace en la V1 y se reescribe en la V2.
- **ABI juego–consola:** tabla de funciones o llamadas al sistema (`svc`/`ecall`). Depende de lo
  que se arme y se quiera aprender; se decide al escribir la spec de la ABI.
- **FPGA, lenguaje de hardware e instrucciones del CPU** (RISC-V o propias). Se investiga al
  terminar la V1.
- **V2: ¿otro aparato o el mismo cuerpo?**
- **Forma física del cartucho:** cómo se conecta la W25Q128 a la consola (no discutida; surgió
  al planificar).

# Sensor de movimiento Elite-i v1. Manual de instalación

Texto en español del manual de Gaviota (GAVIOTA, 07-18), sacado de `raw/gvt/motores_y_automatismos/elite/manuales/Manual Sensor Movimiento Elite-i - ES_GB_FR_IT_DE.PDF`. Entre paréntesis, la página del PDF. Modelo: `sensor_movimiento_elite_i_v1`.

## Advertencias de seguridad (p. 3)

Leer las instrucciones antes de usar el producto y conservarlas. No respetar las instrucciones de montaje, uso y especificaciones, o exceder los rangos de uso, excluye el producto de la política de garantía y del servicio posventa de Gaviota Simbac.

## 01 Descripción del producto (p. 4)

El sensor se instala en la barra de carga, en su interior (usuario, 2026-12-14), capta la vibración que produce el viento y, cuando supera la intensidad fijada, manda al motor la orden de recogida.

**Atención (dibujos de la p. 4):**

- no exponerlo a la lluvia;
- no mojarlo con agua del grifo;
- no golpearlo;
- no taladrarlo.

## 02 Características técnicas (p. 5)

| | |
| --- | --- |
| Alimentación | 2 pilas AAA |
| Frecuencia | 433,90 MHz |
| Dimensiones | 150 × 40 × 25 mm |

## 03 Emisores compatibles (p. 6)

Emisor 1 canal Elite-i, emisor 15 canales Elite-i, emisor pared 1 canal Elite-i y emisor pared 15 canales Elite-i.

## 04 Funcionamiento (p. 7)

Tiene un potenciómetro de 1 a 9 posiciones. Cuando se supera la intensidad fijada, manda la orden de recogida. Cada posición más necesita más movimiento para actuar: la 1 es la más sensible y la 9, la que menos. La posición no cambia el tiempo que tarda en mandar la orden (usuario, 2026-12-16).

**Atención:** la posición 0 está reservada para la programación y no manda recoger. La carcasa tiene que estar montada sobre el soporte para que el sensor detecte el movimiento.

## Procedimientos

Cómo responde el equipo: un **movimiento** es un pequeño giro de subida y bajada del motor; un **pitido** es la señal sonora. «P2» es el botón de la parte trasera del emisor.

### 05 Programar el sensor en el motor (p. 8)

Para: que el sensor de movimiento recoja el toldo cuando el viento lo mueve. Hace falta un mando ya programado en el motor.
Condición previa: Potenciómetro en 0; motor con un emisor programado.

1. (sensor) Poner el potenciómetro en 0.
2. (emisor programado) «P2» 1 s: **1 movimiento y 1 pitido**.
3. (emisor programado) «P2» 1 s: **1 movimiento y 1 pitido**.
4. (sensor) «S1» 1 s: **2 movimientos y 3 pitidos**.

Es la global elite_copiar_emisor con el botón «S1» del sensor y el potenciómetro en 0.

### 06 Eliminar el sensor (p. 9)

Para: que el sensor de movimiento deje de mandar sobre el motor, para quitarlo.
Condición previa: Potenciómetro en 0; sensor programado.

1. (sensor) Poner el potenciómetro en 0.
2. (emisor programado) «P2» 1 s: **1 movimiento y 1 pitido**.
3. (emisor programado) «P2» 1 s: **1 movimiento y 1 pitido**.
4. (sensor) «S1» 1 s: **2 movimientos y 3 pitidos**.

Es la global elite_eliminar_emisor con el botón «S1» del sensor y el potenciómetro en 0.

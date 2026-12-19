# Sensor de movimiento Elite-i v2. Manual de instalación

Texto en español del manual de Gaviota (GAVIOTA, 07-18), sacado de `raw/gvt/motores_y_automatismos/elite/manuales/Manual Sensor Movimiento Elite-i V2 - ES_GB_FR_IT_DE.pdf`. Entre paréntesis, la página del PDF. Modelo: `sensor_movimiento_elite_i_v2`.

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
| Frecuencia | 433,95 MHz |
| Dimensiones | 150 × 40 × 25 mm |

## 03 Emisores compatibles (p. 6)

Emisor 1 canal Elite-i, emisor 15 canales Elite-i, emisor pared 1 canal Elite-i y emisor pared 15 canales Elite-i.

## 04 Funcionamiento (p. 7)

Tiene 7 niveles de sensibilidad, del 0 al 6, y en el 0 el sensor no actúa (usuario, 2026-12-14; el manual dice «6 niveles» en la p. 7 y «0-6» en la p. 9). Cuando se supera la intensidad fijada, manda la orden de recogida. Cada nivel más necesita más movimiento para actuar: el 1 es el más sensible y el 6, el que menos. El nivel no cambia el tiempo que tarda en mandar la orden (usuario, 2026-12-16).

**Atención:** la carcasa tiene que estar montada sobre el soporte para que el sensor detecte el movimiento.

## Procedimientos

Cómo responde el equipo: un **movimiento** es un pequeño giro de subida y bajada del motor; un **pitido** es la señal sonora. «P2» es el botón de la parte trasera del emisor y, en el sensor, el de su placa (con la carcasa abierta).

### 05 Programar el sensor en el motor (p. 8)

Para: que el sensor de movimiento recoja el toldo cuando el viento lo mueve. Hace falta un mando ya programado en el motor.
Condición previa: Motor con un emisor programado.

1. (emisor programado) «P2» 1 s: **1 movimiento y 1 pitido**.
2. (emisor programado) «P2» 1 s: **1 movimiento y 1 pitido**.
3. (sensor) «P2» 1 s: **2 movimientos y 3 pitidos**.

### 05.1 Regular el nivel de vibración (p. 9)

Para: cambiar con cuánto movimiento recoge el sensor el toldo. Si lo recoge con muy poco aire, subir el nivel: el 1 es el más sensible y el 6, el que menos; en el 0 no actúa.
Condición previa: Menos de 10 s entre pasos; si no, sale solo.

1. (sensor) Mantener «P2» 5 s: **2 pitidos**.
2. (sensor) Soltar «P2»: **Los leds muestran el nivel actual (por ejemplo, nivel 1)**.
3. (sensor) Pulsar «Subida» (UP) hasta el nivel deseado (0-6).
4. (sensor) Soltar «Subida»: **Los leds muestran el nivel elegido (por ejemplo, nivel 3)**.
5. (sensor) Mantener «P2» 5 s para guardar: **3 pitidos**.
6. (sensor) Soltar «P2»: **Nivel de vibración guardado**.

Hay 6 leds, numerados del 1 al 6, y se encienden tantos como el nivel: en el nivel 1, el 1; en el nivel 3, el 1, el 2 y el 3 (dibujos de la p. 9). Los niveles son 7, del 0 al 6, y en el 0 el sensor no actúa (usuario, 2026-12-14).

### 06 Eliminar el sensor (p. 10)

Para: que el sensor de movimiento deje de mandar sobre el motor, para quitarlo.
1. (emisor que se mantiene) «P2» 1 s: **1 movimiento y 1 pitido**.
2. (emisor que se mantiene) «P2» 1 s: **1 movimiento y 1 pitido**.
3. (sensor) «P2» 1 s: **2 movimientos y 3 pitidos**.

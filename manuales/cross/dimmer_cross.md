# Dimmer Cross (Teleco STICK433DT): manual de instalación

Manual del fabricante **Teleco Automation S.R.L.** (Colle Umberto, Italia), documento «I128.01_A», fecha 05/02/18. Sacado de `raw/gvt/motores_y_automatismos/cross/manuales/Manual dimmer cross.pdf` (8 páginas). **El manual no está en español**: está en italiano, inglés, francés y alemán, y casi todo son pictogramas. Este texto es una traducción al español hecha desde el inglés, contrastada con los pictogramas; las páginas con pictogramas están renderizadas en `raw/gvt/motores_y_automatismos/cross/extraidos/manual_dimmer_cross/paginas/`. Entre paréntesis, la página del PDF.

Modelo: **ninguno**. No hay ningún dimmer Cross en los libros master (duda abierta en `documentos.xlsx`, id provisional `dimmer_cross`). Por el nombre del archivo, se trata como el dimmer que se usa con los emisores Cross.

## 1. Qué es (p. 1)

Receptor radio de 230 V para controlar LED de un color con ánodo común, con transformador integrado:

| Código Teleco | Frecuencia | Transformador | Potencia |
| --- | --- | --- | --- |
| STICK433DT01 | 433 MHz | AL-24-60WNT | 60 W |
| STICK433DT02 | 433 MHz | AL-24-100WNT | 100 W |

Formato alargado («stick»): 360 × 30 × 20 mm (dibujo de la p. 1). Cable de alimentación H03VVH2-F 2 × 0,75 mm². Tiene tapa, entrada de alimentación de 230 V y salida para los LED.

## 2. Conexiones (p. 2, `paginas/p02.png`)

- Quitar la tapa (4 tornillos). Bien montado, el producto tiene protección IP44.
- Dentro hay un botón de programación **P1**, la alimentación de 24 V DC (bornes 7 «−» y 8 «+», del transformador) y una regleta:
  - bornes 6 (+) y 5 (−): salida LED;
  - bornes 3 (−) y 2 (+): entrada 1-10 V o pulsador ON/OFF/DIM.
- **Atención:** no invertir la polaridad de los LED.
- La entrada 1-10 V tiene prioridad: si está activa, se desactivan las órdenes por radio. Si la entrada está en modo 1-10 V, para pasar a ON/OFF/DIM hay que unir los bornes 2 y 3 y seguir el apartado 1.0.

## 3. Mandos inalámbricos (p. 2)

Emisor de 3 canales:

| Botón | Canal | Qué hace |
| --- | --- | --- |
| Arriba (▲) | CH1 | Enciende (ON) |
| Centro | CH2 | Niveles de intensidad: 15 % - 30 % - 50 % - 75 % |
| Abajo (▼) | CH3 | Apaga (OFF) |

El dibujo es el de un emisor de 3 botones (subida, stop, bajada), como los Cross.

## 4. Programación desde el emisor

El botón P2 está en el interior del emisor. Para programar hace falta tener la carga (los LED) conectada. En los pictogramas, «carga = ON» quiere decir que los LED se encienden, y «la carga parpadea», que parpadean.

### 1.0 Elegir la entrada 1-10 V u ON/OFF/DIM (p. 3)

1. Dar corriente. Antes de 10 segundos:
2. Pulsar 5 veces el botón P2 de un emisor memorizado.
3. Pulsar el botón del emisor correspondiente a un código memorizado.
4. La carga parpadea 2 veces: entrada ON/OFF/DIM. Parpadea 3 veces: entrada 1-10 V.

### 1.1 Memorizar el primer código radio a distancia (p. 4)

Solo con la memoria vacía. Si hay varios receptores, alimentar solo uno cada vez.

1. Dar corriente. Antes de 10 segundos:
2. Pulsar 1 vez el botón P2 del emisor nuevo. La carga se enciende.
3. Pulsar el botón del emisor que se quiere memorizar tantas veces como pida el tipo de memorización (3 canales: 1 vez) y esperar. La carga se apaga con cada pulsación.
4. Esperar hasta que la carga parpadee: código memorizado.

### 1.2 Memorizar más códigos radio a distancia (p. 5)

1. Pulsar 1 vez el botón P2 de un emisor memorizado. La carga se enciende.
2. Pulsar un botón memorizado de ese emisor tantas veces como pida el tipo de memorización del código nuevo (3 canales: 1 vez).
3. Pulsar el botón del emisor nuevo. La carga parpadea: código memorizado.

### 2.1 Borrar un código radio a distancia (p. 6)

1. Pulsar 3 veces el botón P2 de un emisor memorizado (en menos de 5 s).
2. Pulsar el botón del código que se quiere borrar. La carga parpadea y se apaga: código borrado.

### 2.2 Borrar todos los códigos radio a distancia (p. 6)

1. Dar corriente. Antes de 10 segundos:
2. Pulsar 10 veces el botón P2 de un emisor y mantenerlo pulsado 1 s la última vez.
3. La carga parpadea y se queda encendida: memoria borrada.

## 5. Funciones con el botón P1 del receptor (p. 7, `paginas/p07.png`)

Con la tapa quitada. Hace falta tener la carga conectada.

- **Memorizar un código (3 canales):** mantener pulsado P1 y pulsar el botón del emisor que se quiere memorizar. El LED parpadea.
- **Borrar un código:** pulsar P1 4 veces y mantenerlo pulsado la quinta; pulsar el botón del emisor que se quiere borrar. El LED se queda encendido con sonido continuo.
- **Borrar todos los códigos:** pulsar P1 5 veces y mantenerlo pulsado la sexta durante 10 s. El LED parpadea y después se queda encendido con sonido continuo.

(El número de pulsaciones sale de los pictogramas: «×5» y «×6» con la última mantenida.)

## 6. Advertencias (p. 3)

- Lo instala, pone en marcha y revisa solo personal técnico cualificado, según la normativa eléctrica.
- Conexiones para alimentación monofásica de 230 V. Para desconectarlo de la red, interruptor omnipolar con apertura de contactos de al menos 3,5 mm.
- Sección de los cables adecuada a la carga.
- Conectar bien los LED al receptor antes de conectar la alimentación a la red: invertir la polaridad puede dañarlos.
- Al volver la corriente, el receptor recupera el estado que tenía antes del corte.
- No meterlo ni apoyarlo en materiales aislantes (lana de vidrio, poliestireno…). Dejar la caja bien ventilada.
- Al final de su vida útil, no tirarlo con la basura doméstica: llevarlo a un punto de recogida de aparatos eléctricos y electrónicos.

## 7. Características técnicas (p. 8)

| | |
| --- | --- |
| Alimentación | 200-240 V AC ±10 % |
| Salidas | 1 (24 V DC ±5 %) |
| Potencia máxima de salida | 55 W (STICK433DT01), 95 W (STICK433DT02) |
| Transformador integrado AL-24-xWNT | 60 W (AL-24-60WNT), 100 W (AL-24-100WNT) |
| Protección del transformador | Cortocircuito, sobretensión y sobretemperatura |
| Temperatura de funcionamiento | de −20 °C a +45 °C |
| Frecuencia de recepción | 433 MHz |
| Memoria radio | 62 emisores |
| Grado de protección | IP44 |

- Los cables deben tener una sección adecuada a la carga máxima. El cable de salida a los LED no debe pasar de 2 m (norma EMC).
- Solo para cargas LED.
- Hay un dibujo con la posición de montaje en instalaciones de interior (`imagenes/p08_img1.png`).

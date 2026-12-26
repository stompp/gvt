# Motor Elite-i Screen. Manual de instalación

Texto en español del manual de Gaviota (REF. 4004-0664, 06-20), sacado de `raw/gvt/motores_y_automatismos/elite/manuales/Manual Motor Elite-i Screen - ES_GB_FR_IT_DE.pdf`. Entre paréntesis, la página del PDF. Modelo: `elite_i_screen`.

## Advertencias de seguridad (p. 2)

Leer las instrucciones antes de usar el producto y conservarlas. No respetar las instrucciones de montaje, uso y especificaciones, o exceder los rangos de uso (pesos, etc.), excluye el producto de la política de garantía y del servicio posventa de Gaviota Simbac.

## 01 Descripción del producto (p. 4)

Los motores de la línea Elite-i Screen están diseñados para sistemas verticales, como screens y cortavientos. Llevan una electrónica capaz de detectar cualquier obstáculo en su recorrido. Se controlan con emisores, sensores Elite-i de Gaviota y la app Gaviota. Los puntos de parada y el sentido de giro se programan con el emisor.

## Emisores compatibles (p. 5)

Emisor 1 canal Elite-i, emisor 15 canales Elite-i, emisor pared 1 canal Elite-i, emisor pared 15 canales Elite-i, sensor de movimiento Elite-i, módulo CONNECT, central sol viento Elite-i y central sol viento Elite-i inalámbrica.

## Conexiones (p. 6)

Los cables del motor: el amarillo-verde es la tierra, el azul es el neutro y el marrón es la fase.

| Hilo | Color |
| --- | --- |
| 1 | Amarillo (amarillo-verde): tierra |
| 2 | Azul: neutro |
| 3 | Marrón: fase |

## Indicaciones previas a la programación (p. 7)

- Si entre los pasos de la asignación de emisor pasan más de 10 segundos, hay que quitar la alimentación y empezar de nuevo.
- Con varios motores, se programan alimentándolos de uno en uno.
- En los emisores de 15 canales el canal 0 es solo funcional: se deja libre de programaciones.
- En todos los emisores el botón «P2» está en la parte trasera.
- Durante la programación de los finales de carrera el motor funciona a pulsaciones: hay que mantener 2 segundos el botón del sentido en el que se quiere mover. Si funciona de forma continua, los finales ya están programados.

## 06 Finales de carrera: tres formas de programarlos (pp. 11-15)

| Forma | Apartado | Con cerrojillo | Sin cerrojillo |
| --- | --- | --- | --- |
| Manual | 06.1 | Sí | Sí |
| Automática | 06.2 | No | Sí |
| Semiautomática | 06.3 | No | Sí |

## 12 Borrado completo del motor (p. 28)

Hay que hacer los dos puntos: borrar los finales de carrera (06.5) y eliminar todos los emisores (10.3). Si no se hace uno de ellos, se conserva su programación.

Las páginas 29 a 31 están en blanco.

## Procedimientos

Cómo responde el equipo: un **movimiento** es un pequeño giro de subida y bajada del motor; un **pitido** es la señal sonora. «P2» es el botón de la parte trasera del emisor.

### 04 Asignar el primer emisor al motor (pp. 8-9)

Para: dar de alta el primer mando en un motor nuevo o borrado, para poder manejarlo.
Condición previa: Motor recién alimentado; menos de 10 s entre pasos; con varios motores, alimentar uno cada vez.

1. (motor) Dar corriente: **Sin emisores: 1 movimiento y 1 pitido; con un emisor programado: 1 movimiento**.
2. (emisor nuevo) «P2» 1 s: **1 movimiento y 1 pitido**.
3. (emisor nuevo) «P2» 1 s: **1 movimiento y 1 pitido**.
4. (emisor nuevo) «Subida»: **2 movimientos y 3 pitidos**.

Si el motor ya tenía emisor (respuesta B), el reconocimiento conserva su estado: sentido de giro, emisores y finales de carrera. En los emisores de 15 canales el canal 0 es solo funcional: no se programa.

### 05 Invertir el sentido de giro (p. 10)

Para: que el estor baje al pulsar «Bajada» y suba al pulsar «Subida», si ha quedado al revés (le doy a bajar y sube).
Condición previa: Sin finales de carrera programados.

1. (emisor programado) «Subida» y «Bajada» a la vez 2 s: **1 movimiento**.

### 06.1.1 Programación manual del final de bajada (p. 12)

Para: fijar hasta dónde baja el estor: el punto en que se para al bajar.
Condición previa: Finales sin programar.

1. (motor) Llevar a la posición de bajada (a pulsaciones: mantener 2 s el botón).
2. (emisor programado) «Stop» y «Bajada» a la vez 2 s: **2 movimientos y 3 pitidos**.

Compatible con cerrojillo y sin cerrojillo (07).

### 06.1.2 Programación manual del final de subida (p. 13)

Para: fijar hasta dónde sube el estor: el punto en que se para al subir.
Condición previa: Finales sin programar.

1. (motor) Llevar a la posición de subida.
2. (emisor programado) «Stop» y «Subida» a la vez 2 s: **2 movimientos y 3 pitidos**.

Compatible con cerrojillo y sin cerrojillo (07).

### 06.2 Programación automática de los finales (p. 14)

Para: que el motor encuentre solo dónde pararse arriba y abajo, sin ajustarlo a mano (sin cerrojillo).
Condición previa: Finales sin programar; sin cerrojillo.

1. (emisor programado) Mantener pulsado «Subida»: **El motor sube hasta su punto máximo y después baja, reconociendo solo los puntos de parada**.
2. (motor) Esperar: **2 movimientos y 3 pitidos**.

Incompatible con cerrojillo (07).

### 06.3 Programación semiautomática de los finales (p. 15)

Para: que el motor encuentre solo dónde pararse arriba y ajustar a mano dónde se para abajo (sin cerrojillo).
Condición previa: Finales sin programar; sin cerrojillo.

1. (emisor programado) Mantener pulsado «Subida»: **El motor sube hasta su punto máximo y después baja**.
2. (emisor programado) Detener y ajustar el final de bajada; «Stop» y «Bajada» a la vez: **2 movimientos y 3 pitidos**.

Incompatible con cerrojillo (07).

### 06.4.1 Modificar el final de carrera de bajada (p. 17)

Para: cambiar hasta dónde baja el estor cuando ya estaba programado y no se para donde debe.
Condición previa: Finales programados.

1. (emisor programado) En cualquier punto, «Stop» y «Bajada» a la vez 5 s: **1 movimiento y 1 pitido**.
2. (emisor programado) Programar de nuevo el final de bajada (06.1.1): **2 movimientos y 3 pitidos**.

No se pueden modificar los dos a la vez; se puede modificar solo uno.

### 06.4.2 Modificar el final de carrera de subida (p. 17)

Para: cambiar hasta dónde sube el estor cuando ya estaba programado y no se para donde debe.
Condición previa: Finales programados.

1. (emisor programado) En cualquier punto, «Stop» y «Subida» a la vez 5 s: **1 movimiento y 1 pitido**.
2. (emisor programado) Programar de nuevo el final de subida (06.1.2): **2 movimientos y 3 pitidos**.

### 06.5 Borrar los finales de carrera (p. 18)

Para: borrar dónde se para el estor arriba y abajo, para volver a ajustarlo si no se para donde debe.
1. (emisor programado) «P2» 1 s: **1 movimiento y 1 pitido**.
2. (emisor programado) «Bajada» 1 s: **1 movimiento y 1 pitido**.
3. (emisor programado) «P2» 1 s: **2 movimientos y 3 pitidos**.

### 09.1 Programar la parada intermedia (p. 21)

Para: que el estor se pare a media altura, o en otra posición fija entre arriba y abajo, y poder llevarlo ahí con el mando.
Condición previa: Finales de carrera programados.

1. (motor) Llevar el motor al punto deseado.
2. (emisor programado) «P2» 1 s: **1 movimiento y 1 pitido**.
3. (emisor programado) «Stop» 1 s: **1 movimiento y 1 pitido**.
4. (emisor programado) «Stop» 1 s: **2 movimientos y 3 pitidos**.

### 09.2 Ir a la parada intermedia (p. 22)

Para: llevar el estor con el mando a la posición intermedia guardada (media altura).
Condición previa: Parada intermedia programada.

1. (emisor programado) Mantener «Stop» 2 s desde cualquier posición.

### 09.3 Borrar la parada intermedia (p. 22)

Para: quitar la posición intermedia guardada: el estor deja de pararse a media altura.
Condición previa: El motor en la parada intermedia.

1. (emisor programado) Ir a la parada intermedia («Stop» 2 s).
2. (emisor programado) «P2» 1 s: **1 movimiento y 1 pitido**.
3. (emisor programado) «Stop» 1 s: **1 movimiento y 1 pitido**.
4. (emisor programado) «Stop» 1 s: **1 movimiento y 1 pitido**.

Es la misma botonera que programarla: cambia la respuesta final (1 movimiento y 1 pitido en vez de 2 y 3).

### 10.1 Copiar un emisor desde otro (p. 23)

Para: que otro mando haga lo mismo que uno que ya mueve el toldo: el mando nuevo se añade desde el que ya está programado, sin cortar la corriente.
1. (emisor programado) «P2» 1 s: **1 movimiento y 1 pitido**.
2. (emisor programado) «P2» 1 s: **1 movimiento y 1 pitido**.
3. (emisor nuevo) «P2» 1 s: **2 movimientos y 3 pitidos**.

### 10.2 Eliminar un emisor desde otro (p. 24)

Para: que un mando deje de funcionar (perdido, roto o que ya no se usa) sin tocar los demás. Hace falta otro mando que funcione.
Condición previa: Al menos 2 emisores programados.

1. (emisor que se mantiene) «P2» 1 s: **1 movimiento y 1 pitido**.
2. (emisor que se mantiene) «P2» 1 s: **1 movimiento y 1 pitido**.
3. (emisor que se elimina) «P2» 1 s: **2 movimientos y 3 pitidos**.

### 10.3 Eliminar todos los emisores (p. 25)

Para: que ya no funcione ningún mando con el motor, por ejemplo si se ha perdido uno y se quieren dar de alta de nuevo los que quedan.
Condición previa: Un emisor programado.

1. (emisor programado) «P2» 1 s: **1 movimiento y 1 pitido**.
2. (emisor programado) «Stop» 1 s: **1 movimiento y 1 pitido**.
3. (emisor programado) «P2» 1 s: **2 movimientos y 3 pitidos**.

### 10.4 Recuperar la memoria de un motor programado (p. 25)

Para: meter un mando nuevo en un motor ya programado cuando no queda ningún mando que funcione (perdido o roto), sin perder la programación.
Condición previa: Motor ya programado.

1. (motor) Quitar la corriente 5 s y volver a darla.
2. (emisor nuevo) «P2» 1 s: **1 movimiento**.
3. (emisor nuevo) «P2» 1 s: **1 movimiento**.
4. (emisor nuevo) «Subida» 1 s: **1 movimiento y 1 pitido**.

El manual dice «igual que el punto 04», pero las respuestas que da son otras (1 movimiento sin pitido en los dos «P2», y 1 y 1 al final).

### 11 Activar o desactivar hombre presente (p. 27)

Para: que el motor solo funcione mientras se mantiene pulsado el botón, o que haga el recorrido completo con una pulsación.
1. (emisor programado) «P2» 1 s: **1 movimiento y 1 pitido**.
2. (emisor programado) «Subida» 1 s: **1 movimiento y 1 pitido**.
3. (emisor programado) «Bajada» 1 s: **Activado: 1 movimiento y 1 pitido; desactivado: 2 movimientos y 3 pitidos**.

La misma botonera activa y desactiva: es un conmutador. La respuesta del último paso dice en qué modo queda.

### 09.1 Activar o desactivar el cerrojillo (p. 19)

Para: decirle al motor si el estor lleva cerrojillo o no (de fábrica, sin cerrojillo).
1. (emisor programado) «P2».
2. (emisor programado) «Subida».
3. (emisor programado) «Subida»: **Sin cerrojillo: 1 movimiento y 1 pitido; con cerrojillo: 1 movimiento y 3 pitidos**.

Sin cerrojillo es el valor de fábrica. El manual no da la respuesta de los dos primeros pasos ni el tiempo de cada pulsación (las ilustraciones dicen «Clic 1»).

### 09.2 Cambiar el modelo de cerrojillo (p. 19)

Para: decirle al motor si el cerrojillo del estor es automático o manual.
1. (emisor programado) «P2».
2. (emisor programado) «Stop».
3. (emisor programado) «Bajada»: **Cerrojillo automático: 1 movimiento y 1 pitido; manual: 1 movimiento y 3 pitidos**.

Cerrojillo manual es el valor de fábrica. Respuestas leídas de la ilustración (p. 19).

### 10.1 Activar o desactivar la detección de obstáculos (p. 20)

Para: que el estor se pare, o no, si encuentra algo al bajar.
1. (emisor programado) «P2».
2. (emisor programado) «Bajada».
3. (emisor programado) «Bajada»: **Desactivada: 1 movimiento y 1 pitido; activada: 1 movimiento y 3 pitidos**.

El manual no dice cuál es el valor de fábrica. Respuestas leídas de la ilustración (p. 20).


## Esquemas e imágenes

- Pasos y opciones (cerrojillo, antiobstáculos): `raw/gvt/motores_y_automatismos/elite/extraidos/manual_motor_elite_i_screen_es_gb_fr_it_de/paginas/` (pp. 9-28).

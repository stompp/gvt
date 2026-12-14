# Central sol viento radio Cronos. Instrucciones

Texto del folleto de Gaviota «Mando radio. Central sol viento radio Cronos» (4 páginas, en español, sin fecha). Original: `raw/gvt/motores_y_automatismos/general_antiguo/manuales/CENTRAL SOL VIENTO RADIO CRONOS.pdf`. Imágenes en `raw/gvt/motores_y_automatismos/general_antiguo/extraidos/central_sol_viento_radio_cronos/imagenes/`. Automatismo de la generación ASA (sistema radio Cronos), descatalogado; se guarda para soporte.

## Datos técnicos

(p. 1)

| Dato | Valor |
| --- | --- |
| Alimentación | 220-240 V, 50 Hz |
| Índice de protección | IP34 |
| Temperatura de trabajo | −20 a +50 °C |
| Frecuencia | 433,42 MHz |
| Alcance | 20 m con 2 muros de hormigón por medio (contaminación ambiental media) |
| Umbral de viento | 10 a 80 km/h |
| Umbral de sol | 0 a 50 klux |

La central controla automáticamente, por radio, **motores Logos y Argos y receptores Cronos** según el sol y el viento. Está pensada sobre todo para toldos. Activa un receptor igual que cualquier otro emisor Cronos, pero las órdenes no las da una persona: las genera la central cuando detecta cambios del tiempo. (p. 1)

**Capacidad** (p. 1):
- Una central puede accionar un número ilimitado de receptores.
- En un motor o receptor solo se puede memorizar **una** central (1 código).
- Con la central se configura un motor Logos/Argos o un receptor Cronos para la función **solo viento** o **sol y viento**.

| Referencia | Descripción | Frecuencia |
| --- | --- | --- |
| TBD | Sol viento Cronos | 433,42 MHz |
| TBD | Cronos SV | 433,42 MHz |

(Tabla de la p. 1; las referencias están sin rellenar en el folleto.)

## Programación

### Umbrales: el potenciómetro

Los umbrales de sol y viento se ajustan con el potenciómetro del centro de la central (p. 2):
- intensidad de luz solar: de 0 a 50 klux;
- velocidad del viento: de 10 a 80 km/h.

**Modo demo:** todos los temporizadores al mínimo y el umbral de viento a 10 km/h, para simplificar y acelerar la instalación. Se activa girando el potenciómetro del viento a la posición «demo». (p. 2)

### Botón SEL

(p. 2)
1. Envía órdenes de movimiento a los motores y receptores, como los otros emisores Cronos.
2. Configura la electrónica de los motores y receptores para reaccionar a: **solo viento**, o **sol y viento**.

Una pulsación breve en SEL cambia la configuración entre solo viento y sol y viento.

## Funcionamiento

### Función sol

(p. 3)
1. Cuando la luz supera el umbral, la central manda **bajar** el toldo a los **2 minutos** (función sol y viento).
2. Cuando la luz baja del umbral hay un «efecto retardado» de **15 a 30 minutos** antes de dar la orden; así se evita que el toldo abra y cierre continuamente en días nublados.
3. Si pasado ese tiempo la luz sigue por debajo del umbral, la central manda **recoger** el toldo (función sol y viento).

### Función viento

(p. 3)
1. Cuando el viento supera el umbral, la central manda **recoger** el toldo a los **2 segundos** (función viento o sol y viento).
2. **Autoprotección:** mientras el viento siga por encima del umbral, no se puede ejecutar ninguna orden.
3. Cuando el viento baja del umbral, a los **30 segundos** ya se puede mandar bajar el toldo; la función sol sigue sin actividad **12 minutos** más.

### Tiempos de activación

(p. 4)

| Función | Modo utilización | Modo demo |
| --- | --- | --- |
| Sol por encima del umbral (bajar) | 2 min | 10 s |
| Sol por debajo del umbral (recoger) | 15/30 min | 15 s |
| Viento por encima del umbral (recoger) | 2 s | 2 s |
| Viento por debajo del umbral (mando manual / función sol) | 30 s / 12 min | 15 s |

La central **no tiene memoria**: solo emite órdenes a los motores y receptores. (p. 4)

| Condición | 0 (por debajo del umbral) | 1 (por encima del umbral) |
| --- | --- | --- |
| Sol | No envía orden | Envía orden de bajada (función sol y viento) |
| Viento | No envía orden | Envía orden de subida (función viento o sol y viento) |

(p. 4)
- El motor o receptor recibe la señal y reacciona según cómo se haya programado.
- Los motores y receptores programados solo se pueden usar con un emisor **Cronos SV** (ver «programación enviada por emisor»).
- La central funciona por defecto **siempre en solo viento** al empezar.
- La línea de motores y receptores radio solo admite emparejarse con el sensor sol viento Cronos.
- La función sol queda desactivada hasta que se vuelva a programar con el mando **Cronos SV**.

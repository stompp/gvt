# Motor Logos. Instrucciones de codificación (mando radio)

Texto del folleto de Gaviota «Mando radio. Codificación motores Logos» (6 páginas, en español, sin fecha). Original: `raw/gvt/motores_y_automatismos/general_antiguo/manuales/Instrucciones motor LOGOS..pdf`. Imágenes en `raw/gvt/motores_y_automatismos/general_antiguo/extraidos/instrucciones_motor_logos/imagenes/`. Motor de la generación ASA (familia Logos/Argos, radio Cronos), descatalogado; se guarda para soporte. La capa de texto del PDF trae «Motor GMR» en las cabeceras, pero en la página se ve «Mando radio. Motor Logos radio»: es un resto oculto de la plantilla del folleto del GMR.

## Conexionado

Motor monofásico (p. 1):

| Cable | Color | Conexión |
| --- | --- | --- |
| 1 | Amarillo-verde | Tierra |
| 2 | Marrón | Fase |
| 3 | Azul | Común |

**Imprescindible colocar el motor en el eje de arrastre para hacer la programación, y codificar los motores uno por uno.** (p. 1)

## Entrada en programación del motor

Con la corriente «ON» (p. 1):

1. Pulsar a la vez **subida y bajada** del emisor durante 0,5 s. Con un breve movimiento de subida y bajada, el motor entra en modo de programación.

## Sentido de giro

Nada más entrar en programación, pulsar **subida** y ver si el motor se mueve en el sentido correcto. (p. 2)

- **Movimiento incorrecto:** pulsar **Stop durante 2 s**. El motor hace una breve subida y bajada y cambia el sentido de giro.
- **2. Movimiento correcto:** pulsar brevemente **bajada** y esperar 5 s. El motor hace una maniobra de subida y bajada y queda listo para codificar los finales de carrera.

**Nota:** para invertir el sentido de giro solo hay **5 segundos**; pasado ese tiempo el motor no deja invertirlo. En ese caso, quitar la corriente, volver a darla y empezar de nuevo la programación: el motor no guarda la configuración hasta terminarla. (p. 2)

## Codificación del final de carrera de bajada

**Nota:** hay que empezar siempre por el final de carrera de **bajada**; si no, el motor toma los finales «ergonómicos» establecidos (en modo usuario solo se moverá desde el final de bajada programado hasta el otro final de bajada). (p. 3)

3. Mantener pulsado el botón de **bajar**.
4. Reajustar con **subida** o **bajada** hasta llegar al final de carrera de bajada deseado.
5. Para confirmar la posición, pulsar **Stop durante 2 s**. El motor hace una breve subida y bajada y memoriza el final de carrera de bajada. (p. 3)

## Codificación del final de carrera de subida

6. Mantener pulsado el botón de **subir**.
7. Reajustar con **subida** o **bajada** hasta llegar al final de carrera de subida deseado.
8. Para confirmar la posición, pulsar **Stop durante 2 s**. El motor hace **dos veces** una breve subida y bajada y memoriza el final de carrera de subida. (p. 4)

La programación ha terminado y el motor entra en **modo usuario**. (p. 4)

## Añadir y anular emisores

(p. 5)

**Añadir un emisor:**
1. Emisor n.º 1 (ya memorizado): pulsar 2 s el botón **PROG**. Led encendido y movimiento corto de subida y bajada.
2. Emisor n.º 2 (el que se memoriza): pulsación corta (0,5 s) del botón **PROG**. Led intermitente y movimiento corto de subida y bajada. El emisor n.º 2 queda memorizado.

**Anular un emisor:**
1. Emisor n.º 1 (memorizado, el que se mantiene): pulsar 2 s el botón **PROG**. Led encendido y movimiento corto de subida y bajada.
2. Emisor n.º 2 (memorizado, el que se suprime): pulsación corta (0,5 s) del botón **PROG**. Led intermitente y movimiento corto de subida y bajada. El emisor n.º 2 queda anulado.

## Restablecer un emisor perdido

Se hace con un emisor nuevo (p. 6):
1. Corriente OFF durante 5 s.
2. Corriente ON.
3. Pulsación corta (0,5 s) de los botones **subida / parada / bajada** del emisor nuevo: movimiento corto de subida y bajada.
4. Pulsación corta (0,5 s) del botón de **programación** del emisor: movimiento corto de subida y bajada.

Resultado: los demás emisores memorizados quedan **anulados**, y los **finales de carrera se mantienen** (es la diferencia con la reprogramación completa). El motor se sigue manejando con el emisor nuevo.

## Reprogramación completa (reset)

(p. 6)
1. Corriente OFF durante 5 s.
2. Corriente ON.
3. Pulsación corta (0,5 s) de los botones **subida / parada / bajada** de cualquier emisor radio, aunque no se haya usado antes: el motor lo valida con una subida y una bajada.
4. Pulsación larga (**7 s**) del botón de programación de la parte trasera del emisor, **sin soltar**: el motor hace un movimiento de subida y bajada enseguida y otro a los 7 s.

Resultado: los emisores memorizados y los finales de carrera quedan **anulados**; el motor queda reseteado, «virgen».

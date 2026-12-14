# Motor GMR. Instrucciones (mando radio)

Texto del folleto de Gaviota «Mando radio. Motor GMR» (2 páginas, en español, sin fecha). Original: `raw/gvt/motores_y_automatismos/general_antiguo/manuales/Instrucciones motor GMR.pdf`. Páginas renderizadas en `raw/gvt/motores_y_automatismos/general_antiguo/extraidos/instrucciones_motor_gmr/paginas/`. Motor de la generación ASA (familia GM), descatalogado; se guarda para soporte.

Motores con receptor radio incorporado: el cableado de la instalación se reduce a la alimentación del motor, y el motor se maneja con emisores desde donde se quiera. Las órdenes se transmiten por radio a **433,92 MHz**. (p. 1)

**Atención** (p. 1): las instalaciones vía radio pueden verse alteradas temporalmente por emisiones de otros equipos (barridos de frecuencia). En centralizaciones grandes puede fallar un pequeño porcentaje de las órdenes. El motor GMR se activa a unos **25 m** dentro de una vivienda.

## 1. Modo de funcionamiento

El motor GMR está diseñado para usarse **solo con emisores Gaviota de 433,92 MHz**. Según el emisor hay dos modos (p. 1):
- **Modo 1, «paso a paso»**, con emisores de 1 canal: cada pulsación hace lo siguiente de la serie bajar → parar → subir → parar…
- **Modo 2, «selectivo»**, con emisores de 2 canales: una tecla sube y la otra baja.

## 2. Instalación eléctrica y codificación

Leer este apartado antes de la instalación y seguir los pasos en orden. (p. 1)

### A. Codificación del emisor

Abrir el emisor y cambiar su codificación (interruptores numerados del 1 al 10), para evitar interferencias con otros motores. Si hay varios motores, cada emisor lleva una codificación distinta. (p. 1)

### B. Codificación del motor

Conexión a la línea de 220 V / 50 Hz (esquema de la p. 2, `paginas/p02.png`).

El motor entra en programación cuando se conecta a la corriente. Antes de conectarlo hay que tener preparado el emisor con el que va a funcionar y elegido el modo (apartado 1). Una vez conectado, hay **15 segundos** para codificar el motor. **Los motores se codifican siempre uno a uno**, nunca en grupo. (p. 2)

- **Programación modo 1:** nada más conectar el motor, mantener pulsado el botón del emisor hasta que el motor emita 1 «bip»; soltar y esperar a que emita 3 «bip». El motor queda programado. (p. 2)
- **Programación modo 2:** nada más conectar el motor, mantener pulsado un botón del emisor hasta que el motor emita 1 «bip»; a continuación pulsar el otro botón y mantenerlo hasta que emita 2 «bip»; soltar y esperar a que emita 3 «bip». El motor queda programado. (p. 2)

**¡Importante!** Si los dibujos de las teclas del emisor de pared no coinciden con el sentido de giro del motor, hacer un reset (apartado 3) y volver a introducir los códigos, pulsando esta vez primero el botón que antes se pulsó en segundo lugar. (p. 2)

## 3. Cómo hacer un reset al motor

Con un emisor cuyo código esté memorizado: dejar el motor sin tensión unos segundos y, al volver a conectarlo, mantener pulsada la tecla del emisor hasta que el motor emita **4 «bip»**. El receptor queda descodificado y vuelve a entrar en modo de programación. (p. 2)

**Muy importante:** para dejar sin tensión el motor se desconecta el **cable marrón** del motor; nunca el interruptor general de la vivienda. (p. 2)

## 4. Programación de un mando centralizado

Los motores GMR almacenan **32 códigos distintos**, lo que permite un mando centralizado. Para hacerlo se repite la programación modo 2 con un código nuevo, distinto del individual y común a todos los receptores que se quieren centralizar. (p. 2)

**Importante:** el emisor del centralizado tiene que ser de **2 canales**, y al introducirlo se mete primero el código del botón que se metió primero en el mando individual. Por ejemplo, si en el individual se metió primero el de subida, en el general se mete primero el de subida. (p. 2)

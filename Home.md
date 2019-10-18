**PROTOCOLOS**

FEDERICO GÓMEZ-FELIPE MARTÍNEZ

Se debe desarrollar un sistema de doble arquitectura haciendo uso de una Raspberry pi y un Arduino para un sistema de monitorización de temperatura, los datos serán tomados desde el Arduino haciendo uso del sensor DS18B20, se enviarán a la raspberry pi por medio del protocolo I2C donde serán almacenados en una base de datos haciendo uso de SQLite y visualizados en una interfaz.

MATERIALES:

* 1 Raspberry Pi 3
* 1 Arduino Uno
* 1 LED
* 1 pulsador
* Cables de conexión
* Sensor DS18B20

DS18B20


Es un sensor de temperatura que permite mediciones entre -55 y 125 °C, se encuentra en dos empaquetados, en transistor y otro que está sellado en un envoltorio que permite sumergirlo. Funciona en modo 1-wire, es decir que para el envío y la recepción de los datos solo cuenta con un pin; en si, el sensor solo tiene tres conexiones, la mencionada previamente, vcc y gnd, tiene una precisión de +- 0.5 °C con una resolución de 12 bits, cuenta con un rango de funcionamiento de 3 a 5v, lo que permite su fácil uso en cualquier sistema de microcontroladores

![](https://electronilab.co/wp-content/uploads/2015/04/ds18b20-waterproof.jpg)
Características:

Rango de temperatura: -55 a 125°C
Resolución: de 9 a 12 bits (configurable)
Interfaz 1-Wire (Puede funcionar con un solo pin)
Identificador interno único de 64 bits
Múltiples sensores puede compartir el mismo pin
Precisión: ±0.5°C (de -10°C a +85°C)
Tiempo de captura inferior a 750ms
Alimentación: 3.0V a 5.5V



COMPARATIVO ENTRE I2C Y SPI:

![](https://github.com/LuisFelipe1012/Protocolos/blob/master/tabla.PNG)


DIAGRAMA DE BLOQUES DE LA SOLUCION:
![](https://github.com/LuisFelipe1012/Protocolos/blob/master/bloquesfinal.PNG)


CONEXIÓN:

![](https://github.com/LuisFelipe1012/Protocolos/blob/master/diagramafinal.PNG)

DIAGRAMA DE FLUJO RASPBERRY MAESTRO
![](https://github.com/LuisFelipe1012/Protocolos/blob/master/I2C_MASTER.JPG)
DIAGRAMA DE FLUJO ARDUINO ESCLAVO
![](https://github.com/LuisFelipe1012/Protocolos/blob/master/I2C_SLAVE.JPG)

PROYECTO ELABORADO CON SPI:


REFERENCIAS:

https://raspberrypi-aa.github.io/session3/spi.html

https://oscarliang.com/raspberry-pi-arduino-connected-i2c/

https://www.programoergosum.com/cursos-online/raspberry-pi/238-control-de-gpio-con-python-en-raspberry-pi/intermitente

https://franciscomoya.gitbooks.io/taller-de-raspberry-pi/content/es/elems/spi.html

https://circuitdigest.com/microcontroller-projects/arduino-spi-communication-tutorial



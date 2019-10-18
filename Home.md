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


COMPARATIVO ENTRE I2C Y SPI:

![](https://github.com/LuisFelipe1012/Protocolos/blob/master/tabla.PNG)


DIAGRAMA DE BLOQUES DE LAS SOLUCIONES:
![](https://github.com/LuisFelipe1012/Protocolos/blob/master/bloques.PNG)

El arduino configurado como esclavo es el encargado de apagar y prender el LED, este tiene la capacidad de recibir información binaria mediante los protocolos de comunicación SPI e I2C, donde se decide el estado del LED según el valor leído. La información es generada por una raspberry pi configurada como maestro, la cual lee el estado de un pulsador y envía un valor binario al arduino por cada uno de los protocolos de comunicación según sea el valor del pulsador. Se realizaron ejemplos con cada uno de los protocolos de comunicación.

PROYECTO ELABORADO CON I2C:

CONEXIÓN:

![](https://github.com/LuisFelipe1012/Protocolos/blob/master/12c.png)

DIAGRAMA DE FLUJO RASPBERRY MAESTRO
![](https://github.com/LuisFelipe1012/Protocolos/blob/master/I2C_MASTER.JPG)
DIAGRAMA DE FLUJO ARDUINO ESCLAVO
![](https://github.com/LuisFelipe1012/Protocolos/blob/master/I2C_SLAVE.JPG)

PROYECTO ELABORADO CON SPI:

CONEXIÓN:

![](https://github.com/LuisFelipe1012/Protocolos/blob/master/spi.jpg)

DIAGRAMA DE FLUJO RASPBERRY MAESTRO
![](https://github.com/LuisFelipe1012/Protocolos/blob/master/SPI_MASTER.JPG)
DIAGRAMA DE FLUJO ARDUINO ESCLAVO
![](https://github.com/LuisFelipe1012/Protocolos/blob/master/SPI_SLAVE.JPG)

REFERENCIAS:

https://raspberrypi-aa.github.io/session3/spi.html

https://oscarliang.com/raspberry-pi-arduino-connected-i2c/

https://www.programoergosum.com/cursos-online/raspberry-pi/238-control-de-gpio-con-python-en-raspberry-pi/intermitente

https://franciscomoya.gitbooks.io/taller-de-raspberry-pi/content/es/elems/spi.html

https://circuitdigest.com/microcontroller-projects/arduino-spi-communication-tutorial



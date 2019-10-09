PROTOCOLOS:

El objetivo del presente laboratorio es que el estudiante sea capaz de realizar una conexión entre la Raspberry Pi y un arduino para hacer un envío de datos implementando dos  protocolos de comunicacion, el I2C y el SPI.

MATERIALES:

* 1 Raspberry Pi 3
* 1 Arduino Uno
* 1 LED
* 1 pulsador
* Cables de conexión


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





**PROTOCOLOS**

FEDERICO GÓMEZ-FELIPE MARTÍNEZ

Se debe desarrollar un sistema de doble arquitectura haciendo uso de una Raspberry pi y un Arduino para un sistema de monitorización de temperatura, los datos serán tomados desde el Arduino haciendo uso del sensor DS18B20, se enviarán a la raspberry pi por medio del protocolo I2C donde serán almacenados en una base de datos haciendo uso de SQLite y visualizados en una interfaz.

OBJETIVOS

* Afianzar los conceptos básicos asociados a Internet de las Cosas (IoT).
* Familiarizarse con el manaje de gestores de bases de datos y servidores Web en sistemas embebidos.
* Familiarizarse con una arquitectura de dos niveles compuesta por un controlador de bajo nivel y un
sistema embebido para la monitorización de temperatura.
* Desarrollar un controlador de dos niveles para la monitorización de temperatura utilizando la
plataforma Raspberry Pi, un microcontrolador (Arduino), el sensor digital de temperatura DS18B20, una
base de datos e interface Web local y remota.
* Implementar un servidor central en la plataforma Raspberry Pi compuesto al menos por un servidor web
y una base de datos (gestionada en SQLite).
* Implementar un controlador de bajo para la lectura del sensor DS18B20 y transferencia de las
mediciones al servidor central.
* Proponer y codificar un programa para la adquisición, almacenamiento, procesamiento y visualización
de los valores arrojados por el controlador de bajo utilizando scripts.
* Presentar y sustentar la solución alcanzada.
* Elaborar un informe del proyecto empleando el formato IEEE.

MATERIALES:

* 1 Raspberry Pi 3
* 1 Arduino Uno
* 1 LED
* 1 pulsador
* Cables de conexión
* Sensor DS18B20
* 1 computador
* Navegador web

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


DIAGRAMA DE BLOQUES DE LA SOLUCION:
![](https://github.com/LuisFelipe1012/Protocolos/blob/master/bloquesfinal.PNG)


CONEXIÓN:

![](https://github.com/LuisFelipe1012/Protocolos/blob/master/diagramafinal.PNG)

CODIGOS:
RASPBERRY

`from flask import Flask,render_template,request,g
  #def webpage():
  #    app = Flask(__name__)
  #    print("Hello world")
  #    @app.route('/')
 #    def send():
  #       return temp

  #    if __name__ == '__main__':
  #        app.run(debug=True,host='192.168.4.1)


  # PROTOCOLO I2C
  import time
  import smbus
  import RPi.GPIO as GPIO
  import sqlite3

  GPIO.setmode(GPIO.BCM)
  GPIO.setup(18,GPIO.IN,pull_up_down=GPIO.PUD_DOWN)

  channel = 1 # CANAL 1
  from time import sleep
  address = 0x04 # ADRESS ARDUINO
  bus = smbus.SMBus(channel) # BUS DE DATOS

  def connect_db():
    return sqlite3.connect('algo.db')

 while(True):
    conn=sqlite3.connect("algo.db")
    c=conn.cursor()
    temp=bus.read_byte(address) # OBTENER TEMPERATURA DEL ARDUINO
    print(temp)
    bus.write_byte(address,0) # ENVIAR UN '0' AL ARDUINO
    if(temp>=28):
        bus.write_byte(address,1) # ENVIAR UN '1' AL ARDUINO
    app = Flask(__name__)
    print("Hello world")
    @app.route('/usuario')
    def template():
       return render_template("index.html")

    @app.route('/temp')
    def usuario():
        return "<h1>Temperatura actual: " + str(temp) + "</h1>"

    @app.before_request
    def before_request():
        g.db=connect_db()

    @app.teardown_request
    def teardown_request(exception):
        if hasattr(g,'db'):
            g.db.close()

    if __name__ == '__main__':
        app.run(debug=True,host='192.168.4.1')

    time.sleep(1) # ESPERAR UN SEGUNDO

    conn.execute("INSERT INTO temperaturas values(datetime('now'), (?))", (temp))
    conn.commit()
    conn.close()

`

REFERENCIAS:

https://raspberrypi-aa.github.io/session3/spi.html

https://oscarliang.com/raspberry-pi-arduino-connected-i2c/

https://www.programoergosum.com/cursos-online/raspberry-pi/238-control-de-gpio-con-python-en-raspberry-pi/intermitente

https://franciscomoya.gitbooks.io/taller-de-raspberry-pi/content/es/elems/spi.html

https://circuitdigest.com/microcontroller-projects/arduino-spi-communication-tutorial



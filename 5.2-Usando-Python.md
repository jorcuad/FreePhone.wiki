En este caso de uso, la interfaz de teléfono móvil se nos queda claramente insuficiente. Para crear funcionalidades más complejas os recomiendo usar la librería que viene junto con raspbian llamada Serial. Existen otras librerías que probablemente hagan la comunicación más sencilla o más directa, WiringPi está bastante bien. Para usar Serial en vuestro proyecto es tan sencillo como importarla ya que viene junto con Raspian.

`#import serial`

Una vez hecho esto, hay que declarar una instancia del serial.

`self.serial = serial.Serial('/dev/ttyS0', 19200, timeout=5)`

*'/dev/ttyS0’* corresponde a la terminal que queremos usar para la conexión. En la RPi3 viene por defecto desconectado el serial para conexión directa con los GPIOS. Si la instalación añadiste en el fichero */boot/config.txt* la línea *enable_uart=1* deberías poder ver el *ttyS0*.
Para enviarle comandos al GSM debemos escribir en el serial. Para ello tenemos la función *write*. No hay que olvidar poner el salto de línea y el retorno de carro.

`serial.write(“<comando>\r\n”)`

Los comandos básicos y que se han usado en la interfaz para hacer llamadas móviles son:

`[1] AT+CPIN="<PIN de la SIM>”`

`[2] ATD<número de teléfono>;`

`[3] ATH`

```
[1] Desbloquea la tarjeta SIM.
[2] Hace una llamada al teléfono dado.
[3] Cuelga la llamada en curso.
```

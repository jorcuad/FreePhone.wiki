In the instructions it's described how to create a mobile phone keeping in mind the components described below. It's not needed to use the same ones but some parts of the setting up can change.

## SBC
We have test it with [Raspberry Pi 3](https://www.raspberrypi.org/products/raspberry-pi-3-model-b/) and [Raspberry Pi Zero](https://www.raspberrypi.org/products/raspberry-pi-zero/). The tutorials are based on Raspberry Pi 3 since it is simpler than in Raspberry Pi Zero which has some incompatibilities between the touch screen and the GSM module.

[[https://github.com/jorcuad/FreePhone/blob/master/images/pi3.jpg|alt=Raspberry Pi 3]]

## Touch Screen
We will use the [Adafruit PiTFT](https://www.adafruit.com/product/2298) 2.8''. This screen can be connected directly to the Respbarry's Pi pins. It's compatible with most of the Raspberry Pi models and also let the pins free to continue using them.

[[https://github.com/jorcuad/FreePhone/blob/master/images/tft.jpg|alt=Adafruit PiTFT]]

## GSM module

The module used in the project uses a SIMCOM SIM900 chipset. There are many modules that use this chipset and in some online stores you will see several manufacturers which provides clones of [this module](https://www.amazon.es/starall-1900-MHz-tarjeta-desarrollo-arduino/dp/B079M6L8G9/ref=sr_1_1?ie=UTF8&qid=1523362438&sr=8-1&keywords=simcom+900).

[[https://github.com/jorcuad/FreePhone/blob/master/images/gsm.jpg|alt=SIM900 GSM]]

## Battery

***

## Batería
En un principio probamos a comprar un par de baterías en tiendas de componentes, eran perfectamente funcionales pero nos encontramos con que para recargar el teléfono la batería de por si no vale, es necesario añadir más piezas y complejidad al montaje. Es por eso que cuando en la segunda versión decidimos reciclar una power bank. El desmontar una power bank es muy sencillo, vale cualquier modelo y nos permite usar una interfaz USB para dar energía a los componentes del teléfono. En nuestro caso compramos una power bank con dos salidas para alimentar de forma independiente la SBC y el módulo GSM. Esto se debe a que ya desde un principio nos dimos cuenta que los módulos GSM que hemos probado no requieren de mucha energía menos en el momento en que se inicia una llamada, en ese momento generan un pico de consumo y la raspberry pi no es capaz de alimentar al módulo por sí sola. Esto puede dar lugar a que el módulo no llegue a realizar la llamada o en la mayoría de las casos que la Raspberry Pi se reinicie.

[[https://github.com/jorcuad/FreePhone/blob/master/images/powerbank.jpg|alt=Powerbank]]

## Auriculares y micrófono
En nuestro proyecto hemos reciclado unos cascos que venían con micrófono. Eliminamos la diadema, los protectores de los altavoces y conservamos la conexión mini-jack que usaban los cascos para conectarse a los altavoces. Nuestro módulo GSM tiene entrada para conectar altavoces y micrófono mediante jack, en otros módulos la conexión se realiza con un par de puntos de soldadura pero en nuestro caso hemos conservado las conexiones jack por mantener la simplicidad.

## Carcasa
Para hacer la carcasa hemos usado [3D Builder](https://www.microsoft.com/es-es/store/p/3d-builder/9wzdncrfj3t6). Este es un programa gratuito de microsoft. Al principio del proyecto vimos la carcasa como algo opcional pero a medida que avanzaba nos dimos cuenta que transportarlo de un lado para otro acaba dañando las conexiones. Es por eso que decidimos intentar hacer una carcasa. 3D builder es realmente muy sencillo de usar y aunque no permite hacer virguerías y es muy manual, nos permitió hacer una carcasa sencilla.

[[https://github.com/jorcuad/FreePhone/blob/master/images/case.JPG|alt=Case Design]]

***
[Next: Installation (Translating)]
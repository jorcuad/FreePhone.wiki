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
The first aproach was buying some bateries in an electronic component store. It worked fine but if you want to power the battery some extra piezes are needed and that adds more complexity to the mount proces. For that reason we decided to try recycle a power bank. It's easy to desmount the piezes, not an expecific model is needed and we can use an usb wire to power the other modules. We have used one with two power output for powering the SBC and the GSM independently since the Raspberry Pi can't power the GSM itself. The other modules consume few power but the GSM will generate peaks of consume when is calling. When a peak happens the Raspberry Pi can't give enough power to the GSM, so, the module will not stablish the call or the device will reboot.

[[https://github.com/jorcuad/FreePhone/blob/master/images/powerbank.jpg|alt=Powerbank]]

## Speakers and microphone
The project uses a recycled headset and microphone. We removed the plastic parts, getting only the speakers and microphone, it was not needed to cut the wires and the jack connectors can be keep to connect them directly to the GSM. In other GSMs the connection can be made with a bit of soldering but a jack connection is simpler.

## Case

We have design a simple case using [3D Builder](https://www.microsoft.com/es-es/store/p/3d-builder/9wzdncrfj3t6). It is a free software from Microsoft. In the first steps we thought about it like something optional but after some time carrying the prototypes in the backpack or in a box the wirings get damaged, so, we decided to make a case. 3D builder is really easy to use, it's not suitable fot complex designs and it is so manual but it allowed us to design a simple case.

[[https://github.com/jorcuad/FreePhone/blob/master/images/case.JPG|alt=Case Design]]

***
[Next: Installation](https://github.com/jorcuad/FreePhone/wiki/%234-Installation)
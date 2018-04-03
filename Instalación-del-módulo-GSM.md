# Raspberry Pi 3

La instalación del módulo GSM ha sido algo más complicada y puede dar más problemas. En mi caso el módulo GSM que he usado no tiene una documentación ni razonable ni intuitiva. Dentro de esta documentación podéis encontrar un [esquema de conexión](https://drive.google.com/open?id=1pu7Da2jNsguURB45LvSkCE0kLtCUmQ4GWodjcvRJkwU) que hice para documentar el módulo concreto.
En cuanto a su instalación en Raspbian tampoco fue sencillo descubrir la forma correcta de hacerlo funcionar. Entre otras cosas por un interruptor físico en el dispositivo que alterna entre recibir corriente de la RPi o de alimentación externa. Con la configuración actual por algún motivo si escoges que la RPi alimente el módulo, como sería deseable, el módulo se enciende pero no se pueden mandarle mensajes, quizá por la diferencia o falta de voltaje.

Para hacer la instalación del módulo tenemos que configurar correctamente los seriales. Como interfaz yo he usado un programa llamado [Minicom](http://www.skrenta.com/rt/man/minicom.1.html). Ha sido de gran ayuda leer este [blog](http://spellfoundry.com/2016/05/29/configuring-gpio-serial-port-raspbian-jessie-including-pi-3/)  para entender a grandes rasgos el por qué de estas configuraciones y como hacerlas correctamente. Resumiendo los pasos:

`$ sudo vi /boot/config.txt`
En la última línea del fichero, añadimos:

> enable_uart=1

Después de esto tenemos que editar este archivo:

`$ sudo nano /boot/cmdline.txt`
Ahí nos debería aparecer una línea similar a esta:

> dwc_otg.lpm_enable=0 console=serial0,115200 console=tty1 root=/dev/mmcblk0p2 rootfstype=ext4 elevator=deadline fsck.repair=yes root wait

De esa línea eliminamos el *console=serial0,115200.*

Reiniciamos el dispositivo para que se efectúen los cambios.

`$ sudo reboot`

# Raspberry Pi Zero

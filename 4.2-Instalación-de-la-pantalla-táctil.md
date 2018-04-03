Este modelo concreto de pantalla viene preparado para acoplarse a los pins de la RPi3 directamente sin necesidad de cables. Para que esto no dificulte instalar más componentes la pantalla a su vez viene con 40 pins adicionales mapeados a cada uno a uno de los pins de la RPi3. Una vez acoplada la pantalla está mostrara una pantalla en blanco y la imagen seguirá viéndose en blanco. Si usas la imagen oficial de Adafruit la configuración es trivial, sin embargo esto me ha dado problemas y he preferido instalar un raspbian limpio y hacer la instalación completa. Si buscas algun tutorial ten cuidado, dentro de la web oficial de Adafruit hay tutoriales desactualizados que ya no son compatibles con las nuevas versiones de Raspbian. A día de hoy (31/3/2017) este es el [tutorial](https://learn.adafruit.com/adafruit-pitft-28-inch-resistive-touchscreen-display-raspberry-pi/software-installation) que funciona correctamente.

```
$ curl -SLs https://apt.adafruit.com/add-pin | sudo bash
$ sudo apt-get install raspberrypi-bootloader 
$ sudo apt-get install adafruit-pitft-helper 
$ sudo apt-get install raspberrypi-kernel
$ sudo adafruit-pitft-helper -t 28r
```

En una tarjeta SD limpia de mínimo 8GB de espacio y de clase 10 (Clases inferiores tienen gran posibilidad de corromper los datos al apagar el dispositivo) quemamos la imagen de Raspbian. Si estás usando Linux el comando es el siguiente:

`$ sudo dd bs=4M if=<path a la imágen> of=<path a la sd>`

El path a la SD puede comprobarse en usando el comando:

`$ ls -l /dev/sd*`

Esto nos mostrará una lista de los dispositivos montados en nuestro ordenador. Hay comandos más directos, aunque menos genéricos. Yo uso este por características especiales de mi distribución linux.

Para una descripción más completa y en otras plataformas podéis consultar en la [web oficial](https://www.raspberrypi.org/documentation/installation/installing-images/) de la fundación raspberry pi.

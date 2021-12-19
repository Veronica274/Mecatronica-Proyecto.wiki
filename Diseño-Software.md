En este apartado mostraremos y explicaremos el funcionamiento de nuestro robot así como el código utilizado para ello. Todo el código del robot se ha hecho mediante la aplicación [icestudio](https://icestudio.io/).

En un principio, nuestro robot iba a tener un funcionamiento ligeramente diferente al que finalmente ha acabado teniendo. Esto se debe a problemas de interferencias en cuanto ha habido más conexiones de lo normal o más componentes de los que se aceptaría sin usar threads.

## Movimiento del servo de la pinza

Como ya se ha explicado antes, nuestra idea inicial era tener una pinza la cual se abriría y cerraría gracias al movimiento de un servo. Aunque no haya sifo posible imprimir la pieza, el código para su movimiento sí ha sido programado, y aquí está el resultado:

![](https://github.com/Veronica274/Mecatronica-Proyecto/blob/main/codigo/movimiento_pinza1.gif)

Para llegar a ese movimiento, el código en icestudio fue el siguiente:

<img src="https://github.com/Veronica274/Mecatronica-Proyecto/blob/main/codigo/codigo_servo_pinza1.png" width="600" height="500">

En esta imagen se puede ver cómo consideramos que el servo tiene dos posiciones: derecha y centro. Cuando está en la posición de centro, es su posición normal, sin haber pulsado el botón. Cuando se pulsa el botón, este manda la señal para que el servo se mueva desde su posición de reposo a la derecha, gracias a las constantes.

El multiplexor selecciona qué posición se le envía al servo, y dependiendo de esta, el servo se moverá en una dirección o en la otra.

## Sensor IR y Zumbador

<img src="https://github.com/Veronica274/Mecatronica-Proyecto/blob/main/codigo/codigo_zumbador_ir1.png" width="700" height="500">
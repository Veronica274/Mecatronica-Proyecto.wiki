<p align="center">
<img src="https://github.com/Veronica274/Mecatronica-Proyecto/blob/main/titulos/diseno_software.jpg" width="700"/>
</p>

En este apartado mostraremos y explicaremos el funcionamiento de nuestro robot así como el código utilizado para ello. Todo el código del robot se ha hecho mediante la aplicación [icestudio](https://icestudio.io/).

En un principio, nuestro robot iba a tener un funcionamiento ligeramente diferente al que finalmente ha acabado teniendo. Esto se debe a problemas de interferencias en cuanto ha habido más conexiones de lo normal o más componentes de los que se aceptaría sin usar threads.

Podéis encontrar el código que explicaremos a continuación [aquí](https://github.com/Veronica274/Mecatronica-Proyecto/blob/main/codigo/software_codigo.ice).

## Movimiento del servo de la pinza

Como ya se ha explicado antes, nuestra idea inicial era tener una pinza la cual se abriría y cerraría gracias al movimiento de un servo. Aunque no haya sido posible imprimir la pieza, el código para su movimiento sí ha sido programado, y aquí está el resultado:

![](https://github.com/Veronica274/Mecatronica-Proyecto/blob/main/codigo/movimiento_pinza1.gif)

Para llegar a ese movimiento, el código en icestudio fue el siguiente:

<img src="https://github.com/Veronica274/Mecatronica-Proyecto/blob/main/codigo/codigo_servo_pinza2.png" width="600" height="500">

En esta imagen se puede ver cómo consideramos que el servo tiene dos posiciones: derecha y centro. Cuando está en la posición de centro, es su posición normal, sin haber pulsado el botón. Cuando se pulsa el botón, este manda la señal para que el servo se mueva desde su posición de reposo a la derecha, gracias a las constantes.

El multiplexor selecciona qué posición se le envía al servo, y dependiendo de esta, el servo se moverá en una dirección o en la otra.

## Sensor IR y Zumbador

Además del funcionamiento general de un robot móvil de este estilo; que se mueve en distintas direcciones (lo cual se explicará más adelante) y el movimiento de abrir y cerrar de la pinza, decidimos que tuviera un funcionamiento adicional semejante al de un cláxon. Gracias a un sensor de proximidad y a un zumbador, programamos un código de tal manera que si el sensor IR detecta un obstáculo, el zumbador emite un sonido.

[Vídeo demostración funcionamiento del zumbador](https://www.youtube.com/watch?v=ajFCWlzz0R0)

Aquí está el código que usamos:

<img src="https://github.com/Veronica274/Mecatronica-Proyecto/blob/main/codigo/codigo_zumbador_ir1.png" width="900" height="450">

De la parte de arriba siempre nos está llegando una señal, por lo que el zumbador sólo sonará si el sensor IR detecta algo, es decir, si le llega un uno a la puerta lógica AND.

## Luces de los faros

A principio este funcionamiento iba a ser más complejo y completo. Los leds en la parte delantera del chásis brillarían sólo si no le llega luz a un sensor LDR que también iría en esa parte del chásis, como se ha podido ver en el apartado del montaje. Sin embargo, como ya se ha visto que no todo lo que parece fácil lo es realmente, no pudimos hacer funcionar esa idea. No sabemos si fue por la cantidad de actuadores y sensores ya conectados en la placa, o esque simplemente no dimos con la forma correcta de programarlo, pero no se pudo llevar a cabo. Por este motivo decidimos que, ya que habíamos hecho los agujeros en la goma eva y en la madera, pues que aprovecharíamos los leds. Así fue cómo porgramamos un código más sencillo en el que los leds estarían siempre encendidos, como si fuera siempre de noche, total, en Marte no tiene que haber mucha luz no? Este es el código:

<img src="https://github.com/Veronica274/Mecatronica-Proyecto/blob/main/codigo/codigo_faros.png">

Ambos leds están conectados al pin DD0 para poder encenderse los dos juntos tan solo utilizando un pin de la placa FPGA.

## Movimiento de las ruedas

Como buen intento de rover, decidimos que nuestro robot pudiera moverse en las cuatro direcciones posibles: hacia delante, atrás, izquierda y derecha, tal y como se puede ver en este vídeo de demostración:

![](https://github.com/Veronica274/Mecatronica-Proyecto/blob/main/codigo/movimiento_ruedas.gif)

Para programarlo, nos basamos en la el [código de ejemplo](https://github.com/myTeachingURJC/Mecatronica/blob/main/wiki/L08/Examples/servos.ice) que encontramos en el repo de la asignatura. Este simplemente movía un servo en una dirección pero nos fué suficiente para entender la idea y poder implementarlo en las cuatro direcciones:

![](https://github.com/Veronica274/Mecatronica-Proyecto/blob/main/codigo/codigo_base_servos.png)

Nuestro codigo quedó de la siguiente manera:

![](https://github.com/Veronica274/Mecatronica-Proyecto/blob/main/codigo/codigo_servos.png)

Como vemos, es un codigo bastante denso y complejo de explicar, ni si quiera nos ha cabido en una imagen. En definitiva se basa en el uso de puertas lógicas. En el código de ejemplo teníamos un servo que se movía en una dirección, esto lo extrapolamos a nuestro problema de manera que replicamos este codigo en cuatro casos en función de la dirección en la que queríamos que avanzase nuestro robot. Para que girase con mandarle a los dos servos el mismo valor era suficiente porque al estar enfrentados esto hacía que girasen en direcciones contrarias, por ejemplo para que gire a la derecha hay que mandarles el valor de 6000. Para que gire a la izquierda, en cambio, hay que mandar a ambos el valor de 30000. Ahora bien, si queremos que avance o retroceda hay que mandarles a cada uno un valor (30000 y 6000). Pues bien lo que hay que mandar a cada uno se decide por puertas logicas, en función del botón que pulsamos se envía un valor u otro.

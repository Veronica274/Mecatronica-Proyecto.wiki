<p align="center">
<img src="https://github.com/Veronica274/Mecatronica-Proyecto/blob/main/titulos/diseno_3d.jpg" width="700"/>
</p>

Esta sección está dedicada a mostrar la versión final 3D de las piezas y partes que componen nuestro robot. Todos los diseños han sido realizados en [FreeCAD](https://www.freecadweb.org/).

# [Chasis](https://github.com/Veronica274/Mecatronica-Proyecto/blob/main/3d/chasis_v2.FCStd)
El chasis ha sido diseñado con la idea de que quepa en su interior una protoboard, la placa y el soporte de un futuro brazo.

![](https://github.com/Veronica274/Mecatronica-Proyecto/blob/main/3d/chasis.png)

En la siguiente imágen vemos sus medidas:

![](https://github.com/Veronica274/Mecatronica-Proyecto/blob/main/3d/chasis_medidas.png)

Podemos ver en mayor detalle la forma de juntar las ruedas con el chasis en las siguientes imágenes. En el caso de las ruedas frontales se unen con la ayuda del servo que se unirá al chasis mediante bridas. Por otro lado, en el caso de las ruedas traseras, estas se sujetarán con la ayuda de una pieza diseñada que permita que se usen como una rueda loca.

![](https://github.com/Veronica274/Mecatronica-Proyecto/blob/main/3d/chasis_detalles.png)

# Ruedas
A la hora de diseñar las ruedas decidimos elegir primero la junta tórica que íbamos a usar para poder diseñar las ruedas en base a ella. Nos decantamos por la [siguiente](https://www.amazon.es/gp/product/B07JGJRXND/ref=ppx_yo_dt_b_asin_title_o02_s00?ie=UTF8&psc=1):

![](https://github.com/Veronica274/Mecatronica-Proyecto/blob/main/3d/junta_torica.png)

Pese a que las ruedas traseras y las ruedas frontales tienen un diseño diferente debido a que sus maneras de acoplarse al chasis son diferentes, la base es la misma:

![](https://github.com/Veronica274/Mecatronica-Proyecto/blob/main/3d/rueda_general.png)

Para realizar la hendidura sobre la que se va a superponer la junta tórica tuvimos que realizar el siguiente sketch:

![](https://github.com/Veronica274/Mecatronica-Proyecto/blob/main/3d/sketch_ruedas.png)

Por tanto, las [medidas](https://github.com/Veronica274/Mecatronica-Proyecto/blob/main/3d/medida_ruedas.png) de la base de las ruedas nos quedarían de la siguiente manera:

![](https://github.com/Veronica274/Mecatronica-Proyecto/blob/main/3d/medida_ruedas.png)

## [Ruedas Frontales](https://github.com/Veronica274/Mecatronica-Proyecto/blob/main/3d/ruedas_delanteras.png)

Para continuar con el diseño de la rueda frontal destacamos la diferencia principal con respecto a la base explicada anteriormente. En esta en concreto era necesario que se sujetase al servo. Por ello, a la hora de diseñarla hicimos uso del [archivo FreeCad de la corona de 4 brazos del servo](http://www.iearobotics.com/wiki/index.php?title=Freecad:_Corona_de_4_brazos_Servo_SM-S4303R) que íbamos a utilizar. Con este y la función cut de FreeCAD realizamos el orificio de la rueda en el que colocaríamos la corona del servo. Además realizamos cuatro agujeros para que, una vez colocada la corona, esta se fijase con cuatro tornillos. Quedándonos una rueda de la siguiente manera:

![](https://github.com/Veronica274/Mecatronica-Proyecto/blob/main/3d/vistas_rueda_delantera.png)

la [medida](https://github.com/Veronica274/Mecatronica-Proyecto/blob/main/3d/vistas_medidas_rueda_delantera.png) de los agujeros que nos permitirán poner los tornillos que aseguren la pieza al servo es la siguiente:

![](https://github.com/Veronica274/Mecatronica-Proyecto/blob/main/3d/vistas_medidas_rueda_delantera.png)

Quedándonos un diseño para las [ruedas frontales](https://github.com/Veronica274/Mecatronica-Proyecto/blob/main/3d/ruedas_servo.FCStd) que se sujetarán de la siguiente manera:

![](https://github.com/Veronica274/Mecatronica-Proyecto/blob/main/3d/ruedas_delanteras.png)

que al acoplar al servo queda así:

![](https://github.com/Veronica274/Mecatronica-Proyecto/blob/main/3d/vistas_rueda%20delantera_servo.png)

## [Ruedas Traseras](https://github.com/Veronica274/Mecatronica-Proyecto/blob/main/3d/ruedas_traseras.png)

En el caso de la rueda trasera no necesitamos variar la base de las ruedas vista anteriormente, pero si diseñar una pieza que nos permita que las ruedas traseras funcionen como una especie de rueda loca que pueda girar en cualquier dirección y se agarre al chasis. Para diseñarla nos inspiramos en la rueda loca que vimos en la asignatura y que podemos encontrar en la [wiki](https://github.com/myTeachingURJC/Mecatronica/wiki/S4:-Estructuras-mec%C3%A1nicas-(III)) de esta:

![](https://github.com/Veronica274/Mecatronica-Proyecto/blob/main/3d/teaching_rueda_loca.png)

Comenzamos realizando el sketch de nuestra versión de la pieza que iba a soportar la rueda y que quedó con la siguiente forma:

![](https://github.com/Veronica274/Mecatronica-Proyecto/blob/main/3d/sketch_rueda_loca.png)

Tras extruir el sketch y agregar un par de cubos y cortes, podemos ver el [resultado final](https://github.com/Veronica274/Mecatronica-Proyecto/blob/main/3d/pieza_rueda_loca.FCStd) en la siguiente imagen:

![](https://github.com/Veronica274/Mecatronica-Proyecto/blob/main/3d/vistas_rueda_loca.png)

y las [medidas](https://github.com/Veronica274/Mecatronica-Proyecto/blob/main/3d/vistas_medidas_rueda_loca.png) utilizadas:

![](https://github.com/Veronica274/Mecatronica-Proyecto/blob/main/3d/vistas_medidas_rueda_loca.png)

Como hemos dicho, las [ruedas traseras](https://github.com/Veronica274/Mecatronica-Proyecto/blob/main/3d/ruedas_servo2.FCStd) no necesitan variaciones por lo que simplemente quedarían así:

![](https://github.com/Veronica274/Mecatronica-Proyecto/blob/main/3d/ruedas_traseras.png)

al agregar la pieza diseñada a la rueda obtendríamos el siguiente resultado:

![](https://github.com/Veronica274/Mecatronica-Proyecto/blob/main/3d/vistas_rueda_trasera_pieza.png)

# [Pinza](https://github.com/Veronica274/Mecatronica-Proyecto/blob/main/3d/diseño_pinza.FCStd)

El diseño de esta pinza no es ni mucho algo fuera de lo normal, hay muchos diseños parecidos. Sin embargo, se está diseñando desde cero, lo que hace que su diseño y modelado sea más complicado de lo que parece.

El servo que vamos a utilizar para el movimiento de cerrado y abierto de la pinza es un servo Futaba s3003:

Se cogió el diseño de la página x y su archivo es es el siguiente: [archivo servo](https://github.com/Veronica274/Mecatronica-Proyecto/blob/main/3d/Futaba3003.FCStd)

![](https://github.com/Veronica274/Mecatronica-Proyecto/blob/main/3d/vista3_servo_futaba.png)
![](https://github.com/Veronica274/Mecatronica-Proyecto/blob/main/3d/vista2_servo_futaba.png)

En un principio, la idea era hacer un diseño distinto, con un sólo engranaje que empujara una especie de plataforma dentada, y enconces esta movía la pinza. El diseño sobre papel se tenía muy bien propuesto, pero a la hora de diseñarlo en Freecad, para poder hacer la base serrada (el rectángulo empujado por el engranaje), ví que se necesitaba una plataforma de trabajo aparte en la aplicación de diseño. Intenté instalarla de muchas formas, pero no conseguí que apareciera ni que fuera funcional al arrancar Freecad, por lo que decidí cambiar el diseño de la pinza.

El diseño actual tiene una base sobre la irán colocados dos engranajes. En uno de ellos, habrá un acople para poder insertar el cabezal del servo, lo que hará que, al girar el servo, se mueva el engranaje y por ende se mueva también el segundo de ellos. El movimiento de estas dos piezas hará que se muevan los "brazos" de la pinza, lo que les permitirá agarrar objetos y soltarlos, o moverlos de un sitio a otro.

Debido a falta de recursos y tiempo, como el hecho de no disponer de una impresora 3D propia, o el hecho de que las piezas tardaran de media unas dos horas en imprimirse, esta pieza no se ha podido imprimir ni comprobar su funcionamiento. De todos modos, se va a proceder a explicar las piezas y componentes que la componen así como su diseño en la aplicación FreeCad.

## Base

La base de la pinza es la parte donde se permitirá la conexión del servo con las piezas-engranaje. Así mismo es la pieza mediante la cual se une al chásis, ya que, de haber sido impresa, iría en la parte delantera del robot.


<img src="https://github.com/Veronica274/Mecatronica-Proyecto/blob/main/3d/vista1_base_pinza.png" width="400" height="300"> <img src="https://github.com/Veronica274/Mecatronica-Proyecto/blob/main/3d/vista2_base_pinza.png" width="400" height="300">


Y aquí podemos ver cómo se acopla el servo y las medidas:
![](https://github.com/Veronica274/Mecatronica-Proyecto/blob/main/3d/vista3_base_pinza.png)
![](https://github.com/Veronica274/Mecatronica-Proyecto/blob/main/3d/vista4_base_pinza.png)

La pieza de la base completa con el servo tendría este aspecto:

<img src="https://github.com/Veronica274/Mecatronica-Proyecto/blob/main/3d/vista6_base_pinza.png" width="430" height="250">


![](https://github.com/Veronica274/Mecatronica-Proyecto/blob/main/3d/vista5_base_pinza.png)

## Pieza engranaje-servo

Esta pieza está diseñada para adaptarse al cabezal del servo y así, cuando se mueva este, gracias al engranaje, la pieza pueda mover a su vez su pieza gemela, la cual sólo se mueve gracias al movimiento de esta.

<img src="https://github.com/Veronica274/Mecatronica-Proyecto/blob/main/3d/vista1_pieza_engranaje_servo.png" width="430" height="250"> <img src="https://github.com/Veronica274/Mecatronica-Proyecto/blob/main/3d/vista2_pieza_engranaje_servo.png" width="430" height="250">

Y este sería el resultado:

![](https://github.com/Veronica274/Mecatronica-Proyecto/blob/main/3d/vista3_pieza_engranaje_servo.png)

## Pieza de arriba

Esta pieza es mediante la cual el robot va a poder mover o agarrar cosas:

<img src="https://github.com/Veronica274/Mecatronica-Proyecto/blob/main/3d/vista4_pieza_arriba.png" width="430" height="250"> <img src="https://github.com/Veronica274/Mecatronica-Proyecto/blob/main/3d/vista2_pieza_arriba.png" width="430" height="250">


![](https://github.com/Veronica274/Mecatronica-Proyecto/blob/main/3d/vista3_pieza_arriba.png)

## Diseño final de la pinza

Finalmente este es el diseño final de la pinza:

![](https://github.com/Veronica274/Mecatronica-Proyecto/blob/main/3d/vista1_final_pinza.png)
![](https://github.com/Veronica274/Mecatronica-Proyecto/blob/main/3d/vista2_final_pinza.png)

Se ha añadido un fichero "Printing Plate" para tener ahí todas las piezas necesarias y ordenadas para la impresión de la pinza:

# [Printing Plate](https://github.com/Veronica274/Mecatronica-Proyecto/blob/main/3d/printing_plate.FCStd)

<img src="https://github.com/Veronica274/Mecatronica-Proyecto/blob/main/3d/vista1_printing_plate.png" width="400" height="280"> <img src="https://github.com/Veronica274/Mecatronica-Proyecto/blob/main/3d/vista2_printing_plate.png" width="400" height="280">


![](https://github.com/Veronica274/Mecatronica-Proyecto/blob/main/3d/vista3_printing_plate.png)









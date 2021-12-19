<p align="center">
<img src="https://github.com/Veronica274/Mecatronica-Proyecto/blob/main/titulos/montaje.jpg" width="700"/>
</p>

En esta página mostramos el montaje de nuestro robot y los problemas que hemos ido teniendo en el trascurso de este.

Comenzamos imprimiendo las ruedas que habíamos diseñado. Para ello utilizamos una impresora BCN 3D Sigma D25 y el software [BCN3D Stratos](https://www.bcn3d.com/es/bcn3d-stratos/).

En la siguiente imagen vemos el primer intento de impresión de una de las ruedas delanteras:

![](https://github.com/Veronica274/Mecatronica-Proyecto/blob/main/montaje/primera_rueda_impresi%C3%B3n.jpg)

Como resultado no obtuvimos lo esperado, la rueda quedó de la siguiente manera:

![](https://github.com/Veronica274/Mecatronica-Proyecto/blob/main/montaje/primera_rueda_resultado.jpg)

Esto fué debido a que, a la hora de generar el archivo que le enviábamos a la impresora para que ésta imprimiese la pieza, dejamos todos los parámetros como venían por defecto. Esto implicó imprimir en tipo Brim, lo que hacía que se imprimiese un soporte por debajo de toda nuestra pieza. Además, la imprimimos de manera que la parte que tenía el agujero para el cabezal del servo estuviese boca abajo, por ello el soporte tapaba todo. En la siguiente imagen podemos verlo:

![](https://github.com/Veronica274/Mecatronica-Proyecto/blob/main/montaje/app_imprimir_mal_resaltado.png)

Lo correcto hubiese sido imprimir con el tipo Skirt en lugar de Brim de la siguiente manera:

![](https://github.com/Veronica274/Mecatronica-Proyecto/blob/main/montaje/app_imprimir_corregida_resaltado.png)

Vemos resaltado a la izquierda donde podemos rotar la pieza para que la parte con la hendidura para el cabezal quede boca arriba. Por otro lado, vemos resaltado a la derecha como está seleccionado el tipo correcto. Además podemos observar la diferencia en la representación de la pieza a imprimir, ya no tenemos la base bajo toda la pieza.

Decidimos aprovechar esta rueda para una de las ruedas traseras, ya que estas no necesitaban de orificio para encajar el servo, simplemente de un agujero central el cual se había hecho sin problema.

Una vez cambiados los parámetros que causaban el error, nos pusimos a imprimir nuestro segundo intento de rueda delantera. Con este obtuvimos el siguiente error:

![](https://github.com/Veronica274/Mecatronica-Proyecto/blob/main/montaje/segunda_rueda_impresi%C3%B3n.jpg)

Pese a tener todo bien configurado en un momento de la impresión una parte de la capa de abajo se levantaba, provocando que el orificio para la cinta torica en un lado fuese mas grande que en otro, como podemos ver en la siguiente imagen:

![](https://github.com/Veronica274/Mecatronica-Proyecto/blob/main/montaje/segunda_rueda_resultado.jpg)

Con este problema, nuestra junta tórica seguía encajando por lo que decidimos usarlas pese a tener ese error.

Tras esto decidimos acoplar la rueda al servo pero no pudimos porque la impresora no habia impreso con la precisión que esperábamos. Por ello, tuvimos que hacer el hueco mas holgado y quitar los cilindros con un cúter. 

![](https://github.com/Veronica274/Mecatronica-Proyecto/blob/main/montaje/segunda_rueda_servo.jpg)

Tras poner los tornillos y las bridas nuestras ruedas frontales quedaron encajadas de la siguiente manera:

![](https://github.com/Veronica274/Mecatronica-Proyecto/blob/main/montaje/ruedas_frontales_montadas.JPG)

Con esto hecho, nos pusimos a imprimir nuestra pieza de acople de las ruedas traseras al chasis:

![](https://github.com/Veronica274/Mecatronica-Proyecto/blob/main/montaje/pieza_rueda_loca_impresion.jpg) 

El resultado fué el esperado, no tuvimos problemas de impresión. En la siguiente imágen podemos observar como quedó:

![](https://github.com/Veronica274/Mecatronica-Proyecto/blob/main/montaje/pieza_rueda_loca_resultado.jpg)

Para acoplar la pieza al chasis decidimos usar un tornillo y dos tuercas. Con las dos tuercas conseguíamos que la pieza estuviese ajustada al chasis pero pudiese girar con holgura. Para ponerlos tuvimos que taladrar el agujero de la pieza con una tuerca de 4mm para que entrase el tornillo y las tuercas, y con una tuerca de 8mm para que entrase también el cabezal del tornillo. El proceso fué el siguiente:

![](https://github.com/Veronica274/Mecatronica-Proyecto/blob/main/montaje/taladro_rueda_loca.JPG)

Para acoplar la rueda a la pieza de manera que le permitiese girar decidimos usar medio boli y dos tapas. El resultado al acoplarlo al chasis lo vemos en las siguientes imágenes:

![](https://github.com/Veronica274/Mecatronica-Proyecto/blob/main/montaje/rueda_loca_montada.jpg)

Con esto ya teníamos nuestro, aún sin montar, chasis y sus, finalmente, tres ruedas. Esto fué debido a que no teníamos acceso total a una impresora 3D y las piezas tardaban bastante en imprimirse por lo que, en el tiempo que tuvimos acceso a la impresora, solo pudimos imprimir 3 ruedas. Estas quedaron de la siguiente manera:

![](https://github.com/Veronica274/Mecatronica-Proyecto/blob/main/montaje/chasis_ruedas.jpeg)

Ya con la base hecha, nos pusimos a crear nuestro chasis. Utilizamos el contrachapado como material, ya que, pesaba poco pero tenía la resistencia que necesitábamos, y era facil de cortar. Serramos hasta obtener las piezas del tamaño deseado y tras esto las lijamos. Para que tuviese un aspecto mas bonito decidimos pegarle con una pistola de pegamento goma eva. El proceso fue el siguiente:

![](https://github.com/Veronica274/Mecatronica-Proyecto/blob/main/montaje/chasis_montaje.jpeg)

Una vez teníamos nuestra base y nuestras piezas del chasis listas comenzamos a acoplar a la base todos los componentes necesarios para que funcionase nuestro robot. Decidimos no montar el chasis aún porque tenerlo de esta manera nos permitía acceder a él más fácilmente.

![](https://github.com/Veronica274/Mecatronica-Proyecto/blob/main/montaje/chasis_montaje_2.jpeg)

Conectamos todos los componentes y probamos que funcionaban correctamente.

![](https://github.com/Veronica274/Mecatronica-Proyecto/blob/main/montaje/componentes_chasis.JPG)

Tras esto decidimos hacer un mando para los botones, lo cual facilitaba su uso desde una distancia mayor. Para conseguirlo, soldamos los cables.

Soldar cables parece una tarea sencilla, pero lo cierto esque no lo fue en absoluto; 4 años de software no te preparan para esto. El primer contratiempo que tuvimos fue el problema con el soldador. Teníamos uno pero tenía muchísimo tiempo y estaba quemado, es decir, inservible:

<img src="https://github.com/Veronica274/Mecatronica-Proyecto/blob/main/montaje/vista_soldador1.jpeg" width="440" height="330"> <img src="https://github.com/Veronica274/Mecatronica-Proyecto/blob/main/montaje/vista_soldador2.jpeg" width="440" height="330">

Entre que el soldador no ponía mucho de su parte y que o no habíamos soldado nunca o hacía mucho tiempo que no lo hacíamos, este fue el primer resultado que obtuvimos:

<img src="https://github.com/Veronica274/Mecatronica-Proyecto/blob/main/montaje/boton_pegotes_estaño.jpeg" width="440" height="630">

Sin embargo, gracias al profesor [Obijuan](http://www.iearobotics.com/wiki/index.php?title=Obijuan_Academy), que nos prestó su soldador, pudimos soldar los componentes que necesitábamos.

![](https://github.com/Veronica274/Mecatronica-Proyecto/blob/main/montaje/soldado.JPG)

El resultado fue el siguiente:

![](https://github.com/Veronica274/Mecatronica-Proyecto/blob/main/montaje/mando_boton.JPG)

El mando mediante el cual se iban a controlar los servos de las ruedas finalmente no se ha utilizado debido a que, de esta manera, sólo uno de los cuatro botones funcionaba. Aun así el mando quedó de la siguiente forma:

<img src="https://github.com/Veronica274/Mecatronica-Proyecto/blob/main/montaje/vista_mando1.jpeg" width="310" height="420"> <img src="https://github.com/Veronica274/Mecatronica-Proyecto/blob/main/montaje/vista_mando2.jpeg" width="310" height="420">
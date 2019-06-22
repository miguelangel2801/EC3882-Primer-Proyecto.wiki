## Etapa Analógica
 
Esta etapa está formada por los circuitos que permiten el acondicionamiento de las señales de entrada y la protección para evitar dañar la tarjeta. 

Como ya se mencionó en la sección anterior, se trata de cuatro canales, dos analógicos y dos digitales. Para cada canal analógico se tiene un circuito de protección constituido por un 1/4 OPAMP del LM324 en configuración Seguidor, alimentado en modo single supply por una fuente de 5V regulada, cuya salida se encuentra conectada a un diodo zener BZX55C a través de una resistencia de 200Ohms. En la figura 1 se observa el circuito.

![Figura 1. Protección CH1 y CH2](https://github.com/miguelangel2801/EC3882-Primer-Proyecto/blob/master/Imagenes/im1.png)

Figura 1.

El zener actua como un limitador, haciendo que, si por algún motivo, la señal de entrada supera los 3v, esta no alcance el DEMOQE, evitando daños. 


De esta misma forma, para cada canal digital se dispone de dos circuitos protectores y acondicionadores. La protección es básicamente la misma que para los canales analógicos. Por otro lado, estos circuitos cuentan con un par de inversores digitales que hacen NOT a la señal TTL/CMOS de entrada. Para esto se usa el SN54LS04 alimantado con la misma fuente de 5V regulados. La salida de la compuerta es 5v o 0v, por lo tanto se debe reducir la amplitud de la señal con un divisor de tensión con valores de resistencias tales que el microncontrolador logre interpretar la amplitud de la señal de entrada como H o L según sea el caso. El motivo por el cual se emplean los inversores es debido a que los puertos del analizador digital del microcontrolador funcionan según lógica negada (ya que son los mismos puertos que se pueden asociar a los LEDS), de otra forma sería innecesario el uso de la compuerta. En la figura 2 se muestra el circuito para los canales digitales.

![Figura 2. ](https://github.com/miguelangel2801/EC3882-Primer-Proyecto/blob/master/Imagenes/im2.png)

Figura 2.

En la figura 3 se observa el montaje en la protoboard de ambos circuitos usados para la adquisición analógica (arriba) y digital (abajo). Cabe destacar que en la imagen aparece un divisor de tensión a la salida de los canales analógicos. El uso de este divisor es opcional.

![](https://github.com/miguelangel2801/EC3882-Primer-Proyecto/blob/master/Imagenes/ima1.jpg)

Figura 3.

La otra forma de protección que se utiliza en ambos circuitos es la protección por regulación de voltaje. La fuente de alimentación DC de 5v que está alimentando nuestros integrados es una fuente lineal regulada. La entrada de este circuito regulador es de 7v y a pesar de esto se tienen 5v a la salida. Se coloca un LED en serie con una resistencia para detectar que la regulación se está llevando a cabo y el circuio está encendido. La regulación de tensión permite que la alimentación del circuito se mantenga invariante ante cambios en la entrada o en el lado de la carga, sirviendo de protección al circuito. En la figura 4 se ve la circuitería utilizada para montar la fuente regulada.

![Figura 4.](https://github.com/miguelangel2801/EC3882-Primer-Proyecto/blob/master/Imagenes/im3.png)
Figura 4.
 

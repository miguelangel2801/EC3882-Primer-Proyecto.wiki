## Interfaz del Usuario

La interfaz tiene la función de mostrar la señal cual un osciloscopio digital, además provee al usuario de algunas funcionalidades que permiten obtener mejores mediciones o un mejor análisis de lo que aparece en pantalla. La interfaz consiste enun program de Processing 3 que tiene dos funciones básicas procesar los datos y crear un entorno gráfico con funcionalidades que permita la observación y el análisis de las señales. La elección de este lenguaje está motivada en la versatilidad del software, sus multiples usos en aplicaciones en electrónica e ingeniería y el hecho de ser un software de código abierto. 

El diseño del software parte de las dos funciones básicas que este debe cumplir: La de procesar los datos y la de crear funcionalidad. En la figura 1 se ve un esquema que describe el funcionamiento del programa.

![Figura 1.](https://github.com/miguelangel2801/EC3882-Primer-Proyecto/blob/master/Imagenes/im5.png)

Figura 1.

Al ser enviados por puerto serial, es necesario solicitarle al programa que lea el puerto cada vez que haya información disponible en él, esto se logra utilizando la librería _Serial_ de Processing. La velocidad de recepción debe ajustarse a 115200 Baudios que es la que se está utilizando para enviar los datos.

El programa almacena 1000 mensajes en un arreglo tipo _Byte_ con el fin de tener mil puntos disponibles para graficar en la pantalla. En este arreglo están almancenada la información que contiene cada mensaje, es decir, la información de los cuatro canales más la información de control del protocolo usado.

Una vez disponible el arreglo de paquetes, se procede a hacer el desempaquetado y a separar la información en nuevos respectivos arreglos, ahora de tipo entero, donde se guardarán los niveles de la señal digital. Los datos que se grafican no son exactamente los niveles obtenidos por el ADC sino que son reescalados para ser ajustados a los valores de los pixeles en la pantalla. Con los datos reescalados se procede a recorrer el arreglo para graficar en pantalla la señal, sin embargo antes de esto, se verifica qué escalas de tiempo y amplitud están están establecidas así como también el resto de las funcionalidades que están determinadas por el número de veces que se presione un botón. Los botones se muestran en la figura 2, junto con el resto de la interfaz.

![Figura 3.](https://github.com/miguelangel2801/EC3882-Primer-Proyecto/blob/master/Imagenes/im4.png)

Figura 2.

Los botones Volt/div y Sec/div permiten el cambio de las escalas y las configura según el número de veces que se presionen. Finalmente una vez que se verifican las condiciones se imprimie el arreglo completo y se vuelve a repetir el ciclo leyendo datos nuevamente del puerto serial, de esta manera lo que se ve en pantalla son fotos de lo que es la señal en un momento determinado.

Cabe aclarar que las funciones encargadas de generar la interfaz gráfica se ejecutan el _Setup_ la cual es una función reservada y obligatoria en todo Sketch de Processing y que se ejecuta una vez cada vez que se corre el programa. Por otro lado el proceso de lectura y graficación se realiza en el _Draw_ que es una función que se ejecuta infinitamente mientras dure la corrida.

La interfaz cuenta con 7 botones, un grid, y dos campos de texto donde se informa al usuario que escala de amplitud y tiempo está observando en la pantalla. Cada señal aparece en la pantalla con un color diferente y se puede lograr ver todas, ninguna o varias señales en la pantalla según se desee. El botón de Stop detiene la graficación y permite observar la señal capturada en el momento, luego es borrada y se reinicia el ciclo de lectura.

En la figura 3 se aprecia una señal representada en la escala vertical de 1V y en la escala horizontal 0.1s.

![](https://github.com/miguelangel2801/EC3882-Primer-Proyecto/blob/master/Imagenes/ima2.jpg)

Figura 3.

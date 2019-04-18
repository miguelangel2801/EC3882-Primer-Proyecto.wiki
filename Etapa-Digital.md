# **Etapa Digital**
## DEMOQE

Para realizar la lectura de las señales analógicas y digitales, para hacer las conversiones A/D pertinentes usamos una tarjeta de desarrollo de Freescale, el DEMOQE128, el cual trabaja con el procesador MC9S08QE128, al ser de Freescale, se usa la interfaz de programación CodeWarrior, el código está escrito en C.

El esquema de funcionamiento del código es el siguiente: 

![](https://github.com/miguelangel2801/EC3882-Primer-Proyecto/blob/master/Imagenes/Ciclo%20digital.jpg)

En la etapa de Lectura, se toman las señales de los canales analógicos, se digitalizan a 12 bits y luego los canales digitales.

En la etapa de almacenamiento, se guardan todas estas lecturas, cada una en una variable.

En acondicionamiento se manipulan las variables para que las mismas tengan el formato requerido por el protocolo de comunicación.

Se envían por puerto serial a razón de 115200 Baudios.

Se espera, ya que se debe muestrear a razón de 2kHz, o 0.5ms por muestra, por lo que se debe esperar el tiempo necesario para volver a realizar el ciclo.
Dado que lo que se desea finalmente es mostrar datos provenientes, en nuestro caso, del generador de funciones, a través de la interfaz, hemos dividido el proyecto en tres etapas, que son las que corresponden al trayecto que hace la data:

* Etapa Analógica
* Etapa Digital
* Interfaz del Usuario

Con esto se pretende agilizar las tareas y distribuir el trabajo, paralelizando actividades entre los miembros del grupo. 

La **primera etapa** es eminentemente analógica y tiene la tarea de recibir la señal que será mostrada finalmente en pantalla, es decir, la etapa analógica consta de 4 canales de adquisición para acondicionar la señal de entrada y prepararla para pasarla a la tarjeta DEMOQE. Por este motivo, la primera etapa también incorpora dos tipos de protección: protección en la entrada y en la salida, de esta manera se evitar dañar el microcontrolador. 

La **segunda etapa** comprende al microcontrolador, utilizado para convertir los datos analógicos en digitales e interpretar los estados binarios de las señales provenientes de los canales digitales. La conversión se hace con el ADC de 12 bits (aunque también se puede programar para que la conversión se haga hasta 16 bits) que posee el microcontrolador. Además de recibir los datos, se utilizará el DEMO para empaquetar los datos y enviarlo según un protocolo de comunicación a través del puerto serial. 

El protocolo de comunicación que hemos decidido es un mensaje de 4 bytes. Donde cada mensaje tiene la siguiente estructura:


Los datos que salen por puerto serial hacia la PC son tomados por un programa de Processing. Este programa constituye la **tercera etapa**. Aquí se realiza el desempaquetado de la información proveniente del microcontrolador y que adaptada para ser mostrada en la pantalla. El programa no solo realiza la tarea de desempaquetar sino también la de generar una interfaz con la que el usuario pueda interactuar y disponer de cierta funcionalidad. 

En las siguientes secciones se hace una descripción al detalle de las consideraciones de diseño de hardware, software y su implementación.

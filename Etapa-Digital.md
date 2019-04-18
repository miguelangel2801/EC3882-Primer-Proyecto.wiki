# **Etapa Digital**
## DEMOQE

Para realizar la lectura de las señales analógicas y digitales, para hacer las conversiones A/D pertinentes usamos una tarjeta de desarrollo de Freescale, el DEMOQE128, el cual trabaja con el procesador MC9S08QE128, al ser de Freescale, se usa la interfaz de programación CodeWarrior, el código está escrito en C. Usando la herramienta Processor Expert de CodeWarrior, la cual permite con unos pocos clicks acondicionar los perifericos del microcontrolador y la tarjeta de desarrollo según las condiciones necesarias para la aplicación que se desea darles, además posee una serie de funciones preestablecidas de mucha utilidad.

El esquema de funcionamiento del código es el siguiente: 

![](https://github.com/miguelangel2801/EC3882-Primer-Proyecto/blob/master/Imagenes/Ciclo%20digital.jpg)

En la etapa de Lectura, se toman las señales de los canales analógicos, se digitalizan a 12 bits y luego los canales digitales.
Para la lectura de Canales Analógicos usamos: 

```c
    int leerADC12_00(int var){//Leo el ADC y lo mando a una variable de 12bits
	char error;
	AD1_Measure(TRUE);
	do{
	error=AD1_GetChanValue(0,&var);
	}while(error!=ERR_OK);
	return var;
    }
```
Para la lectura de Canales digitales usamos simplemente:

```c
    dig=Bit2_GetVal();
```
En la etapa de almacenamiento, se guardan todas estas lecturas, cada una en una variable.

En acondicionamiento se manipulan las variables para que las mismas tengan el formato requerido por el protocolo de comunicación.

Se envían por puerto serial a razón de 115200 Baudios.

Se espera, ya que se debe muestrear a razón de 2kHz, o 0.5ms por muestra, por lo que se debe esperar el tiempo necesario para volver a realizar el ciclo.
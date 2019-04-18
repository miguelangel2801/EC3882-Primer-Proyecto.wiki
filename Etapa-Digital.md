# **Etapa Digital**
## DEMOQE

Para realizar la lectura de las señales analógicas y digitales, para hacer las conversiones A/D pertinentes usamos una tarjeta de desarrollo de Freescale, el DEMOQE128, el cual trabaja con el procesador MC9S08QE128, al ser de Freescale, se usa la interfaz de programación CodeWarrior, el código está escrito en C. Usando la herramienta Processor Expert de CodeWarrior, la cual permite con unos pocos clicks acondicionar los perifericos del microcontrolador y la tarjeta de desarrollo según las condiciones necesarias para la aplicación que se desea darles, además posee una serie de funciones preestablecidas de mucha utilidad.

El esquema de funcionamiento del código es el siguiente: 

![](https://github.com/miguelangel2801/EC3882-Primer-Proyecto/blob/master/Imagenes/Ciclo%20digital.jpg)

En la etapa de Lectura, se toman las señales de los canales analógicos, se digitalizan a 12 bits y luego los canales digitales.
Para la lectura de Canales Analógicos usamos: 

![](https://github.com/miguelangel2801/EC3882-Primer-Proyecto/blob/master/Imagenes/ADC.JPG)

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

Para los canales analógicos que son 12 bits, los tenemos que "picar" en dos partes de 6 bits cada una, para lo que utilizamos las siguientes funciones:

```c
char mitadSUP(int entrada){ //Pico el int donde está almacenado la lectura del ADC y me quedo
							//Sólo con la mitad superior (6bits más significativos)
	int aux;
	aux=entrada;
	aux=aux>>6;
	aux=aux & 0b00111111;
	return aux;
	}
char mitadINF(int entrada){ //Pico el int donde está almacenado la lectura del ADC y me quedo
							//Sólo con la mitad inferior (6bits menos significativos)
	int aux;
	aux=entrada;
	//aux=aux>>4;		
	aux=aux & 0b00111111;
	return aux;
	}
```

Luego Llenamos un primer arreglo llamado array:

```c
void llenararreglo(int var){ //Solo llena parte analógica.
	var=leerADC12_00(var);        //Leo canal 1
	array[0]=mitadSUP(var);       //Inicio de mensaje tipo 00111111 PRIMER BYTE
	array[1]=mitadINF(var);	      //Inicio de SEGUNDO BYTE tipo 10111111
	var=leerADC12_01(var);        //Leo canal 2
	array[2]=mitadSUP(var);       //Inicio de TERCER BYTE tipo 10111111
	array[3]=mitadINF(var);	      //Inicio de CUARTO BYTE tipo 10111111
	
}
```

Terminamos de acondicionar la trama agregando los canales digitales:

```c
void acondicionartrama1(char array[]){	//Prepara el arreglo para ser enviado cumpliendo el 
        array[1]=array[1]+0b10000000;  //Pone el bit más significativo en 1 para el segundo byte del mensaje
	dig=Bit2_GetVal();             //Leo el canal digital 1
		if(dig!=1){
			lectura0=0;
		}else lectura0=0b01000000; 
	array[1]=array[1]+lectura0;    //Agrego la lectura del canal al arreglo
	array[2]=array[2]+0b10000000;  //Pone el bit más significativo en 1 para el tercer byte del mensaje
	dig=Bit3_GetVal();
		if(dig!=1){
			lectura0=0;
		}else lectura0=0b01000000;
	array[2]=array[2]+lectura0;   //Agrego la lectura del canal al arreglo
	array[3]=array[3]+0b10000000; //Pone el bit más significativo en 1 para el cuarto byte del mensaje
}

```


Se envían por puerto serial a razón de 115200 Baudios.

![](https://github.com/miguelangel2801/EC3882-Primer-Proyecto/blob/master/Imagenes/Serial.JPG)

```c 
AS1_SendBlock(array,4,puntblock);
```

Se espera, ya que se debe muestrear a razón de 2kHz, o 0.5ms por muestra, por lo que se debe esperar el tiempo necesario para volver a realizar el ciclo.

![](https://github.com/miguelangel2801/EC3882-Primer-Proyecto/blob/master/Imagenes/Interrupcion.JPG)

Esta configuración activa una interrupción cada 0.5ms que realiza el proceso de lectura, almacenamiento, acondicionado y envío de los cuatro canales.
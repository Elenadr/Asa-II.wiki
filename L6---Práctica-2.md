# Ejercicio 1
1. Escribe un programa que almacene, en tiempo de compilación, las siguientes tres cadenas en el segmento de datos: "Cadena 1", "Cadena 2" y "Cadena 3" 
```assembly
# -- Escribe un programa que almacene, en tiempo de compilación, las siguientes tres cadenas en el segmento de datos: 
#-- "Cadena 1", "Cadena 2" y "Cadena 3"

	.data 
	.string "Cadena 1"
	.string "Cadena 2"
	.string "Cadena 3"
```

1. ¿Cual es el contenido de la segunda palabra del segmento de datos, en ASCII?
Hexadecimal --> 0x312616e
ASCII --> 1 an
1. ¿Cuántos bytes del segmento de datos se están usando?
27, bytes, contando los /0
1. Completa la siguiente tabla, poniendo en la izquierda las direcciones y en la derecha los caracteres almacenados en cada dirección. Debe tener tantas filas como bytes almacenados en el segmento de datos

|   Dirección | Carácter |
| ----------- | ---------|
| 0x10010000 |'C'|
| 0x10010001 |'a'| 
| 0x10010002 |'d'|
| 0x10010003 |'e'|
| 0x10010004 |'n'|
| 0x10010005 |'a'|
| 0x10010006 |' '|
| 0x10010007 |'1'|
| 0x10010008 |'\0'|
| 0x10010009 |'C'|
| 0x1001000A |'a'| 
| 0x1001000B |'d'|
| 0x1001000C |'e'|
| 0x1001000D |'n'|
| 0x1001000E |'a'|
| 0x1001000F |' '|
| 0x10010010 |'2'|
| 0x10010011 |'\0'|
| 0x10010012 |'C'|
| 0x10010013 |'a'| 
| 0x10010014 |'d'|
| 0x10010015 |'e'|
| 0x10010016 |'n'|
| 0x10010017 |'a'|
| 0x10010018 |' '|
| 0x10010019 |'3'|
| 0x1001001A |'\0'|

# Ejercicio 2
Escribe un programa que defina las dos cadenas siguientes: "Hola\n" y "Adios\n" en tiempo de compilación, y que las imprima por la consola, de manera independiente (primero una cadena y luego la otra)
```assembly
#-- Escribe un programa que defina las dos cadenas siguientes: "Hola\n" y "Adios\n" en tiempo de compilación, 
#-- y que las imprima por la consola, de manera independiente (primero una cadena y luego la otra)

	#-- Codigo de los servicios del Sistema Operativo
	.include "servicios.asm"
	.data
	
	#-- Definimos las cadenas en
	#-- tiempo de compilacion
cad1: 	.string "Hola\n"
cad2:	.string "Adios\n"
	
	
	.text
	
	#------ Imprimir la primera cadena
	
	#-- Situar en a0 la direccion de la cadena
	la a0, cad1
	
	#-- Imprimir la primera cadena
	li a7, PRINT_STRING
	ecall 
	#-- Imprimir la segunda cadena
	la a0, cad2
	li a7, PRINT_STRING
	ecall 
	#-- Terminar
	li a7, EXIT
	ecall
```


# Ejercicio 3
Escribe un programa que realice la suma de dos números enteros que se piden al usuario. El programa imprimirá el mensaje correspondiente en cada momento, informando al usuario de lo que debe hacer: "Introduce primer numero", "Introduce el segundo numero", y "La suma es: "
En esta animación se muestra un ejemplo de funcionamiento del programa pedido


![](https://raw.githubusercontent.com/myTeachingURJC/2019-20-LAB-AO/master/wiki/L06/Ejercicios-01.gif)

```assembly
#-- Escribe un programa que realice la suma de dos números enteros que se piden al usuario. 
#-- El programa imprimirá el mensaje correspondiente en cada momento, informando al usuario de lo que debe hacer: 
#-- "Introduce primer numero", "Introduce el segundo numero", y "La suma es: "


	#-- Codigo de los servicios del Sistema Operativo
	.include "servicios.asm"

	.data
	
	#-- Reserva de espacio para una cadena
cad1:	.string "Introduce primer numero"
cad2: 	.string "Introduce el segundo numero"
cad3:	.string "La suma es: "

	
	.text
	
	#------ Imprimir mensaje para pedir el primer numero
	
	#-- Situar en a0 la direccion de la cadena
	la a0, cad1
	
	#-- Imprimir la cadena
	li a7, PRINT_STRING
	ecall 
	#-- Leer numero
	li a7, READ_INT
	ecall
	# -- Mover el numeor a regstro t1 para guardarlo
	mv t1, a0
	
	#------ Imprimir mensaje para pedir el segundo numero
	#-- Imprimir la cadena
	la a0, cad2
	li a7, PRINT_STRING
	ecall 
	li a7, READ_INT
	ecall
	# -- Mover el numeor a regstro t2 para guardarlo
	mv t2, a0
	
	#-- Hacer la suma en un nuevo registro t3
	#-- Calcular la suma en t3
	add t3, t1, t2
	
	#--- Imprimir resultado
	la a0, cad3
	li a7, PRINT_STRING
	ecall
	#-- Sacar por pantalla el esultado
	li a7, PRINT_INT
	mv a0, t3
	ecall
	
	#-- Terminar
	li a7, EXIT
	ecall 
```

Ejemplo de ejecucion:
![](https://raw.githubusercontent.com/Elenadr/Asa-II/main/L6/Captura%20de%20pantalla%202021-10-25%20a%20las%2012.52.41.png)


# Ejercicio 4
1. Escribe un programa que saque un mensaje pidiendo al usuario que entre un texto: "Introduce un texto: ", el usuario lo introduce y se almacena en una cadena en memoria. A continuación se escribe el mensaje "Esto es lo que has escrito: ". En la siguiente línea debe aparecer el texto introducido por el usuario

En esta animación se muestra un ejemplo:

![](https://raw.githubusercontent.com/myTeachingURJC/2019-20-LAB-AO/master/wiki/L06/Ejercicios-02.gif)


Reserva en memoria 1024 bytes para el almacenamiento de esta cadena, definida en tiempo de ejecución

```assembly
#--  Escribe un programa que saque un mensaje pidiendo al usuario que entre un texto: 
#-- "Introduce un texto: ", el usuario lo introduce y se almacena en una cadena en memoria. 
#--A continuación se escribe el mensaje "Esto es lo que has escrito: ". 
#-- En la siguiente línea debe aparecer el texto introducido por el usuario


	#-- Codigo de los servicios del Sistema Operativo
	.include "servicios.asm"
	#-- Tamaño máximo del texto
	
	.data
	
	#-- Reserva de espacio para una cadena
cad1:	.string "Introduce un texto: "
cad2: 	.string "Esto es lo que has escrito: "

text:	.space MAX
	.text
	
	#------ Imprimir mensaje para pedir el primer numero
	#-- Situar en a0 la direccion de la cadena
	la a0, cad1
	
	#-- Imprimir la cadena
	li a7, PRINT_STRING
	ecall 
	#-- Leer numero
	#-- Longitud máxima de la cadena
	li a1, MAX
	li a7, READ_STRING
	ecall
	# -- Mover el STRING a regstro t1 para guardarlo
	mv t1, a0
		
	#--- Imprimir resultado
	la a0, cad2
	li a7, PRINT_STRING
	ecall
	#-- Sacar por pantalla el esultado
	li a7, PRINT_STRING
	mv a0, t1
	ecall
	
	#-- Terminar
	li a7, EXIT
	ecall 
```
Ejemplo:
![](https://raw.githubusercontent.com/Elenadr/Asa-II/main/L6/Captura%20de%20pantalla%202021-10-25%20a%20las%2013.01.04.png)
2. Una vez que te funcione, pruébalo con la siguiente cadena: "Busca el caracter X" (introdúcelo sin las comillas). ¿En qué dirección está almacenado el carácter X?
0x10010045. 


# Ejercicio 5
Analiza el siguiente programa y responde a las preguntas. El código lo ha hecho una persona que no ha puesto ningún comentario, por lo que no está claro cuál es el propósito del código
```assembly
	.data
	
	.string "1234"
v1:	.byte 0xAA
	.byte 0xBB
	.byte 0xCC
	.byte 0xDD
	
	.text
	
	la t0, v1
	lw t1, 0(t0)
	
	li a7,10
	ecall
```
1. ¿Cual es el tamaño total en bytes de los datos almacenados en el segmento de datos?
1. ¿Cuántas palabras del segmento de datos se están usando?
1. ¿Cuales son los bytes almacenados?
1. Ejecuta el programa. ¿Qué ocurre?
1. Soluciona el error, pero sólo modificando el segmento de datos
1. A partir del código original, soluciona el error pero sólo modificando el segmento de código

# Ejercicio 6
Escribe un programa en el que se defina la cadena "Hola\n" en tiempo de compilación. El programa la imprimirá en la consola. A continuación accederá a memoria y cambiará el carácter 'a' por una 'i', e imprimirá la nueva cadena. Al ejecutar el programa, en la consola deberá aparecer lo siguiente:
```
Hola
Holi
```
# Ejercicio 7
Escribir un programa para hacer un cifrado simple de la cadena definida en tiempo de compilación "Hola\n". Primero se imprime el mensaje original: "Hola". A continuación se incrementan los 4 caracteres en una unidad 1 (sin hacer bucles, porque todavía no sabemos). Finalmente se imprime la cadena resultante, que ya está cifrada. En la consola deberá aparecer:
```
Hola
Ipmb
```
Para incrementar cada carácter hay que cargarlo en un registro, sumarle una unidad, y volverlo a guardar en su posición

# Ejercicio 8
Escribir un programa que defina tres variales en la memoria, en este orden. Primero una palabra (v1), después una media palabra (v2) y finalmente un byte (v3). Deben estar inicializados con los valores 0xCADACAFE, 0xBACA y 0xEA respectivamente. El programa deberá incrementar en una unidad cada una de estas variables, y terminar

# Ejercicio 9
En este ejemplo vamos a manejar los dos displays de 7 segmentos: el derecho y el izquierdo. Escribir un programa que defina dos contadores, uno inicializado a 0 y otro inicializado a 1. Los valores de estos contadores se escribirán en los puertos de salida del display derecho y el izquierdo, respectivamente (recordar que son bytes). Luego se incrementan los contadores y se repite en un bucle infinito.
Para probarlo, bien bajar la velocidad de ejecución o bien colocar un breakpoint y ejecutar con el play. En los dos displays veremos ciertos segmentos encendidos y ciertos apagados.

# Ejercicio 10
Escribe un programa para leer el código de cualquiera de las teclas de la primera fila del teclado hexadecimal. Este código se debe escribir en el puerto de salida del display de 7 segmentos izquierdo. Meterlo en un bucle infinito para que esta operación se realiza todo el tiempo.
No olvidar probarlo a baja velocidad, para que se refresque el teclado y el display


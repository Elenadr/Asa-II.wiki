# Ejercicio 1
Escribe un programa que almacene, en tiempo de compilación, las siguientes tres cadenas en el segmento de datos: "Cadena 1", "Cadena 2" y "Cadena 3" 
* ¿Cual es el contenido de la segunda palabra del segmento de datos, en ASCII?
* ¿Cuántos bytes del segmento de datos se están usando?
* Completa la siguiente tabla, poniendo en la izquierda las direcciones y en la derecha los caracteres almacenados en cada dirección. Debe tener tantas filas como bytes almacenados en el segmento de datos

# Ejercicio 2
Escribe un programa que defina las dos cadenas siguientes: "Hola\n" y "Adios\n" en tiempo de compilación, y que las imprima por la consola, de manera independiente (primero una cadena y luego la otra)

# Ejercicio 3
Escribe un programa que realice la suma de dos números enteros que se piden al usuario. El programa imprimirá el mensaje correspondiente en cada momento, informando al usuario de lo que debe hacer: "Introduce primer numero", "Introduce el segundo numero", y "La suma es: "
En esta animación se muestra un ejemplo de funcionamiento del programa pedido


![](https://raw.githubusercontent.com/myTeachingURJC/2019-20-LAB-AO/master/wiki/L06/Ejercicios-01.gif)

# Ejercicio 4
1. Escribe un programa que saque un mensaje pidiendo al usuario que entre un texto: "Introduce un texto: ", el usuario lo introduce y se almacena en una cadena en memoria. A continuación se escribe el mensaje "Esto es lo que has escrito: ". En la siguiente línea debe aparecer el texto introducido por el usuario

En esta animación se muestra un ejemplo:

![](https://raw.githubusercontent.com/myTeachingURJC/2019-20-LAB-AO/master/wiki/L06/Ejercicios-02.gif)


Reserva en memoria 1024 bytes para el almacenamiento de esta cadena, definida en tiempo de ejecución

2. Una vez que te funcione, pruébalo con la siguiente cadena: "Busca el caracter X" (introdúcelo sin las comillas). ¿En qué dirección está almacenado el carácter X?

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

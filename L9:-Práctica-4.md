Los conceptos de subrutina y programa principal son muy importantes. Sólo se llega a comprenderlos correctamente haciendo ejericicios, y practicando mucho. Lo mismo con el convenio de uso de los registros. Recuerda: No los puedes usar de cualquier manera. Y es fácil violar estas reglas si no se han practicado mucho
# Ejercicio 1

    Se tiene este programa principal que imprime en la consola dos mensajes: Uno para indicar que comienza el programa y otro para saludar. Crea una subrutina llamada saludar, que se encargue de imprimir el mensaje del saludo. El programa principal debe imprimir el primer mensaje, llamar a la subrutina saludar para imprimir el segundo mensaje (el saludo) y terminar. Implementar la subrutina en el mismo fichero que el programa principal, con su punto de entrada después del punto de salida del programa principal
```assembly
	
	    .data
msg_main:   .string "Comienza el programa principal\n"
msg_saludo: .string "Hola!\n"	
	
	.text
	
	#----- PROGRAMA PRINCIPAL ----------------
	
	#-- Imprimir mensaje desde programa principal
	la a0, msg_main
	li a7, PRINT_STRING
	ecall
	
	#-- Saludar
	la a0, msg_saludo
	li a7, PRINT_STRING
	ecall
	
	#-- Terminar (Punto de salida)
	li a7, EXIT
	ecall
	#-----------------------------------------
```

    Modificar la implementación para que el programa principal se encuentre en un fichero: Ej1-main1.s y la función saludar en otro: saludar.s. Ejecutarlo y comprobar que el funcionamiento es igual. Ambos ficheros tiene que tener las direcivas .text y .data para indicar al ensamblador qué es código y qué son datos (dado que ambas partes tienen tanto código como datos)

    Modificar el programa principal para que llame a la función saludar 2 veces y nos aparezca el saludo dos veces por tanto (no usar bucle, sino simplemente llamar a la función dos veces seguidas)
![](https://github.com/myTeachingURJC/2019-20-LAB-AO/raw/master/wiki/L09/Ej01-3.png)

# Ejercicio 2

Escribe un programa que pida al usuario un número entero, al que llamaremos x. A continuación el programa imprimirán una lína con x caracteres '*' (asteriscos). Así, si se introduce el 10, el programa imprimirá la cadena: "**********"

Este programa debe llamar a la subrutina línea(x) que recibe como entrada el parámetro x (número de asteriscos a imprimir) y no devuelve nada. El programa principal pide el número de caracteres al usuario, llama a la función linea y termina

Tanto el programa principal como la subrutina deben estar en ficheros separados

En esta animación lo puedes ver en funcionamiento. Se ha ejecutado 2 veces, con valores distintos
![](https://github.com/myTeachingURJC/2019-20-LAB-AO/raw/master/wiki/L09/Ej02-1.gif)

# Ejercicio 3

Modificar el programa anterior, tanto el principal como la subrutina línea para que ahora la función línea admita dos parámetros: car y x, siendo car el carácter a repetir y x el número de repeticiones:

Este sería el propotitpo de la nueva función:

    void linea (char car, int x) El primer argumento es un carácter y el segundo un entero. La función No devuelve nada

El programa principal deberá pedir al usuario que introduzca el carácter y la cantidad, y luego invocar a la función linea con ellos
![](https://github.com/myTeachingURJC/2019-20-LAB-AO/raw/master/wiki/L09/Ej03-1.gif)

# Ejercicio 4

Escribe un programa para pedir al usuario una cadena y calcular su longitud. El programa principal pide la cadena al usuario, llama a la función len, que es la encargada de calcular la longitud, y se imprime su valor en la consola

La función len tiene como primer argumento el puntero a la cadena a calcular su longitud y devuelve dicha longitud. El prototipo de la función es:

    int len(*cad)

Tanto el programa principal como la subrutina deben estar en ficheros separados

En esta animación se muestra en funcionamiento
![](https://github.com/myTeachingURJC/2019-20-LAB-AO/raw/master/wiki/L09/Ej04-1.gif)

# Ejercicio 5

Escribir la subrutina count que cuenta el número de veces que aparece un cierto carácter en la cadena. Su primer argumento es el puntero a la cadena introducida por el usuario y el segundo el carácter a contador. El prototipo es:

    int count(*cad, car)

Esta subrutina debe estar en su propio fichero

Hacer un programa principal en un fichero separado que pida al usuario una cadena, y que indique la cantidad de caracteres 'a' y 'e' que hay en ella. Para hacerlo, deberá llamar dos veces a la subrutina count

En esta animación el programa se ejecuta dos veces, para ver su funcionamiento
![](https://github.com/myTeachingURJC/2019-20-LAB-AO/raw/master/wiki/L09/Ej05-1.gif)

# Ejercicio 6

Usando la función count del ejercicio 5 (en su propio fichero) y la función len del ejecicio 4 (también en su propio fichero), crear un programa principal (en otro fichero) que pida al usuario una cadena, imprima su longitud, y luego imprima el número de veces que aparece el carácter 'a' y 'e'
![](https://github.com/myTeachingURJC/2019-20-LAB-AO/raw/master/wiki/L09/Ej06-1.gif)

# Ejercicio 7

Escribir la función palindromo que tiene un parámetro de entrada con el puntero a la cadena a analizar y devuelve un 1 si es un palíndromo y un 0 si NO lo es. Prototipo:

    int palindromo(*cad)

Escribir la subrutina en un fichero separado

Escribe un programa principal para probar la función palindromo, que pida al usuario una cadena e imprima un mensaje indicando si es o no un palíndromo. Esto se repite en un bucle hasta que el usuario introduzca una cadena vacía (pulsando Enter). En ese momento terminará. La cadena vacía se caracteriza porque su primer elemento es el carácter '\n'

En esta animación se muestra en funcionamiento. Se introduce las palabras "hola" y "rotor". La tercera vez se introduce la cadena vacía y el programa finaliza
![](https://github.com/myTeachingURJC/2019-20-LAB-AO/raw/master/wiki/L09/Ej07-1.gif)

# Ejercicio 8

Escribir la función cifrar, cuyo primer parámetro es el puntero a una cadena y el segundo el número K a incrementar cada carácter para realizar el cifrado. Deberá estar en su propio fichero. El prototipo de la función es:

    void cifrar(*cad, k)

Hacer un programa principal que pida al usuario una cadena, llame a la función cifrar, imprima la cadena cifrada y finalice. Deberá estar en un fichero separado
![](https://raw.githubusercontent.com/myTeachingURJC/2019-20-LAB-AO/master/wiki/L08/Ej08-1.gif)

# Ejercicio 9

Escribir la función upper, cuyo primer parámetro es el puntero a una cadena y no devuelve nada. Se encarga de pasar la cadena a mayúsculas. Los caracteres que no sean 'a'-'z' se dejan igual. Deberá estar en un fichero separado. El prototipo de la función es:

    void upper(*cad)

Hacer un programa principal que pida al usuario una cadena, llame a la función upper, imprima la cadena en mayúsculas y finalice. Deberá estar en un fichero separado
![](https://raw.githubusercontent.com/myTeachingURJC/2019-20-LAB-AO/master/wiki/L08/Ej09-1.gif)

# Ejercicio 10

Escribir la función atoi, a la que se le pasa como parámetro el puntero a la cadena, que convierte a número y lo devuelve. Supondremos que la cadena es correcta, y que está formada sólo por los caracteres '0' - '9' (No se hará control de errores). Deberá estar en un fichero separado. El prototipo de la función es:

    int atoi(*cad)

Hacer un programa principal que pida al usuario una cadena, llame a la función atoi, imprima el número y finalice. Deberá estar en un fichero separado
![](https://raw.githubusercontent.com/myTeachingURJC/2019-20-LAB-AO/master/wiki/L08/Ej05-1.gif)


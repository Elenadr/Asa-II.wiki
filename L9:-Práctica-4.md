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
* Ejer1-main.s
```assembly
	
	    .data
msg_main:   .string "Comienza el programa principal\n"
	
	
        .include "servicios.s"

	.text
	
	#----- PROGRAMA PRINCIPAL ----------------
	
	#-- Imprimir mensaje desde programa principal
	la a0, msg_main
	li a7, PRINT_STRING
	ecall
	
	#-- LLamar a la subrutina
	jal saludar
	jal saludar
	#-- Terminar (Punto de salida)
	li a7, EXIT
	ecall
	#-----------------------------------------

```
* saludar.s

```assembly
	.include "servicios.s"
	.globl saludar
	.data
msg_saludo: .string "Hola!\n"
	.text
#---- SUBRUTINA: saludar()
saludar:

        #-- Saludar
	la a0, msg_saludo
	li a7, PRINT_STRING
	ecall

	#-- Punto salida
	ret
	

```
# Ejercicio 2

Escribe un programa que pida al usuario un número entero, al que llamaremos x. A continuación el programa imprimirán una lína con x caracteres '*' (asteriscos). Así, si se introduce el 10, el programa imprimirá la cadena: "**********"

Este programa debe llamar a la subrutina línea(x) que recibe como entrada el parámetro x (número de asteriscos a imprimir) y no devuelve nada. El programa principal pide el número de caracteres al usuario, llama a la función linea y termina

Tanto el programa principal como la subrutina deben estar en ficheros separados

En esta animación lo puedes ver en funcionamiento. Se ha ejecutado 2 veces, con valores distintos
![](https://github.com/myTeachingURJC/2019-20-LAB-AO/raw/master/wiki/L09/Ej02-1.gif)

 * Ejer2.asm

```assembly
#-- Programa principal

		
	    .data
msg_main:   .string "\nIntroduce el número de asteriscos: "
	
	
        .include "servicios.s"

	.text
	
	#----- PROGRAMA PRINCIPAL ----------------
	
	#-- Imprimir mensaje desde programa principal
	la a0, msg_main
	li a7, PRINT_STRING
	ecall
	#-- LEER NUMERO
	li a7, READ_INT
	ecall
	
	#-- LLamar a la subrutina
	#-- llAMAR A la funcion linea pasandole como parametro a0
	jal linea

	
	
	#-- Terminar (Punto de salida)
	li a7, EXIT
	ecall
	#-----------------------------------------

```

* linea.s

```assembly
#-- Función linea
#-- Entrada
#--  a0: Número de asteriscos a imprimir
#-- Salida:
#-- Ninguno
#------------------------------------------------
	.include "servicios.s"
	.globl linea
	.text
	
linea:
	#-- IMrimir una línea de asteriscos
	#-- de longitud n
	
	#-- t0. va a ser mi contador de asteriscos
	mv t0,a0
bucle:	
	#-- Si t0==0 terminar
	beqz t0, fin
	#Quedan asteriscos por impriir
	li a0, '*'
	li a7, PRINT_CHAR
	ecall
	#Qued uno menos por imprimir
	addi t0, t0, -1
	b bucle
fin:	
	#-qz - Punro de salida
	ret

```

# Ejercicio 3

Modificar el programa anterior, tanto el principal como la subrutina línea para que ahora la función línea admita dos parámetros: car y x, siendo car el carácter a repetir y x el número de repeticiones:

Este sería el propotitpo de la nueva función:

    void linea (char car, int x) El primer argumento es un carácter y el segundo un entero. La función No devuelve nada

El programa principal deberá pedir al usuario que introduzca el carácter y la cantidad, y luego invocar a la función linea con ellos
![](https://github.com/myTeachingURJC/2019-20-LAB-AO/raw/master/wiki/L09/Ej03-1.gif)

 * Ejer3.asm

```assembly
#-- Función linea (car,x)
#-- Entrada
#--  a0: Caracter a imprimir
#--  a1: Número de asteriscos a imprimir
#-- Salida:
#-- Ninguno
#------------------------------------------------
	.include "servicios.s"
	.globl linea3
	.text
	
linea3:
	#-- IMrimir una línea de asteriscos
	#-- de longitud n
	
	mv t0, a0
	#-- t0. va a ser mi contador de asteriscos
	mv t1,a1
	
	
bucle:	
	#-- Si t1==0 terminar
	beqz t1, fin
	#Quedan asteriscos por impriir
	mv a0,t0
	li a7, PRINT_CHAR
	ecall
	#Qued uno menos por imprimir
	addi t1, t1, -1
	b bucle
fin:	
	#-qz - Punro de salida
	ret

```
 * linea3.s

```assembly
#-- Función linea (car,x)
#-- Entrada
#--  a0: Caracter a imprimir
#--  a1: Número de asteriscos a imprimir
#-- Salida:
#-- Ninguno
#------------------------------------------------
	.include "servicios.s"
	.globl linea3
	.text
	
linea3:
	#-- IMrimir una línea de asteriscos
	#-- de longitud n
	
	mv t0, a0
	#-- t0. va a ser mi contador de asteriscos
	mv t1,a1
	
	
bucle:	
	#-- Si t1==0 terminar
	beqz t1, fin
	#Quedan asteriscos por impriir
	mv a0,t0
	li a7, PRINT_CHAR
	ecall
	#Qued uno menos por imprimir
	addi t1, t1, -1
	b bucle
fin:	
	#-qz - Punro de salida
	ret
```
# Ejercicio 4

Escribe un programa para pedir al usuario una cadena y calcular su longitud. El programa principal pide la cadena al usuario, llama a la función len, que es la encargada de calcular la longitud, y se imprime su valor en la consola

La función len tiene como primer argumento el puntero a la cadena a calcular su longitud y devuelve dicha longitud. El prototipo de la función es:

    int len(*cad)

Tanto el programa principal como la subrutina deben estar en ficheros separados

En esta animación se muestra en funcionamiento
![](https://github.com/myTeachingURJC/2019-20-LAB-AO/raw/master/wiki/L09/Ej04-1.gif)

 * Ejer4.asm

```assembly
#-- Programa principal
#-- Escribe un programa para pedir al usuario una cadena y calcular su longitud. 
#--El programa principal pide la cadena al usuario, llama a la función len, que es la encargada de calcular la longitud, 
#--y se imprime su valor en la consola

	#-- Longitud maxima de la cadena
	.eqv MAX 1024
	    .data
msg1:   .string "\nIntroduce una cadena: "
msg2:   .string "\nLa longitud es: "
cad:	.space MAX
	
	
        .include "servicios.s"

	.text
	
	#----- PROGRAMA PRINCIPAL ----------------
	#-- Imprimir mensaje desde programa principal
	la a0, msg1
	li a7, PRINT_STRING
	ecall
	#-- LEER CADENA DE CARACTERES
	la a0, cad
	li a1, MAX
	li a7, READ_STRING
	ecall
	
	#-- llamar a la subrutina
	jal len
	
	#-- Imprimir mensaje desde programa principal
	la a0, msg2
	li a7, PRINT_STRING
	ecall
	
	# imprimir la longitud
	mv a0, t0
	li a7, PRINT_INT
	ecall
	
	#-- Terminar (Punto de salida)
	li a7, EXIT
	ecall
	#-----------------------------------------
```
 * len.s

```assembly
#-- Función len tiene como primer argumento el puntero a la cadena a calcular su longitud y devuelve dicha longitud. 
#--El prototipo de la función es:
#-- int len(*cad)
#-- Entrada
#--  a0: Puntero a la cadena a calcukar
#-- Salida:
#-- a0: Longitud de la cadena
#------------------------------------------------
	.include "servicios.s"
	.globl len
	.text
	
len:
	#-- Inicializar contador de caracteres
	li t0, 0
	
bucle:	
	#-- LEER caracyer de la cadena (t1)
	lb t1, 0(a0)
	
	#-- Si es '\n' terminar
	li t2, '\n'
	beq t1,t2, fin
	
	#-- Incrementar numero de caracteres
	addi t0, t0, 1
	# apuntar al siguiente caracter
	addi a0, a0, 1
	b bucle
fin:	
	# Devolcer el numero de caracteres
	mv a0, t0
	#-qz - Punro de salida
	ret

```

# Ejercicio 5

Escribir la subrutina count que cuenta el número de veces que aparece un cierto carácter en la cadena. Su primer argumento es el puntero a la cadena introducida por el usuario y el segundo el carácter a contador. El prototipo es:

    int count(*cad, car)

Esta subrutina debe estar en su propio fichero

Hacer un programa principal en un fichero separado que pida al usuario una cadena, y que indique la cantidad de caracteres 'a' y 'e' que hay en ella. Para hacerlo, deberá llamar dos veces a la subrutina count

En esta animación el programa se ejecuta dos veces, para ver su funcionamiento

![](https://github.com/myTeachingURJC/2019-20-LAB-AO/raw/master/wiki/L09/Ej05-1.gif)

 * Ejer5.asm

```assembly
#-- Programa principal
#-- Escribir la subrutina count que cuenta el número de veces que aparece un cierto carácter en la cadena. 
#-- Su primer argumento es el puntero a la cadena introducida por el usuario y el segundo el carácter a contador.
#--El programa principal pide la cadena al usuario, llama a la función len, que es la encargada de calcular la longitud, 
#--y se imprime su valor en la consola

	#-- Longitud maxima de la cadena
	.eqv MAX 1024
	    .data
msg1:   .string "\nIntroduce una cadena: "
msg2:   .string "\nNumero de caracteres 'a': "
msg3:   .string "\nNumero de caracteres 'e': "
cad:	.space MAX
	
	
        .include "servicios.s"

	.text
	
	#----- PROGRAMA PRINCIPAL ----------------
	#-- Imprimir mensaje desde programa principal
	la a0, msg1
	li a7, PRINT_STRING
	ecall
	#-- LEER CADENA DE CARACTERES
	la a0, cad
	li a1, MAX
	li a7, READ_STRING
	ecall
	
	#-- Almacenar el puntero a la cadena en s0
	#-- ¡OJO! ESTO ES MUY IMPORTANTE! Hay que almacenarlo en 
	#-- cualquiera de los registros estáticos s0-s11...
	#-- PERO NO PODEMOS USAR LOS TEMPORALES t0-t6
	mv s0, a0
	
	#-- Llamar a la funcion na = count(a0, 'a')
	li a1, 'a'
	jal count
		#-- El convenio de uso de registros especifica que tras la ejecucion
	#-- de una subrutina, los registros estáticos s0-s11 deben tener
	#-- el mismo valor que tenian antes de la llamada....
	#-- Sin embargo el valor de los temporales se debe considerar 
	#-- perdido. Por eso hemos almacendo el puntero de la cadena en S0
	
	#-- a0 Contiene el número de 'a'. Lo guardamos en t0
	mv t0, a0
	
	#-- Imprimir mensaje desde programa principal
	la a0, msg2
	li a7, PRINT_STRING
	ecall
	
	# imprimir la longitud
	mv a0, t0
	li a7, PRINT_INT
	ecall
	#-- Llamar a la función na =  count(a0, 'e')
	mv a0, s0
	li a1, 'e'
	jal count
	
	#-- a0 Contiene el número de 'e'. Lo guardamos en t0
	mv t0, a0
	#-- Imprimir mensaje desde programa principal 'e'
	la a0, msg3
	li a7, PRINT_STRING
	ecall
	
	# imprimir la longitud
	mv a0, t0
	li a7, PRINT_INT
	ecall
	#-- Terminar (Punto de salida)
	li a7, EXIT
	ecall
	#-----------------------------------------
```
 * count.s

```assembly
#-- Subrutina para contar el numero de veces que aparece un carácter
#-- int count(*cad, car)
#-- ENTRADAS:
#--    * a0: Puntero a la cadena
#--    * a1: Carácter a contador
#-- SALIDAS:	
#--    * a0: Número de veces que aparece el caracter en la cadena
#-------------------------------------------------------------------
	.include "servicios.s"
	.globl count
	.text
	
count:
	#-- Inicializar contador de caracteres 'a'
	li t0, 0

bucle:	
	#-- Leer caracter de la cadena (t1)
	lb t1, 0(a0)
	
	#-- Si es '\0' terminar
	li t2, '\n'
	beq t1, t2, fin

	#-- Comprobar si el caracter es a1
	#-- Si NO lo es pasar al siguiente
	bne t1, a1, next
	
	#-- Caracter detectado. Incrementar contador
	addi t0, t0, 1
	
next:	
	#-- Apuntar al siguiente caracter
	addi a0, a0, 1
	
	#-- Repetir el bucle
	b bucle
fin:	
	# Devolcer el numero de caracteres
	mv a0, t0
	mv a1, t1
	#-qz - Punro de salida
	ret

```

# Ejercicio 6

Usando la función count del ejercicio 5 (en su propio fichero) y la función len del ejecicio 4 (también en su propio fichero), crear un programa principal (en otro fichero) que pida al usuario una cadena, imprima su longitud, y luego imprima el número de veces que aparece el carácter 'a' y 'e'
![](https://github.com/myTeachingURJC/2019-20-LAB-AO/raw/master/wiki/L09/Ej06-1.gif)

 * Ejer6.asm

```assembly
#-- Programa principal
#-- Contar el número de caracteres 'a' y 'e' que hay en una frase pedida al usuario
#-- Contar la longitud total de la cadena

	.include "servicios.s"
	
	#-- Longitud maxima de la cadena
	.eqv MAX 1024
	
	.data
	
msg1:	.string "\nIntroduce una cadena: "
msg2:   .string "\nNumero de caracteres 'a': "
msg3:   .string "\nNumero de caracteres 'e': "
msg4:   .string "\nLongitud total: "

	#-- Cadena introducida por el usuario
cad:	.space MAX
		
	.text
	
	#-- Imprimir mensaje 1
	la a0, msg1
	li a7, PRINT_STRING
	ecall
	
	#-- Pedir cadena
	la a0, cad
	li a1, MAX
	li a7, READ_STRING
	ecall
	
	#-- Almacenar el puntero a la cadena en s0
	#-- ¡OJO! Solo podemos almacenarlo en un registro estático...
	#-- porque tras la llamada a subrutina está garantizado 
	#-- que su valor se mantiene... Pero NO ESTÁ GARANTIZADO
	#-- para los temporales
	mv s0, a0
	
	#-- Llamar a la función n = len(a0)
	jal len
	
	#-- a0 contiene la longitud
	mv t0, a0
	
	#-- Imprimir mensaje 4
	la a0, msg4
	li a7, PRINT_STRING
	ecall
	
	#-- Imprimir la longitud de la cadena
	mv a0, t0
	li a7, PRINT_INT
	ecall
	
	#-- Llamar a la funcion na = count(a0, 'a')
	mv a0, s0
	li a1, 'a'
	jal count
	
	#-- a0 Contiene el número de 'a'. Lo guardamos en t0
	mv t0, a0
	
	#-- Imprimir mensaje 2
	la a0, msg2
	li a7, PRINT_STRING
	ecall
	
	#-- Imprimir la cantidad
	mv a0, t0
	li a7, PRINT_INT
	ecall
	
	#-- Llamar a la función na =  count(a0, 'e')
	mv a0, s0
	li a1, 'e'
	jal count
	
	#-- a0 Contiene el número de 'e'. Lo guardamos en t0
	mv t0, a0
	
	#-- Imprimir mensaje 3
	la a0, msg3
	li a7, PRINT_STRING
	ecall
	
	#-- Imprimir la cantidad
	mv a0, t0
	li a7, PRINT_INT
	ecall
	
	
	#-- Terminar
	li a7, EXIT
	ecall
```


# Ejercicio 7

Escribir la función palindromo que tiene un parámetro de entrada con el puntero a la cadena a analizar y devuelve un 1 si es un palíndromo y un 0 si NO lo es. Prototipo:

    int palindromo(*cad)

Escribir la subrutina en un fichero separado

Escribe un programa principal para probar la función palindromo, que pida al usuario una cadena e imprima un mensaje indicando si es o no un palíndromo. Esto se repite en un bucle hasta que el usuario introduzca una cadena vacía (pulsando Enter). En ese momento terminará. La cadena vacía se caracteriza porque su primer elemento es el carácter '\n'

En esta animación se muestra en funcionamiento. Se introduce las palabras "hola" y "rotor". La tercera vez se introduce la cadena vacía y el programa finaliza
![](https://github.com/myTeachingURJC/2019-20-LAB-AO/raw/master/wiki/L09/Ej07-1.gif)

 * Ejer7.asm

```assembly
#-- Programa principal
#-- Escribir la función palindromo que tiene un parámetro de entrada con el puntero a la cadena a analizar y 
#-- devuelve un 1 si es un palíndromo y un 0 si NO lo es. Prototipo:
#-- int palindromo(*cad)
#-- Escribe un programa principal para probar la función palindromo, que pida al usuario una cadena 
#-- e imprima un mensaje indicando si es o no un palíndromo. 
#-- Esto se repite en un bucle hasta que el usuario introduzca una cadena vacía (pulsando Enter). En ese momento terminará. 
#-- La cadena vacía se caracteriza porque su primer elemento es el carácter '\n'


	#-- Longitud maxima de la cadena
	.eqv MAX 1024
	    .data
msg1:   .string "\n\nIntroduzca cadena: "
msg2:   .string "NO es palíndromo "
msg3:   .string "ES UN PALINDROMO "
cad:	.space MAX
	
	
        .include "servicios.s"

	.text
	
	#----- PROGRAMA PRINCIPAL ----------------
bucle:
	#-- Imprimir mensaje desde programa principal
	la a0, msg1
	li a7, PRINT_STRING
	ecall
	#-- LEER CADENA DE CARACTERES
	la a0, cad
	li a1, MAX
	li a7, READ_STRING
	ecall
	#-- Si el primer caracter de la cadena es '\n' --> Hemos terminado
	lb t0, 0(a0)
	li t1, '\n'
	beq t0, t1, fin
	
	#-- llmaar a palindromo
	jal palindromo
	
	#-- ES un palindromo
	#-- Imprimir mensaje
	la a0, msg3
	li a7, PRINT_STRING
	ecall
	
	b bucle

noes:	la a0, msg2
	li a7, PRINT_STRING
	ecall
	b bucle

	
fin:	#-- Terminar (Punto de salida)
	li a7, EXIT
	ecall
	#-----------------------------------------

```
 * palindromo.s

```assembly
#-- Subrutina #-- Escribir la función palindromo que tiene un parámetro de entrada con el puntero a la cadena a analizar y 
#-- devuelve un 1 si es un palíndromo y un 0 si NO lo es. Prototipo:
#-- int palindromo(*cad)
#-- ENTRADAS:
#--    * a0: Puntero a la cadena
#-- SALIDAS:	
#--    * a0: 0 NO ES
#--	     1 SI ES
#-------------------------------------------------------------------
	.include "servicios.s"
	.globl palindromo
	.text
palindromo:	
	
	#-- Inicializar los punteros a la cadena
	#-- t0: Puntero izquierdo
	#-- t1: Puntero derecho
	mv t0, a0
	mv t1, t0
	 
	#----------- Actualizar t1 para que apunte al final de la cadena
	#-- Comprobar si el caracter actual es 0
bucle1:
	lb t2, 0(t1)
	beq t2, zero, final_cadena
	
	#-- Apuntar al siguiente caracter
	addi t1, t1, 1
	b bucle1
	
final_cadena:	
	#-- t1 apunta al final de la cadena
	#-- Hay que retroceder 2 caracteres: uno es el 0, el otro \n
	addi t1, t1, -2
	
	#-- Ahora t1 apunta al último carácter ASCII legible
	#-- Que comiencen los juegos del palindromo!

bucle:		
	#-- Condicion de salida: si el puntero derecho (t1) 
        #   es menor o igual que el izquierdo (t0):Terminamos: 
        #   es un palindromo
	ble t1, t0, es_palindromo
	
	#-- Leer caracteres izquierdo (t2) y derecho (t3)
	lb t2, 0(t0)
	lb t3, 0(t1)
	
	#-- Si no son iguales: no es un palindromo
	bne t2, t3, no_palindromo
	
	#-- Actualizar los punteros
	addi t0, t0, 1  #-- Puntero izquierdo
	addi t1, t1, -1 #-- Puntero derecho
	
	#-- repetir
	b bucle
	

	#------- La palabra NO es un palindromo
no_palindromo:	
	#-- a0 = 0:  No es un palindromo
	li a0, 0
	
	b fin

						
	#--------- La palabra SÍ es un palíndromo
es_palindromo:
	
	#-- a0 = 1: Si es palíndromo
	li a0, 1

fin:	
	ret

```

# Ejercicio 8

Escribir la función cifrar, cuyo primer parámetro es el puntero a una cadena y el segundo el número K a incrementar cada carácter para realizar el cifrado. Deberá estar en su propio fichero. El prototipo de la función es:

    void cifrar(*cad, k)

Hacer un programa principal que pida al usuario una cadena, llame a la función cifrar, imprima la cadena cifrada y finalice. Deberá estar en un fichero separado
![](https://raw.githubusercontent.com/myTeachingURJC/2019-20-LAB-AO/master/wiki/L08/Ej08-1.gif)

 * Ejer8.asm

```assembly
#-- Programa principal
#--Escribir la función cifrar, cuyo primer parámetro es el puntero a una cadena y 
#-- el segundo el número K a incrementar cada carácter para realizar el cifrado. 
#-- Deberá estar en su propio fichero. El prototipo de la función es:

#--void cifrar(*cad, k)


	#-- Longitud maxima de la cadena
	.eqv MAX 1024
	#-- Constante a sumar, para cifrar
	.eqv K   5
	 .data
msg1:   .string "\n\nIntroduce una cadena: "
msg2:   .string "Cadena cifrada:  "

cad:	.space MAX
	
	
        .include "servicios.s"

	.text
	
	#----- PROGRAMA PRINCIPAL ----------------
bucle:
	#-- Imprimir mensaje desde programa principal
	la a0, msg1
	li a7, PRINT_STRING
	ecall
	#-- LEER CADENA DE CARACTERES
	la a0, cad
	li a1, MAX
	li a7, READ_STRING
	ecall
	
	#-- Almacenar el puntero a la cadena en s0
	#-- Solo lo podemos almacenar en registros estáticos
	#-- que son los únicos que está garantizado que mantiene
	#-- su valor al realizar una llamda a subrutina
	mv s0, a0
	
	#-- Llamar a la funcion cifrar(a0, K)
	li a1, K
	#-- llmaar a cifrar
	jal cifrar
	
fin:	#-- Imprimir mensaje
	la a0, msg2
	li a7, PRINT_STRING
	ecall
	
	# Imprimie la cadena cifrada
	mv a0, s0
	li a7, PRINT_STRING
	ecall
	
	#-- Terminar (Punto de salida)
	li a7, EXIT
	ecall
	#-----------------------------------------

```
 * cifrar.s

```assembly
#-- Subrutina #-- 
#-- void cifrar(*cad, k)
#-- ENTRADAS:
#--    * a0: Puntero a la cadena
#--    * a1: Numero a incrementar cada caracter de la cadena en el cifrado
#-- SALIDAS:	
#--    * nada
#-------------------------------------------------------------------
	.include "servicios.s"
	.globl cifrar
	.text
cifrar:	
bucle:
	#-- Leer caracter
	lb t0, 0(a0)
	
	#-- Condicion de finalizacion
	li t1, '\n'
	beq t0, t1, fin
	
	#-- Sumar K al caracter
	add t0,t0, a1
	
	#-- Almacenar el caracter cifrado
	sb t0, 0(a0)
	
	#-- Apuntar al siguiente caracter
	addi a0, a0, 1
	
	#-- Repetir
	b bucle

fin:	
	ret

```

# Ejercicio 9

Escribir la función upper, cuyo primer parámetro es el puntero a una cadena y no devuelve nada. Se encarga de pasar la cadena a mayúsculas. Los caracteres que no sean 'a'-'z' se dejan igual. Deberá estar en un fichero separado. El prototipo de la función es:

    void upper(*cad)

Hacer un programa principal que pida al usuario una cadena, llame a la función upper, imprima la cadena en mayúsculas y finalice. Deberá estar en un fichero separado
![](https://raw.githubusercontent.com/myTeachingURJC/2019-20-LAB-AO/master/wiki/L08/Ej09-1.gif)

 * Ejer9.asm

```assembly
#-- Programa principal
#-- Hacer un programa principal que pida al usuario una cadena, llame a la función upper, 
#-- imprima la cadena en mayúsculas y finalice. Deberá estar en un fichero separado

#--void upper(*cad)


	#-- Longitud maxima de la cadena
	.eqv MAX 1024

	 .data
msg1:   .string "\n\nIntroduce una cadena: "
msg2:   .string "Cadena en mayúsculas:  "

cad:	.space MAX
	
	
        .include "servicios.s"

	.text
	
	#----- PROGRAMA PRINCIPAL ----------------
bucle:
	#-- Imprimir mensaje desde programa principal
	la a0, msg1
	li a7, PRINT_STRING
	ecall
	#-- LEER CADENA DE CARACTERES
	la a0, cad
	li a1, MAX
	li a7, READ_STRING
	ecall
	
	#-- Almacenar el puntero a la cadena en s0
	#-- Solo lo podemos almacenar en registros estáticos
	#-- que son los únicos que está garantizado que mantiene
	#-- su valor al realizar una llamda a subrutina
	mv s0, a0
	
	#-- llmaar a cifrar
	jal upper
	
fin:	#-- Imprimir mensaje
	la a0, msg2
	li a7, PRINT_STRING
	ecall
	
	# Imprimie la cadena en mayusculas
	mv a0, s0
	li a7, PRINT_STRING
	ecall
	
	#-- Terminar (Punto de salida)
	li a7, EXIT
	ecall
	#-----------------------------------------

```
 * upper.s

```assembly
#-- Subrutina #-- 
#-- void upper(*cad)
#-- ENTRADAS:
#--    * a0: Puntero a la cadena
#-- SALIDAS:	
#--    * nada
#-------------------------------------------------------------------
	.include "servicios.s"
	.globl upper
	.text
upper:	
bucle:
	#-- Leer caracter
	lb t0, 0(a0)
	
	#-- Condicion de finalizacion
	li t1, '\n'
	beq t0, t1, fin
	
	#-- Si el caracter es menor que 'a' o mayor que 'z'
	#-- hay que pasar al siguiente
	li t1, 'a'
	blt t0,t1,next
	
	li t1, 'z'
	bgt t0, t1, next
	
	#-- Pasar a minuscila
	addi t0,t0,-32
	
	#-- Almacenar el caracter cifrado
	sb t0, 0(a0)

next:
	#-- Apuntar al siguiente caracter
	addi a0, a0, 1
	
	#-- Repetir
	b bucle

fin:	
	ret

```

# Ejercicio 10

Escribir la función atoi, a la que se le pasa como parámetro el puntero a la cadena, que convierte a número y lo devuelve. Supondremos que la cadena es correcta, y que está formada sólo por los caracteres '0' - '9' (No se hará control de errores). Deberá estar en un fichero separado. El prototipo de la función es:

    int atoi(*cad)

Hacer un programa principal que pida al usuario una cadena, llame a la función atoi, imprima el número y finalice. Deberá estar en un fichero separado
![](https://raw.githubusercontent.com/myTeachingURJC/2019-20-LAB-AO/master/wiki/L08/Ej05-1.gif)

 * Ejer10.asm

```assembly
#-- Programa principal
#-- Hacer un programa principal que pida al usuario una cadena, llame a la función atoi, 
#-- imprima el número y finalice. Deberá estar en un fichero separado

#--void atoi(*cad)


	#-- Longitud maxima de la cadena
	.eqv MAX 1024

	 .data
msg1:   .string "\n\nIntroduce una cadena: "
msg2:   .string "Numero:  "
cad:	.space MAX
	
        .include "servicios.s"

	.text
	
	#----- PROGRAMA PRINCIPAL ----------------
	#-- Imprimir mensaje desde programa principal
	la a0, msg1
	li a7, PRINT_STRING
	ecall
	
	#-- LEER CADENA DE CARACTERES
	la a0, cad
	li a1, MAX
	li a7, READ_STRING
	ecall
	
	#-- Almacenar el puntero a la cadena en s0
	#-- Solo lo podemos almacenar en registros estáticos
	#-- que son los únicos que está garantizado que mantiene
	#-- su valor al realizar una llamda a subrutina
	
	
	#-- llmaar a cifrar
	jal atoi
	mv s0, a0
	#-- Imprimir mensaje
	la a0, msg2
	li a7, PRINT_STRING
	ecall
	
	# Imprimie numero
	mv a0, s0
	li a7, PRINT_INT
	ecall
	
	#-- Terminar (Punto de salida)
	li a7, EXIT
	ecall
	#-----------------------------------------

```
 * atoi.s

```assembly
#-- Subrutina #-- 
#-- void ATOI(*cad)
#-- ENTRADAS:
#--    * a0: Puntero a la cadena
#-- SALIDAS:	
#--    * nada
#-------------------------------------------------------------------
	.include "servicios.s"
	.globl atoi
	.text
atoi:	
	li t0, 0
	
next_car:
	#-- Leer caracter
	lb t1, 0(a0)
	
	#-- Condicion de finalizacion
	li t5, '\n'
	beq t1, t5, fin
	
	#-- Si el caracter no es cero
	#-- multiplicar t0 por 10
	li t2, 10
	
	mul t0,t0,t2
	#-- Obtener el numero del digito (t1 - '0')
	li t3, '0'
	sub t4, t1, t3  #-- t4 = t1 - '0
	
	#-- t0 = t0 + t4
	add t0, t0, t4
	
	#-- Apuntar al siguiente caracter
	addi a0, a0, 1
	
	#-- Repetir
	b next_car
	
fin:	
	mv a0,t0
	ret
```

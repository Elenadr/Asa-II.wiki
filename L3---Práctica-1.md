# Ejercicio 1

Escribe un programa en ensamblador (init.s) para inicializar los registros x5, x6, x7 y x8 con los valores 5, 6, 7 y 8 respectivamente. Utiliza li. Además, estos valores se deben transferir a los registros x15, x16, x17 y x18 respectivamente: x15 = x5, x16 = x6, x17 = x7 y x18 = x8. Usa mv. Por último el programa termina

* ¿Cuántas instrucciones tiene el programa?
* ¿Cuántos bytes ocupa el programa?
* Obtén el código máquina exportando a un fichero en formato hexadecimal (init.hex)
```assembly
#-- Programa para inizializar los registros x5= 5, x6 = 6, x7= 7, x8= 8 c
# -- Transferir a x15 = x5, x16 = x6, x17 = x7 y x18 = x8

	.text
	
	#-- Cargar valores
	li x5, 5
	li x6, 6
	li x7, 7
	li x8, 8
	
	#-- Mover valores
	mv x15, x5
	mv x16, x6
	mv x17, x7
	mv x18, x8
	
	#-- Terminar
	li a7, 10
	ecall
#-- tiene 10 instucciones
#-- ocupa 10x4 = 40 nbytes
```
init.hex
```hexadecimal
00500293
00600313
00700393
00800413
005007b3
00600833
007008b3
00800933
00a00893
00000073
```
# Ejercicio 2
*  ¿Cuántas palabras hay almacenadas en el segmento de datos?
* ¿Cuántos bytes ocupa el segmento de datos?
* ¿Cuántos bytes ocupa el programa?
* Escribe en una tabla las direcciones de las etiquetas:

```assembly
	.data
	
a:
b:
	.word 1,2,3,4
c:
	.word 10
	.word 20
d:	.word 30
e:

	.text
	
	li a7, 10
	ecall 

#--1. -- ¿Cuántas palabras hay almacenadas en el segmento de datos?
#-- cinco palabras almacenadas en el segmento datos

#--2. --¿Cuántos bytes ocupa el segmento de datos?
#-- 7 bytes

#-- 3. --¿Cuántos bytes ocupa el programa?
#-- 2 instrucciones, 2x4 = 8 bytes

#-- 4. -- Escribe en una tabla las direcciones de las etiquetas:
#-- Etiqueta 	Dirección
#-- a		0x10010000
#-- b		0x10010000
#-- c		0x10010010
#-- d		0x10010018
#-- e		0x1001001c


#-- 5.    ¿Qué palabra hay almacenada en la dirección 0x10010014?
#-- Palabra 20

#-- 6.    Rellena esta tabla, indicando qué bytes están almacenados en cada dirección
#-- Dirección 	Byte
#-- 0x10010000  01

#-- 0x10010001  00

#-- 0x10010002 00 

#-- 0x10010003 00

#-- 0x10010004 02

#-- 0x10010005 00 

#-- 0x10010006 00

#-- 0x10010007 00

#-- 0x10010018 1e

#-- 0x10010019 00

#-- 0x1001001A

#-- 0x1001001B

#-- 7. -- Vuelca el segmento de datos a un fichero en formato hexadecimal

```hexadecimal
00000001
00000002
00000003
00000004
0000000a
00000014
0000001e
00000000
.....
00000000
```
# Ejercicio 3
Escribe un programa (variables4.s) que tenga un segmento de datos con 4 variables: v1, v2, v3 y v4, inicializadas con los valores 0x12345678, 0x11223344, 0xCACABACA, 0x00FABADA respectivamente. En el segmento de código sólo deben estar las instrucciones para terminar

* Ensambla el programa y comprueba que las palabras se encuentran en el segmento de datosç
* Exporta el segmento de datos a un fichero hexadecimal (variables4.hex) y comprueba que estén los valores de las 4 variables
* Exporta el segmento de datos a un fichero binario (variables4.bin) y examina los bytes con el comando hd (o cualquier visor hexadecimal que tengas instalado en tu sistema). ¿Qué byte está almacenado en la quinta posición? ¿A qué dirección corresponde?

```assembly
#-- Escribe un programa (variables4.s) que tenga un segmento de datos con 4 variables: v1, v2, v3 y v4, 
#-- inicializadas con los valores 0x12345678, 0x11223344, 0xCACABACA, 0x00FABADA respectivamente. 
#--En el segmento de código sólo deben estar las instrucciones para terminar

.data 

v1: .word 0x12345678

v2: .word 0x11223344

v3: .word 0xCACABACA

v4: .word 0x00FABADA


	.text
	
	li a7, 10
	ecall 

```
# Ejercicio 4
Escribe un programa en ensamblador (vardir.s) que defina 4 variables: a,b,c y d inicializadas a 0. Debe cargar en los registros x5,x6,x7 y x8 las direcciones de cada una de ellas usando 4 pseudoinstrucciones la Ensambla el programa. Abre la tabla de símbolos y comprueba que en los registros x5-x8 se han cargado las direcciones de las variables a-d respectivamente
¿Cuántos bytes ocupa el programa?

```assembly
#-- Escribe un programa en ensamblador (vardir.s) que defina 4 variables: a,b,c y d inicializadas a 0.
#-- registros x5,x6,x7 y x8 las direcciones de cada una de ellas usando 4 pseudoinstrucciones la
#-- a,b,c y d en los registros x10, x11, x12 y x13. 
#-- En el segmento de datos las variables deben estar inicializadas a 1,2,3 y 4 respectivamente. 

	.data
a:	.word 1
b:	.word 2
c:	.word 3
d:	.word 4

	#-- Segmento de código
	.text
	
	#-- Obtener la direccion de a
	la x5, a
	
	#-- Inicializar los registros
	lw x10, 0(x5)  #-- x10 = a
	lw x11, 4(x5)  #-- x11 = b
	lw x12, 8(x5)  #-- x12 = c
	lw x13, 12(x5)  #-- x13 = d
	
	#-- Terminar
	
	li a7, 10
	ecall
	
#-- 14 instrucciones x 4 bytes= 56 byts
```
# Ejercicio 5
Modifica el programa anterior (llámalo vardir2.s) para que cargue los valores de las variables a,b,c y d en los registros x10, x11, x12 y x13. En el segmento de datos las variables deben estar inicializadas a 1,2,3 y 4 respectivamente. Ensambla el programa y comprueba que los registros x10-x13 tiene los valores 1,2,3 y 4 respectivamente ¿Cuántos bytes ocupa el programa?
```assembly
#-- Escribe un programa en ensamblador (vardir.s) que defina 4 variables: a,b,c y d inicializadas a 0.
#-- registros x5,x6,x7 y x8 las direcciones de cada una de ellas usando 4 pseudoinstrucciones la
#-- a,b,c y d en los registros x10, x11, x12 y x13. 
#-- En el segmento de datos las variables deben estar inicializadas a 1,2,3 y 4 respectivamente. 

	.data
a:	.word 1
b:	.word 2
c:	.word 3
d:	.word 4

	#-- Segmento de código
	.text
	
	la x5, a
	la x6, b
	la x7, c
	la x8, d
	
	#-- Inicializar los registros
	lw x10, 0(x5)  #-- x10 = a
	lw x11, 0(x6)  #-- x11 = b
	lw x12, 0(x7)  #-- x12 = c
	lw x13, 0(x8)  #-- x13 = d
	
	#-- Terminar
	
	li a7, 10
	ecall
	
#-- 14 instrucciones x 4 bytes= 56 byts

```
# Ejercicio 6
Haz una nueva versión del programa anterior (vardir3.s) que haga lo mismo PERO usando sólo el registro x5 con la dirección de la variable a. Este registro NO se puede modificar, siempre debe contener la dirección de a, y es el único que se puede usar para acceder al resto de variables. En los registros x10-x13 se deben cargar los valores de las variables a,b,c y d (que valen 1,2,3 y 4) (Igual que en la versión anterior)
¿Cuántos bytes ocupa este nuevo programa? 
¿Cuál de los dos métodos usarías para acceder a las variables si queremos que el programa ocupe el menor espacio posible en la memoria?
```assembly
#-- Escribe un programa en ensamblador (vardir.s) que defina 4 variables: a,b,c y d inicializadas a 0.
#-- registros x5,x6,x7 y x8 las direcciones de cada una de ellas usando 4 pseudoinstrucciones la
#-- a,b,c y d en los registros x10, x11, x12 y x13. 
#-- En el segmento de datos las variables deben estar inicializadas a 1,2,3 y 4 respectivamente. 

	.data
a:	.word 1
b:	.word 2
c:	.word 3
d:	.word 4

	#-- Segmento de código
	.text
	
	#-- Obtener la direccion de a
	la x5, a
	
	#-- Inicializar los registros
	lw x10, 0(x5)  #-- x10 = a
	lw x11, 4(x5)  #-- x11 = b
	lw x12, 8(x5)  #-- x12 = c
	lw x13, 12(x5)  #-- x13 = d
	
	#-- Terminar
	
	li a7, 10
	ecall
	
#-- 14 instrucciones x 4 bytes= 56 byts

```
# Ejercicio 7
Escribe un programa (expresion.s) que calcule la siguiente expresión: f = (a + b + c) - (d - 3). Implementa la expresión tal cual, sin hacer simplificaciones y respetando la prioridad de los paréntesis
Las variables a,b,c,d y f están en la memoria, inicializadas con los valores -5, 2, 30, 5 y 0 respectivamente. El resultado final se debe depositar en la variable f
* Ensámblalo y comprueba que el valor calculado en la variable f es correcto
* ¿Cuántos bytes ocupa el programa?
* ¿En qué dirección de memoria está almacenada la variable f?
```assembly
#-- scribe un programa (expresion.s) que calcule la siguiente expresión: f = (a + b + c) - (d - 3). 
#-- Implementa la expresión tal cual, sin hacer simplificaciones y respetando la prioridad de los paréntesis

	.data 
#-- Las variables a,b,c,d y f están en la memoria, inicializadas con los valores -5, 2, 30, 5 y 0	
a:	.word -5
b:	.word 2
c:	.word 30
d:	.word 5
f:	.word 0

	.text
	#-- Para calcular la expresion usaremos los sig. registros:
	#-- x5 = a
	#-- x6 = b
	#-- x7 = c
	#-- x8 = d
	#-- x12 = f
	
	#-- Leer las variables y las situamos en los registros
	la x4, a  #-- Usamos x4 como puntero para acceder a las varaibles
	lw x5, 0(x4) #-- a
	lw x6, 4(x4) #-- b
	lw x7, 8(x4) #--c
	lw x8, 12(x4) #--d
	
	#--Calcular la expresion
	add x9, x5, x6 # -- a + b
	add x9, x9, x7 # -- a + b + c
	addi x10, x8, -3
	sub x12, x9, x10
	
	sw x12, 16(x4)  #-- f = (a + b + c) - (d - 3)
	
	#-- Terminar
	li a7, 10
	ecall
	
	#-- El programa tiene 13 instrucciones, por lo que ocupa 13 * 4 = 52 ybtes

```

# Ejercicio 8
Escribe un programa (fibonacci.s) que calcule la sucesión de Fibonacci. En las variables fib0 y fib1 se deben almacenar los valores iniciales: 0 y 1 y a partir de ellos se calculan el resto de los términos de la sucesión, que se irán almacenando en palabras consecutivas de la memoria 
El cálculo se realiza indefinidamente, usando un bucle infinito. Para probarlo coloca un Breakpoint y ejecuta el programa manualmente para comprobar que en la memoria aparecen los términos de la sucesión
Quita el breakpoint y dale a ejecutar... (Deja configurada el simulador para funcionar a la máxima velocidad). Espera unos 10 segundos. ¿Qué sucede? ¿Sabrías explicar qué ha pasado?
```assembly
#-- Calcular la sucesion de fibonacci
#-- Almacenarla en el segmento de datos,
#-- en palabras consecutivas

	.data
	
	#-- Valores iniciales de la secuencia de fibonacci
fib0:	.word 0
fib1: 	.word 1


	.text
	
	#-- Puntero para acceder a los datos
	la x5, fib0
	
	#-- Los terminos de Fibonacci estan en los registros x10 y x11
	lw x10, 0(x5)  #-- Primer termino de fibonacci
	lw x11, 4(x5)  #-- Segundo termino de fibonacci
	
	#-- x5 es el puntero hacia el siguiente termino de fibonacci en memoria
	addi x5, x5, 8
	
bucle:
	#-- Obtener el siguiente termino de Fibonacci
	add x12, x10, x11  
	
	#-- Almacenarlo en la memoria, en la direccion apuntada por x5
	sw x12, 0(x5)
	
	#-- Incrementar el puntero x5 para apuntar a la siguiente palabra
	addi x5, x5, 4
	
	#-- Actulizar los terminos anteriores de fibonacci
	mv x10, x11
	mv x11, x12
	
	#-- Repetir
	b bucle
```

# Ejercicio 9
Utiliza el monitor de memoria con el programa anterior de Fibonacci. Pon un breakpoint y comprueba si se accede a todas las posiciones de memoria secuencialmente

# Ejercicio 10
En un sistema con RISC-V que está funcionando en la estación espacial internacional se ha detectado la llegada de unos rayos gamas que podrían haber destruido ciertas direcciones de memoria. Necesitamos crear un programa que acceda a esas posiciones, y sólo a esas, escribiendo el valor 0xAA5555AA en ellas
Las direcciones a comprobar son 4, correspondientes a las palabras 1, 4,5 y 8 del segmento de datos. Al ejecutar el programa, se debe generar el siguiente patrón en el Monitor de memoria
```assembly
#-- Comprobacion de la memoria
#-- Este programa debe escribir un valor en las palabras
#-- de la memoria 0, 3, 4 y 7

	.data
memoria:

	.text
	
	#-- Puntero para acceder a la memoria, en x5
	la x5, memoria
	
	#-- Valor de test a escribir:
	li x10, 0xAA5555AA
	
	#-- Escribir en la primera posicion
	sw x10, 0(x5)
	
	#-- Escribir en la cuarta palabra
	sw x10, 0xC(x5)
	
	#-- Escribir en la quinta palabra
	sw x10, 0x10(x5)
	
	#-- Escribir en la octava palabra
	sw x10, 0x1C(x5)
	
	#-- Terminar
	li a7, 10
	ecall
```
![](https://raw.githubusercontent.com/Elenadr/Asa-II/main/L3/Captura%20de%20pantalla%202021-10-21%20a%20las%2019.57.48.png)
# Ejercicio 11
Escribe un programa que genere este patrón de acceso a memoria en el visualizar de memoria :smiley:
![](https://raw.githubusercontent.com/Elenadr/Asa-II/main/L3/Captura%20de%20pantalla%202021-10-21%20a%20las%2020.00.17.png)
```assembly
	.data
memoria:

	.text

	#-- Puntero al comienzo del segmento de datos
	la x5, memoria
	
	#-- Valor a almacenar en las posiciones de memoria
	#-- vale cualquiera
	li x10, 1
	
	#-- Ojos
	sw x10, 0x48(x5)
	sw x10, 0x50(x5)
	sw x10, 0x88(x5)
	sw x10, 0x90(x5)
	
	#-- Parte superior sonrisa
	sw x10, 0x104(x5)
	sw x10, 0x114(x5)
	
	#-- Parte inferior sonrisa
	sw x10, 0x148(x5)
	sw x10, 0x14C(x5)
	sw x10, 0x150(x5)
	
	#-- Terminar
	li a7, 10
	ecall

```

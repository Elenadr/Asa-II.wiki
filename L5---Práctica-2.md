# Ejercicio 1
Escribe un programa para calcular la expresión f = (2*a - b) + c - 1. Utiliza los registros con sus nombres de la ABI de RISC-V. Evalúa la expresión para a = 10, b = 20 y c = 30, y comprueba que el resultado es correcto
```assembly
# -- Escribe un programa para calcular la expresión f = (2*a - b) + c - 1. 
# -- Utiliza los registros con sus nombres de la ABI de RISC-V. Evalúa la expresión para a = 10, b = 20 y c = 30, 
#-- y comprueba que el resultado es correcto

.text
	
	#-- Inicializacion de los registros
	#-- t0 = a = 10
	li t0, 10
	
	#-- t1 = b = 2
	li t1, 20
	
	#-- t2 = c = 3
	li t2, 30
	
	#-- t0 = 2*a
	add t0, t0, t0
	#-------- Realizar el calculo de la expresion
	#-- t3 = (a - b)
	sub t3, t0, t1  
	
	#-- t4 = c - 1
	addi t4, t2, -1
	
	#-- t6 = t3 + t4 = (a - b) + (c + 5)
	add t5, t3, t4
	
	#-- Terminar
	li a7, 10
	ecall
```
# Ejercicio 2
Escribe un programa que realice la suma de dos números enteros introducidos por el teclado. Se introducen los dos números y se muestra el resultado de la suma en la consola. Intenta usar buenas prácticas de programación. Activa los diálogos emergentes para la introducción de datos
Prueba el programa ejecutándolo desde la línea de comandos directamente
```assembly
# -- Escribe un programa que realice la suma de dos números enteros introducidos por el teclado. 
#-- Se introducen los dos números y se muestra el resultado de la suma en la consola. 
#-- Intenta usar buenas prácticas de programación. Activa los diálogos emergentes para la introducción de datos
#-- Prueba el programa ejecutándolo desde la línea de comandos directamente

.eqv READ_INT 5
.eqv EXIT 10
.eqv PRINT_INT 1

.text
#-- leer por teclado
li, a7, READ_INT
ecall
#-- mover a var temporal t0
mv t0, a0

#ller el otro entero
li, a7, READ_INT
ecall

# mover a var temporal t1
mv t1, a0

# sumar en t3, t0 y t1
add t3, t0, t1

# mover t3, a a0
mv a0, t3

# imprimir
li a7, PRINT_INT
ecall
li, a7, EXIT
ecall
```
# Ejercicio 3
Modifica el programa anterior para que los valores leidos se almacenen primero en las variables a y b. Después se debe realizar la suma leyendo estas variables, depositar el resultado en la variable f y finalmente imprimirlo por la cosola. Usa como único puntero para acceder a las tres variables el registro s0. Ejecutar el programa y comprobar que las variables contienen los valores correctos, y que la suma es la que aparece en la consola
```assembly
#-- Modifica el programa anterior para que los valores leidos se almacenen primero en las variables a y b. 
#-- Después se debe realizar la suma leyendo estas variables, depositar el resultado en la variable f y 
#-- finalmente imprimirlo por la cosola. Usa como único puntero para acceder a las tres variables el registro s0. 
#-- Ejecutar el programa y comprobar que las variables contienen los valores correctos, y que la suma es la que aparece en la consola

.eqv READ_INT 5
.eqv EXIT 10
.eqv PRINT_INT 1

.text
#-- leer por teclado
li, a7, READ_INT
ecall
#-- mover a var temporal t0
mv t0, a0

#ller el otro entero
li, a7, READ_INT
ecall

# mover a var temporal t1
mv t1, a0

# sumar en t3, t0 y t1
add t3, t0, t1

# mover t3, a a0
mv a0, t3

# imprimir
li a7, PRINT_INT
ecall
li, a7, EXIT
ecall

```
# Ejercicio 4
Escribe un programa para pedir al usuario las 3 variables a,b y c, y calcular la expresión f = (2*a - b) + c - 1 (es la misma expresión del ejercicio 1). El resultado se imprime en la consola. No hace falta almacenar a,b, y f en memoria. Usar registros temporales
```assembly
	.eqv READ_INT 5
	.eqv EXIT 10
	.eqv PRINT_INT 1
	

	.text
	
	#-- Petición de los registroa al usuario

	#-- leer por teclado  A
	li, a7, READ_INT
	ecall
	#-- mover a var temporal t0
	mv t0, a0
	#-- leer por teclado  b
	li, a7, READ_INT
	ecall
	#-- mover b var temporal t0
	mv t1, a0
	#-- leer por teclado  c
	li, a7, READ_INT
	ecall
	#-- mover a var temporal t0
	mv t2, a0
		#----- Calculo de la expresion
	
	#-- t0 = 2*a
	add t0, t0, t0
	
	#-- t3 = (2*a - b)
	sub t3, t0, t1
	
	#-- t4 = c - 1
	addi t4, t2, -1
	
	#-- t5 = (2*a - b) + c - 1
	add t5, t3, t4
	#-- mover a var temporal t0
	mv a0, t5
	
	li, a7, PRINT_INT
	ecall
	
	#-- Terminar
	li a7, EXIT
	ecall

```
# Ejercicio 5
Escribre un programa para pedir un número entero (0 - 255) y escribirlo en el puerto de salida del display de 7 segmentos derecho. Comprueba que funciona bien introduciendo diferentes valores. Por ejemplo, con el 255 (0xFF) se deben encender todos los segmentos (NOTA: No se está pidiendo que se visualice el número que introduce el usuario, sino que este número se envíe al Display de 7 segmentos directamente)
```assembly
#-- Ejercicio 5
#-- Pedir un numero entero al usuario
#-- y enviarlo tal cual al display de 7 segmentos derecho
#-- Test: el 255 (0xFF) debe encender todos los segmentos

	#--- Direccion donde está mapeado el display derecho
	.eqv DISP_R 0xFFFF0010
	.eqv EXIT 10
	.eqv READ_INT 5
	
	
	.text
	
	#-- Petición de los registroa al usuario

	#-- leer por teclado  A
	li, a7, READ_INT
	ecall
	#-- mover a var temporal t0
	mv t0, a0
	#-- t0 = puntero para acceder al display
	li t0, DISP_R
	
	
	#-- Sacar el valor por el puerto, para que se iluminen
	#-- los segmentos del display
	sw a0, 0(t0)
	
	#-- Terminar
	li a7, EXIT
	ecall
```
# Ejercicio 6
Escribe un programa que pida al usuario cuatro valores enteros y los deposite consecutivamente en el segmento de datos. Luego los debe leer de memoria e imprimirlos en la consola. Tras cada número se debe sacar una coma "," por la consola. Todavía no sabemos hacer bucles, así que las escrituras y las lecturas se hacen para las 4 posiciones de memoria, una detrás de otra
Para probarlo, bajar la velocidad a 29 instrucciones por segundo. De esta forma podrás ver de manera interactiva cómo se van situando los valores en sus posiciones de memoria correspondientes
```assembly

	#-- Códigos de servicio
	.eqv EXIT      10
	.eqv READ_INT  5
	.eqv PRINT_INT 1
	.eqv PRINT_CHAR 11

	#-- Segmento de datos
	.data
datos:


	.text
	
	#-- t0 es un puntero al comienzo del segmento de datos
	la t0, datos
	
	#-- Pedir valor al usuario
	li a7, READ_INT
	ecall
	
	#-- Almacenar el numero en la direccion indicada por t0
	sw a0, 0(t0)
	
	#-- Incrementar t0 para apuntar a la siguiente palabra
	addi t0, t0, 4
	
	#-- Pedir valor al usuario
	li a7, READ_INT
	ecall
	
	#-- Almacenar el numero en la direccion indicada por t0
	sw a0, 0(t0)
	
	#-- Incrementar t0 para apuntar a la siguiente palabra
	addi t0, t0, 4
	
	#-- Pedir valor al usuario
	li a7, READ_INT
	ecall
	
	#-- Almacenar el numero en la direccion indicada por t0
	sw a0, 0(t0)
	
	#-- Incrementar t0 para apuntar a la siguiente palabra
	addi t0, t0, 4
	
	#-- Pedir valor al usuario
	li a7, READ_INT
	ecall
	
	#-- Almacenar el numero en la direccion indicada por t0
	sw a0, 0(t0)
	
	#-- Incrementar t0 para apuntar a la siguiente palabra
	addi t0, t0, 4
	
	#------------- Ya estan todos los valores en la memoria
	#-- Ahora los leemos y los imprimimos
	
	#-- t0 apunta al comienzo de los datos
	la t0, datos
	
	#-- Leer palabra
	lw a0, 0(t0)
	
	#-- Imprimir palabra en la consola
	li a7, PRINT_INT
	ecall
	
	#-- Imprimir una coma
	li a0, ','
	li a7, PRINT_CHAR
	ecall
	
	#-- Incrementar puntero t0
	addi t0, t0, 4
	
	#-- Leer palabra
	lw a0, 0(t0)
	
	#-- Imprimir palabra en la consola
	li a7, PRINT_INT
	ecall
	
	#-- Imprimir una coma
	li a0, ','
	li a7, PRINT_CHAR
	ecall
	
	#-- Incrementar puntero t0
	addi t0, t0, 4
	
	#-- Leer palabra
	lw a0, 0(t0)
	
	#-- Imprimir palabra en la consola
	li a7, PRINT_INT
	ecall
	
	#-- Imprimir una coma
	li a0, ','
	li a7, PRINT_CHAR
	ecall
	
	#-- Incrementar puntero t0
	addi t0, t0, 4
	
	#-- Leer palabra
	lw a0, 0(t0)
	
	#-- Imprimir palabra en la consola
	li a7, PRINT_INT
	ecall
	
	#-- Incrementar puntero t0
	addi t0, t0, 4
	
	#-- Terminar
	li a7, EXIT
	ecall

```
# Ejercicio 7
Escribe un programa que recorra el segmento de datos (con bucle infinito) leyendo cada palabra e imprimiéndola en la consola. Inicializar el segmento de datos con los valores 1,2,3,4,5,6,7,8,9 y 10. Se debe usar el caracter de salto de línea para separar los valores impresos en la consola. Para probar el programa baja la velocidad a 29 instrucciones/segundo o bien utiliza un Breakpoint
```assembly
# -- Escribe un programa que recorra el segmento de datos (con bucle infinito) leyendo cada palabra e imprimiéndola en la consola. 
#-- Inicializar el segmento de datos con los valores 1,2,3,4,5,6,7,8,9 y 10. Se debe usar el caracter de salto de línea para separar los valores impresos en la consola. 
#-- Para probar el programa baja la velocidad a 29 instrucciones/segundo o bien utiliza un Breakpoint

	#-- Códigos de servicio
	.eqv EXIT 10
	.eqv PRINT_INT 1
	.eqv PRINT_CHAR 11

	#-- Segmento de datos
	.data
datos:	.word 1,2,3,4,5,6,7,8,9,10
	

	.text

	#-- t0 es un puntero al comienzo del segmento de datos
	la t0, datos
	
bucle:	
	#-- Leer palabra
	lw a0, 0(t0)
	#-- Imprimir el numero en la consola
	li a7, PRINT_INT
	ecall
	
	#-- Imprimir el salto de linea
	li a0, '\n'
	li a7, PRINT_CHAR
	ecall
	
	#-- Incrementar el puntero
	addi t0, t0, 4
	 
	
	b bucle
```
# Ejercicio 8
Escribe el programa del cálculo de la secuencia de Fibonacci , que ya has hecho en otros ejericicios, pero usando los registros con nombres ABI e imprimiendo cada término por la consola, separados por el carácter ','. No hay que imprimir los dos términos iniciales de fibonacci
```assembly
#-- Escribe el programa del cálculo de la secuencia de Fibonacci , que ya has hecho en otros ejericicios, 
#-- pero usando los registros con nombres ABI e imprimiendo cada término por la consola, separados por el carácter ','. 
#-- No hay que imprimir los dos términos iniciales de fibonacci

	#-- Códigos de servicio
	.eqv PRINT_INT 1
	.eqv PRINT_CHAR 11

	#-- Valores de fibonacci iniciales
	.eqv INI0  0
	.eqv INI1  1
	#-- Segemtno de códigp
	.text
	# INicializamos los registros temporales a 0 y a 1
	li t0, INI0
	li t1, INI1
	
	#-- Bucle principal
bucle:
	#-- Incrementar contador principal
	
	add t2, t0, t1   #-- Guardo en t2, la suma de t0 + t1
	# IMrpimo els igueitne termino
	mv a0, t2
	li a7, PRINT_INT
	ecall
	#-- Imprimir el salto de linea
	li a0, ','
	li a7, PRINT_CHAR
	ecall
	
	#-- Actualizar los terminos
	mv t0, t1
	mv t1, t2

	
	#-- Repetir el bucle
	b bucle
```
# Ejercicio 9
Escribe un programa para leer un caracter usando el servicio ReadChar. El programa se ejecuta en un bucle infinito. Lee el carácter, lo incrementa en una unidad , lo imprime en la consola (es un cifrado muy simple) e imprime un salto de línea
```assembly
#-- Escribe un programa para leer un caracter usando el servicio ReadChar. El programa se ejecuta en un bucle infinito.
#-- Lee el carácter, lo incrementa en una unidad , lo imprime en la consola (es un cifrado muy simple) e imprime un salto de línea

	#-- Códigos de servicio
	.eqv EXIT 10
	.eqv READ_CHAR 12
	.eqv PRINT_CHAR 11

	#-- Segmento de datos


	.text

	
bucle:	
	li a7, READ_CHAR 
	ecall	
	#-- Incrementar el caracter recibido en una unidad
	addi a0, a0, 1
	li a7, PRINT_CHAR
	ecall
	#-- Imprimir el salto de linea
	li a0, '\n'
	li a7, PRINT_CHAR
	ecall
	
	#-- Incrementar el puntero
	addi t0, t0, 4
	 
	
	b bucle
```
# Ejercicio 10
Modifica el programa del ejercicio 7 para que se impriman los valores del segmento de datos en hexadecimal usando el servicio PrintHex. Incializa el segmento de datos con las palabras: 10,11,12,13,14,15,127,255,0x00FABADA, 0xCAFEBACA
```assembly
# -- Modifica el programa del ejercicio 7 para que se impriman los valores del segmento de datos en hexadecimal usando el servicio PrintHex. 
#-- Incializa el segmento de datos con las palabras: 10,11,12,13,14,15,127,255,0x00FABADA, 0xCAFEBACA

	#-- Códigos de servicio
	.eqv EXIT 10
	.eqv PRINT_INT 1
	.eqv PRINT_CHAR 11
	.eqv PRINT_INT_HEX  34

	#-- Segmento de datos
	.data
datos:	.word 1,2,3,4,5,6,7,8,9,10,0x00FABADA, 0xCAFEBACA

	.text

	#-- t0 es un puntero al comienzo del segmento de datos
	la t0, datos
	
bucle:	
	#-- Leer palabra
	lw a0, 0(t0)
	#-- Imprimir el numero en la consola
	li a7, PRINT_INT_HEX
	ecall
	
	#-- Imprimir el salto de linea
	li a0, '\n'
	li a7, PRINT_CHAR
	ecall
	
	#-- Incrementar el puntero
	addi t0, t0, 4
	 
	
	b bucle
```
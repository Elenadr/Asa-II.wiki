# Ejercicio 1 
Escribe un programa que defina la variable contador cuyo valor inicial esté dado por el identificador INICIO. Dentro de un bucle infinito se incrementará esta varible en la cantidad indicada por el identificador INC. Para comprobar su funcionamiento usa los valores de INICIO = 100 e INC=10. No olvides colocar un Breakpoint en el bucle infinito, o bien ejecutarlo paso a paso
```assembly
#-- Escribe un programa que defina la variable contador cuyo valor inicial esté dado por el identificador INICIO. 
#-- Dentro de un bucle infinito se incrementará esta varible en la cantidad indicada por el identificador INC. 
#-- Para comprobar su funcionamiento usa los valores de INICIO = 100 e INC=10. 
#-- No olvides colocar un Breakpoint en el bucle infinito, o bien ejecutarlo paso a paso

#-- Definir el valor inicial para el contador
	.eqv INICIO 100
	.eqv INC 10
	
	.data
contador:	.word 0

	.text
	li x5, INICIO
	la x6, contador

bucle:
	sw x5, 0(x6)
	addi x5,x5, INC
	
	b bucle
```
# Ejercicio 2
Los identificadores definidos mediante la directiva .eqv son muy útiles. Nos permite por ejemplo assignar un identificador a un desplazamiento de una tabla, para acceder de una forma sencilla a sus elementos. En este programa se define una tabla de 4 palabra, con unos valores iniciales
```assembly
	.eqv E1 0
	.eqv E2 4
	.eqv E3 8
	.eqv E4 0xC
	
	.data
tabla:	.word 0xBEBECAFE, 0xFACEB00C, 0x00FABADA, 0xCACABACA
	
	.text
	
	la x5, tabla
	
	lw x10, E1(x5)	 #-- Se almacena bebecafe
	lw x11, E2(x5)	#-- Se almacena faceb00c
	lw x12, E3(x5)	#-- Se almacena 00fabada
	lw x13, E4(x5) #-- Se almacena cacabaca
	
	#-- Terminar
	li a7, 10
	ecall
```
Ejecuta el programa e indica los valores que se almacenan en los registros x10, x11, x12 y x13. Fíjate en cómo se están usando los identificadores E1, E2, E3 y E4
# Ejercicio 3
Modifica el programa anterior para que cada elemento de la tabla se incremente en INC unidades, donde INC es un identificador (prueba el programa con INC=1). El programa leerá cada elemento, lo incrementará en INC unidades y lo almacenará en su sitio. Simula el programa y comprueba que tras su ejecución, efectivamente todos los elementos de la tabla se han modificado
```assembly
#-- Modifica el programa anterior para que cada elemento de la tabla se incremente en INC unidades, 
#-- donde INC es un identificador (prueba el programa con INC=1). 
#-- El programa leerá cada elemento, lo incrementará en INC unidades y lo almacenará en su sitio. 
#-- Simula el programa y comprueba que tras su ejecución, efectivamente todos los elementos de la tabla se han modificado

	.eqv E1 0
	.eqv E2 4
	.eqv E3 8
	.eqv E4 0xC
	.eqv INC 1
	
	.data
tabla:	.word 0xBEBECAFE, 0xFACEB00C, 0x00FABADA, 0xCACABACA
	
	.text
	
	la x5, tabla
	
	lw x10, E1(x5)	 #-- Se almacena bebecafe
	lw x11, E2(x5)	#-- Se almacena faceb00c
	lw x12, E3(x5)	#-- Se almacena 00fabada
	lw x13, E4(x5) #-- Se almacena cacabaca
	
	#--Incrementar en una unidad los registros
	addi x10, x10, INC
	addi x11, x11, INC
	addi x12, x12, INC
	addi x13, x13, INC
	
	#-- aCTUALIZAR VALORES
	sw x10, E1(x5)
	sw x11, E2(x5)
	sw x12, E3(x5)
	sw x13, E4(x5)
	
	#-- Terminar
	li a7, 10
	ecall
```
# Ejercicio 4
Modifica el programa del contador del ejercicio 1 para que en vez de almacenar la cuenta en la variale contador, se envíe por el puerto de salida de la dirección 0xFFFF0000. Símulalo, coloca un Breakpoint en el bucle principal, y comprueba que en esa dirección se van almacenando los valores de contador
Si este programa se ejecutase en el RISC-V real se vería la cuenta en binario en los LEDs (Bueno, en realidad habría que añadir una pausa para ralentizar el micro, pero ya veremos cómo se hace)
```assembly
#-- Modifica el programa del contador del ejercicio 1 para que en vez de almacenar la cuenta en la variale contador, 
#-- se envíe por el puerto de salida de la dirección 0xFFFF0000. 
#-- Símulalo, coloca un Breakpoint en el bucle principal, y comprueba que en esa dirección se van almacenando los valores de contador

#-- Si este programa se ejecutase en el RISC-V real se vería la cuenta en binario en los LEDs 
#-- (Bueno, en realidad habría que añadir una pausa para ralentizar el micro, pero ya veremos cómo se hace)

#-- Definir el valor inicial para el contador
	.eqv INICIO 100
	.eqv INC 10
	.eqv LEDS 0xFFFF0000
	

	.text
	li x5, INICIO
	li x6, LEDS

bucle:
	sw x5, 0(x6)
	addi x5,x5, INC
	
	b bucle
```
# Ejercicio 5
Modifica el programa del ejercicio 4 para que el valor del contador se envíe a la dirección 0xFFFF0010 donde se encuentra el Display de 7 segmentos. Haz que el valor inicial sea de 0, y el incremento de 1. Lanza el display en el simulador y conéctalo. Simula el programa (no olvides el Breakpoint o bien bajar la velocidad de la ejecución). Observa lo que aparece en el display. ¿Qué valores del contador hace que aparezcan dígitos o letras reconocibles en el display? (hay 128 combinaciones posibles, 2 elevado a 7, sin tener en cuenta el punto)
```assembly
#-- Modifica el programa del contador del ejercicio 1 para que en vez de almacenar la cuenta en la variale contador, 
#-- se envíe por el puerto de salida de la dirección 0xFFFF0010.donde se encuentra el Display de 7 segmentos 
#-- Símulalo, coloca un Breakpoint en el bucle principal, y comprueba que en esa dirección se van almacenando los valores de contador

#-- ¿Qué valores del contador hace que aparezcan dígitos o letras reconocibles en el display? 
#-- (hay 128 combinaciones posibles, 2 elevado a 7, sin tener en cuenta el punto)

#-- Definir el valor inicial para el contador
	.eqv INICIO 0
	.eqv INC 1
	.eqv DISPLAY 0xFFFF0010
	

	.text
	li x5, INICIO
	li x6, DISPLAY

bucle:
	sw x5, 0(x6)
	addi x5,x5, INC
	
	b bucle
```
# Ejercicio 6
Escribe un programa que muestre por el display de 7-segmentos derecho el dígito 3. Utiliza un identificador para este valor que hace aparecer un 3. Obtén los valores para que aparezca uno 1, 2 y 4
```assembly
#-- Escribe un programa que muestre por el display de 7-segmentos derecho el dígito 3. 
# -- Utiliza un identificador para este valor que hace aparecer un 3. Obtén los valores para que aparezca uno 1, 2 y 4

	.eqv DISPLAY 0xFFFF0010
	.eqv DIGIT3  0x4F #-- PARA SACAR EN NUMERO 3 0X4F
	.eqv DIGIT1  0x06 		#-- NUMERO 1 0X6
	.eqv DIGIT2  0x5B 		#-- NUMERO 2 0X5B
	.eqv DIGIT4  0X66 		#-- NUMERO 4 0X66
	.text
	li x5, DISPLAY
	
	li x6, DIGIT3

	sw x6, 0(x5)

	
	li a7, 10
	ecall
```
# Ejercicio 7
Escribe un programa, similar al del ejercicio 2, donde se defina una tabla con 4 palabras, accesible mediante los identificadores E1, E2, E3 y E4. Esta tabla deberá estar inicializada con los valores que hacen aparecer los dígitos 1,2,3 y 4 en el display de 7 segmentos (calculados en el ejericico anterior). El valor de estos dígitos estará definido también con identificadores: DIG1, DIG2, DIG3 y DIG4
El programa leerá cada uno de estos valores de la tabla y los enviará al display, uno detrás de otro, de forma que al simularlo paso a paso veremos los dígitos 1,2,3 y 4
```assembly
#-- Escribe un programa, similar al del ejercicio 2, donde se defina una tabla con 4 palabras, accesible mediante los identificadores E1, E2, E3 y E4. 
#-- Esta tabla deberá estar inicializada con los valores que hacen aparecer los dígitos 1,2,3 y 4 en el display de 7 segmentos 
#-- (calculados en el ejericico anterior). El valor de estos dígitos estará definido también con identificadores: DIG1, DIG2, DIG3 y DIG4


#-- El programa leerá cada uno de estos valores de la tabla y los enviará al display, uno detrás de otro, 
# -- de forma que al simularlo paso a paso veremos los dígitos 1,2,3 y 4

	.eqv E1 0
	.eqv E2 4
	.eqv E3 8
	.eqv E4 0xC
	
	.eqv DIGIT1 0x06
	.eqv DIGIT2 0x5B
	.eqv DIGIT3 0x4F
	.eqv DIGIT4 0x66
	
	.eqv DISPLAY 0xFFFF0010
	
	.data
tabla:	
	.word DIGIT1
	.word DIGIT2
	.word DIGIT3
	.word DIGIT4
	
	.text
	
	la x5, tabla
	li x6, DISPLAY
	
	lw x10, E1(x5)	 #-- Se almacena bebecafe
	sw x10, 0(x6)
	lw x10, E2(x5)	#-- Se almacena faceb00c
	sw x10, 0(x6)
	lw x10, E3(x5)	#-- Se almacena 00fabada
	sw x10, 0(x6)
	lw x10, E4(x5) #-- Se almacena cacabaca
	sw x10, 0(x6)
	
	#-- Terminar
	li a7, 10
	ecall

```
# Ejercicio 8
Amplía la tabla para contener 10 valores, que hagan aparecer los dígitos del 0 al 9 en el display. El programa deberá leer los valores, uno a uno y mandarlos al display, para ver los dígitos del 0 al 9 en el display. Luego termina Todavía no sabemos hacer bucles así que hazlo igual que en el ejercicio anterior, con instrucciones lw y sw para cada dígito
```assembly
#-- Amplía la tabla para contener 10 valores, que hagan aparecer los dígitos del 0 al 9 en el display. 
#-- El programa deberá leer los valores, uno a uno y mandarlos al display, para ver los dígitos del 0 al 9 en el display. Luego termina

#-- Escribe un programa, similar al del ejercicio 2, donde se defina una tabla con 4 palabras, accesible mediante los identificadores E1, E2, E3 y E4. 
#-- Esta tabla deberá estar inicializada con los valores que hacen aparecer los dígitos 1,2,3 y 4 en el display de 7 segmentos 
#-- (calculados en el ejericico anterior). El valor de estos dígitos estará definido también con identificadores: DIG1, DIG2, DIG3 y DIG4


#-- El programa leerá cada uno de estos valores de la tabla y los enviará al display, uno detrás de otro, 
# -- de forma que al simularlo paso a paso veremos los dígitos 1,2,3 y 4

	.eqv E1 0
	.eqv E2 4
	.eqv E3 8
	.eqv E4 0xC
	.eqv E5 0x10
	.eqv E6 0x14
	.eqv E7 0x18
	.eqv E8 0x1C
	.eqv E9 0x20
	.eqv E10 0x24
	
	.eqv DIG0 0x3F  #-- Digito 0
	.eqv DIG1 0x06  #-- Digito 1
	.eqv DIG2 0x5B  #-- Digito 2
	.eqv DIG3 0x4F  #-- Digito 3
	.eqv DIG4 0x66  #-- Digito 4
	.eqv DIG5 0x6D  #-- Digito 5
	.eqv DIG6 0x7D  #-- Digito 6
	.eqv DIG7 0x07  #-- Digito 7
	.eqv DIG8 0x7F  #-- Digito 8
	.eqv DIG9 0x6F  #-- Digito 9
	
	.eqv DISPLAY 0xFFFF0010
	
	.data
tabla:  .word DIG0  #-- E1
	.word DIG1  #-- E2
	.word DIG2  #-- E3
	.word DIG3  #-- E4
	.word DIG4  #-- E5
	.word DIG5  #-- E6
	.word DIG6  #-- E7
	.word DIG7  #-- E8 
	.word DIG8  #-- E9
	.word DIG9  #-- E10
	
	.text
	
	la x5, tabla
	li x6, DISPLAY
	
	lw x10, E1(x5)	 #-- Se almacena bebecafe
	sw x10, 0(x6)
	
	lw x10, E2(x5)	#-- Se almacena faceb00c
	sw x10, 0(x6)
	
	lw x10, E3(x5)	#-- Se almacena 00fabada
	sw x10, 0(x6)
	
	lw x10, E4(x5) #-- Se almacena cacabaca
	sw x10, 0(x6)
	
	lw x10, E5(x5)
	sw x10, 0(x6)
	
	lw x10, E6(x5)
	sw x10, 0(x6)
	
	lw x10, E7(x5)
	sw x10, 0(x6)
	
	lw x10, E8(x5)
	sw x10, 0(x6)
	
	lw x10, E9(x5)
	sw x10, 0(x6)
	
	lw x10, E10(x5)
	sw x10, 0(x6)
	
	#-- Terminar
	li a7, 10
	ecall

```
# Ejercicio 9
Escribe un programa que saque por el display de 7 segmentos derecho una cuenta atrás: 9, 8, 7....0 al llegar a 0 volverá otra vez mostrar el 9 y repetir la cuenta atrás indefinidamente (bucle infinito). Simula tu programa sin poner breakpoints, pero a baja velocidad, para que puedas ver la cuenta en acción
```assembly
#-- Escribe un programa que saque por el display de 7 segmentos derecho una cuenta atrás: 9, 8, 7....0 
#-- al llegar a 0 volverá otra vez mostrar el 9 y repetir la cuenta atrás indefinidamente (bucle infinito). 
#-- Simula tu programa sin poner breakpoints, pero a baja velocidad, para que puedas ver la cuenta en acción

	.eqv E1 0
	.eqv E2 4
	.eqv E3 8
	.eqv E4 0xC
	.eqv E5 0x10
	.eqv E6 0x14
	.eqv E7 0x18
	.eqv E8 0x1C
	.eqv E9 0x20
	.eqv E10 0x24
	
	.eqv DIG0 0x3F  #-- Digito 0
	.eqv DIG1 0x06  #-- Digito 1
	.eqv DIG2 0x5B  #-- Digito 2
	.eqv DIG3 0x4F  #-- Digito 3
	.eqv DIG4 0x66  #-- Digito 4
	.eqv DIG5 0x6D  #-- Digito 5
	.eqv DIG6 0x7D  #-- Digito 6
	.eqv DIG7 0x07  #-- Digito 7
	.eqv DIG8 0x7F  #-- Digito 8
	.eqv DIG9 0x6F  #-- Digito 9
	
	.eqv DISPLAY 0xFFFF0010
	
	.data
tabla:  .word DIG9  #-- E1
	.word DIG8  #-- E2
	.word DIG7  #-- E3
	.word DIG6  #-- E4
	.word DIG5  #-- E5
	.word DIG4  #-- E6
	.word DIG3  #-- E7
	.word DIG2  #-- E8 
	.word DIG1  #-- E9
	.word DIG0  #-- E10
	
	.text
	
	la x5, tabla
	li x6, DISPLAY

bucle:
	lw x10, E1(x5)	 #-- Se almacena bebecafe
	sw x10, 0(x6)
	
	lw x10, E2(x5)	#-- Se almacena faceb00c
	sw x10, 0(x6)
	
	lw x10, E3(x5)	#-- Se almacena 00fabada
	sw x10, 0(x6)
	
	lw x10, E4(x5) #-- Se almacena cacabaca
	sw x10, 0(x6)
	
	lw x10, E5(x5)
	sw x10, 0(x6)
	
	lw x10, E6(x5)
	sw x10, 0(x6)
	
	lw x10, E7(x5)
	sw x10, 0(x6)
	
	lw x10, E8(x5)
	sw x10, 0(x6)
	
	lw x10, E9(x5)
	sw x10, 0(x6)
	
	lw x10, E10(x5)
	sw x10, 0(x6)
	
	b bucle

```
# Ejercicio 10
¿Sabrías hacer un programa que muestre una animación en el display de 7 segmentos en la que sólo hay un único segmento encendido cada vez, que va recorriendo el perímetro en sentido horario? Primero se enciende el segmento a, luego el b, luego el c... y finalmente el f (el g no se enciende nunca). Se repite en un bucle infinito. Usa sólo las instrucciones que conocemos hasta el momento
```assembly
#-- ¿Sabrías hacer un programa que muestre una animación en el display de 7 segmentos en la que sólo hay un único segmento encendido 
#-- cada vez, que va recorriendo el perímetro en sentido horario? 
#-- Primero se enciende el segmento a, luego el b, luego el c... y finalmente el f (el g no se enciende nunca). 
#-- Se repite en un bucle infinito. Usa sólo las instrucciones que conocemos hasta el momento

	.eqv E1 0
	.eqv E2 4
	.eqv E3 8
	.eqv E4 0xC
	.eqv E5 0x10
	.eqv E6 0x14
	
	.eqv SEGA 0x01  #-- sEGMENTO A
	.eqv SEGB 0x02  #-- sEGMENTO B
	.eqv SEGC 0x04  #-- sEGMENTO C
	.eqv SEGD 0x08  #--sEGMENTO D
	.eqv SEGE 0x10  #-- sEGMENTO E
	.eqv SEGF 0x20  #-- sEGMENTO F

	
	.eqv DISPLAY 0xFFFF0010
	
	.data
tabla:  .word SEGA  #-- E1
	.word SEGB  #-- E2
	.word SEGC  #-- E3
	.word SEGD  #-- E4
	.word SEGE  #-- E5
	.word SEGF  #-- E6
	
	.text
	
	la x5, tabla
	li x6, DISPLAY

bucle:
	lw x10, E1(x5)	 #-- Se almacena bebecafe
	sw x10, 0(x6)
	
	lw x10, E2(x5)	#-- Se almacena faceb00c
	sw x10, 0(x6)
	
	lw x10, E3(x5)	#-- Se almacena 00fabada
	sw x10, 0(x6)
	
	lw x10, E4(x5) #-- Se almacena cacabaca
	sw x10, 0(x6)
	
	lw x10, E5(x5)
	sw x10, 0(x6)
	
	lw x10, E6(x5)
	sw x10, 0(x6)
	
	b bucle

```
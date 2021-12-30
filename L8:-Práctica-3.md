Estudia los ejemplos presentados en esta sesión. Compréndelos muy bien. Modifícalos. Aplica lo aprendido a resolver los ejercicios. Algunos son muy sencillos, pero en otros tendrás que pensar más. Y tomar decisiones. Y resolver ambigüedades. Recuerda: hay infinitas soluciones. Los problemas se pueden resolver con programas diferentes
# Ejercicio 1

Escribir un programa que pida al usuario un número entero y que imprima por pantalla su carácter ASCII correspondiente. NOTA: Para que sea un caraćter ASCII visible, el entero deberá estar comprendido entre 33 y 126

Su funcionamiento se muestra en esta animación

![](https://github.com/myTeachingURJC/2019-20-LAB-AO/raw/master/wiki/L08/Ej01-1.gif)

```assembly
# -- Escribir un programa que pida al usuario un número entero y que imprima por pantalla su carácter ASCII correspondiente. 
#-- NOTA: Para que sea un caraćter ASCII visible, el entero deberá estar comprendido entre 33 y 126

	.include "servicios.asm"
	
	
	.data
msg:	.string "Introduzca codigo ASCII: "
msg2:	.string "El caracter es: "

	.text
	
	#-- Imprimimos la cadena
	la a0, msg
	li a7, PRINT_STRING
	ecall
	
	#-- Pedir número
	li a7, READ_INT
	ecall
	
	# --mover a registro temporal
	mv t0, a0
	
	#-- Imprimimos la otra cadena
	la a0, msg2
	li a7, PRINT_STRING
	ecall
	# Imprimir el ascii
	mv a0, t0
	li a7, PRINT_CHAR
	ecall
	#Punto de salida
	li, a7, EXIT
	ecall
```

# Ejercicio 2

Escribe un programa que pida al usuario que introduzca un carácter y que imprima su código ASCII. Su funcionamiento se muestra en esta animación

![](https://github.com/myTeachingURJC/2019-20-LAB-AO/raw/master/wiki/L08/Ej02-1.gif)

```assembly
#-- Escribe un programa que pida al usuario que introduzca un carácter y que imprima su código ASCII. 
#-- Su funcionamiento se muestra en esta animación

	.include "servicios.asm"

 	.data
msg:	.string "Introduzca un carácter: "
msg2:	.string "\nSu código ASCII es:  " 

	.text

	#-- Imprimimos la cadena
	la a0, msg
	li a7, PRINT_STRING
	ecall
	
	#-- Pedir número
	li a7, READ_CHAR
	ecall

	# --mover a registro temporal
	mv t0, a0
	
	#-- Imprimimos la otra cadena
	la a0, msg2
	li a7, PRINT_STRING
	ecall
	# Imprimir el ascii
	mv a0, t0
	li a7, PRINT_INT
	ecall
	
	#-- Punto de salida
	li,a7,EXIT
	ecall
```
# Ejercicio 3

Escribir un programa que pida un carácter al usuario y lo convierta a su número correspondiente. El carácter debe ser un dígito '0'-'9'. Si el usuario introduce un carácter diferente, se imprimirá un mensaje de error y se volverá a pedir otro carácter

Una vez que se ha introducido un carácter correcto, se convierte al número entero que representa y se imprime en la consola

![](https://github.com/myTeachingURJC/2019-20-LAB-AO/raw/master/wiki/L08/Ej03-1.gif)

```assembly

#-- Escribir un programa que pida un carácter al usuario y lo convierta a su número correspondiente. ç
#-- El carácter debe ser un dígito '0'-'9'. Si el usuario introduce un carácter diferente, 
#-- se imprimirá un mensaje de error y se volverá a pedir otro carácter

	.include "servicios.asm"

 	.data
msg1:	.string "Introduce un numero de un digito (0 - 9): "
error:   .string "\nCaracter inválido\n"
msg2:	.string "\nEl número es: "

	.text

bucle_pedir:	
	#--- Imprimir mensaje 1
	la a0, msg1
	li a7, PRINT_STRING
	ecall 
	
	#-- Pedir el dígito (es un caracter)
	li a7, READ_CHAR
	ecall
	
	#-- El dígito está en a0. Lo movemos a t0
	#-- Si es menor que '0' es incorrecto
	li t1, '0'
	blt a0, t1, no_valido
	
	#-- Si es mayor que '9' es incorrecto
	li t1, '9'
	bgt a0, t1, no_valido
	
	#-- El carácter es válido: Realizar la conversión
	li t1 '0'
	sub t2, a0, t1  #-- t2 = a0 - '0'
	
	#-- Imprimir el mensaje 2
	la a0, msg2
	li a7, PRINT_STRING
	ecall
	
	#-- Imprimir el numero en la consola: Servicio PRINT_INT
	mv a0, t2
	li a7, PRINT_INT
	ecall
	
	#-- Terminar: saltar al punto de salida
	b fin
	
no_valido:

	#-- El digito introducido NO es valido
	#-- Imprimir mensaje de error
	la a0, error
	li a7, PRINT_STRING
	ecall	
	
	#-- volver a pedir
	b bucle_pedir

fin:
	#-- Punto de salida
	li,a7,EXIT
	ecall
```

# Ejercicio 4

Escribir un programa para realizar la conversión de una cadena de 2 caracteres en un número. Esta cadena se pide al usuario. NO se realizará comprobación de errores. Daremos por supuesto que los caracteres introducidos por el usuario son correctos. El resultado de la conversión se imprime en la consola. Usar la fórmula num = (d1 - 48) * 10 + (d0 - 48), donde d1 es el primer carácter de la cadena y d0 el segundo

![](https://github.com/myTeachingURJC/2019-20-LAB-AO/raw/master/wiki/L08/Ej04-1.gif)

```assembly
#-- Escribir un programa para realizar la conversión de una cadena de 2 caracteres en un número. 
#-- Esta cadena se pide al usuario. NO se realizará comprobación de errores. 
#-- Daremos por supuesto que los caracteres introducidos por el usuario son correctos. 
#-- El resultado de la conversión se imprime en la consola. Usar la fórmula num = (d1 - 48) * 10 + (d0 - 48), 
#-- donde d1 es el primer carácter de la cadena y d0 el segundo

	.include "servicios.asm"
	
	#-- Los dos dígitos + el cero, es el numeor máximoq ue s epuede introducir
	.eqv MAX 3
	# -- Segmento de datos
	.data
cad1:   .string "\nIntroduce cadena de dos dígitos: "
#--variable paa guardar el numeor introducido por el user
numcad: .space MAX
cad2:	.string "\nNúmero: "

	#-- Segmento de código
	.text
	#-- Imprimimos la cadena
	la a0, cad1
	li a7, PRINT_STRING
	ecall
	
	#-- Leemos la cadena por el teclado
	la a0, numcad
	li a1, MAX
	li a7, READ_STRING
	ecall
	
	#-- Usar la fórmula num = (d1 - 48) * 10 + (d0 - 48), 
	lb t1, 0(a0)
	addi t1, t1, -48 #--primer digito -48
	li t0, 10
	mul t1, t1, t0
	lb t2, 1(a0)
	addi t2, t2, -48
	add t3, t1, t2
	
	
	#-- Imprimimos la cadena
	la a0, cad2
	li a7, PRINT_STRING
	ecall
	#-- Imprimir el numero en consola
	mv a0,t3
	li a7, PRINT_INT
	ecall
	#-- Punto de salida
fin:	
	li, a7, EXIT
	ecall
```

# Ejercicio 5

Escribir un programa para pedir al usuario una cadena de como máximo 10 caracteres y convertirla a un número entero. NO se realizará una comprobación de errores. Debes implementar el algoritmo descrito en este apartado. En esta animación se muestra su funcionamiento

![](https://github.com/myTeachingURJC/2019-20-LAB-AO/raw/master/wiki/L08/Ej05-1.gif)

``` assembly
#--Escribir un programa para pedir al usuario una cadena de como máximo 10 caracteres y convertirla a un número entero. 
#-- NO se realizará una comprobación de errores. Debes implementar el algoritmo descrito en este apartado. 
# --    Inicializar el resultado parcial a cero: num = 0
#--    Repetir las siguientes acciones (bucle)
#--        Leer el carácter actual de la cadena (car)
#--           Si car es un salto de línea '\n', entonces hemos terminado. El resultado está en num
 #--          Multiplicar num por 10: num = num * 10
 #--          Convertir el dígito car a su número: n = car - '0'
 #--          Calcular: num = num + n
 #--          Apuntar al siguiente carácter
#--           Repetir el bucle

#-- En esta animación se muestra su funcionamiento

	.include "servicios.asm"
	#--  tAMAÑo máximo, 10 + el 0 
	.eqv MAX 11
	#-- Segmento de datos
	.data
cad1:	.string "\nIntroduzca cadena: "
cad2:   .string "\nNúmero: "
numcad: .space MAX
	
	#-- Segmento de código
	.text
	#-- Imprimimos la cadena
	la a0, cad1
	li a7, PRINT_STRING
	ecall
	#-- Leemos la cadena por el teclado
	la a0, numcad
	li a1, MAX
	li a7, READ_STRING
	ecall
# --    Inicializar el resultado parcial a cero: num = 0
	li t0, 0
#--    Repetir las siguientes acciones (bucle)
bucle:	
#--  Leer el carácter actual de la cadena (car)
# -- t1 = car
	lb t1, 0(a0) # -- en t1, tnemos caracter actual
	
#-- Si car es un salto de línea '\n', entonces hemos terminado. El resultado está en num
#-- si t1, barra n
	li t2, '\n'
	beq t1, t2, fin
	
	#-- Si no
 #-- Multiplicar num por 10: num = num * 10
 	li t2, 10
 	mul t0, t0, t2
 	
 #-- Convertir el dígito car a su número: n = car - '0'
 # n= t1 - '0'// t3 = n
 	addi, t3, t1, -48

 #-- Calcular: num = num + n
 	add t0, t0, t3
 	
 #-- Apuntar al siguiente carácter
 	addi a0, a0, 1
#-- Repetir el bucle
	b bucle
	
	#-- Punto de salida
fin:	
	#-- Imprimimos la cadena
	la a0, cad2
	li a7, PRINT_STRING
	ecall
		#-- Imprimir el numero en consola
	mv a0,t3
	li a7, PRINT_INT
	ecall
	li a7, EXIT
	ecall
```
# Ejercicio 6

Modificar el programa del ejercicio anterior para que el usuario pueda introducir también números negativos como cadenas, usando el carácter '-' al comienzo, y que se convierta la cadena correctamente al número positivo o negativo que le corresponda. NO se realizará una comprobación de errores. Se dará por sentado que el número introducido por el usuario es correcto (y que no tiene caracteres extraños)

![](https://github.com/myTeachingURJC/2019-20-LAB-AO/raw/master/wiki/L08/Ej06-1.gif)
```assembly
#--Modificar el programa del ejercicio anterior para que el usuario pueda introducir 
#--también números negativos como cadenas, usando el carácter '-' al comienzo, 
#-- y que se convierta la cadena correctamente al número positivo o negativo que le corresponda. 
#--NO se realizará una comprobación de errores. Se dará por sentado que el número introducido por 
#--el usuario es correcto (y que no tiene caracteres extraños)

	.include "servicios.asm"

	.eqv MAX 10

	.data

cadnum: .space MAX  #-- Cadena a convertir

msg1:   .string "\nIntroduzca cadena: "
msg2:   .string "\nNumero: "
			
	.text
	
	#-- Imprimir mensaje 1
	la a0, msg1
	li a7, PRINT_STRING
	ecall

	#-- Pedir cadena al usuario
	la a0, cadnum
	li a1, MAX
	li a7, READ_STRING
	ecall
		
	#--- t0: Resultado parcial
	li t0, 0
	
	#-- Primero comprobamos si hay signo
	#-- En el registro t6 metemos -1 ó 1
	#-- dependiendo de si tiene o no signo
	#-- Multiplicaremos el resultdo final por t6
	li t6, 1
	
	#--- Leer primer digito
	lb t1, 0(a0)
	
	#-- ¿NO es signo menos? --> ir al bucle principal
	li t5, '-'
	bne t1, t5, next_car
	
	#-- Es signo menos, guardar -1 en t6
	li t6, -1
	
	#-- Apuntar al siguiente caracter
	addi a0, a0, 1
	
	#-- Bucle principal
next_car:
	#--- Leer digito
	lb t1, 0(a0)
	
	#-- ¿Es \n? Hemos terminado
	#-- El resultado es el que esta en t0
	li t5, '\n'
	beq t1,t5, imprimir
	
	#-- El caracter no es cero
	#-- Multiplicar t0 por 10
	li t2, 10
	mul t0, t0, t2
	 
	#-- Obtener el numero del digito (t1 - '0')
	li t3, '0'
	sub t4, t1, t3  #-- t4 = t1 - '0
	
	#-- t0 = t0 + t4
	add t0, t0, t4
	
	#-- Apuntar al siguiente caracter
	addi a0, a0, 1
	
	#-- Repetir
	b next_car
	
	
imprimir:

        #-- El resultado está en t0
        #-- multiplicar t0 = t6 * t0
        #-- para añdir el signo
        mul t0, t6, t0
	
	#-- Imprimir el mensaje 2
	la a0, msg2
	li a7, PRINT_STRING
	ecall
	
	#-- Imprimir el numero calculado
	mv a0, t0
	li a7, PRINT_INT
	ecall
 
	#-- Terminar
	li a7, EXIT
	ecall
```
# Ejercicio 7

Escribe un programa que pida una cadena al usuario y que se almacene al comienzo del segmento de datos. Luego el programa la copiará a otra posición de memoria. Finalmente imprimirá la cadena copia en la consola

![](https://github.com/myTeachingURJC/2019-20-LAB-AO/raw/master/wiki/L08/Ej07-1.gif)

```assembly
#-- Escribe un programa que pida una cadena al usuario y que se almacene al comienzo del segmento de datos. 
#-- Luego el programa la copiará a otra posición de memoria. Finalmente imprimirá la cadena copia en la consola

	.include "servicios.asm"
	.eqv MAX 32
	
	.data
msg:	.string "\nIntroduce cadena: "
msg2:	.string "Cadena copia: "
cad:	.space MAX
cad2:	.space MAX

	.text
	
	#-- Imprimir mensaje 1
	la a0, msg
	li a7, PRINT_STRING
	ecall

	#-- Pedir cadena al usuario
	la a0, cad
	li a1, MAX
	li a7, READ_STRING
	ecall
	#------ Copiar la cadena 

	#-- Puntero a la cadena destino
	la t0, cad2
	
bucle:
	# lEER CARACTER ORIGINAL
	lb t1, 0(a0)
	
	#-- Almacenarlo
	sb t1, 0(t0)
	
	# es 0?
	beq t1,zero, fin
	
	#-- Incrementar los punteros
	addi a0, a0, 1
	addi t0, t0, 1
	
	#repetir
	b bucle
	
	
fin:
	#-- Imprimir mensaje 2
	la a0, msg2
	li a7, PRINT_STRING
	ecall
	la a0, cad2
	li a7, PRINT_STRING
	ecall
	#-- Punto de salida
	li a7, EXIT
	ecall
```

# Ejercicio 8

Escribe un programa que pida una cadena al usuario, la cifre y la imprima. El cifrado consistirá en sumar una constante K a cada uno de los caracteres de la cadena

En esta animación se muestra en funcionamiento, para un cifrado con K=5

![](https://github.com/myTeachingURJC/2019-20-LAB-AO/raw/master/wiki/L08/Ej08-1.gif)

```assembly
#-- Escribe un programa que pida una cadena al usuario, la cifre y la imprima. 
#-- El cifrado consistirá en sumar una constante K a cada uno de los caracteres de la cadena

	.include "servicios.asm"
	#-- Tamaño máximo de la cadena
	.eqv MAX 32
	
	#-- Constante a sumar, para cifrar
	.eqv K   5
	.data
msg:	.string "\nIntroduce una cadena: "
msg2:	.string "Cadena cifrada: "
cad:    .space MAX

	.text
		
	#-- Imprimir mensaje 1
	la a0, msg
	li a7, PRINT_STRING
	ecall

	#-- Pedir cadena al usuario
	la a0, cad
	li a1, MAX
	li a7, READ_STRING
	ecall
	
bucle:
	#-- Leer caracter
	lb t0, 0(a0)
	
	#-- Condicion de finalizacion
	li t1, '\n'
	beq t0, t1, fin
	
	#-- Sumar K al caracter
	addi t0,t0, K
	
	#-- Almacenar el caracter cifrado
	sb t0, 0(a0)
	
	#-- Apuntar al siguiente caracter
	addi a0, a0, 1
	
	#-- Repetir
	b bucle

	
fin:    #-- Hemos terminado
	#-- Imprimir el mensaje 2
	la a0, msg2
	li a7, PRINT_STRING
	ecall
	
	#-- Imprimir la cadena
	la a0, cad
	li a7, PRINT_STRING
	ecall			
	#-- Punto de salida
	li a7, EXIT
	ecall
```

# Ejercicio 9

Escribe un programa que pida una cadena al usuario y los caracteres que estén en minúsculas los pase a Mayúsculas. Sólo los caracteres 'a' - 'z' se pasan a mayúsculas, el resto se dejan igual

Este es un ejemplo de funcionamiento:

![](https://github.com/myTeachingURJC/2019-20-LAB-AO/raw/master/wiki/L08/Ej09-1.gif)

```assembly
#-- Escribe un programa que pida una cadena al usuario y los caracteres que estén en minúsculas los pase a Mayúsculas. 
#-- Sólo los caracteres 'a' - 'z' se pasan a mayúsculas, el resto se dejan igual

	.include "servicios.asm"
	.eqv MAX 32
	.data
msg:	.string "Introduce cadena: "
msg2:	.string "Cadena en mayúsculas: "
cad:	.space MAX
	.text
	#-- Imprimir mensaje 1
	la a0, msg
	li a7, PRINT_STRING
	ecall

	#-- Pedir cadena al usuario
	la a0, cad
	li a1, MAX
	li a7, READ_STRING
	ecall

bucle:		
	#----------- Pasar a mayúsculas
	#-- Leer caracter
	lb t0, 0(a0)
	
	#-- Condicion de terminacion
	beq t0, zero, fin
	
	#-- Si el caracter es menor que 'a' o mayor que 'z'
	#-- hay que pasar al siguiente
	li t1, 'a'
	blt t0,t1,next
	
	li t1, 'z'
	bgt t0, t1, next
	
	#-- Hay que pasarlo a mayusculas
	addi t0,t0,-32
	
	#-- Guardarlo
	sb t0, 0(a0)
	
next:
	#-- Pasar al siguiente caracter
	addi a0, a0, 1
	
	#-- Repetir
	b bucle

fin:	
	#-- Imprimir mensaje 1
	la a0, msg2
	li a7, PRINT_STRING
	ecall
	#-- Imprimir la cadena
	la a0, cad
	li a7, PRINT_STRING
	ecall
	# Punto de salida
	li a7, EXIT
	ecall
```

# Ejercicio 10

Escribe un programa que pida al usuario una cadena y la modifique para ponerla del revés. Deberá imprimir la cadena invertida

En esta animación se muestra un ejemplo de funcionamiento

![](https://github.com/myTeachingURJC/2019-20-LAB-AO/raw/master/wiki/L08/Ej10-1.gif)

```assembly
#-- Escribe un programa que pida al usuario una cadena y la modifique para ponerla del revés. Deberá imprimir la cadena invertida

	.include "servicios.asm"
	.eqv MAX 32
	.eqv K   5
	
	.data
msg:	.string "Introduce cadena: "
msg2:	.string "Cadena invertida: "
cad:	.space MAX

	.text
	
	#-- Imprimir mensaje msg1
	la a0, msg
	li a7, PRINT_STRING
	ecall
	
	#-- Pedir cadena al usuario
	la a0, cad
	li a1, MAX
	li a7, READ_STRING
	ecall
	
	#-- t1 es el puntero derecho
	#-- Para obtenerlo hay que recorrer la cadena hasta llegar al caracter '\n'
	mv t1, a0
recorrer:
	#-- Leer car
	lb t2, 0(t1)
	
	#-- ¿Es \n?
	li t3, '\n'
	beq t2, t3, fin_recorrer
	
	#-- No hemos llegado al final
	addi t1, t1, 1
	
	#--- bucle
	b recorrer
fin_recorrer:	
	#-- Decrementar a1 en una unidad para que apunte al último
	#-- caracter
	addi t1,t1,-1

	#-- a0 es el puntero izquierod. t1 es el upntero derecho

bucle:
	#-- Condicion de salida: ¿puntero derecho <= puntero izquierdo?
	ble t1,a0 fin
	
	#-- Intercambiar los caracteres izquierdo y derecho
	#-- TODO

	#-- Leer caracter izquierdo
	lb t0, 0(a0)
	
	#-- Leer caracter derecho
	lb t2, 0(t1)
	
	#-- Intercambiarlos
	sb t2, 0(a0)
	sb t0, 0(t1)
	
	#-- Incrementar puntero izquierdo
	addi a0, a0, 1
	
	#-- Decrementar puntero derecho
	addi t1, t1, -1
	
	#-- Repetir
	b bucle
		
fin:    #-- Hemos terminado
	#-- Imprimir el mensaje 2
	la a0, msg2
	li a7, PRINT_STRING
	ecall
	
	#-- Imprimir la cadena
	la a0, cad
	li a7, PRINT_STRING
	ecall		
	# Punto de salida
	li a7, EXIT
	ecall
	
```
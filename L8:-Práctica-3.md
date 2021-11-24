Estudia los ejemplos presentados en esta sesión. Compréndelos muy bien. Modifícalos. Aplica lo aprendido a resolver los ejercicios. Algunos son muy sencillos, pero en otros tendrás que pensar más. Y tomar decisiones. Y resolver ambigüedades. Recuerda: hay infinitas soluciones. Los problemas se pueden resolver con programas diferentes
# Ejercicio 1

Escribir un programa que pida al usuario un número entero y que imprima por pantalla su carácter ASCII correspondiente. NOTA: Para que sea un caraćter ASCII visible, el entero deberá estar comprendido entre 33 y 126

Su funcionamiento se muestra en esta animación

![](https://github.com/myTeachingURJC/2019-20-LAB-AO/raw/master/wiki/L08/Ej01-1.gif)

# Ejercicio 2

Escribe un programa que pida al usuario que introduzca un carácter y que imprima su código ASCII. Su funcionamiento se muestra en esta animación

![](https://github.com/myTeachingURJC/2019-20-LAB-AO/raw/master/wiki/L08/Ej02-1.gif)

# Ejercicio 3

Escribir un programa que pida un carácter al usuario y lo convierta a su número correspondiente. El carácter debe ser un dígito '0'-'9'. Si el usuario introduce un carácter diferente, se imprimirá un mensaje de error y se volverá a pedir otro carácter

Una vez que se ha introducido un carácter correcto, se convierte al número entero que representa y se imprime en la consola

![](https://github.com/myTeachingURJC/2019-20-LAB-AO/raw/master/wiki/L08/Ej03-1.gif)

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

# Ejercicio 6

Modificar el programa del ejercicio anterior para que el usuario pueda introducir también números negativos como cadenas, usando el carácter '-' al comienzo, y que se convierta la cadena correctamente al número positivo o negativo que le corresponda. NO se realizará una comprobación de errores. Se dará por sentado que el número introducido por el usuario es correcto (y que no tiene caracteres extraños)

![](https://github.com/myTeachingURJC/2019-20-LAB-AO/raw/master/wiki/L08/Ej06-1.gif)

# Ejercicio 7

Escribe un programa que pida una cadena al usuario y que se almacene al comienzo del segmento de datos. Luego el programa la copiará a otra posición de memoria. Finalmente imprimirá la cadena copia en la consola

![](https://github.com/myTeachingURJC/2019-20-LAB-AO/raw/master/wiki/L08/Ej07-1.gif)

# Ejercicio 8

Escribe un programa que pida una cadena al usuario, la cifre y la imprima. El cifrado consistirá en sumar una constante K a cada uno de los caracteres de la cadena

En esta animación se muestra en funcionamiento, para un cifrado con K=5

![](https://github.com/myTeachingURJC/2019-20-LAB-AO/raw/master/wiki/L08/Ej08-1.gif)

# Ejercicio 9

Escribe un programa que pida una cadena al usuario y los caracteres que estén en minúsculas los pase a Mayúsculas. Sólo los caracteres 'a' - 'z' se pasan a mayúsculas, el resto se dejan igual

Este es un ejemplo de funcionamiento:

![](https://github.com/myTeachingURJC/2019-20-LAB-AO/raw/master/wiki/L08/Ej09-1.gif)

# Ejercicio 10

Escribe un programa que pida al usuario una cadena y la modifique para ponerla del revés. Deberá imprimir la cadena invertida

En esta animación se muestra un ejemplo de funcionamiento

![](https://github.com/myTeachingURJC/2019-20-LAB-AO/raw/master/wiki/L08/Ej10-1.gif)

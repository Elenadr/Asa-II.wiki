# Ejercicio 1

Escribe un programa para RISC-V que asigne los siguientes valores a los registros indicados: x3=3, x4=4, x5=5, x6=6, x7=7 y x8=8. Ejecútalo paso a paso y comprueba que funciona correctamente. 
```assembly
# Programa que asigna los siguientes valores a los registros indicados.
# x3 = 3 ; x4 = 4; x5 = 5; x6 = 6 ; x7 = 7

	.text 
	
	addi x3, x0, 3
	addi x4, x0, 4
	addi x5, x0, 5
	addi x6, x0, 6
	addi x7, x0, 7
	
	li a7, 10
	
	ecall
```

# Ejercicio 2

Modifica el programa del contador de las actividades guiadas para que se incremente el registro x5 de dos en dos. Ejecútalo paso a paso para comprobar que funciona bien. ¿Cuál es la dirección de la primera instrucción?  
```assembly
#-- Modificacion de Programa contador
#-- El registro x5 ahora se incremeta de dos en dos indefinidamente

	.text
	
	#-- Inicializar el registro x5 a 0
	addi x5, x0, 0
	
bucle:
	#-- Incrementar el registro x5 en una unidad
	addi x5, x5, 2  #-- x5 = x5 + 1
	
	#-- Repetir indefinidamente		
	b bucle
```
# Ejercicio 3

Escribe un programa para el RISC-V para que el registro x3 tome los valores 0,1,2,3,4,5..., el x4 0,3,6,9,12,15... y el x5 0,5,10,15,20,25.... indefinidamente. Ejecútalo paso a paso para comprobarlo. 
```assembly

#-- Programa contador
#-- El registro x3 se incremeta indefinidamente
#-- El registro x4 se incremeta de 3 en 3 indefinidamente
#-- El registro x5 se incremeta de 5 en 5 indefinidamente

	.text
	
	#-- Inicializar los tres registros  a 0
	addi x3, x0, 0
	addi x4, x0, 0
	addi x5, x0, 0
	
bucle:
	#-- Incrementar el registro x5 en una unidad
	addi x3, x3, 1  #-- x5 = x5 + 1
	addi x4, x4, 3 #-- x4 = x4 + 3
	addi x5, x5, 5 #-- x5 = x5 + 5
	
	#-- Repetir indefinidamente		
	b bucle

```
# Ejercicio 4

Escribe un programa que ejecute las siguientes acciones:

    Inicializar el registro 6 a 0
    Restarle 1
    Terminar ¿Cual es el valor hexadecimal del registro 6 al terminar el programa?
```assembly
# Programa que inicializa registro 6 a cero y resta 1

	.text
	
	addi x6, x0, 0
	addi x6, x6, -1
	
	li a7, 10
	ecall

```


Ejercicio 5

Ejecuta este código paso a paso. ¿Qué es lo que hace?
```assembly
# Programa de investigacion

	.text
	
	addi x3, x0, 10
a:
	addi x3,x3,-1
	bgt x3,x0, a
	
	li a7, 10
	ecall
#Va restando de uno en uno, hasta que llega a cero

```

Ejercicio 6

Ejecuta este código paso a paso. ¿Qué es lo que hace?  
```assembly
	.text
	
	addi x5, x0, 5
	addi x6, x0, 6
	addi x7, x0, 0
a:
	beq x5,x0,fin
	add x7, x7, x6
	addi x5, x5, -1
	b a
fin:
	li a7, 10
	ecall

```

Ejercicio 7

El siguiente código NO se ensambla correctamente porque tiene errores. Introdúcelo en el simulador y soluciona los programas para que ensamble correctamente y se pueda ejecutar paso a paso. ¿Qué hace?  

```assembly

        .text

	addi x17, x0, 10
	addi x12, x0, 8
	addi x7, x0, 0
a:
	beq x17,x0,fin  #-- Comprueba terminacion
	add x7, x7, x12
	addi x17, x17, -1
	
	#-- repetir 
	
	b a
	
fin:
	li a7, 10
	ecall

```
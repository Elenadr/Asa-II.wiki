[Enunciado en pdf](https://github.com/Elenadr/Asa-II/blob/main/GISAM_JUL2020/2020-07-03-exam-Enunciado.pdf)

* mult.s
```assembly
#------------------------------------------------------------------
#- SUBRUTINA: MULT(A,B)
#-- Esta función multiplicad dos enteros
#-- ENTRADAS:
#--    a0: Entero 32 bits
#--    a1: Entero 32 bits
#-- SALIDAS:
#--    a0 : a*b multiplicado
#------------------------------------------------------------------

	.include "so.s"
	.globl mult
	
	.text
mult:	
	li t0, 0
bucle:	#-- comprobar terminación
	#-- si es 0, retornamos
	beqz a0, fin
	
	add t0, t0, a1
	addi a0, a0, -1
	
	b bucle

fin:	#-- Ssalida
	mv a0, t0
	ret
```


* test_mult.s
```assembly
#--- PROGRAMA PRINCIPAL
#-- El Programa para probar la función de multiplicación. Se pide al
#-- usuario que introduzca un número entero y que imprima en la consola la tabla
#-- de multiplicación, mostrando una operación en cada línea. 
#-- terminará

	.include "so.s"

	.data
msg:	.string "\nIntroduce un numero entero no negativo: "
msg1:	.string " * "
msg2:	.string " = "

	.text


	#-- PIDE al user el numreo
	la a0, msg
	li a7, PRINT_STRING
	ecall
	
	#-- Leemos el entero
	li a7, READ_INT
	ecall
	#-- guardar el numeor originarl 
	mv s0, a0
	li s1, 0
bucle:
	mv a0, s0
	li a7, PRINT_INT
	ecall
	#-- guardar el numeor originarl 
	mv s0, a0
	
	la a0, msg1
	li a7, PRINT_STRING
	ecall
	
	mv a0, s1
	li a7, PRINT_INT
	ecall
	#-- imprimir el igual
	la a0, msg2
	li a7, PRINT_STRING
	ecall
	
	mv a0, s0
	mv a1, s1
	jal mult
	
	#-- imprimir el resultado
	mv a0, t0
	li a7, PRINT_INT
	ecall
	# --- Imprimir un salto de linea
	li a0, '\n'
	li a7, PRINT_CHAR
	ecall
	
	#--- Incrementar el contador
	addi s1, s1, 1
		# -- Si s1 es menor a 11, repetir 
	li t0, 11
	blt s1, t0, bucle 
fin:	li a7, EXIT
	ecall

```


* exp.s
```assembly
#------------------------------------------------------------------
#- SUBRUTINA: exp(a, n)
#-- Esta función multiplicad dos enteros
#-- ENTRADAS:
#--    a0: base
#--    a1: exponente
#-- SALIDAS:
#--    a0 : resultado
#------------------------------------------------------------------

	.include "so.s"
	.globl exp
	
	.text
exp:	
	#-- creamos la pila
	addi sp, sp, -16
	#-- guardamos la direccion
	sw ra, 12(sp)
	
	#-- guardar en la pila sw0 y sw1
	sw s0, 8(sp)
	sw s1, 4(sp)
	#-- valor intermetiod
	sw s2, 2(sp)
	
	mv s0, a0
	mv s1, a1
	li s2, 1
bucle:	
	mv a0, s0
	mv a1, s2
	
	addi s1, s1, -1
	
	bgtz s1, bucle
	mv a0, s2
	
	lw s2, 2(sp)
	lw s1, 4(sp)
	lw s0, 8(sp)
	#--Devolvemos la direccion
	lw ra, 12(sp)
	#-- devolvemos la pila
	addi sp, sp, 16
	
fin:	#-- Ssalida
	ret
```


* testexp.s
```assembly
#--- PROGRAMA PRINCIPAL
#--para probar la función de cálculo de potencias. Se pide
#--al usuario que introduzca la base e imprime en la consola los cálculos para el
#--exponente desde 1 hasta 10, una operación en cada línea. 
#-- terminará

	.include "so.s"

	.data
msg:	.string "\nIntroduce la base (no negativo): "
msg1:	.string " ^ "
msg2:	.string " = "

	.text


	#-- PIDE al user el numreo
	la a0, msg
	li a7, PRINT_STRING
	ecall
	
	#-- Leemos el entero
	li a7, READ_INT
	ecall
	#-- guardar el numeor originarl 
	mv s0, a0
	li s1, 1
bucle:
	mv a0, s0
	li a7, PRINT_INT
	ecall
	
	la a0, msg1
	li a7, PRINT_STRING
	ecall
	
	mv a0, s1
	li a7, PRINT_INT
	ecall
	#-- imprimir el igual
	la a0, msg2
	li a7, PRINT_STRING
	ecall
	
	mv a0, s0
	mv a1, s1
	jal exp
	
	#-- imprimir el resultado
	mv t0, a0
	li a7, PRINT_INT
	ecall
	# --- Imprimir un salto de linea
	li a0, '\n'
	li a7, PRINT_CHAR
	ecall
	
	#--- Incrementar el contador
	addi s1, s1, 1
		# -- Si s1 es menor a 11, repetir 
	li t0, 11
	blt s1, t0, bucle 
fin:	li a7, EXIT
	ecall

```
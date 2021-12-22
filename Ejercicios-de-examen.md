# TELECO ENERO 2021
* max.s
```assembly
	.globl max
	.text

#---------------------------
# Funcion max(a,b) : funcion max
# max(128.500) = 500
# ENTRADAS:
# A0: pRIMER numero entero
# a1: Segundo numero entero

# SALIDAS:
# a0: Valor max
#---------------------------------
max:
	# funcion hoja: no hay que llamar a otra función
	#-- a,b Si a > b devuelvo a
	
	#-- si no devuelvo b
	bgt a0, a1, mayor_a0
	#-- cASO en el que a0<=a1
	#-- EL maximo es a1
	mv a0, a1
	
mayor_a0: #-- Valor max en a0

	#-- Punto de salida
	ret

```

* test_max.s
```assembly
#-----------------------------------
#-- Programa principal: Test_max
#-----------------------------------

	#-- Especificacion: Me piden que los codigos de los servicios
	#-- del sistema operativo se encuentre en el fichero so.s
	.include "so.s"
	
	#-- Constantes con los numeros a probar
	.eqv K1 20
	.eqv K2 30
	
	.data
msg1:	.string "\nCalcular valor max entre: "
msg2:   .string " y "
msg3:   .string "\nResultado: "
	
	.text
main:

	#--- Imprimir mensaje
	li a7, PRINT_STRING
	la a0, msg1
	ecall
	
	#-- Imprimir constante K1
	li a7, PRINT_INT
	li a0, K1
	ecall
	
	#--- Imprimir mensaje
	la a0, msg2
	li a7, PRINT_STRING
	ecall
	
	#-- Imprimir constante K2
	li a0, K2
	li a7, PRINT_INT
	ecall
	
	#-- Llamar a max
	li a0, K1
	li a1, K2
	jal max
	
	#-- Guardar el resultado en s0
	#-- (se podría usar tambien un registro temporal)
	mv s0, a0
	
	#--- Imprimir mensaje
	li a7, PRINT_STRING
	la a0, msg3
	ecall
	
	#-- Imprimir el resultado
	mv a0, s0
	li a7, PRINT_INT
	ecall

	#-- Terminar
	li a7, EXIT
	ecall

```
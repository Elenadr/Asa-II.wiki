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

* peso.s
```assembly

	.globl peso
	.text
	
#------------------------------------------------------
#-- Función peso(pcad) : Calcular el peso de una cadena
#--- ENTRADAS:
#-- a0: pcad: Puntero a la cadena
#-- SALIDA
#-- a0: Peso de la cadena
#------------------------------------------------------

peso:	
	#-- Función hoja: no llama a ninguna otra función
	#--(suspiro de alivio)
	
	
	# Recorrer la cadena sumando todos sus caracteres
	#-- Dejamos de recorrer la cadena al detectar \n o el 0
	
	#-- Variable para guardar el peso
	#-- t0: peso
	
	li t0,0
bucle:	
	# Leer el caracter
	lb t1,0(a0)
	
	#Comprobar si el caracter es 0
	beq t1,zero,fin
	#Comrpobar si el caractes es /n
	li t2, '\n'
	beq t1,t2,fin
	# SUmar el peso a la cuenta actual
	add t0,t0,t1
	#Apuntar añ siguiente caracter
	addi a0,a0,1
	# Repetir el bucle
	b bucle

fin:
	#-- Devolver e peso
	mv a0,t0
		
	#-- Punto de salida
	ret
```

* test_peso.s
```assembly
	.include "so.s"
	.data
msg:	.string "Peso de la cadena "
msg1:	.string ": "
cad:	.string "hola"

	.text

#--Programa principal
	#Imprimir msg generico
	la a0,msg
	li a7,PRINT_STRING
	ecall
	
	#Imprimir la cadena parámetro
	
	la a0,cad
	li a7,PRINT_STRING
	ecall
	
	#Imrpimir fin del msg
	la a0,msg1
	li a7,PRINT_STRING
	ecall
	
	#-- Llamar a peso()
	la a0,cad
	jal peso
	
	#-- En a0 está el peso
	li a7,PRINT_INT
	ecall
	
	#-- Punto de salida
	li a7,EXIT
	ecall
```
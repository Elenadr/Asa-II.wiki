[Enunciado en pdf](SF)

* len.s
```assembly
#------------------------------------------------------------------
#- SUBRUTINA: len(cad)
#-- Calcular la longitud de una cadena
#-- Como final de cadena se usa \0 y \n
#-- ENTRADAS:
#--    a0: Puntero a la cadena
#-- SALIDAS:
#--    a0: Longitud de la cadena
#------------------------------------------------------------------

	.globl len
	.include "so.s"
	.data
	
	.text
len:	

	li t0,0
bucle:	
	lb t1, 0(a0)
	#- Si el caracter es \n, terminar
	li t2, '\n'
	beq t1, t2, fin
	#-- Si es 0 terminar
	beq t1, zero, fin
	
	#-- si no sumamos al contador
	addi t0,t0,1
	#-- Apuntar siguinete carcaryer
	addi a0,a0,1
	b bucle
	
	
	# fin bucle
fin:

	#Punto de salida
	mv a0, t0	
	#-- salida
	ret
```

* reverse.s

```assembly
#-------------------------------------------------------
#--  SUBRUTINA: Reverse(cad)
#--  
#--  ENTRADA:
#--   a0: Puntero a la cadena a imprimir al reves
#--
#--  SALIDAS:
#--   Ninguna
#-------------------------------------------------------

	.globl reverse
	.include "so.s"
	.data

	.text
reverse:	

	lb t0, 0(a0)
	#- Si el caracter es \n, terminar
	li t1, '\n'
	beq t0, t1, fin
	#-- Si es 0 terminar
	beq t0, zero, fin
	
	#-- si no sumamos al contador
	addi t0,t0,1
	#-- Apuntar siguinete carcaryer
	addi a0,a0,1
	#------- Algoritmo recursivo
	
	#-- Es necesario crear la pila
	addi sp, sp, -16
	
	#-- Guardar la direccion de retonro
	sw ra, 12(sp)
	
	
	#-- Guardar el puntero a la cadena actual, para no
	#-- perderlo al llamar a reverse
	sw a0, 8(sp)

	#-- Obtener la subcadena
	addi a0, a0, 1
	
	#-- Imprimir la subcadena al reves
	jal reverse
	

	#-- Recuperar puntero de la pila
	lw a0, 8(sp)
		
	#-- Imprimir el primer caracter
	lb a0, 0(a0)
	li a7, PRINT_CHAR
	ecall

	#-- Recuperar la direccion de retorno
	lw ra, 12(sp)
	
	#-- Liberar la pila
	addi sp, sp, 16

	b fin

	#-- Ultimo nivel
terminar:
        #-- Aqui llega en el ultimo nivel
        #-- ESta es una instruccion nula, que se usa para poner un breakpoint
        #-- y saber el valor del sp en este último nivel
        addi zero, zero, 0  #--- ULTIMO NIVEL
        #-- El valor del sp es: 0x7fffefac
fin:
	#-- Imprimir la cadena 
	ret
```

* procesar.s
```assembly
#-------------------------------------------------------
#--  SUBRUTINA: procesar(cad)
#--  
#--  ENTRADA:
#--   a0: Puntero a la cadena 
#--
#--  SALIDAS:
#--   Ninguna
#-------------------------------------------------------
	.globl procesar
	.include "so.s"
	.data
long:	.string "Longitud cadena: "
inv:	.string "\nCadena invertida: "

	.text
procesar:
	#-- Es una funcion intermedia
	#-- Hay que crear la pila para guardar la direccion de retorno
	addi sp, sp, -16

	#-- Guardar la direccion de retorno
	sw ra, 12(sp)
	#-- FUNCIONES SUBRUTINA
	#-- Almacenar la direccion de la cadena para no perderla
	sw a0, 8(sp)
	#-- iMPRIMIR LONG
	la a0, long
	li a7, PRINT_STRING
	ecall
	
	lw a0, 8(sp)
	jal len
	#-- IMprimir long cadena
	li a7, PRINT_INT
	ecall
	
	#-- Imprimir reverse
	la a0, inv
	li a7, PRINT_STRING
	ecall
	
	lw a0, 8(sp)
	#-- llamar a reverse
	jal reverse

	#-- recuperar la direccion de retorno
	lw ra, 12(sp)
	# recuoerar la pila
	addi sp, sp, 16
	
	#-- Punto de salida
fin:	ret
```

* main.s
```assembly
#--- PROGRAMA PRINCIPAL
#-- El programa principal solicitará una cadena al usuario e invocará a la función
#-- procesar() para imprimir su longitud y la cadena del revés. El programa seguirá
#-- pidiendo cadenas al usuario hasta que se introduzca una cadena vacía (que
#-- se obtiene al apretar ENTER sin escribir la cadena). En ese momento
#-- terminará

	.include "so.s"
	.eqv MAX 1024
	.data
msg:	.string "Introduce una cadena: "
cad:	.space MAX

	.text
bucle:

	#-- PIDE al user cadena
	la a0, msg
	li a7, PRINT_STRING
	ecall
	#-- Leemos la cadena por el teclado
	la a0, cad
	li a1, MAX
	li a7, READ_STRING
	ecall
	
	lb t0, 0(a0)
	li t1, '\n'
	beq t0, t1, fin
	#-- llama a procesar
	jal procesar
	
	b  bucle
	
	#-- lee la cadena
	
#-- TERMINAR
fin:	li a7, EXIT
	ecall
```

Prueba tu programa con la cadena “Hola” y responde: ¿Qué valor tiene el registro
SP cuando se ejecuta la función reverse() en el nivel de mayor profundidad? (Es el
punto indicado en los comentarios del algoritmo).

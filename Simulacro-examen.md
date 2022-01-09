[Enunciado en pdf](https://github.com/Elenadr/Asa-II/blob/main/Simulacro_Examen/2019-11-Enunciado.pdf)
 
* upper

```assembly
 #------------------------------------------------------------------
#- SUBRUTINA: upper(pcad)
#-- COnvierte a mayusculas
#-- ENTRADAS:
#--    a0: Puntero a la cadena
#-- SALIDAS:
#--    nada
#------------------------------------------------------------------
	.globl upper
	
	#-- Segmento de código
	.text
upper:	
	#-- a0 es el puntero a la cadena
	#-- leer caracter
bucle:
	lb t0, 0(a0)
	beqz t0, fin
	
	#-- solo  cambiamos caracteres entre a y z
	li t1, 'a'
	blt t0,t1, next
	
	li t2, 'z'
	bgt t0,t2, next
	#-- para pasarlo a mayusculas hayq ue restar 32
	addi t0,t0,-32
	sb t0, 0(a0)
next:
	addi a0,a0,1
	b bucle
	
fin:	#--z  Punto de salida
	ret
```

* copiar

```assembly
 #------------------------------------------------------------------
#- SUBRUTINA: copiar(psrc, pdest)
#-- Debe copiar la cadena origen a la zona indicada por el
#-- puntero destino
#-- ENTRADAS:
#--    a0: Puntero a la cadena
#--    a1: Puntero a destino
#-- SALIDAS:
#--    nada
#------------------------------------------------------------------
	.globl copiar
	
	.text
	
copiar:	
bucle:
	#-- leeer caracter
	lb t0, 0(a0)
	#-- si es /0, terminar
	beqz t0, fin
	#-- copiar a destino
	sb t0, 0(a1)
	
	#-- incrementar punteros
	addi a0, a0, 1
	addi a1, a1, 1
	b bucle


fin:	#-- Ssalida
	ret
```

* procesar
```assembly
#------------------------------------------------------------------
#- SUBRUTINA: procesar(psrc, pdest)
#-- Esta función copia la cadena
#-- origen en la zona destino y la convierte a mayúsculas. 
#-- Para ello debe invocar alas funciones copiar() y upper() en el orden correcto
#-- ENTRADAS:
#--    a0: Puntero a la cadena
#--    a1: Puntero a destino
#-- SALIDAS:
#--    nada
#------------------------------------------------------------------
	.globl procesar
	
	.text
	
procesar:	
	#-- necesitamos la pila
	addi sp, sp, -16
	#-- almacenar dirección
	sw ra, 12(sp)
	
	#-- guardar direccion a1 en la pila
	sw a1, 0(sp)
	
	#--llamar a copiar
	jal copiar
	#-- reciperar dir destino
	lw a0, 0(sp)
	
	jal upper
	#-- recuperar direccion
	lw ra, 12(sp)
	#-- recuperar la pila
	addi sp, sp, 16
	#-- Ssalida
	ret
```

* main
```assembly
#--- PROGRAMA PRINCIPAL
#-- Pedirá una cadena al usuario y llamará a la función procesar(). 
#-- Después deberá imprimir la cadena procesada y luego
#-- la original.

	.include "so.s"
	.eqv MAX 1024
	.data
msg:	.string "\nIntroduce una cadena: "
msg1:	.string "\nCadena procesada: "
msg2:	.string "\nCadena original: "
cad:	.space MAX
cad2:	.space MAX

	.text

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
	la a0, cad
	la a1, cad2
	jal procesar
	
	#-- Imprime la cadena procesada
	la a0, msg1
	li a7, PRINT_STRING
	ecall
	
	#-- Imprimir cadena procesada
	la a0, cad2
	li a7, PRINT_STRING
	ecall
	
	#-- Imprime la cadena original
	la a0, msg2
	li a7, PRINT_STRING
	ecall
	
	la a0, cad
	li a7, PRINT_STRING
	ecall
	
#-- TERMINAR
fin:	li a7, EXIT
	ecall

```
# Ejercicio 1

Abre en el simulador el programa de la suma de los números enteros: suma-enteros.s Responde a las siguientes preguntas:
*  ¿Cuantas instrucciones en código máquina tiene?
* ¿Cuantos bytes de memoria ocupa el programa?
* Completa esta tabla, indicando la instrucción en código máquina y su dirección (alineada). 

``` assembly
#-- Programa para calcular la suma de los números enteros: 1+2+3+4+5+...
#-- El resultado se deja en el registros 6
#-- Usamos el registro x5 como contador: 1,2,3,4,5,6...
#-- En cada vuelta sumamos el valor de x5 a la cuenta acumulada en x6

	.text

	#-- Inicializamos los registros x5,x6 a 0
	addi x5, x0, 0
	addi x6, x0, 0
	
	#-- Bucle principal
bucle:
	#-- Incrementar contador principal
	addi x5, x5, 1   #-- x5 = x5 + 1
	
	#-- Obtener termino i-simo
	add x6, x6, x5  #-- x6 = x6 + x5
	
	#-- Repetir el bucle
	b bucle
#-- 
  #  ¿Cuantas instrucciones en código máquina tiene? 
  #-- 5 Instrucciones
  
   # ¿Cuantos bytes de memoria ocupa el programa?
   #-- 5 instrucciones x 4 bytes = 20 bytes de memoria
  
    #Completa esta tabla, indicando la instrucción en código máquina y su dirección (alineada)
    #Direccion 			Instruccion en codigp máquina
    
    #0x0040000			0x00000293

    #0x0040004			0x00000313
    #0x0040008			0x00128293
    #0x004000c			0x00530333
    #0x0040010			0xff9ff06f
    
    #Completa la tabla indicando qué byte del programa está almacenado en qué dirección
    #0x0040000			93
    #0x0040001			02
    #0x0040002			00	
    #0x0040003			00
    #0x0040004			13
    #0x0040005			03
    #0x0040006			00
    #0x0040007			00
    #0x0040008			93
    #0x0040009			82
    #0x004000a			12
    #0x004000b			00
    #0x004000c			33
    #0x004000d			03
    #0x004000e			53
    #0x004000f			00
    #0x0040010			6f
    #0x0040011			f0
    #0x0040012			9f
    #0x0040013			ff

```

# Ejercicio 2

    Modifica el programa de la suma de los números enteros (suma-enteros.s) para realizar la suma de los números pares: 2 + 4 + 6 + 8 + 10 + 

*  ¿Cuantas instrucciones en código máquina tiene?
* ¿Cuantos bytes de memoria ocupa el programa?
* Completa esta tabla, indicando la instrucción en código máquina y su dirección (alineada)

```assembly
#-- Programa para calcular la suma de los números enteros pares: 0+2+4+6+...
#-- El resultado se deja en el registros 6
#-- Usamos el registro x5 como contador: 0,2,4,6...
#-- En cada vuelta sumamos el valor de x5 a la cuenta acumulada en x6

	.text

	#-- Inicializamos los registros x5,x6 a 0
	addi x5, x0, 0
	addi x6, x0, 0
	
	#-- Bucle principal
bucle:
	#-- Incrementar contador principal
	addi x5, x5, 2   #-- x5 = x5 + 2
	
	#-- Obtener termino i-simo
	add x6, x6, x5  #-- x6 = x6 + x5
	
	#-- Repetir el bucle
	b bucle
#--¿Cuantas instrucciones en código máquina tiene? 5
#--¿Cuantos bytes de memoria ocupa el programa? 5x4
    #Completa esta tabla, indicando la instrucción en código máquina y su dirección (alineada)
    #Direccion 			Instruccion en codigp máquina
    
    #0x0040000			0x00000293

    #0x0040004			0x00000313
    #0x0040008			0x00128293
    #0x004000c			0x00530333
    #0x0040010			0xff9ff06f
 
 #Completa la tabla indicando qué byte del programa está almacenado en qué dirección
    #0x0040000			93
    #0x0040001			02
    #0x0040002			00	
    #0x0040003			00
    #0x0040004			13
    #0x0040005			03
    #0x0040006			00
    #0x0040007			00
    #0x0040008			93
    #0x0040009			82
    #0x004000a			12
    #0x004000b			00
    #0x004000c			33
    #0x004000d			03
    #0x004000e			53
    #0x004000f			00
    #0x0040010			6f
    #0x0040011			f0
    #0x0040012			9f
    #0x0040013			ff
```

# Ejercicio 3

Escribe un programa para calcular la sucesión de fibonacci: 0,1,1,2,3,5,8,13,21,34,55.. El programa es similar al de la suma de los números enteros: un bucle infinito. Dejar el resultado de cada iteración en el registro x7

* Simula el programa poniendo un Breakpoint para que se pare en cada iteración del bucle. Obten el valor del término f(10) de fibonacci
* ¿Cuántas instrucciones en código máquina tiene?
* ¿Cuantos bytes de memoria ocupa el programa?
* Completa esta tabla, indicando la instrucción en código máquina y su dirección (alineada)
```assembly
#-- Simula el programa sucesión de fibonacci: 0,1,1,2,3,5,8,13,21,34,55..

	.text

	#-- Inicializamos los registros x5,x6,x7 a 0
	addi x5, x0, 0
	addi x6, x0, 1
	addi x7, x0, 0
	
	#-- Bucle principal
bucle:
	#-- Incrementar contador principal
	
	add x7, x5, x6   #-- Guardo en x7, la suma de x5 + x6
	add x5, x6, x0   #-- Actualizo x5, con el valor de x6 y valor cer

	add x6, x7, x0   #actualizo x6 con el valor de x7
	
	
	#-- Repetir el bucle
	b bucle
#-- 
  #  ¿Cuantas instrucciones en código máquina tiene? 
  #-- 7 Instrucciones
  
   # ¿Cuantos bytes de memoria ocupa el programa?
   #-- 7 instrucciones x 4 bytes = 28 bytes de memoria
  
    #Completa esta tabla, indicando la instrucción en código máquina y su dirección (alineada)
    #Direccion 			Instruccion en codigp máquina
    
    #0x0040000			0x00000293

    #0x0040004			0x00100313
    #0x0040008			0x00000393
    
    #0x004000c			0x006283b3
    #0x0040010			0x000302b3
    #0x0040014			0x00038333
    #0x0040018			0xff5ff06f
    
 #Completa la tabla indicando qué byte del programa está almacenado en qué dirección
    #0x0040000			93
    #0x0040001			02
    #0x0040002			00	
    #0x0040003			00
    #0x0040004			13
    #0x0040005			03
    #0x0040006			10
    #0x0040007			00
    #0x0040008			93
    #0x0040009			03
    #0x004000a			00
    #0x004000b			00
    #0x004000c			b3
    #0x004000d			83
    #0x004000e			62
    #0x004000f			00
    #0x0040010			b3
    #0x0040011			02
    #0x0040012			03
    #0x0040013			00
    #0x0040014			33
    #0x0040015			83
    #0x0040016			00
    #0x0040017			6f
    #0x0040018			f0
    #0x0040019			5f
    #0x0040020			ff
```



# Ejercicio 4

Escribe un programa en ensamblador para calcular la expresión:
f = (a + b + c) - [(d - a) + (e + 3) - 30]
Implementa la expresión tal cual, sin aplicar simplificaciones ni cálculos previos
Comprueba el resultado para los valores de las variables: a=2, b=4, c=6, d=8, e=10

```assembly
#-- Escribe un programa en ensamblador para calcular la expresión:

#-- f = (a + b + c) - [(d - a) + (e + 3) - 30]
# -- a --> x3 --> 2
# -- b --> x4 --> 4
# -- c --> x5 --> 6
# -- d --> x6 --> 8
# -- e --> x7 --> 10
# -- f --> x10 --> 0
#--
	.text
	#-- Inicializo todos los registros
	addi x3,x0,2
	addi x4,x0,4
	addi x5,x0,6
	addi x6,x0,8
	addi x7,x0,10
	 #--Refistro para almacenar el reesultado, lo inicializo a cero
	addi x10,x0,0
	addi x17,x0,30
	addi x18,x0,3
	
	#--Calculo la expresion
	
	add  x11, x3, x4 #--Sumamos a + b y lo almacenamos en x10
	add x12, x11, x5 #-- Le añadimos c a la suma de + b y guaradmos en x12 //Con los valores dados, aqui tenemos acum,ulado 12
	
	sub x13, x6, x3 #-- guardo en x13, el resultado de d-a
	add x14, x7, x18 #-- sumo d con el 3
	add x15, x13, x14 #-- sumo x13, y x 14
	sub x16, x15, x17 #-- resto 30 a lo acumulado //con los valores aportaods aqui tenemos acumulado -11
	
	#--junt el primer termino almacenado en x12, con el segundo almacenado en x16
	sub x10, x12, x16 #-- //con los valores aportados, el resultado en x10=f=23
	
	#-- Terminar
	li a7,10
	ecall
```
# Ejercicio 5
 Obtén la expresión general que calcula el siguiente programa en ensamblador
* ¿Para qué valores se prueba?
* ¿Cuanto vale el resultado
* ¿Cuál es el valor del byte de la posición de memoria 0x00400015
* ¿Cuantos bytes de memoria ocupa este programa?

```assembly
	.text
	
	addi x5, x0, 3  #-- x5--> a = 3
	addi x6, x0, 5  #-- x6--> b = 5
	addi x7, x0, 7  #-- x7--> c = 7
	addi x8, x0, 9  #-- x8--> d = 9
			#-- x10--> f = 43
	
	
	sub x9, x7, x8   #--  (x7-x8)
	add x6, x6, x6   #--  (2*x6)
	add x6, x6, x6   #--  (4*x6)
	sub x9, x6, x9   #--  (4*x6)-(x7-x8)
	add x5, x5, x5   #--  (2*x5)
	add x5, x5, x9   #--  2*x5+ (4*x6)-(x7-x8)
	addi x10, x5, 15 #-- 15 + 2*x5+ (4*x6)-(x7-x8)
			#-- f = 15+ 2b + (4c -(c-d)) = 43 con calc
	
	#-- Terminar
	li a7, 10
	ecall 
 
 #-- Expresion x10 = 2x5 + 4x6 - (x7 - x8) + 15
 #--el bit en la posicion 15 a mi me sale que es el 03
 #--El programa tiene 13 instrucciones. Cada instrucción es de 4 bytes. Por tanto ocupa 13 * 4 = 52 bytes
```

# Ejercicio 6

¿Cuál es el código máquina de estas dos instrucciones?

  ```assembly
addi x0, x0, 0
  addi x0, x0, 0xFA
```
Analiza la diferencia entre ellos. A partir de esos código máquina, ¿Cuál crees que sería el código máquina de la instrucción addi x0, x0, 0xBB? Intenta obtener el código máquina por deducción, y luego compruébalo con el ensamblador

Obtén el código máquina de estas instrucciones. Escríbelas en binario y marca los bits que sean diferentes en ambas
```assembly
addi x0, x1, 0
addi x0, x2, 0
```
Repite el punto anterior pero con estas dos instrucciones. ¿Qué bits son diferentes?. ¿Podrías deducir en qué bits de la instrucción en código máquina se codifica el número de registro?
```assembly
addi x0, x0, 0
addi x31, x0, 0
```
```assembly
  .text
  addi x0, x0, 0 	#-- 0x00000013
  addi x0, x0, 0xFA 	#-- 0x0fa00013
 addi x0, x0, 0xBB	#-- 0x0bb00013
 
  addi x0, x1, 0        #-- 0x00008013  Binario  0000 0000 0000 0000 1000 0000 0001 0011
  addi x0, x2, 0	#-- 0x00010013  Binario  0000 0000 0000 0001 0000 0000 0001 0011
 			#--       		 ==== ==== ==== ===x x=== ==== ==== ====
  
  addi x0, x0, 0	#-- 0x00000013  Binario  0000 0000 0000 0000 0000 0000 0001 0011
addi x31, x0, 0		#-- 0x00000f93  Binario  0000 0000 0000 0000 0000 1111 1001 0011
			#--       		 ==== ==== ==== ==== ==== xxxx x=== ====
			#-- Parece que el número de registro se codifica los bits 7-11 (5 bits)

#--El registro 0 tiene esos 5 bits a 0: 00000
#--El registro 31 tiene esos 5 bits a 1: 11111
```

# Ejercicio 7
¿Qué dirección le corresponde a cada etiqueta en este programa?. Completa la tabla
```assembly
	.text 
	
ini:
a:	
	addi x5, x5, 3  
	addi x6, x6, 5  
	addi x7, x7, 7 
b:
	addi x8, x8, 9  
		
	sub x9, x7, x8   
	add x6, x6, x6  
	add x6, x6, x6
c:   
	sub x9, x6, x9  
	add x5, x5, x5  
	add x5, x5, x9
d:   
	addi x10, x5, 15 
	
	li a7, 10
fin:	ecall
last:

#-- Etiqueta 	Dirección
#--ini 		0x00400000
#--a 		0x00400000
#--b 		0x0040000c
#--c 		0x0040001c
#--d 		0x00400028
#--fin 		0x00400030
#--last 	0x00400034
```
# Ejercicio 8
Sabiendo que el PC tiene el valor 0x0040000C. ¿Qué instrucción de este program es la siguiente que se va a ejecutar?
```assembly

        .text
ini:
a:	
	addi x5, x5, 3  
	addi x6, x6, 5  
	addi x7, x7, 7 
b:
	addi x8, x8, 9  #--sE VA A EJECUTAR ESTA INSTRUCCION
		
	sub x9, x7, x8   
	add x6, x6, x6  
	add x6, x6, x6
c:   
	sub x9, x6, x9  
	add x5, x5, x5  
	add x5, x5, x9
d:   
	addi x10, x5, 15 
	
	li a7, 10
fin:	ecall
last:
```
# Ejercicio 9
Sabiendo que la etiqueta b tiene el valor 0x00502020. ¿Cual es el valor del resto de etiquetas de este fragmento de programa?. Commpleta la tabla
```assembly
#----- Fragmento de codigo (No es el principio)
b:
	addi x8, x8, 9  
		
	sub x9, x7, x8   
	add x6, x6, x6  
	add x6, x6, x6
c:   
	sub x9, x6, x9  
	add x5, x5, x5  
	add x5, x5, x9
d:   
	addi x10, x5, 15 
	
	li a7, 10
fin:	ecall
#-- 0x00502020

#-- Etiqueta 	Dirección
#-- b 		0x00502020
#--c 		0x00502030
#--d 		0x0050203c
#--fin 		0x00502044


#-- no se si entiendo el por que de esto
```
# Ejercicio 10
Escribe un programa en ensamblador que calcule esta expresión:
f = (d - c) + 15 - (a + b)
para los siguientes valores de las variables:

  a = 1, 2, 3, 4, 5....
    b = 2, 3, 4, 5, 6 ....
    c = 3, 4, 5, 6, 7 ....
    d = 4, 5, 6, 7, 8 ....
Así, en la primera iteración se calcula f para los valores: a=1, b=2, c=3, d=4. En la siguiente para a=2, b=3, c=4, d=5... ¿Cuánto vale la expresión en la iteración 10?. Simúlalo con breakpoints para comprobarlo
```assembly
#-- programa que calcule esta expresion 
#-- f = (d - c) + 15 - (a + b)
	.text
	
	addi x5, x0, 1  #-- x5--> a = 3
	addi x6, x0, 2  #-- x6--> b = 5
	addi x7, x0, 3  #-- x7--> c = 7
	addi x8, x0, 4  #-- x8--> d = 9
	addi x10, x0, 0	#-- x10--> f = 0
	addi x11, x0, 15
	
bucle:	
	sub x9, x8, x7   #--  (d-c)
	add x12, x9, x11  #--  (d-c) + 15
	
	add x11, x5, x6   #--  (a+b)
	
	sub x10, x12, x11   #-- (d - c) + 15 - (a + b)
	
	#-- Incrementar todos los valores en una unidad
	addi x5, x5, 1   #--  (2*x5)
	addi x6, x6, 1  #-- x6--> b = 5
	addi x7, x7, 1  #-- x7--> c = 7
	addi x8, x8, 1  #-- x8--> d = 9

b bucle

```
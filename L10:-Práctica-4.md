Nos acercamos al final del laboratorio. En el examen tendréis que hacer programas desde cero que tengan subrutinas de varios niveles, pila y habrá que preservar registros. Para entenderlo bien es necesario practicar. Mucho. Haz los ejercicios. Cuantos más mejor
# Ejercicio 1
1. Dentro de un programa principal se tiene el siguiente fragmento de código

``` assembly
#....

li s0, 30
li t0, 5
jal tarea1

mv a0, s0
mv a1, t0


#....
```
* ¿Cuanto valor a0?
30
* ¿Cuanto vale a1?
Indefinido.

2. Este fragmento de programa principal llama a la función print_int(num), que imprime en la connsola el número entero pasado como parámetro y no retorna ningún valor. ¿Es correcto? ¿Qué numeros se imprimen en la consola?
``` assembly
#....

li a0, 5
jal print_int

jal print_int 
#.....
```
No es correcto. La segunda llamada a jal. tiene a0 un valor indefinido.
Para solucionarlo, proponemos el siguiente código.
``` assembly
#....

li a0, 5
jal print_int

li a0, 5
jal print_int 
#.....
```

3. Este es un fragmento de código de un programa principal. ¿Cual es el valor del registro t0 al ejecutarse?
``` assembly
li t0, 5
li s0, 25
jal tarea1

addi s1, s0, 1

jal tarea2

addi s2, s1, 1
mv t0, s0
```
t0 vale, lo que valga s0, 25.

4. La función tarea1() no tiene ningún parámetro de entrada, ni retorna ningún valor. Este es un fragmento de código de su implementacion
```assembly
# -- Punto de entrada
tarea1: 
   mv t1, s0

#.....aquí habría más código...
```
¿Se está violando el convenio de uso de registros?
Sí, se está violando el convenio. No le puedo pasr información a la función por el parámetro s0.

5. La función inc(x) recibe un valor entero y lo devuelve incrementado en una unidad. Este es un fragmento de su implementación. ¿Es correcto?
```assembly
#-- Punto de entrada
inc: 

     #-- Leer el primer argumento
     mv s0, a0

     #-- Incrementar su valor en una unidad
     addi s0, s0, 1

     #-- Devolver el valor incrementado por a0
     mv a0, s0
     ret
```
La línea mv s0, a0, está violando el convenio.

6. Este es el un fragmento de la función par() que comprueba si el número de caracteres de una cadena es par. Si lo es, llama a la función mensaje_par() que imprime en la consola un mensaje indicando que es par. Luego devuelve por a0 el código 1. ¿Es correcto?
```assembly
#-- Punto de entrada
par:  

    #.... resto de instrucciones

    #.... es par
    li t0, 1

    #-- Imprimir mensaje
    jal mensaje_par

    #-- devolver codigo de retorno (que está en t0)
    mv a0, t0
    ret
```
Al llamar al mensaje par, perdemos los regstros temporales. Luego no es correcto, estamos devolviendo un valor indefinido.

# Ejercicio 2

1. En los siguientes fragmentos de código se está violando alguno de los convenios. Escribir el código necesario para solucionarlo,  e forma que se cumplan las normas de la ABI RISCV
Fragmento de código dentro de un programa principal
```assembly
#....

li s0, 30
li t0, 5
jal tarea1

mv a0, s0
mv a1, t0
// Está línea es erronea, despues de una funcion se pierde el valor t0. 
// Podemos corregir el programa cambiando t0 por s1, YA que con los registros estáticos no hay problema
#....
```
2. Este fragmento de programa principal. La función print_int(num) tiene un parámetro de entrada y ninguno de salida
```assembly
#....

li a0, 5
jal print_int
li a0, 5
jal print_int 
#.....
```
3.Fragmento de la función inc(x) recibe un valor entero y lo devuelve incrementado en una unidad
```assembly
#-- Punto de entrada
inc: 

     #-- Leer el primer argumento
     mv s0, a0

     #-- Incrementar su valor en una unidad
     addi s0, s0, 1

     #-- Devolver el valor incrementado por a0
     mv a0, s0
     ret
```
No podemos hacer eso con el s0, luego proponemos cambiarlo por a0
```assembly
li a0, 5
```
otra opcion usando so
```assembly
#-- Punto de entrada
inc: 

     #-- Reservar espacio para la pila
     addi sp, sp, -16

     #-- Almacenar s0 en la pila
     sw s0, 0(sp)

     #-- Leer el primer argumento
     mv s0, a0

     #-- Incrementar su valor en una unidad
     addi s0, s0, 1

     #-- Devolver el valor incrementado por a0
     mv a0, s0

     #-- Recuperar s0 de la pila
     lw s0, 0(sp)
     
     #-- Liberar espacio de la pila
     addi sp, sp, 16
     ret
```
4. Fragmento de la función par() que comprueba si el número de caracteres de una cadena es par. Si lo es, llama a la función mensaje_par() que imprime en la consola un mensaje indicando que es par. Luego devuelve por a0 el código 1
```assembly
#-- Punto de entrada
par:  

    #.... resto de instrucciones

    #.... es par
    li t0, 1

    #-- Imprimir mensaje
    jal mensaje_par
    #.... es par
    li t0, 1
    #-- devolver codigo de retorno (que está en t0)
    mv a0, t0
    ret
```

# Ejercicio 3

En un fichero tenemos este programa principal, que imprime un mensaje en la consola, llama a la función tarea1() y termina
```assembly
#-- Programa principal

	.include "servicios.asm"
	
	.data
msg:	.string "Programa principal\n"
	
	.text
	
	#-- Imprimir el mensaje
	la a0, msg
	li a7, PRINT_STRING
	ecall
	
	#-- Llamar a la funcion tarea1
	jal tarea1
	
	
	#-- Imprimir el mensaje
	la a0, msg
	li a7, PRINT_STRING
	ecall
	
	#-- Terminar
	li a7, EXIT
	ecall
``` 
La función tarea1() se encuentra en otro fichero:
```assembly
#---------------------------------
#-- Subrutina Tarea 1
#-- ENTRADAS: Ninguna
#-- SALIDAS: Ninguna
#---------------------------------

	#-- Punto de entrada
	.globl tarea1
	
	.include "servicios.asm"

	.data
msg:	.string "  Tarea 1\n" 	
			
	.text
	
	
#-------- Punto de entrada
tarea1:

	
	#-- Imprimir el mensaje
	la a0, msg
	li a7, PRINT_STRING
	ecall
	
			
#------- Punto de salida
	ret
```
El ejecutar el programa principal, se obtiene esto en la consola:
![](https://github.com/myTeachingURJC/2019-20-LAB-AO/raw/master/wiki/L10/Ej03-02.png)

Modificar la función tarea1() para que imprima el mensaje, llame a la función tarea2(), definida en otro fichero separado, imprima de nuevo el mensaje y termine. La función tarea2() imprime el mensaje " Tarea2" y termina

Al ejecutar el nuevo programa, la salida por consola debe ser como esta:
![](https://github.com/myTeachingURJC/2019-20-LAB-AO/raw/master/wiki/L10/Ej03-01.png)

* Tarea 1
```assembly
#---------------------------------
#-- Subrutina Tarea 1
#-- ENTRADAS: Ninguna
#-- SALIDAS: Ninguna
#---------------------------------

	#-- Punto de entrada
	.globl tarea1
	
	.include "servicios.s"

	.data
msg:	.string "  Tarea 1\n" 	
			
	.text
	
	
#-------- Punto de entrada
tarea1:

	#-- Es una función intermedia
	#-- Es una funcion que llama a orra funcion
	addi sp,sp,-16
	#-- Guardar direccion de retorno
	sw ra, 12(sp)
	#-- Imprimir el mensaje
	la a0, msg
	li a7, PRINT_STRING
	ecall
	
	#-- LLamar a la funcion tarea 2 
	jal tarea2
	
	#-- IMprimir el mensaje de nuevo
		#-- Imprimir el mensaje
	la a0, msg
	li a7, PRINT_STRING
	ecall
	#-- Recuperar direccion de retorno
	lw ra,12(sp)
	#-- Liberar la pila
	addi sp,sp,16
	
			
#------- Punto de salida
	ret
```
* Tarea 2
```assembly
#-- Función tarea 2
#-- Entrada: NINGUNO
#-- Salida: NINGUNO
#---------------
	.globl tarea2
	.include "servicios.s"
	.data
msg:	.string "  Tarea 2\n" 	
	.text
tarea2:
	#-- Imprimir el mensaje
	la a0, msg
	li a7, PRINT_STRING
	ecall
	#-- Punto salida
	ret
```

# Ejercicio 4

Escribir un programa principal que pida al usuario un número entero y llame a la función print_int(num) que imprime este número precedido por la cadena "-->". La función print_int tiene como parámetro de entrada el número entero y no devuelve nada. Tanto el programa principal como la función print_int() deben estar en archivos separadados

Esta es una animación del funcionamiento
![](https://github.com/myTeachingURJC/2019-20-LAB-AO/raw/master/wiki/L10/Ej04-1.gif)

* MainEjercicio4
```assembly
#-- Programa principal 
	.include "servicios.s"
	.data
msg:	.string "Introduce un numero: "

	.text
	# IMprimir msg
	la a0, msg
	li a7, PRINT_STRING
	ecall
	
	
	li a7, READ_INT
	ecall
	#eN A0 ESTÁ eñ num pedodp r eñ user
	
	
	
	#-- Pedir un número de usuario
	
	#-- Llama a la función print int(num)
	#li a0, 5
	jal print_int #-- Print int (5)
	
	#-- Punto salida
	li a7, EXIT
	ecall

```
* Funcion print_int
``` assembly
#-- Función print_int(num)
#-- Entrada: a0 -> numero entero a iprimir
#-- Salida: NINGUNO
#---------------------

	.globl print_int
	.include "servicios.s"
	
	.data
msg:	.string "--> "
	.text
	
	
print_int:
	# FUNCIÓN HOJA
	#No tiene que llamar a ninguna otra
	
	mv t0,a0
	
	# IMprimir el numero entero
	la a0, msg
	li a7, PRINT_STRING
	ecall
	
	mv a0,t0
	li a7, PRINT_INT
	ecall
	
	
	#Punto de salida
	ret

```
# Ejercicio 5

Ampliar el ejemplo anterior. La función print_int() debe imprimir un carácter '\n' al final. El programa pricipal debe invocar a la función operar(num) en vez de print_int() (el resto es igual). La subrutina operar() tiene como parámetro de entrada un número entero y no devuelve nada. Debe imprimir el valor del número entero pasado, llamando a print_int(), luego debe multiplicar este número por dos, llamando a la función mult2(), y finalmente debe volver a imprimir el número original llamando otra vez a print_int()

En esta animación se muestra el fucionamiento:
![](https://github.com/myTeachingURJC/2019-20-LAB-AO/raw/master/wiki/L10/EJ05-1.gif)

La función mult2(num) tiene como parámetro de entrada el número que se quiere multiplicar por dos. Como salida, devuelve por a0 el número multplicado por dos

* main_5.s
``` assembly
#-- Programa principal 
	.include "servicios.s"
	.data
msg:	.string "Introduce un numero: "

	.text
	# IMprimir msg
	la a0, msg
	li a7, PRINT_STRING
	ecall
	
	
	li a7, READ_INT
	ecall
	#eN A0 ESTÁ eñ num pedodp r eñ user
	
	
	
	#-- Pedir un número de usuario
	
	#-- Llama a operar
	jal operar #-- Print int (5)
	
	#-- Punto salida
	li a7, EXIT
	ecall
```
* Print_int.s
``` assembly
#-- Función print_int(num)
#-- Entrada: a0 -> numero entero a iprimir
#-- Salida: NINGUNO
#---------------------

	.globl print_int
	.include "servicios.s"
	
	.data
msg:	.string "--> "
	.text
	
	
print_int:
	# FUNCIÓN HOJA
	#No tiene que llamar a ninguna otra
	
	mv t0,a0
	
	# IMprimir el numero entero
	la a0, msg
	li a7, PRINT_STRING
	ecall
	
	mv a0,t0
	li a7, PRINT_INT
	ecall
	
	#Imprimir un \n
	li a0, '\n'
	li a7,PRINT_CHAR
	ecall
	#Punto de salida
	ret

```
* operar.s
``` assembly
## FUncion operar
##-- UN parametro de entrada
## ENTRADA -> Un numeor de entero
# -- SALIDA -> ninguna
#----------------------------------


	.globl operar
	.include "servicios.s"
	
	.text
	
	
operar:



	#-- FUNICON INTERMEDIA
	#-- Es una funcion que llama a otra función
	# Crear la pila
	addi sp, sp, -16
	# Guardar la direccion de retorno
	sw ra,12(sp)
	#-- a0: num
	#-- Fuardamos en la pila num 
	sw a0, 0(sp) 
	# Imptimit num llamando a print_int(num)
	jal print_int
	#-- a0 lo hemos perdidoooo
		
	#-- Multiplicar num * 2 func_mult2_
	lw a0,0(sp)
	jal mult2
	
	jal print_int
	#-- Volver a imprimir  num
	lw a0,0(sp)
	jal print_int
	#--Recuperar dir retorno
	lw ra,12(sp)
	# Crear la pila
	addi sp, sp, 16
	# PUnto de salitda
	ret
```
* func_mult.s
``` assembly
## FUncion mult2
##-- UN parametro de entrada
## ENTRADA -> NUmeor a mult por 2
# -- SALIDA -> El numero numero * 2
#----------------------------------


	.globl mult2
	.include "servicios.s"
	
	.text
	
	
mult2:
	 #-- FUncion hija
	 
	 li t0,2
	 mul a0,a0,t0
	
	# PUnto de salitda
	ret
```
# Ejercicio 6

Escribe el siguiente programa, formado por tres ficheros independientes: el programa principal, la función operar() y la función print_vec()

La función print_vect(x,y) tiene dos argumentos de entrada que son números enteros: la coordenada x y la coordenada y. No tiene ningún parámetro de salida. Se imprime en la consola el vector de esta forma: "(x,y)"
La función operar(x,y) tiene los mismos argumentos que print_vec. Imprime en la consola el vector original (x,y), llamando a print_vec y otro debajo con las componentes incrementadas en una unidad (x+1, y+1) (también llamando a print_vec)
El programa principal pide al usuario que introduzca las coordenadas x,y y luego llama a la función operar()

![](https://github.com/myTeachingURJC/2019-20-LAB-AO/raw/master/wiki/L10/Ej06-1.gif)

* main6.s

```assembly
#-- Programa principal
#-- pide al usuario que introduzca las coordenadas x,y y luego llama a la función operar()

	 .data
	 
msg1:   .string "\nCoordenada x: "
msg2:   .string "\nCoordenada x: "

        .include "servicios.s"

	.text
	
	#----- PROGRAMA PRINCIPAL ----------------
	#-- Imprimir mensaje desde programa principal
	la a0, msg1
	li a7, PRINT_STRING
	ecall
	
	#-- Pedir coordenada x
	li a7, READ_INT
	ecall
	
	#-- Guardar cordenada x en s0
	mv s0, a0

	#-- Imprimir mensaje desde coordenada y
	la a0, msg2
	li a7, PRINT_STRING
	ecall
	
	#-- Pedir coordenada y
	li a7, READ_INT
	ecall
	
	#-- Guardar cordenada y en a1
	mv a1, a0
	mv a0, s0

	jal operar
	
	#-- Terminar (Punto de salida)
	li a7, EXIT
	ecall
	#-----------------------------------------
```
* printvec.s

```assembly
# -- SUBRUTINA 
# -- print_vect(x,y)
# -- La función print_vect(x,y) tiene dos argumentos de entrada que son números enteros: 
# -- la coordenada x y la coordenada y. No tiene ningún parámetro de salida. Se imprime en la consola el vector de esta forma: "(x,y)"
# -- Entradas:
# -- 	a0:cOORDENADA x
# -- 	a1:cOORDENADA y
# -- Salidas:
# --   Ninguna
#------------------------------------------------------------------------------------------

	.globl print_vect

	.include "servicios.s"
	
	.text
	
print_vect:

	addi sp, sp, -16
	
	#-- Necesitamos guardar a0 en la pila
	sw a0, 0(sp)
	
	li a0, '('
	li a7, PRINT_CHAR
	ecall
	
	#-- Imprimir coordenada x
	lw a0, 0(sp)
	li a7, PRINT_INT
	ecall
	
	#-- Imprimir la coma
	li a0, ','
	li a7, PRINT_CHAR
	ecall
	
	#-- Imprimir coordenada y
	mv a0, a1
	li a7, PRINT_INT
	ecall
	
	li a0, ')'
	li a7, PRINT_CHAR
	ecall
	
	li a0, '\n'
	li a7, PRINT_CHAR
	ecall
	
	addi sp, sp, 16	
	ret
	
```
* operar.s

```assembly
# -- SUBRUTINA 
# -- operar(x,y)
# -- tiene los mismos argumentos que print_vec. Imprime en la consola el vector original (x,y), llamando a print_vec 
# --  otro debajo con las componentes incrementadas en una unidad (x+1, y+1) (también llamando a print_vec)
# -- Entradas:
# -- 	a0:cOORDENADA x
# -- 	a1:cOORDENADA y
# -- Salidas:
# --   Ninguna
#------------------------------------------------------------------------------------------

	.globl operar

	.include "servicios.s"
	
	.text
	
operar:	

	#--- Crear pila
	addi sp, sp, -16
	
	#-- Guardar direccion de retorno
	sw ra, 12(sp)
	
	#-- Almacenar a0 y a1 en la pila
	sw a0, 8(sp)
	sw a1, 4(sp)

	#-- Imprimir el vector (x,y)
	jal print_vect
	
	#-- Recuperar x,y
	lw a0, 8(sp)
	lw a1, 4(sp)
	
	#-- Incrementar las coordenadas
	addi a0, a0, 1
	addi a1, a1, 1
	
	#-- Imprimir el vector incrementado (x+1, y+1)
	jal print_vect

	#-- Recuperar direccion de retorno
	lw ra, 12(sp)

	addi sp, sp, 16
	ret

```
# Ejercicio 7

Ampliar el programa anterior para que la función operar(x,y,incx,incy) admita ahora 4 argumentos: las coordenas x,y y los incrementos de x y de y. En vez de imprimirse el vector incrementado en una unidad cada componente, debe imprimir (x,y, x+incx, y+incy)

El programa principal llamará a la función operar(x,y,10,100), usando los valores constantes 10 y 100 para el incremento de la x y la y respectivamente

![](https://github.com/myTeachingURJC/2019-20-LAB-AO/raw/master/wiki/L10/Ej07-1.gif)
* main7.s

```assembly
#-- Programa principal
#-- pide al usuario que introduzca las coordenadas x,y y luego llama a la función operar()

	 .data
	 
msg1:   .string "\nCoordenada x: "
msg2:   .string "\nCoordenada x: "

        .include "servicios.s"

	.text
	
	#----- PROGRAMA PRINCIPAL ----------------
	#-- Imprimir mensaje desde programa principal
	la a0, msg1
	li a7, PRINT_STRING
	ecall
	
	#-- Pedir coordenada x
	li a7, READ_INT
	ecall
	
	#-- Guardar cordenada x en s0
	mv s0, a0

	#-- Imprimir mensaje desde coordenada y
	la a0, msg2
	li a7, PRINT_STRING
	ecall
	
	#-- Pedir coordenada y
	li a7, READ_INT
	ecall
	
	#-- Guardar cordenada y en a1
	mv a1, a0
	mv a0, s0

	#--- Llamar a la subrutina operar(x,y, 10, 100)
	li a2, 10
	li a3, 100
	jal opera
	
	#-- Terminar (Punto de salida)
	li a7, EXIT
	ecall
	#-----------------------------------------

```
* opera.s

```assembly
# -- SUBRUTINA 
# -- operar(x,y,xinc, yinc)
#-- Imprimir el vector (x,y)
#-- Imprimir el vector incrementado (x+xinc, y+yinc)
# -- Entradas:
# -- 	a0:cOORDENADA x
# -- 	a1:cOORDENADA y
# -- 	a2: Incremento de x
# -- 	a3: Incremento de y
# -- Salidas:
# --   Ninguna
#------------------------------------------------------------------------------------------

	.globl opera

	.include "servicios.s"
	
	.text
	
opera:	

	#--- Crear pila
	addi sp, sp, -32
	
	#-- Guardar direccion de retorno
	sw ra, 28(sp)
	
	#-- Almacenar a0 y a1 en la pila
	sw a0, 0(sp)
	sw a1, 4(sp)
	sw a2, 8(sp)
	sw a3, 12(sp)

	#-- Imprimir el vector (x,y)
	jal print_vect
	
	#-- Recuperar x,y
	lw a0, 0(sp)
	lw a1, 4(sp)
	lw a2, 8(sp)
	lw a3, 12(sp)
	
	#-- Incrementar las coordenadas
	add a0, a0, a2
	add a1, a1, a3
	
	#-- Imprimir el vector incrementado (x+1, y+1)
	jal print_vect

	#-- Recuperar direccion de retorno
	lw ra, 28(sp)

	addi sp, sp, 32
	ret

```

# Ejercicio 8

Escribe el siguiente programa, formado por tres ficheros independientes: el programa principal, la función box(car,anch,alt) y la función line(car,anch)

    La line(car,anch) tiene dos argumentos de entrada. El primer es un caracter y el segundo un entero. No tiene ningún parámetro de salida. Se imprime una línea formada por el carácter car repetido anch veces

    La función box(car, anch, alt) tiene tres argumentos de entrada: un carácter, la anchura y la altura. No tiene ningún parámetro de salida. Imprime un rectángulo en la consola formado por el carácter car, y con las dimensiones de altura y anchura indicadas en los parámetros

El programa principal pide al usuario que introduzca el carácter, la anchura y la altura. Luego llama a box() co nestos parámetros para imprimir el rectángulo en la consola. Por último termina

![](https://github.com/myTeachingURJC/2019-20-LAB-AO/raw/master/wiki/L10/Ej08-1.gif)
* main.s

```assembly
#-- Programa principal
#-- pide al usuario que introduzca que introduzca el carácter, la anchura y la altura. 
#-- Luego llama a box() co nestos parámetros para imprimir el rectángulo en la consola. Por último termina

	 .data
	 
msg1:   .string "\nCaracter: "
msg2:   .string "\nAnchura: "
msg3:   .string "\nAltura: "

        .include "servicios.s"

	.text
	
	#----- PROGRAMA PRINCIPAL ----------------
	#-- Imprimir mensaje desde programa principal
	la a0, msg1
	li a7, PRINT_STRING
	ecall
	
	#-- Pedir CARACTER
	li a7, READ_CHAR
	ecall
	
	#-- Guardar char en s0
	mv s0, a0

	#-- Pedir anchura
	la a0, msg2
	li a7, PRINT_STRING
	ecall
	
	#-- Pedir anchura
	li a7, READ_INT
	ecall
	
#-- Guardar altura en a2
	mv s1, a0
	
	#-- Pedir altira
	la a0, msg3
	li a7, PRINT_STRING
	ecall
	
	li a7, READ_INT
	ecall
	#-- Guardar altura en a2
	mv a2, a0
	
	#--- Llamar a la subrutina box(car, anch, alt)
	mv a0, s0
	mv a1, s1
	#--- Llamar a la subrutina box
	jal box
	
	#-- Terminar (Punto de salida)
	li a7, EXIT
	ecall
	#--------------------------------------
```
* box.s

```assembly
# -- SUBRUTINA 
# -- box(car,anch,alt)
# -- Entradas:
# -- 	a0: car
# -- 	a1: anch
# --    a2: alt
# -- Salidas:
# --   Ninguna
#------------------------------------------------------------------------------------------

	.globl box

	.include "servicios.s"
	
	.text
	
box:

	addi sp, sp, -16
	
	#-- Guardar direccion de retorno
	sw ra, 12(sp)
	
	#-- Almacenar a0 y a1, a2 en la pila
	sw a0, 0(sp)
	sw a1, 4(sp)

	#-- Necesitamos guardar a0 en la pila
	sw s0, 8(sp)
	mv s0, a2
bucle:
	#--- Si quedan 0 lineas por imprimir--> terminar	
	beq s0, zero, fin
	
	#-- Recuperar parametros de la pila
	lw a0, 0(sp) #-- Caracter
	lw a1, 4(sp) #-- Anchura
	
	#-- Imprimir una linea
	jal line
	
	#-- Queda un linea menos por imprimir
	addi s0, s0, -1
	
	#-- Siguiente linea
	b bucle
fin:	
	lw s0, 8(sp)
	#-- Recuperar direccion de retorno
	lw ra, 12(sp)
	
	addi sp, sp, 16	
	ret
	
```
* line.s

```assembly
# -- SUBRUTINA 
# -- line(car,anch)
# -- Se imprime una línea formada por el carácter car repetido anch veces
# -- Entradas:
# -- 	a0: catacyer
# -- 	a1: entero
# -- Salidas:
# --   Ninguna
#------------------------------------------------------------------------------------------

	.globl line

	.include "servicios.s"
	
	.text
	
line:
bucle:	
	# -- comprobación de fin
	beq a1, t0, fin
	
	# -- Imprimir el caracter
	li a7, PRINT_CHAR
	ecall
	
	addi a1, a1, -1
	
	#-- fin bucle
	b bucle
	
fin:	#-- Mprimir caracter de newline
	li a0, '\n'
	li a7, PRINT_CHAR
	ecall
	ret
```
# Ejercicio 9

Escribe el siguiente programa, formado por dos ficheros independientes: el programa principal y la función concat(pcad1, pcad2)

    La función concat(pcad1, pcad2) tiene dos argumentos de entrada: son punteros a dos cadenas. No tiene ningún parámetro de salida. La cadena 2 se copia al final de la cadena 1 (los caracteres '\n' y '\0' del cadena 1 se aliminan, sobreescribiendo encima los de la cadena 2) de forma que la cadena 1 es ahora una única cadena, formada mediante la concatenación de la primera con la segunda
```assembly
#-----------------------------------------------------
#-- Funcion: concat(pcad1, pcad2)
#--
#-- Concatenar la cadena 2 a la 1
#--
#-- ENTRADAS:
#--  a0: Puntero a la cadena 1
#--  a1: Puntero a la cadena 2
#-- SALIDAS: Ninguna
#----------------------------------------------------

	#-- Punto de entrada
	.globl concat
	
	.text
concat:	

	#--Ir al final de la cadena 1
	
bucle:	
	li t1, '\n'
	lb t0, 0(a0)
	
	#-- Si llegamos al caracter '\n' hemos terminado
	beq t0, t1, copiar
	
	#-- Apuntar al siguiente caracter
	addi a0, a0, 1
	
	#-- Repetir
	b bucle
	
	#-- Copiar la cadena 2 a continuacion de la 1
copiar:	
	#-- Leer caracter de cadena 2
	lb t1, 0(a1)
	
	#-- Copiarlo en la cadena 1
	sb t1, 0(a0)
	
	#-- Si es el caracter \0 terminar
	beq t1, zero, fin
	
	#-- Incrementar los punteros
	addi a0, a0, 1
	addi a1, a1, 1
	
	#-- Repetir
	b copiar
	
fin:
	#-- Terminar
	ret

```
    El programa principal pide al usuario una cadena, luego un prefijo y finalmente un sufijo. Mediante llamadas a la función concat() debe construir una cadena formada por el prefijo-cadena-sufijo. Esta cadena se imprimirá en la consola
```assembly
#-- Programa principal
#-- pide al usuario una cadena, luego un prefijo y finalmente un sufijo. 
#-- Mediante llamadas a la función concat() debe construir una cadena formada por el prefijo-cadena-sufijo. 
#-- Esta cadena se imprimirá en la consola

	.include "servicios.s"
	.eqv MAX 1024
	.data
prefijo:  .space MAX
cadena:   .space MAX
sufijo:   .space MAX
msg:	.string "\nCadena: "
msg1:	.string "\nPrefijo: "
msg2:	.string "Sujifo: "
	
	.text
	
	#-- Imprimir el mensaje
	la a0, msg
	li a7, PRINT_STRING
	ecall
	
	#-- Leemos la cadena por el teclado
	la a0, cadena
	li a1, MAX
	li a7, READ_STRING
	ecall
		
	#-- Imprimir el mensaje
	la a0, msg1
	li a7, PRINT_STRING
	ecall
	
	#-- Leemos prejifo
	la a0, prefijo
	li a1, MAX
	li a7, READ_STRING
	ecall
	
	#-- Imprimir el mensaje sijigo
	la a0, msg2
	li a7, PRINT_STRING
	ecall
	
	#-- Leer el sujifo
	la a0, sufijo
	li a1, MAX
	li a7, READ_STRING
	ecall

	#-- Concatear la cadena al prefijo
	la a0, prefijo
	la a1, cadena
	jal concat

	#-- Concatenar el sufijo
	la a0, prefijo
	la a1, sufijo
	jal concat
	
	#-- Imprimir salto de linea
	li a0, '\n'
	li a7, PRINT_CHAR
	ecall
	
	#-- Imprimir la cadena completa
	la a0, prefijo
	li a7, PRINT_STRING
	ecall 		
	#-- Terminar
	li a7, EXIT
	ecall

```

![](https://github.com/myTeachingURJC/2019-20-LAB-AO/raw/master/wiki/L10/Ej09-1.gif)

# Ejercicio 10

Escribe el siguiente programa, formado por tres ficheros independientes: el programa principal, la función cifrar(pcad,k) y la función descifrar(pcad, k)
La función cifrar(pcad,k) tiene dos argumentos de entrada. El primer es un puntero a la cadena a cifrar y el segundo es la clave para cifrar. Es un número entero entre 1 y 255. Es el valor que se suma a cada carácter de la cadena original para cifrar
```assembly
# La función cifrar(pcad,k) tiene dos argumentos de entrada. 
#-- El primer es un puntero a la cadena a cifrar y el segundo es la clave para cifrar. 
#-- Es un número entero entre 1 y 255. Es el valor que se suma a cada carácter de la cadena original para cifrar
#-----------------------------------------------------
#-- Funcion: cifrar(pcad, k)
#--
#-- ENTRADAS:
#--  a0: Puntero a la cadena 1
#--  a1: clave (1 -255))
#-- SALIDAS: Ninguna
#----------------------------------------------------
#-- Punto de entrada
	.globl cifrar
	
	.text
cifrar:	
	
bucle:	
	# -- leer el caranter
	lb t0, 0(a0)
	
	#-- Si es '\n' hemos terminado
	li t1, '\n'
	beq t0, t1, fin
	
	# -- si no, sumamos la clave
	add t0, t0, a1
	
	#-- guardas cifrado
	sb t0, 0(a0)
	
	#-- Apuntar al siguiente caracter
	addi a0, a0, 1
	
	#-- Repetir
	b bucle
	
fin:
	#-- Terminar
	ret
```
La función descifrar(pcad, k) tiene los mismos parámetros que la función cifrar() pero realiza el descifrado. Está implementanda llamando a la función de cifrar pero con la clave -k (la clave cambiada de signo)
```assembly
# La función descifrar(pcad, k) tiene los mismos parámetros que la función cifrar() 
#-- Está implementanda llamando a la función de cifrar pero con la clave -k (la clave cambiada de signo)
#-----------------------------------------------------
#-- Funcion: cifrar(pcad, k)
#--
#-- ENTRADAS:
#--  a0: Puntero a la cadena 1
#--  a1: clave (1 -255))
#-- SALIDAS: Ninguna
#----------------------------------------------------
#-- Punto de entrada
	.globl descifrar
	
	.text
descifrar:	
	
	addi sp, sp, -16
	
	sw ra, 12(sp)
	
	#-- Multiplicar a1 por -1
	li t0, -1
	mul a1, a1,t0
	
	# -- llamar a ifrar
	jal cifrar
	
	lw ra, 12(sp)
	
	addi sp, sp, 16
	
fin:
	#-- Terminar
	ret
```
El programa principal pide al usuario que introduzca una cadena inicial y la clave. Imprime primero la cadena sin cifrar. Luego llama a cifrar() y la imprime cifrada. Después llama a descifrar() y la imprime descifrada. Finalmente termina
```assembly
#-- Programa principal
#-- pide al usuario que introduzca una cadena inicial y la clave. 
#-- Imprime primero la cadena sin cifrar. Luego llama a cifrar() y la imprime cifrada. 
#-- Después llama a descifrar() y la imprime descifrada. Finalmente termina

	.include "servicios.s"
	.eqv MAX 1024
	.data
cadena:  .space MAX
clave:   .space MAX

msg:	.string "\nCadena: "
msg1:	.string "Clave (0-255): "
msg2:	.string "Cadena sin cifrar: "
msg3:	.string "Cadena cifrada: "
msg4:	.string "Cadena descifrada: "	

	.text
	
	#-- Imprimir el mensaje
	la a0, msg
	li a7, PRINT_STRING
	ecall
	
	#-- Leemos la cadena por el teclado
	la a0, cadena
	li a1, MAX
	li a7, READ_STRING
	ecall
		
	#-- Imprimir el mensaje
	la a0, msg1
	li a7, PRINT_STRING
	ecall
	
	#-- Leemos prejifo
	li a7, READ_INT
	ecall
	#-- Guardar a0 en s0 // LA CLAVE
	mv s0, a0
	
	#-- Imprimir el mensaje ORIGINAL
	la a0, msg2
	li a7, PRINT_STRING
	ecall
	
	#-- Imprimir la cadena sin cifrar
	la a0, cadena
	li a7, PRINT_STRING
	ecall 		
	
	#-- llama a cifrar
	# movemos puntero a la cadena a a0
	# -- movemos clave a a1
	la a0, cadena
	mv a1, s0 
	jal cifrar

	#-- Imprimir el mensaje de cad cifrada
	la a0, msg3
	li a7, PRINT_STRING
	ecall
	#-- Imprimir la cadena cifrada
	la a0, cadena
	li a7, PRINT_STRING
	ecall 
	
	# llama a descifrar
	jal descifrar
	
	#-- Imprimir el mensaje de cad descifrada
	la a0, msg4
	li a7, PRINT_STRING
	ecall
	#-- Imprimir la cadena descifrada
	la a0, cadena
	li a7, PRINT_STRING
	ecall 
	#-- Imprimir salto de linea
	li a0, '\n'
	li a7, PRINT_CHAR
	ecall
	

	#-- Terminar
	li a7, EXIT
	ecall

```

![](https://github.com/myTeachingURJC/2019-20-LAB-AO/raw/master/wiki/L10/Ej10-1.gif)


Escribe muchos programas. Pruébalos. Modifícalos. Piensa en todos los casos posibles. Piensa qué ocurriría si.... Es la única manera de dominar la programación. Lo más importante, la clave de todo, es aprender a pensar. Es aprender a resolver problemas nuevos
# Ejercicio 1

Escribe un programa que pida al usuario dos números enteros e imprima el mensaje "IGUALES" si son iguales y "DIFERENTES" si son distintos. Utiliza la instrucción beq para hacer la comparación. En esta animación se muestra cómo debe funcionar:


![](https://github.com/myTeachingURJC/2019-20-LAB-AO/raw/master/wiki/L07/Ej01-1.gif)

```assembly
#-- Escribe un programa que pida al usuario dos números enteros e imprima el mensaje "IGUALES" 
#-- si son iguales y "DIFERENTES" si son distintos. Utiliza la instrucción beq para hacer la comparación. 

	.include "servicios.asm"
	.data
msg:	.string "Introduce un número: "
equal:	.string "IGUALES"
difer:	.string "DIFERENTES"


	.text
	# --Imprimir un mensaje
	la a0, msg
	li a7, PRINT_STRING
	ecall
	#-- Pedir el primer número
	
	li a7, READ_INT
	ecall
	#--- se guarda en a0 el numeor que el user ha introducido
	#-- Mover el numero al registro gtemporal t0
	mv t0, a0
	
	# --Imprimir un mensaje
	la a0, msg
	li a7, PRINT_STRING
	#-- Pedir el segundo número
	li a7, READ_INT
	ecall
	#-- Mover el numero al registro gtemporal t0
	mv t1, a0
	
	#-- Comparamos los números
	beq t0,t1, iguales
	#-- si no son iguakes
	la a0, difer
	li a7, PRINT_STRING
	ecall
        b fin
iguales: 
	la a0, equal
	li a7, PRINT_STRING
	ecall
	b fin

#-- punto de salida	
fin: 	
	li a7, EXIT
	ecall
```
# Ejercicio 2

Modificar el programa anterior para que funcione exactamente igual, pero usando la instrucción bne en vez de beq
```assembly
#-- Escribe un programa que pida al usuario dos números enteros e imprima el mensaje "IGUALES" 
#-- si son iguales y "DIFERENTES" si son distintos. Utiliza la instrucción beq para hacer la comparación. 

	.include "servicios.asm"
	.data
msg:	.string "Introduce un número: "
equal:	.string "IGUALES"
difer:	.string "DIFERENTES"


	.text
	# --Imprimir un mensaje
	la a0, msg
	li a7, PRINT_STRING
	ecall
	#-- Pedir el primer número
	
	li a7, READ_INT
	ecall
	#--- se guarda en a0 el numeor que el user ha introducido
	#-- Mover el numero al registro gtemporal t0
	mv t0, a0
	
	# --Imprimir un mensaje
	la a0, msg
	li a7, PRINT_STRING
	#-- Pedir el segundo número
	li a7, READ_INT
	ecall
	#-- Mover el numero al registro gtemporal t0
	mv t1, a0
	
	#-- Comparamos los números
	bne t0,t1, diferentes
	#-- si no son iguakes
	la a0, equal
	li a7, PRINT_STRING
	ecall
	b fin
diferentes: 
	la a0, difer
	li a7, PRINT_STRING
	ecall
	b fin

#-- punto de salida	
fin: 	
	li a7, EXIT
	ecall
```

# Ejercicio 3

La operación de comparación de registros (beq) es muy útil para comprobar si un carácter es uno u otro. En este ejericicio la utilizaremos para comprobar si el carácter introducido por el usuario es el '1' ó el '2', y realizar un operacion diferente según su valor

Escribe un programa que presente el siguiente menú, con dos opciones:
```
Menu de opciones
================
1. Incrementar contador
2.Exit

Opcion? :
```


Cuando el usuario introduce el carácter '1', se incrementará un contador y se imprimirá su valor en la consola. Estará inicializado a 0, por lo que la primera vez que se ejecute esta opción aparecerá:
```
Contador: 1
```
y se volverá a imprimir el menú. La segunda vez que se introduzca esta opción, obtendremos esto:
```
Contador: 2
```
y así sucesivamente. Después de incrementar el contador e imprimirlo en la consola, se volverá a sacar el menú

Si el usuario introduce el carácter '2', el programa terminará, imprimiendo la siguiente cadena:
```
EXIT: Terminando el programa
```
Si se introduce una opción no conocida, se mostrará el sigueinte mensaje de error, y se volverá a mostrar el menú de opciones:
```
ERROR: Opcion invalida
```
En esta animación se muestra el programa en funcionamiento. En este ejemplo se solicita tres veces la opción 1, por lo que el contador se incrementará hasta 3, luego se introduce una opción incorrecta, y por último se termina, con la opción 2


![](https://github.com/myTeachingURJC/2019-20-LAB-AO/raw/master/wiki/L07/Ej03-1.gif)

```assembly
#-- Escribe un programa implementando un menú con dos opciones, una para incrementar un contador y la otra para salir.
#-- Nos piden explicitamente que useamos beq
	
	.include "servicios.asm"
	#-- Segmento de datos
	.data
menu:	.ascii "\nMenu de opciones\n"
	.ascii "================\n"
	.ascii "1. Incrementar el contador\n"
 	.ascii "2. Exit\n"
 	.ascii "\n"
 	.ascii "Opcion?:"
 	.byte 0
msg1: .string "\nContador: "
msg_byte: .string "\nEXIT: Terminando el programa\n"
error: .string "\nERROR: Opcion invalida\n"

 	


	#-- Segmento de código
	.text
	#-- implemento el contador t1: contador
	li t1,0
loop:	
	#-- Imprimir el menu
	la a0, menu
	li a7, PRINT_STRING
	ecall
	
	#-- Pedir al usuario la opcion /(caracter)
	li a7, READ_CHAR
	ecall
	
	#-- a0: caracter leido
	# ¿es un 1?
	li t0, '1'
	beq a0,t0,contador
	
	
	#-- si no es igual a 1
	# -- es un dos?
	li t0,'2'
	beq a0,t0,fin
	
#-- Si llega aqui es que es una opcion incorrecta
	#-- Imprimir mensaje error y volver al menu
	la a0, error
	li a7, PRINT_STRING
	ecall
	
	b loop
	
contador:
	#-- incremtnar un contador, 
	addi t1,t1,1
	#-- imprimir en oantalla
	la a0, msg1
	li a7, PRINT_STRING
	
	ecall
	#-- imprimir el contador
	mv a0,t1
	li a7, PRINT_INT
	ecall
	# enseñar menu de nuevo
	b loop
	

	#-- Punto de salida
fin:	
#Imprimir un mensaje
	la a0, msg_byte 
	li a7, PRINT_STRING
	ecall
	
	li a7, EXIT
	ecall
```

# Ejercicio 4

Escribe un programa que pida al usuario que introduzca un número entero (n), se impriman en pantalla los números de 1 hasta n, separados por una el carácter ','y termine. En esta animación se muestra un ejemplo de funcionamiento del programa. Se ejecuta dos veces. En la primera se introduce n=5, y e la segunda n=10:


![](https://github.com/myTeachingURJC/2019-20-LAB-AO/raw/master/wiki/L07/Ej04-1.gif)

```assembly
#-- Escribe un programa que pida al usuario que introduzca un número entero (n), 
#-- se impriman en pantalla los números de 1 hasta n, separados por una el carácter ','y termine. 
#-- En esta animación se muestra un ejemplo de funcionamiento del programa. 
#-- Se ejecuta dos veces. En la primera se introduce n=5, y e la segunda n=10:

	.include "servicios.asm"
	.data
msg:	.string "Introduce un numero (n): "
long:   .string "Longitud: "
	
	.text

	#-- Imprimir mensaje 
	la a0, msg
	li a7, PRINT_STRING
	ecall
	#-- Pedir al user un int
	li a7, READ_INT
	ecall
	#-- Moverlo del registro a0, al t0
	# -- t0 = n
	mv t0, a0
	
	#-- implemento el contador t1: contador
	li t1,0
bucle:
	# imPRIMIR DEsde 1 hasta n
	# es t1 = n? si sí, termino
	beq t1,t0, end
	# Si t1 != n
	addi t1,t1,1
	#-- Imprimir el contador
	mv a0, t1
	li a7, PRINT_INT
	ecall
	
	#--Imrpimir caracter de separacion
	li a0, ','
	li a7, PRINT_CHAR
	ecall
	#--Repetimos 
	b bucle
	
	#-- Punto de salida
end: 	
	li, a7, EXIT
	ecall

```
# Ejercicio 5

Escribe un programa que pida al usuario que introduzca una cadena, que calcule su longitud, la imprima en la consola y termine. El tamaño máximo de la cadena será de 1024 bytes. Ten en cuenta que el servicio READ_STRING introduce el carácter '\n' al final de la cadena. Usa este carácter para encontrar el final

En esta animación se muestra el programa en funcionamiento:


![](https://github.com/myTeachingURJC/2019-20-LAB-AO/raw/master/wiki/L07/Ej05-1.gif)

```assembly
	#-- Escribe un programa que pida al usuario que introduzca una cadena, que calcule su longitud, 
	#-- la imprima en la consola y termine. El tamaño máximo de la cadena será de 1024 bytes. 
	#-- Ten en cuenta que el servicio READ_STRING introduce el carácter '\n' al final de la cadena. 
	#-- Usa este carácter para encontrar el final
	
	.include "servicios.asm"
	#-- Definimos máximo
	.eqv MAX 1024
	.data
msg:	.string "Introduce una cadena: "
cad:	.space MAX
count:	.string "Longitud: "
	
	.text 
	
	#-- Pedir al usuario que eintroduzca una cadena
	#-- Imprimir mensaje
	la a0, msg
	li a7, PRINT_STRING
	ecall
	
	#-- Pedir cadena
	la a0, cad
	li a1, MAX
	li a7, READ_STRING
	ecall
	
	#-- t0 puntero a la cadena
	la t0, cad
	
	#-- Implemento el contador
	li t1,0
bucle:	
	lb t2, 0(t0)
	#- Si el caracter es \n, terminar
	li t3, '\n'
	beq t2, t3, fin_bucle
	
	#-- si no sumamos al contador
	addi t1,t1,1
	#-- Apuntar siguinete carcaryer
	addi t0,t0,1
	b bucle
	
	
	# fin bucle
fin_bucle:
	#-- Imprimir mensaje
	la a0, count
	li a7, PRINT_STRING
	ecall
	#Punto de salida
	mv a0, t1
	li a7, PRINT_INT
	ecall
end:	
	li,a7, EXIT
```
# Ejercicio 6

Escribe un programa que pida al usuario dos números enteros (n1 y n2) y te indique en la pantalla cuál es la relación entre ellos, imprimiendo alguna de estas cadenas: "n1 < n2", "n1 == n2" o "n1 > n2"

En esta animación lo puedes ver en funcionamiento


![](https://github.com/myTeachingURJC/2019-20-LAB-AO/raw/master/wiki/L07/Ej06-1.gif)

```assembly
#-- Escribe un programa que pida al usuario dos números enteros (n1 y n2) y 
#-- te indique en la pantalla cuál es la relación entre ellos, 
#-- imprimiendo alguna de estas cadenas: "n1 < n2", "n1 == n2" o "n1 > n2"

	.include "servicios.asm"
	.data
msg1:	.string "Introduce n1: "
msg2:	.string "Introduce n2: "
msg_menor: .string "n1 < n2"
msg_igual: .string "n1 == n2"
msg_mayor: .string "n1 > n2"

	.text

	## Imprimir mensaje para pedir n1
	la a0, msg1
	li a7, PRINT_STRING
	ecall	
	# Leemos el entero n1 por teclado
	li a7, READ_INT
	ecall
	#-- movemos n1 a t1 para no perderlo
	mv t1, a0	
	

	## Imprimir mensaje para pedir n2
	la a0, msg2
	li a7, PRINT_STRING
	ecall	
	# Leemos el entero n1 por teclado
	li a7, READ_INT
	ecall
	#-- movemos n2 a t2 para no perderlo
	mv t2, a0	
	
	#--- Realizar las comparaciones entre t1 y t2
	
	#-- ¿n1 < n2?
	blt t1, t2, menor
	
	#-- ¿n1 > n2?
	bgt t1, t2, mayor
	
	#-- Si llega aqui es que son iguales n1 == n2
	la a0, msg_igual
	li a7, PRINT_STRING
	ecall 
	
	#-- Terminar
	b end	
menor:  #-- n1 es menor que n2
	la a0, msg_menor
	li a7, PRINT_STRING
	ecall
	
	#-- Terminar
	b end
	
mayor: #-- n1 es mayor que n2
	la a0, msg_mayor
	li a7, PRINT_STRING
	ecall
#-- Punto de salida

end:	
	li, a7, EXIT
	ecall
```

# Ejercicio 7

Escribe un programa que pida números enteros al usuario, los sume, imprima el total y termine. El número 0 se utiliza como terminador: al introducirse, el programa deja de pedir números y muestra el resultado de la suma

En esta animación se muestra un ejemplo de funcionamiento


![](https://github.com/myTeachingURJC/2019-20-LAB-AO/raw/master/wiki/L07/Ej07-1.gif)

```assembly
#-- Escribe un programa que pida números enteros al usuario, los sume, imprima el total y termine. 
#-- El número 0 se utiliza como terminador: al introducirse, el programa deja de pedir números y muestra el resultado de la suma

	.include "servicios.asm"
	
	.data
msg:	.string "Introduzca número: "
msg2:	.string "La suma total es: "

	.text
	#-- El regitro t0 se contiene a suma de los numeros
	li t0, 0
bucle:
	## Imprimir mensaje para números
	la a0, msg
	li a7, PRINT_STRING
	ecall	
	## Pedir número
	li a7, READ_INT
	ecall
	## si se introduce cero
	beq a0, zero, imprimir
	#--sumar
	add t0,t0, a0
	b bucle
	
imprimir:	
	la a0, msg2
	li a7, PRINT_STRING
	ecall
	
	mv a0, t0
	li a7, PRINT_INT
	ecall
	#Punto de lalida
	li, a7, EXIT
	ecall
```
# Ejercicio 8

Escribe un programa para calcular todos los términos de la serie de fibonacci hasta el N, donde N es una constante con el valor 10. Los dos primeros términos 0 y 1, se imprimen directamente (como la cadena "0,1,") y el resto los calcula el programa

Para un valor de la constante N = 10, la salida del programa es:


![](https://github.com/myTeachingURJC/2019-20-LAB-AO/raw/master/wiki/L07/Ej08-1.png)

```assembly
#-- Escribe un programa para calcular todos los términos de la serie de fibonacci hasta el N, 
#-- donde N es una constante con el valor 10. Los dos primeros términos 0 y 1, 
#-- se imprimen directamente (como la cadena "0,1,") y el resto los calcula el programa

	.include "servicios.asm"
	.data
msg:	.string "0,1,"	

	.text
	#-- Maximo termino
	.eqv N 10
	#-- Los registros t0 y t1 contienen los terminos anteriores
	#-- de fibonacci. Inicialmente: t0=0, t1 = 1
	li t0, 0
	li t1, 1
	
	#-- El registro t2 contiene el numero del termino actual
	li t2, 2
	
	#-- Imprimir los terminos iniciales
	la a0, msg
	li a7, PRINT_STRING
	ecall
	bucle:	
	#-- Cacular el termino actual: t3 = t0 + t1
	add t3, t0, t1
	 
	#-- Imprimir el termino actual
	mv a0, t3
	li a7, PRINT_INT
	ecall
	
	#-- Si se ha llegado al término N, terminar
	li t4, N
	beq t2, t4, fin
	
	#-- No es el ultimo
	#-- Incrementar el numero de termino
	addi t2, t2, 1
	
	#-- Imprimir la ',' de separacion
	li a0, ','
	li a7, PRINT_CHAR
	ecall
	
	#-- Preparase para calcular los siguientes términos
	mv t0, t1
	mv t1, t3
	
	#-- Repetir
	b bucle

fin:
	#-- Punto de salida
	li, a7, EXIT
	ecall
```
# Ejercicio 9

Escribe un programa que pida al usuario una cadena (de tamaño máximo 1024 bytes) y cuente la cantidad de caracteres 'a' que hay en ella. Ese resultado lo debe mostrar en la consola

Este es una aminación con el funcionamiento del programa:


![](https://github.com/myTeachingURJC/2019-20-LAB-AO/raw/master/wiki/L07/Ej09-1.gif)
```assembly
#-- Escribe un programa que pida al usuario una cadena (de tamaño máximo 1024 bytes) 
#-- y cuente la cantidad de caracteres 'a' que hay en ella. Ese resultado lo debe mostrar en la consola

	.include "servicios.asm"
	#-- Definimos máximo
	.eqv MAX 1024	
	.data
msg:	.string "Introduce una cadena: "
msg1:	.string "Contador del carácter 'a': "
cad:	.space MAX

	.text
	#-- Imprimir msg inicial
	la a0, msg
	li a7, PRINT_STRING
	ecall
	#-- Pedir cadena
	la a0, cad
	li a1, MAX
	li a7, READ_STRING
	ecall
	#-- t0 puntero a la cadena
	la t0, cad
	
	#-- Implemento el contador
	li t1,0
bucle:	
	#-- Leer el caracter actual
	lb t2, 0(t0)
		
	#-- Comprobar si se ha llegado al final de la cadena
	beq t2, zero, fin_bucle
	
	#-- Comprobar si es el caracter 'a'
	li t3, 'a'
	bne t2, t3, continua  #--> NO, continua
	
	#-- Se ha encontrado una 'a'
	#-- Incrementar contador
	addi t1, t1, 1
	 
continua: 
	
	#-- Pasar al siguiente caracter: Incrementar puntero
	addi t0, t0, 1
	
	b bucle
	
	#--- Imprimir el resultado
fin_bucle:

	la a0, msg1
	li a7, PRINT_STRING
	ecall
	
	#-- Imprimir el valor del contador de 'a's
	mv a0, t1
	li a7, PRINT_INT
	ecall	

fin:	# -- Punto de salida
	li, a7, EXIT
	ecall
```
# Ejercicio 10

Alguien ha escrito un programa en el simulador RARs, que al ensamblarlo produce este segmento de código:


![](https://github.com/myTeachingURJC/2019-20-LAB-AO/raw/master/wiki/L07/Ej10-1.png)
1. La primera instrucción es un salto. ¿A qué dirección se realiza este salto?
En las instrucciones de salto del RISCV, el último argumento indica la dirección relativa de la instrucción destino, pero expresado en "medias palabras". Nos está indicando que el salto se realizará 10 medias-palabras hacia adelante. Es decir, 5 instrucciones hacia adelante. Como el jal está en la direcciónn 0x00400000, salta a la dirección 0x00400000 + 5 * 4 (5 palabras más adelante), que en hexadecimal es: 0x00400000 + 0x14 = 0x00400014
Salta a la dirección 0x0040014

2. ¿Cuál es, por tanto, la instrucción que se ejecuta tras el jal?
La instrucción, por tanto, que se ejecutará después de jal será la que está en la dirección 0x00400014: addi x30, x0, 5

3. ¿Cuál sería el código fuente del programa ensamblador que al ensamblarlo produce ese segmento de código?
```assembly
      jal x0, next         
      addi x6,x0,1      
      addi x7,x0,2      
      addi x28,x0,3     
      addi x29,x0,4
next:     
      addi x30,x0,5     
      addi x17,x0,10    
      ecall
```
Si usamos directamente la instrucciónn jal x0, 10, aunque se trata de una instrucción correcta del RISC-V, el ensamblador producirá un mensaje de error. Este ensamblador nos obliga a usar etiquetas, que es lo que los humanos entendemos

4. Comprobar que el código es correcto, ensamblándolo y viendo que efectivamente el segmento de código generado es igual al mostrado en la imagen
Como li es una pseudoinstruccion para inicilizar registros, que es equivalente a addi, el programa original también podría ser este otro. El segmento de código obtenido es exactamente igual

```assembly
.text

      jal x0, next
      li t1, 1
      li t2, 2
      li t3, 3
      li t4, 4
next:	li t5, 5
      li a7, 10
      ecall
```

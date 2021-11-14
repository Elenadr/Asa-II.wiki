# Ejercicio 1

El computador A utiliza ordenación little-endian. Dispone de registros de propósito general de 64-bits (x1, x2, x3....). Para leer datos de la memoria se usa direccionamiento directo. Estas son las instrucciones de carga (load) disponibles:
* load_byte reg, dir : Carga del byte almacenado en la dirección dir en el registro reg
* load_half reg, dir : Carga de la media palabra (16-bits) almacenada en la dirección dir en el registro reg
* load_word reg, dir : Carga de la palabra (32-bits) almacenada en la dirección dir en el regisgtro reg
* load_dword reg, dir : Carga de la doble palabra (64-bits) almacenada en la dirección dir en el registro reg

Se ha realizado un volcado de la memoria (en bytes) a partir de la dirección 0x10010000. Esto es lo obtenido:
![](https://raw.githubusercontent.com/myTeachingURJC/Arq-computadores-01/main/wiki/S04/Ej01-1.png)
Inidicar el valor (en hexadecimal) del dato que se almacena en el registro x1 al ejecutar las siguientes instrucciones:

* a) load_byte x1, 0x10010003

x1 = 0x1D
* b) load_byte x1, 0x10010005

x1 = 0xCA
* c) load_half x1, 0x10010003

x1 = 0x001D
* d) load_half x1, 0x10010005

x1 = 0xBACA
* e) load_word x1, 0x10010002

x1 = 0xCA001D2C
* f) load_word x1, 0x10010005

x1 = 0xDEFEBACA
* g) load_dword x1, 0x10010001

x1 = 0xDEFEBACA001D2C3B

# Ejercicio 2

El computador B es igual que el computador A del ejercicio 1, pero su ordenación es de tipo Big Endian. Si el volcado de memoria es el mismo que el del ejercicio 1, inidicar el valor (en hexadecimal) del dato que se almacena en el registro x1 al ejecutar las mismas instrucciones de los apartados a-g del ejercicio 1. 

* a) load_byte x1, 0x10010003

x1 = 0x1D
* b) load_byte x1, 0x10010005

x1 = 0xCA
* c) load_half x1, 0x10010003

x1 = 0x1D00
* d) load_half x1, 0x10010005

x1 = 0xCABA
* e) load_word x1, 0x10010002

x1 = 0x2C1D00DA
* f) load_word x1, 0x10010005

x1 = 0xCABAFEDE
* g) load_dword x1, 0x10010001

x1 = 0x3B2C1D00CABAFEDE


# Ejercicio 3

El computador C tiene una arquitectura de 32-bits. La memoria que usa tiene por tanto una anchura de 32-bits, lo que le permite leer o escribir palabras de 32-bits con un único acceso. Dispone de instrucciones de load y store para acceder a datos de tipo byte, media palabra y palabra. Estas instrucciones usan direccionamiento directo. Las instrucciones de load son las siguientes:

* load_byte reg, dir : Carga del byte almacenado en la dirección dir en el registro reg
* load_half reg, dir : Carga de la media palabra (16-bits) almacenada en la dirección dir en el registro reg
* load_word reg, dir : Carga de la palabra (32-bits) almacenada en la dirección dir en el regisgtro reg

El computador C permite acceso tanto a datos alineados como no alineados. Indica la cantidad de accesos a memoria para la lectura de los datos que se realizan al ejecutarse estas instrucciones

* a) load_byte x1, 0x2003
Los bytes son un acceso a memoria, al ser la unidad minima de almacenamiento 
* b) load_byte x1, 0x2000
Un acceso
* c) load_half x1, 0x2000
Dirección alineada, un acceso a memoria.
* d) load_half x1, 0x2007
Dirección no alineada, dos acceso a memoria.
* e) load_half x1, 0x200A
Dirección alineada, un acceso a memoria.
* f) load_word x1, 0x2000
Dirección alineada, un acceso a memoria.
* g) load_word x1, 0x2004
Dirección alineada, un acceso a memoria.
* h) load_word x1, 0x2007
Dirección no alineada, dos acceso a memoria.
* i) load_word x1, 0x200A
Dirección no alineada, dos acceso a memoria.

# Ejercicio 4

El computador D es de 32 bits. La anchura de su memoria es de 32-bits. Utiliza ordenación Little-endian y puede acceder a datos situados en direcciones alineadas y no alineadas. Utiliza direccionmiento directo para el acceso a memoria. Estas son las instrucciones de almacenamiento (store) disponibles:

* store_byte reg, dir : Almacenar el byte del registro reg en la dirección dir
* store_half reg, dir : Almacenar la media palabra (16-bits) del registro reg en la dirección dir
* store_word reg, dir : Almacenar la palabra (32-bits) del registro reg en la dirección dir

Inicialmente, los registros del procesador contienen estos valores:

|Registro| 	Valor|
|--|--|
x1 	|0xFF
x2 |	0x00
x3 |	0xCAFE
x4 	|0xBEBA
x5 	|0xD0D1
x6 |	0xFEDEDABA
x7 	|0x01020304
x8 	|0xABCDEF12

Tras ejecutarse este programa:

store_byte x1, 0xBA05
store_byte x1, 0xBA1F
store_byte x2, 0xBA10
store_half x3, 0xBA07
store_half x4, 0xBA0A
store_half x5, 0xBA1D
store_word x6, 0xBA01
store_word x7, 0xBA0F
store_word x8, 0xBA18

Indicar:

    a) Los valores que se han almacenado en cada posición de memoria (Rellena el dibujo)
![](https://raw.githubusercontent.com/myTeachingURJC/Arq-computadores-01/main/wiki/S04/Ej04-1.png)

![](https://github.com/Elenadr/Asa-II/blob/main/S5/image3721.png?raw=true)

    b) ¿Cuantos accesos de escritura a memoria se han realizado en total? 
 
|Instrucción 	|Dir alineada 	|Accesos escritura|
|--|--|--|
|store_byte x1, 0xBA05 	|si 	|1
|store_byte x1, 0xBA1F 	|si 	|1
|store_byte x2, 0xBA10 	|si 	|1
|store_half x3, 0xBA07 	|no 	|2
|store_half x4, 0xBA0A 	|si 	|1
|store_half x5, 0xBA1D 	|no 	|2
|store_word x6, 0xBA01 	|no 	|2
|store_word x7, 0xBA0F 	|no 	|2
|store_word x8, 0xBA18 	|si 	|1
|Total 		||13 accesos|

# Ejercicio 5

En un computador con arquitectura base RV64I (Risc-V de 64 bits) se ha definido un array de dobles palabras en un lenguaje de alto nivel. Implementar en ensamblador de ese computador las instrucciones que permite calculas las siguientes expresiones. Supón que la dirección base del array A se encuentra en el registro s0, y la variable h en el registro s1
* a) a = h + A[8]. Utiliza el registro t0 para la variable a
El enunciado nos proporciona la dirección base del array, que está en s0 y también la variable h, que está en el registro s1. Para implementar la expresión lo primero es obtener el elemento A[8] que está en memoria. Esto lo hacemos una instrucción de load-doble word (ld). El elemento del array a leer es el que tiene índice 8. Como es un array de dobles palabras, este elemento se encuentra en la dirección A + 8 * 8 (ya que una doble palabra son 8 bytes)

El código pedido es el siguiente:
```
ld t1, 64(s0)    #-- t1 = A[8]
addi t0, s1, t1  #-- t0 = h + A[8]

```
* b) A[12] = h + A[8]. El resultado de h + A[8] se almacena en el propio array A, en el índice 12. 
Para almacenar h + A[8] en la posición 12 del array hay que obtener su dirección: A + 12 * 8 = A + 96. En el apartado anterir ya tenemos en el registro t0 el resultado h + A[8], así que simplemente habrá que guardar t0 en la dirección A + 96 usando la instrucción store-double-word (sd). El programa completo es:
```assembly
ld t1, 64(s0)    #-- t1 = A[8]
addi t0, s1, t1  #-- t0 = h + A[8]
sd t0, 96(s0)    #-- A[12] = h + A[8]
```

# Ejercicio 6

En un computador con arquitectura base RV64IM (Risc-V de 64 bits) se han definido un array A en un lenguaje de alto nivel. Se quiere implementar la siguiente expresión

A[12] = h + A[i]

Supón que la dirección base del array A se encuentra en el registro s3, la variable h en el registro s2 y la variable i en el registro s1

Implementar en ensamblador de ese computador las instrucciones que permite calcular esa expresión para los siguientes tipos de datos almacenados en el array:
* a) Los elementos del array son dobles palabras
* b) Los elementos del array son palabras
* c) Los elementos del array son medias palabras
* d) Los elementos del array son bytes. 

# Ejercicio 7

En un computador con arquitectura base RV64IM (Risc-V de 64 bits con la extensión de multiplicación y división de enteros) se han definido dos Arrays: A y B en un lenguaje de alto nivel. Se quiere implementar la siguiente expresión

B[12] = h - A[i]

Supón que la dirección base del array B se encuentra en el registro s4, la dirección base del array A en el registro s3, la variable h en el registro s2 y la variable i en el registro s1

Implementar en ensamblador de ese computador las instrucciones que permite calcular esa expresión para los siguientes tipos de datos almacenados en el array:

a) Los elementos del array son dobles palabras
b) Los elementos del array son palabras
c) Los elementos del array son medias palabras
d) Los elementos del array son bytes

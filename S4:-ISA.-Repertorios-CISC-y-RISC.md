# Ejercicio 1

El formato de las instrucción del computador EDSAC (1949) es el siguiente:
![](https://raw.githubusercontent.com/myTeachingURJC/Arq-computadores-01/main/wiki/S03/Ej01-1-EDSAC.png)
* a) ¿Cuantas instrucciones como máximo se pueden tener en esta arquitectura?

En el formato de la instrucción observamos que el campo opcodes es de 5 bits. Esto significa que hay un total de 32 posibles valores. Por tanto, este procesador sólo puede tener 32 instrucciones como máximo
* b) ¿Cual es el tamaño máximo de la memoria del EDSAC (en palabras)? Supón que todos los datos son palabras de 17 bits

El bit del campo T nos define el tamaño del operando: pequeño o grande. Es decir, que las instrucciones pueden trabajar con palabras de 17 bits ó de 35 bits. Para hacer este apartado nos indican que supongamos que las palabras son de 17 bits solamente

El campo Dirección del dato contiene la dirección del operando en memoria. Este campo tiene 10 bits, por lo que sólo puede haber 2 elevado a 10 = 1024 direcciones posibles. Sólo tenemos acceso a 1024 palabras desde las instrucciones. Por tanto, el tamaño máximo de la memoria será de 1024 palabras
* c) En la posición de memoria 921 se encuentra la variable var1, que tiene el valor 30 (de 17 bits). El código de operación de la instrucción de suma es el 11100 en binario, que suma al regisgtro acumulador el contenido de la variable de memoria indicada: A = A + variable, donde A es el acumulador del EDSAC. Escribe la instrucción en código máquina que hace la operación: A = A + var1  

Utilizando el formato de las instrucciones del EDSAC, asignamos los valores correspondientes a cada campo:
* Opcode = 11100 (binario)
* R = 0 (Bit reservador, lo ponemos a 0)
* Dirección del dato: 921 en decimal = 1110011001 binario (10 bits)
* Tamaño: 17 bits. Por tanto el bit T lo ponemos a cero

|Opcode 	|R 	|Direccion 	|T|
|--|--|--|--|
|11100 	|0 	|1110011001 	|0|

Por tanto, la instrucción en código máquina es:

11100011100110010

# Ejercicio 2

El formato de las instrucciones del Computador de guiado del Apolo XI (1969), la nave que nos llevó a la Luna, es el siguiente:
![](https://raw.githubusercontent.com/myTeachingURJC/Arq-computadores-01/main/wiki/S03/Ej02-1-AGC.png)
En cada posición de memoria se almacena un dato de 16 bits (medias palabras). Así, en la dirección 0 está el primer dato de 16 bits, en la direción 1 el segundo, etc... La unidad mínima de intercambio con la memoria son 16 bits
* a) ¿Cuantas instrucciones como máximo se pueden tener en esta arquitectura?
En el formato de la instrucción observamos que el campo opcodes es de 3 bits. Esto significa que hay un total de 2 elevado a 3 posibles valores. Por tanto, este procesador sólo puede tener 8 instrucciones como máximo. ¡Con un computador de sólo 8 tipos de instrucciones llegamos a la luna! Bueno, en realidad, 8 son las instrucciones implementadas por hardware, sin embargo se crearon más implementadas por software

* b) ¿Cual es el tamaño máximo de la memoria del AGC (en unidades de 16 bits)?

El campo Dirección del dato contiene la dirección del operando en memoria. Este campo tiene 12 bits, por lo que sólo puede haber 2 elevado a 12 = 4096 direcciones posibles. Sólo tenemos acceso a 4096 posiciones de 16 bits desde las instrucciones. Por tanto, el tamaño máximo de la memoria será de 4096 palabras

Como curiosidad, en la actualidad, la unidad mínima de almacenamiento es de 1 byte, por eso cada dirección de memoria se refiere un byte. Un dato de 16 bits ocupa 2 posiciones de memoria. No es así en el computador del Apollo, ya que la unidad mínima de intercambio son de 16 bits

* c) En la memoria se encuentran dos variables de 16 bits referenciadas por las etiquetas var1 y var2. La instrucción en ensamblador que realiza la operación A = A + var se escribe como: AD var, donde var es la etiqueta de referencia de la variable y A es el registro acumulador. Escribe las instrucciones en ensamblador del AGCC para calcular A = var1 + var2. Supón que inicialmente el acumulador vale 0
```assembly
AD var1
AD var2
```
* d) Si las etiquetas var1 y var2 se corresponden con las direcciones 0x080 y 0x1F0, y el código de operación de la instruccion AD es 011 en binario, escribe en código máquina (en hexadecimal) del programa del apartado c  
|Opcode |Direccion |
|--|--|
|011 	|0x080 |
|011 	|0x1F0 |

En binario:
```
011000010000000
011000111110000
```
Y en hexadecimal
```
0x3080
0x31F0
```

# Ejercicio 3

Sabiendo que la instrucción addi en el RISC-V tiene el siguiente formato:
![](https://raw.githubusercontent.com/myTeachingURJC/Arq-computadores-01/main/wiki/S03/Ej03-1-RISCV.png)
a) Obtén el código máquina (en hexadecimal) del siguiente programa:
```assembly
addi x0, x0, 0
addi x31, x15, 0x0F
```
|Valor |rs1|func3|rd|Opcode|
|--|--|--|--|--|
|12 bits|5 bits| 3 bits| 5 bits| 7 bits|
|--|--|--|--|--|
|0|x0|000|x0|addi|
|000000000000|00000|000|00000|0010011|
|--|--|--|--|--|
|0x0F|x15|000|x31|addi|
|00000000000F|01111|000|11111|0010011|

De 4 en 4
|Clasificamos|--|de|--|4|en|4|--|
|--|--|--|--|--|--|--|--|
|0|x0|000|x0|addi|--|--|--|
|0000|0000|0000|0000|0000|0000|0001|0011|
|0|0|0|0|0|0|1|3|
|0x0F|x15|000|x31|addi|--|--|--|
|0000|0000|1111|0111|1000|1111|1001|0011|
|0|0|F|7|8|F|9|3|

0x00000013
0x00F78F93

b) Desensambla este programa en código máquina y obtén su equivalente en lenguaje ensamblador. ¿Qué hace este programa?

0x00100193
|Decodificamos|--|--|--|--|--|--|--|
|--|--|--|--|--|--|--|--|
|0|0|1|0|0|1|9|3|
|0000|0000|0001|0000|0000|0001|1001|0011|

|Valor |rs1|func3|rd|Opcode|
|--|--|--|--|--|
|12 bits|5 bits| 3 bits| 5 bits| 7 bits|
|000000000001|00000| 000| 00011| 0010011|
|1|x0|000|x3|addi|--|--|--|

``` addi x3, x0, 1 ```


0x00218193  
|Decodificamos|--|--|--|--|--|--|--|
|--|--|--|--|--|--|--|--|
|0|0|2|1|8|1|9|3|
|0000|0000|0010|0001|1000|0001|1001|0011|

|Valor |rs1|func3|rd|Opcode|
|--|--|--|--|--|
|12 bits|5 bits| 3 bits| 5 bits| 7 bits|
|000000000010|00011| 000| 00011| 0010011|
|2|x3|000|x3|addi|--|--|--|

``` addi x3, x3, 2 ```

# Ejercicio 4

Un computador A tiene una arquitectura registro-registro, con 16 registros de propósito general de 32 bits. Las direcciones de memoria son de 32 bits y las variables almacenadas en memoria son palabras de 32 bits también. El fabricante nos proporciona el formato de las instrucciones load/store así como las de suma (add) y resta (sub). La instrucción de suma realiza esta operación: Rd = Rs1 + Rs2 y la de resta: Rd = Rs1 - Rs2
![](https://raw.githubusercontent.com/myTeachingURJC/Arq-computadores-01/main/wiki/S03/Ej04-Comp-A-01.png)
En memoria están almacenadas las variables a, b, c y d. Se quiere hacer la operación f = (a + b) - c + d, dejando el resultado en la variable de memoria f

a) Escribe el programa en ensamblador del computador A que realiza esta operación

```assembly
# -- Llevar las variables en memoria a registros
load x1, a
load x2, b
load x3, c
load x4, d

# -- Realizar las operaciones intermedias
add x5, x1, x2  #-- x5 = (a + b)
sub x5, x5, x3  #-- x5 = (a + b) - c
add x5, x5, x4  #-- x5 = (a + b) - c + d

# -- Almacenar el resultado en f
store x5, f

```
El programa tiene 8 instrucciones en total

b) Calcula el tráfico total (en bytes) entre el procesador y la memoria cuando se ejecuta este programa  
Las instrucciones de load y store ocupan 5 bytes (40 bits) y al ejecutarse realizan la lectura/escritura de un dato de 4 bytes (32 bits)
Las instrucciones add y sub ocupan 2 bytes (16 bits) y al ejecurse no acceden a memoria por lo que no generan tráfico de datos
|Instruccion| 	Trafico Instruciones (bytes) 	|Trafico datos (Bytes) |	Total (bytes)|
|--|--|--|--|
|load x1, a |	5 	|4 	|9|
|load x2, b 	|5 	|4 	|9|
|load x3, c |	5 	|4 	|9|
|load x4, d 	|5 	|4 	|9|
|add x5, x1, x2| 2 	|0 	|2|
|sub x5, x5, x3 |2 	|0 	|2|
|add x5, x5, x4 |2 	|0 	|2|
|store x5, f 	|5 	|4 	|19
|Total 	|31 	|20 	|51|
# Ejercicio 5

Un computador B tiene una arquitectura registro-memoria, con 16 registros de propósito general de 32 bits. Las direcciones de memoria son de 32 bits y las variables almacenadas en memoria son palabras de 32 bits también. El fabricante nos proporciona el formato de las instrucciones store así como las de suma (add) y resta (sub). La operación de suma realiza esta operación: Reg = Reg + dato, y la de resta: Reg = Reg - dato
![](https://raw.githubusercontent.com/myTeachingURJC/Arq-computadores-01/main/wiki/S03/Ej05-Comp-B-01.png)
En memoria están almacenadas las variables a, b, c y d. Se quiere hacer la operación f = (a + b) - c + d, dejando el resultado en la variable de memoria f (Misma operación que en el ejercicio anterior). Suponed que los registros del computador B están inicialmente a 0

a) Escribe el programa en ensamblador del computador B que realiza esta operación
```assembly
#-- Realizar las operaciones
add x1, a  #-- x1 = 0 + a
add x1, b  #-- x1 = (a + b)
sub x1, c  #-- x1 = (a + b) - c
add x1, d  #-- x1 = (a + b) - c + d

#-- Almacenar el resultado en memoria
store x1, f

```
b) Calcula el tráfico total (en bytes) entre el procesador y la memoria cuando se ejecuta este programa

Todas las instrucciones ocupan 5 bytes (40 bits), y todas realizan acceso a memoria, por lo que su tráfico de datos es de 4 bytes

El tráfico total debido a la lectura de las instrucciones es de 5 * 5 = 25 bytes. El trafíco debido a los datos es de 5 * 4 = 20 bytes. El tráfico total es de 25 + 25 = 45 bytes
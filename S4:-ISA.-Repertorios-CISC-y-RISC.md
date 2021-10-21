# Ejercicio 1

El formato de las instrucción del computador EDSAC (1949) es el siguiente:
![](https://raw.githubusercontent.com/myTeachingURJC/Arq-computadores-01/main/wiki/S03/Ej01-1-EDSAC.png)
a) ¿Cuantas instrucciones como máximo se pueden tener en esta arquitectura?

b) ¿Cual es el tamaño máximo de la memoria del EDSAC (en palabras)? Supón que todos los datos son palabras de 17 bits

c) En la posición de memoria 921 se encuentra la variable var1, que tiene el valor 30 (de 17 bits). El código de operación de la instrucción de suma es el 11100 en binario, que suma al regisgtro acumulador el contenido de la variable de memoria indicada: A = A + variable, donde A es el acumulador del EDSAC. Escribe la instrucción en código máquina que hace la operación: A = A + var1  

# Ejercicio 2

El formato de las instrucciones del Computador de guiado del Apolo XI (1969), la nave que nos llevó a la Luna, es el siguiente:
![](https://raw.githubusercontent.com/myTeachingURJC/Arq-computadores-01/main/wiki/S03/Ej02-1-AGC.png)
En cada posición de memoria se almacena un dato de 16 bits (medias palabras). Así, en la dirección 0 está el primer dato de 16 bits, en la direción 1 el segundo, etc... La unidad mínima de intercambio con la memoria son 16 bits

a) ¿Cuantas instrucciones como máximo se pueden tener en esta arquitectura?

b) ¿Cual es el tamaño máximo de la memoria del AGC (en unidades de 16 bits)?

c) En la memoria se encuentran dos variables de 16 bits referenciadas por las etiquetas var1 y var2. La instrucción en ensamblador que realiza la operación A = A + var se escribe como: AD var, donde var es la etiqueta de referencia de la variable y A es el registro acumulador. Escribe las instrucciones en ensamblador del AGCC para calcular A = var1 + var2. Supón que inicialmente el acumulador vale 0

d) Si las etiquetas var1 y var2 se corresponden con las direcciones 0x080 y 0x1F0, y el código de operación de la instruccion AD es 011 en binario, escribe en código máquina (en hexadecimal) del programa del apartado c  

# Ejercicio 3

Sabiendo que la instrucción addi en el RISC-V tiene el siguiente formato:
![](https://raw.githubusercontent.com/myTeachingURJC/Arq-computadores-01/main/wiki/S03/Ej03-1-RISCV.png)
a) Obtén el código máquina (en hexadecimal) del siguiente programa:

addi x0, x0, 0
addi x31, x15, 0x0F

b) Desensambla este programa en código máquina y obtén su equivalente en lenguaje ensamblador. ¿Qué hace este programa?

0x00100193
0x00218193  


# Ejercicio 4

Un computador A tiene una arquitectura registro-registro, con 16 registros de propósito general de 32 bits. Las direcciones de memoria son de 32 bits y las variables almacenadas en memoria son palabras de 32 bits también. El fabricante nos proporciona el formato de las instrucciones load/store así como las de suma (add) y resta (sub). La instrucción de suma realiza esta operación: Rd = Rs1 + Rs2 y la de resta: Rd = Rs1 - Rs2
![](https://raw.githubusercontent.com/myTeachingURJC/Arq-computadores-01/main/wiki/S03/Ej04-Comp-A-01.png)
En memoria están almacenadas las variables a, b, c y d. Se quiere hacer la operación f = (a + b) - c + d, dejando el resultado en la variable de memoria f

a) Escribe el programa en ensamblador del computador A que realiza esta operación
b) Calcula el tráfico total (en bytes) entre el procesador y la memoria cuando se ejecuta este programa  

# Ejercicio 5

Un computador B tiene una arquitectura registro-memoria, con 16 registros de propósito general de 32 bits. Las direcciones de memoria son de 32 bits y las variables almacenadas en memoria son palabras de 32 bits también. El fabricante nos proporciona el formato de las instrucciones store así como las de suma (add) y resta (sub). La operación de suma realiza esta operación: Reg = Reg + dato, y la de resta: Reg = Reg - dato
![](https://raw.githubusercontent.com/myTeachingURJC/Arq-computadores-01/main/wiki/S03/Ej05-Comp-B-01.png)
En memoria están almacenadas las variables a, b, c y d. Se quiere hacer la operación f = (a + b) - c + d, dejando el resultado en la variable de memoria f (Misma operación que en el ejercicio anterior). Suponed que los registros del computador B están inicialmente a 0

a) Escribe el programa en ensamblador del computador B que realiza esta operación
b) Calcula el tráfico total (en bytes) entre el procesador y la memoria cuando se ejecuta este programa
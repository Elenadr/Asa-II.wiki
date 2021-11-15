# 1. Instrucciones

![](https://github.com/myTeachingURJC/2019-20-LAB-AO/raw/master/wiki/L03/instrucciones.png)

_**La dirección a la que se accede tiene que estar situada en un registro, al que se le suma un desplazamiento (offset), que puede ser 0. Sólo se puede acceder a la memoria de esta forma (no hay más modos de direccionamiento)**_
# 2. Pseudo-instrucciones
Instrucciones equivalentes, porque li y mv son pseudoinstruccioness

addi x5, x0, 30  <-> li x5, 30
add x10, x0, x5 <-> mv x10, x5

![](https://github.com/myTeachingURJC/2019-20-LAB-AO/raw/master/wiki/L03/pseudo-instrucciones.png)ç

# 3. Segmentos

* **.text**, no genera ninguna instrucción pero sirve para informar que lo que está dentro es el código a ejecutar.


* **.data**, comienza a partir de la dirección 0x10010000, justo después del segmento de código. lo que viene a continuación son datos, y que por tanto se deben almacenar en el segmento de datos

* **.word**, Almacenar en el segmento de datos las palabras indicadas (32-bits)
* **.eqv**, Directiva que se utiliza para definir constantes
* **.string**, (que es un alias de la directiva .asciiz) Para escribir cadenas de texto
* **.space**, sirva para especificar el número de bytes que queremos reservar.
* **.align**, le dice al ensamblador que la siguiente direción esté alineada. 
* **.byte**,  almacenar bytes aislados en la memoria
* **.half**, definir variables de tipo media-palabra 
* **.include**, el ensamblador del RARs incluye una directiva que permite incluir otro fichero en ensamblador dentro de nuestro fichero.



# 4. Valores permitidos
* Dobles Palabras 64 bits
* Palabras, **word** 32 bits
* Medias palabras, **half-word** 16 bits
* Bytes, **byte**



En el RISC-V que usamos las instrucciones son de 32-bits, por lo que cada una ocupa 4 bytes. Por eso la segunda instrucción está en la dirección 0x00400000 + 4 = 0x00400004 y la tercera en la 0x00400008
Este programa de ejemplo lo forman las siguientes instrucciones: 0x00000293, 0x00128293, 0xffdff06f, y ocupa en total 12 bytes

Las instrucciones en su formato numérico, las que realmente entiende el procesador, se denominan código máquina

Los bytes pueden estar en cualquier posición de memoria. Los referenciamos para leeerlos y escribirlos sin mayor problema. Sin embargo, cuando trabajamos con datos mayores que un byte, como las medias palabras (2 bytes), las palabras (4 bytes) o las dobles palabras (8 bytes) la dirección en la que se encuentren tiene un impacto directo en el número de accesos a memoria, y por tanto en el rendimiento del procesador

En vez de direcciones pares o impares, hablamos de direcciones ALINEADAS o NO ALINEADAS. Si el dato al que acceder está en una dirección Alineada, sólo se necesita una operación de memoria, mientras que si está en direcciones NO alineadas serán necesarios dos accesos

* Alineadas

En el caso de los bytes, TODAS las direcciones están alineadas. Esto significa que siempre podemos acceder a los bytes de forma individual y que sólo se requiere una operación de memoria

Las medias palabras (16 bits) ocupan 2 bytes, por lo que sólo están alineadas las que se encuentran en direcciones pares. Por tanto, su último dígito (en hexadecimal) siempre acaba en 0, 2, 4, 6, 8, A, C ó E

Las palabras (32 bits) ocupan 4 bytes. Sus direcciones alineadas son múltiplo de 4. En hexadecimal son las que terminan en 0, 4, 8 ó C

Por último, las dobles palabras (64 bits) ocupan 8 bytes. Sus direcciones alineadas son múltiplos de 8. En hexadecimal acaban en 0 ó 8

# 5. Tipos de instrucciones
* Tipo R -> add y subb
* Tipo I -> addi y load
* Tipo S -> store
* Tipo B -> salto
* Tipo U -> auip y lui
* Tipo J -> jal. Es el mismo formato U, pero los bits del inmediato están en diferentes posiciones

![](https://github.com/myTeachingURJC/Arq-computadores-01/raw/main/wiki/S04/RISCv-resumen.png)

# 6. El mapa de memoria

El RISC-V es de 32 bits. Eso significa que podemos acceder hasta 2 elevado a 32 direcciones, lo que nos da un total de 4GiB de almacenamiento. En cada dirección de memoria se almacena 1 byte
![](https://github.com/myTeachingURJC/2019-20-LAB-AO/raw/master/wiki/L02/mapa-memoria2.png)

Esto es una cuestión de convenio. Cualquier orden sería válido. El criterio que usa el RISC-V es el de Little endian, que se resumen así: El byte de menor peso se sitúa SIEMPRE en la dirección menor (la alineada)
![](https://github.com/myTeachingURJC/2019-20-LAB-AO/raw/master/wiki/L02/little-endian-02.png)

# 7. Risc vs Cisc

|Criterio 	|CISC 	|RISC|
|--|--|--|
Tamaño repertorio 	|Muchas instrucciones 	|Pocas instrucciones
Tamaño instrucciones 	|Variable 	|Fijo
Modos direccionamiento 	|Muchos 	|muy pocos
Programa en ensamblador 	|Más cortos 	|Más largos
Compilador 	|Más sencillo 	|Más complejo
Hardware 	|Más complejo, lento y caro 	|Sencillo, rápido y barato
Optimización 	|Difícil 	|más fácil

# 8. Circuitos
2 tipos, combinacionales y secuenciales.
Combinacionales, la salida depende excluivamente de las entradas.

Salida estable y salida transitoria

En los circuitos combinacionales, en cuanto cambia una entrada, la salida se recalcula y se obtiene el resultado correcto al cabo de un tiempo igual al retardo. Decimos que una salida es estable, o que un circuito combinacional es estable cuando ha transcurrido un tiempo mayor o igual al retardo desde que se cambió alguna de las entradas

Decimos que una salida es transitoria cuando todavía no ha llegado el resultado final, y por tanto esa salida todavía NO es válida

    Regla de diseño: Los resultados de los circuitos combinacionales sólo se pueden almacenar cuando sus salidas sean estables

Los circuitos secuenales almacenan información en su interior. Sus salidas no sólo dependen de las entradas, sino también de la información que habían almacenado previamente (su estado)

Los circuitos secuenciales sólo funcionan cuando llega un flanco de subida del reloj (o de bajada, pero sólo en uno de los dos). En ese momento es cuando leen las entradas, capturan información del exterior y modifican sus salidas. Por tanto, estos circuitos NO CAMBIAN todo el rato, como pasaba con los combinaciones. Aunque cambie una entrada, su salida no cambia, hasta que no llegue un pulso del reloj (un latido del corazón.
Frecuencia máxima de una la que puede funcionar este contador es de: 1 / (r1 + r2) siendo r1 y r2, los retardos de la parte combinacional y de la secuencial.
* Si se superan los límites de la frecuencia, habrá circuitos que generen datos inválidos.
* Si se trabaja por debajo de la frecuencia máxima los datos siempre serán válidos, pero el funcionamiento será más lento del que se podría obtener

# 9. El computador NanoRisc-V
![](https://github.com/myTeachingURJC/Arq-computadores-01/raw/main/wiki/S05/nanoRISC-v-formato-1.png)

la memoria principal se divide en dos memorias separadas, que físicamente están en chips distintos:
* Memoria de instrucciones: Contiene nuestro programa (segmento de código)
* Memoria de datos: Contiene las variables (Segmento de datos)

# 10. NanoRISC-V Monociclo
El NanoRISC-V **monociclo** ejecuta las instrucciones en un único ciclo de reloj, por lo que tiene un CPI de 1. Todos los cálculos se realizan usando circuitos combinacionales y al llegar el flanco de subida del siguiente ciclo se actualiza el estado del procesador

* El **funcionamiento** se describe utilizando el esquema que ya conocemos del **encadenamiento de la parte secuencial** con la parte **combinacional**. La parte combinacional es la encargada de calcular el estado siguientes: es decir, calcular cuáles serán los nuevos valores internos del procesador una vez que se ha ejecutado la instrucción

* La **frecuencia máxima** de funcionamiento del procesador monociclo viene determinado por la suma de los retardos de la parte secuencial (actualización estado) y de la parte combinacional (calculo del siguiente estado). Fmax = 1/(r1 +r2)
         * El retardo de la parte combinacional viene dado por su camino crítico
         * El retardo de la parte combinacional lo determina la instrucción más lenta
* El **estado** del procesador está determinado por _(Este estado se actualiza con cada flanco de subida del reloj del sistema)_:
         * El PC: El contador de programa. Dirección de la instrucción a ejecutar
         * Los registros x1-x31

## Fases de la ejecución

1. **Fetch** (IF): Obtener de la memoria la siguiente instrucción (apuntada por el PC)
2. **Decode** (ID): Decodificación de la instrucción (¿Qué instrucción es?), separación de los siguientes campos y lectura de los operandos de los registros
3. **Ejecución** (EX): Realización del cálculo indicado por la intrucción (Por medio de la ALU)
* Instrucciones addi, add, sub, and, or: Cálculo de la operación
* Instrucción beq: Realizar la comparación de los registros
* Instrucciones load/store: Cálculo de la dirección de memoria (registro + offset)
4. **Acceso a memoria** (MEM): Lectura del dato de la memoria (sólo instrucción load) _La fase de acceso a memoria sólo se usa con las instrucciones load. El resto de fases se usan con todas las instrucciones_
5. **WriteBack** (WB): Captura del nuevo estado: actualización de los registros, el PC y escritura en la memoria de datos


![](https://github.com/myTeachingURJC/Arq-computadores-01/raw/main/wiki/S06/tablero-moniclo.png)
--



## Extra

### Display 7 segmentos

El rars tiene dos displays, el derecho y el izquierdo, están mapeados en las direcciones 0xFFFF0010 y 0xFFFF0011 

![](https://github.com/myTeachingURJC/2019-20-LAB-AO/raw/master/wiki/L04/display-04.png)

### Registros rars

|Nombre| 	Nombre ABI |	Uso 	|Descripción|
|--|--|--|--|
|x0 	|zero 	|Zero 	|(Inmutable). Siempre está a 0|
|x1 	|ra 	|Dirección de retorno 	|
|x2 	|sp 	|Puntero de Pila (stack pointer) 	|Los accesos a la pila se hacen a través de este registro|
|x3 	|gp 	|Puntero global (Global pointer) 	|NO USAR. Se reserva para la gestión de excepciones|
|x4 	|tp 	|Puntero de hilo (Thread pointer) 	|NO USAR. Se reserva para la gestión de excepciones|
|x5-x7 	|t0-t2 	|Registros temporales 	|Se usan en cualquier momento, por cualquiera, para cualquier uso|
|x8-x9 	|s0-s1 	|Registro estáticos 	|Se garantiza que mantienen su valor al llamar a cualquier módulo|
|x10-x17 	|a0-a7 	|Registro de argumentos 	|Son registros también temporales, usados para pasar datos entre módulos|
|x18-x27 	|s2-s11 |	Registro estáticos 	|Se garantiza que mantienen su valor al llamar a cualquier módulo|
|x28-x31 	|t3-t6 |	Registros temporales 	|Se usan en cualquier momento, por cualquiera, para cualquier uso|


    t0-t6: Registros temporales. Los usaremos para cualquier cálculo intermedio o temporal
    a0-a7: Registros de argumentos. Se usan para almacenar los argumentos en las llamadas a otros módulos, y pasar así información entre ambos módulos. Son registro temporales. Los podemos usar para cualquier cálculo intermedio
--

### Mis dudas resueltas 
* S04, Ejercicio 4, b

¿Por que el tráfico de datos es 4bytes?

Por que es una arquitectura registro a registro, sub y add no acceden a memoria nada más que para leer la instrucción, por eso su tráfico de datos es 0 bytes.

* S05, Ejercicio 4 

¿store_byte x2, 0xBA10?

Se pierde el registro x2, porque el resgistro x7, escribe encima.

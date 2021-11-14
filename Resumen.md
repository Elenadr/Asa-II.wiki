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

# 4. Valores permitidos
* Dobles Palabras 64 bits
* Palabras, **word** 32 bits
* Medias palabras, **half-word** 16 bits
* Bytes, **byte**



En el RISC-V que usamos las instrucciones son de 32-bits, por lo que cada una ocupa 4 bytes. Por eso la segunda instrucción está en la dirección 0x00400000 + 4 = 0x00400004 y la tercera en la 0x00400008
Este programa de ejemplo lo forman las siguientes instrucciones: 0x00000293, 0x00128293, 0xffdff06f, y ocupa en total 12 bytes

Las instrucciones en su formato numérico, las que realmente entiende el procesador, se denominan código máquina


El mapa de memoria

El RISC-V es de 32 bits. Eso significa que podemos acceder hasta 2 elevado a 32 direcciones, lo que nos da un total de 4GiB de almacenamiento. En cada dirección de memoria se almacena 1 byte
![](https://github.com/myTeachingURJC/2019-20-LAB-AO/raw/master/wiki/L02/mapa-memoria2.png)

Esto es una cuestión de convenio. Cualquier orden sería válido. El criterio que usa el RISC-V es el de Little endian, que se resumen así: El byte de menor peso se sitúa SIEMPRE en la dirección menor (la alineada)
![](https://github.com/myTeachingURJC/2019-20-LAB-AO/raw/master/wiki/L02/little-endian-02.png)

li es una pseudoinstrucción
ls -l contador.bin

# Risc vs Cisc

|Criterio 	|CISC 	|RISC|
|--|--|--|
Tamaño repertorio 	|Muchas instrucciones 	|Pocas instrucciones
Tamaño instrucciones 	|Variable 	|Fijo
Modos direccionamiento 	|Muchos 	|muy pocos
Programa en ensamblador 	|Más cortos 	|Más largos
Compilador 	|Más sencillo 	|Más complejo
Hardware 	|Más complejo, lento y caro 	|Sencillo, rápido y barato
Optimización 	|Difícil 	|más fácil

S04, Ejercicio 4, b
¿Por que el tráfico de datos es 4bytes?

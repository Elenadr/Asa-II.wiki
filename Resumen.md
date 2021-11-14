Instrucción addi


![]( https://github.com/myTeachingURJC/2019-20-LAB-AO/raw/master/wiki/L01/addi-01.png)

Instrucción add

![](https://github.com/myTeachingURJC/2019-20-LAB-AO/raw/master/wiki/L02/add-01.png)

Instrucción sub

![](https://github.com/myTeachingURJC/2019-20-LAB-AO/raw/master/wiki/L02/sub-01.png)

Instrucción li (load inmediate)

![](https://github.com/myTeachingURJC/2019-20-LAB-AO/raw/master/wiki/L03/li-01.png)

Instrucción mv (move to)


![](https://github.com/myTeachingURJC/2019-20-LAB-AO/raw/master/wiki/L03/mv-01.png)

![](https://github.com/myTeachingURJC/2019-20-LAB-AO/raw/master/wiki/L02/instrucciones.png)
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

Instrucciones equivalentes

addi x5, x0, 30  <-> li x5, 30
add x10, x0, x5 <-> mv x10, x5

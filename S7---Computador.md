# Actividades para practicar
* Actividad 1: Escribe un programa para el NanoRisc-v que implemente la operación de alto nivel f = a + 1. El valor inicial que tiene a es de 170. Recuerda que NO hay sistema operativo, por lo que no uses la instrucción ecall. Así que, de momento, no uses nada para terminar
a=170
l = [t0, a0]
add = t1, t0, 1
* Actividad 2: Escribe un programa para el NanoRISC-V que lea una variable (de 64 bits) de la posición de memoria 0x100 y la guarde en el registro x1. Como estamos a bajo nivel y las direcciones las queremos controlar nosotros, NO uses etiquetas, sino direcciones directamente
leer la variable que esta en la posicion de memoria 100 en hexadecimal y guardarlo ne x1.
x1=numo[ox100]
li = x2, 0x100
ld x1, 0(x2)
* Actividad 3: Escribe un programa para el NanoRISC-V que almacene el valor 0xCAFE en la posición de memoria 0x108. No utilices etiquetas, sino direcciones directamente


Ejercicios

Ejerccios para practicar y asimilar los conceptos más importantes
# Ejercicio 1

Partimos de este circuito:
![](https://raw.githubusercontent.com/myTeachingURJC/Arq-computadores-01/main/wiki/S05/Ej06-1.png)


*   a) Calcula su máxima frecuencia de funcionamiento
*   b) Si inicialmente el registro tiene el valor 0x00400000, indica sus valores en los siguientes 4 ciclos de reloj 

A la salida del registro conectamos una memoria ROM que contiene instrucciones, que se almacenan en otro registro en cada ciclo de reloj
![](https://raw.githubusercontent.com/myTeachingURJC/Arq-computadores-01/main/wiki/S05/Ej06-2.png)
*   c) Calcula frecuencia máxima de funcionamiento de este nuevo circuito

Ejercicio 2

Hemos construido un computador nanoRISC-v que sólo tiene memoria de instrucciones:
![](https://raw.githubusercontent.com/myTeachingURJC/Arq-computadores-01/main/wiki/S05/Ej07-1.png)

Los accesos a memoria para la lectura de las instrucciones tardan 10ns. El tiempo que tarda en ejecutarse una instrucción depende del tipo de instrucción. Las instrucciones de tipo R tardan 50ns, las de tipo I 60ns y las de salto condicional 70ns. Las instrucciones se ejecutan en un único ciclo de reloj
* a) Calcular la frecuencia máxima a la que puede funcionar este computador para que se ejecuten correctamente las instrucciones de tipo R, I y los saltos condicionales (el resto de instrucciones se ignoran en este ejemplo)
* b) Si estamos usando la frecuencia máxima calculada anteriormente, ¿Cuanto tiempo tarda el procesador en ejecutar estas 6 instrucciones?
```assembly
      beq x0,x0,next
next: li t0, 1
      addi t1, t0, 1
      add t2, t1, t0
      li t3, 1
      sub t4, t2, t3
      ...
```

Ejercicio 3

TODO

(ejercicio con computador nanoRISC-V con memoria de instrucciones + memoria de datos)
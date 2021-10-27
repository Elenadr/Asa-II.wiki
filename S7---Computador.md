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
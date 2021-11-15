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

Fmax = 1/10ns = 0.1 Ghz = 100Mhz

*   b) Si inicialmente el registro tiene el valor 0x00400000, indica sus valores en los siguientes 4 ciclos de reloj 

El circuito está formado por un registro de 32 bits conectado en anillo a través de un sumador. Es decir, que lo que tenemos es un circuito que cuenta de 4 en 4. Si inicialmente tiene el valor 0x00400000, en los siguientes 4 ciclos de reloj tendrá los valores 0x00400004, 0x00400008, 0x0040000C y 0x00400010

A la salida del registro conectamos una memoria ROM que contiene instrucciones, que se almacenan en otro registro en cada ciclo de reloj

![](https://raw.githubusercontent.com/myTeachingURJC/Arq-computadores-01/main/wiki/S05/Ej06-2.png)

*   c) Calcula frecuencia máxima de funcionamiento de este nuevo circuito

El valor mínimo del periodo de reloj será el que garantice que los valores capturados en los registros sean estables. Si llega un flanco de subida antes de que estos valores sean estables entonces no funcionará correctamente

Al conectar la memoria Rom tenemos un nuevo camino que va desde el registro origianl hacia el nuevo regitro. Al regar un flanco, el nuevo valor tarda un tiempo de 5ns (retardo del primer registro) + 10ns (retardo de la memoria) = 15ns en llegar a la entrada del segundo registro. En ese momento ya es un valor estable

Por otro lado tenemos el camino anterior, que tiene un retardo de 10ns. Nos quedamos con el mayor de ambos: 15ns. Es la manera de garantizar que ambos registros leen valores estables. Por tanto, ahora, la máxima frecuencia de funcionamiento es de 1 / 15ns = 66.7 Mhz

Ejercicio 2

Hemos construido un computador nanoRISC-v que sólo tiene memoria de instrucciones:
![](https://raw.githubusercontent.com/myTeachingURJC/Arq-computadores-01/main/wiki/S05/Ej07-1.png)

Los accesos a memoria para la lectura de las instrucciones tardan 10ns. El tiempo que tarda en ejecutarse una instrucción depende del tipo de instrucción. Las instrucciones de tipo R tardan 50ns, las de tipo I 60ns y las de salto condicional 70ns. Las instrucciones se ejecutan en un único ciclo de reloj
* a) Calcular la frecuencia máxima a la que puede funcionar este computador para que se ejecuten correctamente las instrucciones de tipo R, I y los saltos condicionales (el resto de instrucciones se ignoran en este ejemplo)

 El nanoRisc-v está conectado en anillo con la memoria de código. La frecuencia máxima de funcionamiento vendrá dada por el camino con retardo máximo. La lectura de cualquier instrucción tarda 10ns, sin embargo su ejecución depende del tipo que sea. Nos quedamos con el caso pero: 70ns. Por tanto, el camino crítico tendrá un retardo de 10ns + 70ns = 80ns. Y la frecuencia máxima será de: 1 / 80ns = 12.5Mhz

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
Dado que se trata de un procesador monociclo, se ejecuta una instrucción en cada ciclo de reloj. Como en total hay 6 instrucciones y cada ciclo tarda 80ns, el tiempo total será de 6 * 80ns = 480ns

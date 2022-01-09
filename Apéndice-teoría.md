# Ejercicios S11

Ejercicios para practicar y asimilar los conceptos más importantes

#### Ejercicio 1
Se tiene un procesador NanoRisc-V implentado con los siguientes componentes:

|Componente	|Retardo (ps)|
|--|--|
Memoria de codigo (Lectura)	|220
Banco registros (Lectura)	|100
ALU	|80
Memoria de datos (Lectura)	|400

Tanto la escritura en el Banco de registros como en la memoria de datos las consideraremos muy rápidas por los que sus retardos serán despreciables (= 0 ps)

Se pide:

* a) Calcular la frecuencia máxima de funcionamiento si este procesador tiene una implementación Monociclo
**Retardo tota = 220 + 100 + 80 + 400 = 800ps**
**Frecuencia = 1/Retardo total = 1/ 800ps = 1.25Ghz**

* b) Calcular la frecuencia máxima de funcionamiento si se utiliza una implementación segmentada
**Frecuencia = 1/ 400 = 2.5GHz.**

* c) Se tiene un programa de prueba que ejecuta 1000 instrucciones y termina. Calcular el CPI del procesador segmentando
El CPI será igual al número total de ciclos que tarda el programa de prueba dividido entre el número de instrucciones. CPI = Ciclos totales / 1000

La primer instrucción tarda 5 ciclos, pero el resto de instrucciones (las 999 restantes) se ejecutan en un único ciclo de reloj. Esa es la magia de la segmentación. Por tanto el CPI = (5 + 999) / 1000 = 1004 / 1000 = 1.004 (que lo aproximamos por 1). CPI=1

* d) ¿Cual es la mejora del rendimiento al pasar de la implementación monociclo a la segmentada?

**Tmono = 1000/1.25 = 800ns**
**Tseg = 1000/2.5 = 400ns**
**n = Tmono/Tseg = 800/400 = 2**
**La implementación segmentada es el doble de rápido que la monociclo.**


//solución obijuan más engorrosa a mí gusto

La mejora del rendimiento la calculamos aplicando la fórmula que ya conocemos: n = Tiempo monociclo/Tiempo segmentado. El tiempo que tarda el monociclo en ejecutar las 1000 instrucciones es de: Tmono = (1000 * CPImono) / Fmono = (1000 * 1) / 800ns. El tiempo que tarda el segmentado es de Tseg = (1000 * CPIseg) / Fseg = (1000 * 1) / 2.5 = 400ns. La mejora del rendimiento es de n = 2. La implementación segmentada es el doble de rápida que la versión monociclo

# S12 Ejercicios 
#### Ejercicio 1

Se tiene un programa de prueba para un procesador Risc-V formado por una única instrucción:
``` assembly
li x5,5
```
Se dispone de los siguientes computadores:
Computador A: Risc-V monociclo. Frecuencia: 1Ghz
Computador B: Risc-V segmentando. 5 etapas. Frecuencia: 3Ghz

Se pide:
* a) Calcular el tiempo que tarda el computador A en ejecutar el programa de pruebas
Se trata de un computador RISC-V monociclo, por lo que su CPI es de 1 (cada instrucción tarda un ciclo de reloj). Como sólo hay una instrucción, el tiempo que se tarda es igual al perido del reloj. Ta = 1/Fa = 1 / 1Gz = 1ns

* b) Calcular el tiempo que tarda el computador B en ejecutar el programa de pruebas
El computador B es un RISC-V segmentando, de 5 etapas. Cada etapa se ejecuta en un tiempo igual a 1/b. La instrucción se completa transcurridos 5 ciclos de reloj, por lo que el tiempo que se tarda es: Tb = 5 * 1 / Fb = 5 / 3Ghz = 1.7ns (aprox)

* c) Calcular el rendimiento relativo. Usando sólo ese programa de pruebas, ¿Qué computador ofrece mejor rendimiento?
El rendimiento relativo es: n = Tb / Ta = 1.7 / 1 = 1.7. Utilizando ese programa de prueba, el rendimiento del computador A (Monociclo) es 1.7 veces mejor que el rendimiento del computador B (segmentado)

#### Ejercicio 2

Seguimos usando los mismos computadores A y B anteriores. Pero ahora tenemos un programa de prueba formado por 2 instrucciones:
``` assembly
li x5,5
li x6,6
``` 
Se pide:
* a) Calcular el tiempo que tarda el computador A en ejecutar el programa de pruebas
Es un RISC-V monociclo, por lo que CPI es 1. Hay 2 instrucciones, por lo que tarda 2 ciclos en completarse. Como la frecuencia es de 1Ghz, Ta = 2 * 1ns = 2 ns

* b) Calcular el tiempo que tarda el computador B en ejecutar el programa de pruebas
La primera instrucción tarda 5 ciclos en ejecutarse, pero en ese tiempo el pipeline se ha llenado. En el siguente ciclo se completa la segunda instrucción. Por tanto, el programa tarda 6 ciclos en ejecutarse. Tb = 6 * 1/Fb = 6 * 1/Fb = 6 / 3 = 2 ns

* c) Calcular el rendimiento relativo. Usando sólo ese programa de pruebas, ¿Qué computador ofrece mejor rendimiento?
 El rendimiento relativo es 1. Es decir, que ambos computadores tienen el mismo rendimiento al ejecutar ese programa

#### Ejercicio 3

Disponemos de 3 computadores, A, B y C, con las siguientes características:
* Computador A: RISC-V Monociclo. Frecuencia de 1Ghz
* Computador B: RSIC-V segmentando en 5 etapas. SIN adelantamiento de datos. Frecuencia de 3Ghz
* Computador C: RISC-V segmentado en 5 etapas. CON adelantamiento de datos. Frecuencia de 3Ghz

Tenemos el siguiente programa de pruebas formado por 2 instruciones:
```assembly
li x5,5
mv x6,x5
```
El programa ensamblador, que convierte este programa a código máquina, realiza una primera etapa en la que modifica el programa para que pueda funcionar correctamente en el comptador indicado, solucionando por software los problemas que puede haber. Tras esta fase se genera el programa ejecutable final (código máquina)

Se pide

* a) Tiempo que tarda en ejecutar en el computador A
 En el computador A, monociclo, no hay ningún problema, ya que la ejecución secuencial. Hasta que no se termina de ejecutar la primera instrucción no se pasa a la segunda. El ensamblador no tiene que modificar nada. El programa usado será el mismo. Por tanto, el programa tarda 2 ciclos. El tiempo es: Ta = 2 * 1/Fa = 2 * 1ns = 2 ns

* b) Tiempo que tarda en ejecutarse en el computador B
Este mismo programa NO funcionará correctamente en el computador B debido al riesgo de datos. Para que funcione correctamente el ensamblador debe insertar 3 instrucciones nop. Como NO hay adelantamiento de datos, sólo se puede resolver el problema por software. LO hará el ensamblador. El programa real a ejecutar será por tanto este:
```assembly
addi x5,x0,5
nop
nop
nop
add x6,x0,x5
```
Este programa tarda en total 5 + 4 = 9 ciclos en ejecutarse (La primetra instrucción tarda 5 ciclos y el resto sólo 1). Tb = 9 * 1 / Fb = 9 / 3 = 3ns

* c) Tiempo que tarda en ejecutarse en el computador C
En el computador C el riesgo de datos sigue existiendo, pero se soluciona exclusivamente por hardware, porque tiene adelantamiento de datos. En este caso el programa ensamblador NO tiene que añandir nada por lo que el programa a ejecutar será este:
```assembly
addi x5,x0,5
add x6,x0,x5
```
El tiempo que tarda el programa en ejecutarse es: Tc = 6 * 1/Fc = 6 / 3 = 2ns

#### Ejercicio 4

Disponemos de los mismos computadores A,B y C del apartado anterior, y del mismo ensamblador. Pero ahora el programa de pruebas es el siguiente:
```assembly
ld x5,0(x0)
mv x6,x5
```
Se pide
* a) Tiempo que tarda en ejecutar en el computador A
* b) Tiempo que tarda en ejecutarse en el computador B
* c) Tiempo que tarda en ejecutarse en el computador C

Ejercicios para practicar y asimilar los conceptos más importantes
# Ejercicio 1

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

# Ejercicio 2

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

# Ejercicio 3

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

# Ejercicio 4

Disponemos de los mismos computadores A,B y C del apartado anterior, y del mismo ensamblador. Pero ahora el programa de pruebas es el siguiente:
```assembly
ld x5,0(x0)
mv x6,x5
```
Se pide
* a) Tiempo que tarda en ejecutar en el computador A
* b) Tiempo que tarda en ejecutarse en el computador B
* c) Tiempo que tarda en ejecutarse en el computador C

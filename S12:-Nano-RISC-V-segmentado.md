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
* b) Calcular el tiempo que tarda el computador B en ejecutar el programa de pruebas
* c) Calcular el rendimiento relativo. Usando sólo ese programa de pruebas, ¿Qué computador ofrece mejor rendimiento?

# Ejercicio 2

Seguimos usando los mismos computadores A y B anteriores. Pero ahora tenemos un programa de prueba formado por 2 instrucciones:
``` assembly
li x5,5
li x6,6
``` 
Se pide:
* a) Calcular el tiempo que tarda el computador A en ejecutar el programa de pruebas
* b) Calcular el tiempo que tarda el computador B en ejecutar el programa de pruebas
* c) Calcular el rendimiento relativo. Usando sólo ese programa de pruebas, ¿Qué computador ofrece mejor rendimiento?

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
* b) Tiempo que tarda en ejecutarse en el computador B
* c) Tiempo que tarda en ejecutarse en el computador C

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

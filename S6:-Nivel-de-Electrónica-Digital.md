# Ejercicio 1

Tenemos el siguiente circuito:  

![](https://raw.githubusercontent.com/myTeachingURJC/Arq-computadores-01/main/wiki/S05/Ej01-1.png)


1.  Indicar qué tipo de circuito es: combinacional o secuencial
 
Es un circuito combinacional porque está formado por la unión de puertas lógicas, que son combinacionales. En cuanto se produzca un cambio cualquiera de las entradas se propagará hacia las salidas, que se actualizarán transcurrido un tiempo
2. Indicar el número de entradas y salidas de 1 bit que tiene

Dos entradas de un bit y dos salidas de un bit.
3. Obtener todos los caminos posibles que van desde las entradas hacia las salidas, y calcular su retardo
 * Camino 1 => and + not = 1ns + 10ns = 11ns
 * Camino 2 => and1 + and2 = 1ns +  4ns = 5ns
 * Camino 3 => and1 + or + and2 = 1ns+ 2ns + 4ns = 7 ns
 * Camino 4 => not + or + and2 = 1ns + 2ns + 4ns = 7ns
4. Obtener el camino crítico

El peor camino,  * Camino 1 => and + not = 1ns + 10ns = 11ns
5. ¿Cual es el retardo de este circuito?

El retardo es 11ns porque es el del camino crítico, el retardo máximo que vamos a tener.

6. ¿Qué cambio sugerirías como ingeniero/a para mejorar el retardo de este circuito?

Cambiar la puerta not2, por una que tenga un menos retardo.



# Ejercicio 2

Partimos del diseño del ejercicio 1. Para mejorarlo decidimos cambiar la puerta NOT2 por una similar a la NOT1, que es mucho más rápida. El circuito a nivel lógico es igual, pero los retardos se mejoran. 

![](https://raw.githubusercontent.com/myTeachingURJC/Arq-computadores-01/main/wiki/S05/Ej02-1.png). 

1. Calcular el retardo del circuito al realizar ese cambio
 * Camino 1 => and + not = 1ns + 1ns = 2ns
 * Camino 2 => and1 + and2 = 1ns +  4ns = 5ns
 * Camino 3 => and1 + or + and2 = 1ns+ 2ns + 4ns = 7 ns
 * Camino 4 => not + or + and2 = 1ns + 2ns + 4ns = 7ns

El retardo del circuito será 7ns.

2. Para mejorar el circuito todavía más, se decide cambiar la AND2 por otra similar a la AND1. Calcular el nuevo retardo. 
![](https://raw.githubusercontent.com/myTeachingURJC/Arq-computadores-01/main/wiki/S05/Ej02-2.png). 
 * Camino 1 => and + not = 1ns + 1ns = 2ns
 * Camino 2 => and1 + and2 = 1ns +  1ns = 2ns
 * Camino 3 => and1 + or + and2 = 1ns+ 2ns + 1ns = 4 ns
 * Camino 4 => not + or + and2 = 1ns + 2ns + 1ns = 4 ns


El retardo del circuito será 4ns.



# Ejercicio 3

Analiza este circuito:  
![](https://raw.githubusercontent.com/myTeachingURJC/Arq-computadores-01/main/wiki/S05/Ej03-1.png). 


1. ¿Qué tipo de circuito es? (combinacional/secuencial)

Secuencial. Tnemos clk.Pero hay parte combinacional, la puerta not

2. Calcular su frecuencia máxima de funcionamiento

Fmax = 1/(r1+r2) = 1/ (5ns + 1ns) = 166.7MHz

3. Si inicialmente el registro tiene el valor 0, calcular el que tendrá transcurridos 5 ciclos

Al cabo de 5 ciclos de reloj el registro tiene el valor 1

4. (Curiosidad) ¿Sabrías decir qué hace este circuito?

Este circuito es un divisor de frecuencia: genera una señal cuadrada que tiene la frecuencia mitad del reloj del sistema. Como este componente se usa mucho, tiene nombre propio: biestable T

# Ejercicio 4

Analiza este circuito:  
![](https://raw.githubusercontent.com/myTeachingURJC/Arq-computadores-01/main/wiki/S05/Ej04-1.png). 

El circuito está formado por la conexión en anillo de un registro de 2 bits y un sumador de 2 bits. La parte combinacional es el sumador, que tiene un retardo de 1ns, y el registro es la parte secuencial, con un retardo de 4ns

1.  Calcula su frecuencia máxima de funcionamiento

Fmax = 1 / (r1+r2) = 1 / (1+4)ns = 0.2Ghz = 200Mhz

2. Si inicialmente el registro tiene el valor 0, ¿Cuantos ciclos de reloj transcurren hasta que valga 3?

Analizando el circuito vemos que trata de un contador que va contando en binario 00, 01, 10, 11 (0,1,2,3,0,1,2,3,0...). Como me dicen que inicialmente empieza en 0, al llegar 3 ciclos de reloj, pasa a valer 11

3. Si el registro tiene el valor 3 y llega un flanco de reloj, ¿Cual es el nuevo valor del registro?

Estamos usando nueros de dos bits, en el siguiente vale 0.

4. ¿Cuanto tiempo transcurre desde que vale 0, llega el primer ciclo de reloj y vuelve otra vez a cero?

Si está a máxima frecuencia tarda 5ns , sabemos que tarda 4 ciclos de reloj de volver otra vez a 0. Por tanto tarda 4 * 5ns = 20ns
  
Ejercicio 5

Analiza el siguiente circuito:  
![](https://raw.githubusercontent.com/myTeachingURJC/Arq-computadores-01/main/wiki/S05/Ej05-1.png)

1. Explica este circuito

Está formado por un registro de 8 bits con entrada de write, es decir, que sólo se actualizará cuando la señal cnt valga 1 y llegue un flanco de subida de reloj. Tiene una parte secuencial, conectada en anillo, que es un sumador de 8 bits. El estado siguiente que calcula este sumador siempre será el valor del registro más 1. El retardo del registro es de 3ns y el del sumador de 1ns

2. Calcula su frecuencia máxima de funcionamiento

Fmax = 1 / (r1+r2) = 1 / (3+1)ns = 0.25Ghz = 250Mhz

3. Inicialmente el registro contiene el valor 0 y la señal cnt está a 0. Durante el tercer ciclo de reloj la señal cnt se pone 1, y se vuelve a poner a 0 en el cuarto ciclo, permaneciendo así indefinidamente. ¿Cuál será el valor del registro en el sexto ciclo de reloj?

Se trata de un contador de 8 bits que se incrementa de 1 en 1. Pero, a diferencia del ejercicio anterior (5), es un contador que podemos controlar. Si la señal cnt está a 1, entonces cuenta (siempre cuando llega el flanco de subida del reloj), pero si está a 0 el registro mantiene su estado y no cambia

El enunciado nos dice que la señal cnt vale 0 inicialmente y que se mantiene así hasta la mitad del tercer ciclo, momento en el que se pone a 1. En los ciclos 1, 2 y 3 como cnt está a 0, el contador permanece a 0. Durante la mitad del tercer ciclo cnt se pone a 1, por lo que al llegar el flanco de subida del cuarto ciclo el contador se incrementa en 1 unidad, pasando de 0 a 1. Como en el ciclo 4 la señal cnt se pone a 0, el contador permanecerá a 1 el resto de ciclos

4. Si la señal cnt está a 0 durante 3 ciclos de reloj, en el siguiente se pone 1, en los siguientes 3 a 0, luego otra vez a 1 y así sucesivamente... ¿A qué frecuencia funciona este contador?

La señal de control del contador está durante 3 ciclos a cero y durante 1 activado. Este comportamiento se repite. El periodo total de repetición es de 4 ciclos de reloj. El periodo del reloj es el calculado en el apartado b: 4ns. Como el periodo es de 4 ciclos, el tiempo entre actualizaciones del contador es de 4 * 4ns = 16ns. El contador se incrementa en una unidad cada 16ns, es decir, que funciona a una frecuencia de 1 / 16ns = 62.5Mhz

La frecuencia máxima a la que puede funcionar es de 250Mhz, pero a través de la señal de control cnt lo que se hace es que funcione a una frecuencia 4 veces menor. Es un ejemplo de cómo hacer que un contador funcione más lentamente



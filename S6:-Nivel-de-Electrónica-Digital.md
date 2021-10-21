# Ejercicio 1

Tenemos el siguiente circuito:  

![](https://raw.githubusercontent.com/myTeachingURJC/Arq-computadores-01/main/wiki/S05/Ej01-1.png)


1.  Indicar qué tipo de circuito es: combinacional o secuencial
1. Indicar el número de entradas y salidas de 1 bit que tiene
1. Obtener todos los caminos posibles que van desde las entradas hacia las salidas, y calcular su retardo
1. Obtener el camino crítico
1. ¿Cual es el retardo de este circuito?
1. ¿Qué cambio sugerirías como ingeniero/a para mejorar el retardo de este circuito?



# Ejercicio 2

Partimos del diseño del ejercicio 1. Para mejorarlo decidimos cambiar la puerta NOT2 por una similar a la NOT1, que es mucho más rápida. El circuito a nivel lógico es igual, pero los retardos se mejoran. 

![](https://raw.githubusercontent.com/myTeachingURJC/Arq-computadores-01/main/wiki/S05/Ej02-1.png). 

1. alcular el retardo del circuito al realizar ese cambio
1. Para mejorar el circuito todavía más, se decide cambiar la AND2 por otra similar a la AND1. Calcular el nuevo retardo. 

![](https://raw.githubusercontent.com/myTeachingURJC/Arq-computadores-01/main/wiki/S05/Ej02-2.png). 

# Ejercicio 3

Analiza este circuito:  
![](https://raw.githubusercontent.com/myTeachingURJC/Arq-computadores-01/main/wiki/S05/Ej03-1.png). 


1. ¿Qué tipo de circuito es? (combinacional/secuencial)
1. Calcular su frecuencia máxima de funcionamiento
1. Si inicialmente el registro tiene el valor 0, calcular el que tendrá transcurridos 5 ciclos
1. (Curiosidad) ¿Sabrías decir qué hace este circuito?



# Ejercicio 4

Analiza este circuito:  
![](https://raw.githubusercontent.com/myTeachingURJC/Arq-computadores-01/main/wiki/S05/Ej04-1.png). 
Explica este circuito
1.  Calcula su frecuencia máxima de funcionamiento
1. Si inicialmente el registro tiene el valor 0, ¿Cuantos ciclos de reloj transcurren hasta que valga 3?
1. Si el registro tiene el valor 3 y llega un flanco de reloj, ¿Cual es el nuevo valor del registro?
1. ¿Cuanto tiempo transcurre desde que vale 0, llega el primer ciclo de reloj y vuelve otra vez a cero?

  
Ejercicio 5

Analiza el siguiente circuito:  
![](https://raw.githubusercontent.com/myTeachingURJC/Arq-computadores-01/main/wiki/S05/Ej05-1.png)

1. Explica este circuito
1. 1. Calcula su frecuencia máxima de funcionamiento
1. 1. Inicialmente el registro contiene el valor 0 y la señal cnt está a 0. Durante el tercer ciclo de reloj la señal cnt se pone 1, y se vuelve a poner a 0 en el cuarto ciclo, permaneciendo así indefinidamente. ¿Cuál será el valor del registro en el sexto ciclo de reloj?
1. 1. Si la señal cnt está a 0 durante 3 ciclos de reloj, en el siguiente se pone 1, en los siguientes 3 a 0, luego otra vez a 1 y así sucesivamente... ¿A qué frecuencia funciona este contador?

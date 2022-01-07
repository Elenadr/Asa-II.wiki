# Indice
 * [Segmentación s11](#segmentación---s11)
 * [Nano RISC-V Segmentado -> S12](#nano-risc-v-segmentado---s12)
 * [Caracteres alfanuméricos: Tabla ASCII -> L8](#)

# TEORÍA
# Segmentación -> S11

## Modo de ejecución 

* Fetch -> Lectura de la instrucción (memoria de código)
* Decodificación -> Lectura del banco de registro
* Ejecución -> ALU
* Acceso a memoria -> sólo accede load en los RISC-V. Lectura de la memoria de datos.
* Write-Back -> Tiempos de escritura en registros y memoria

## Paralelismo en Procesador monociclo

Para meter paralelismo en un procesador, duplicamos el core.  Que es un elemento que nos permite ejecutar una instrusción, tarde el tiempo que tarde.
Dos cores me duplican la velocidad, pero no me aceleran el programa, porque cada core esta ejecutando un programa. Esto permite tener más programas en paralelo funcionando.

### Problemas del procesador monociclo
En este caso, duplicar core, significa duplica el hardware. Esto es muy poco eficiente.

## Segmentación en el Procesador 
La clave para porder segmentarlo es dividirlo en tramos de igual tiempo. Voy a diseñar una líne ade producción donde cada una de las etapas va a ser de 200 ps, porque en el cuadr de informacion que me han dado la instrucción más crítica tarda 200.
|Ins|Fetch|Decodif	|Ejecucion|Acceso memo|Write B|
|--|--|--|--|--|--|
|I1|200|200|200|200|200|

Cuando I1, está ejecutando entera, tenemos el pipeline lleno, tenemos máximo rendimiento.
La primera instrucción tarda 1ns
Apartir de la primera, vamos a ejecutar una instrucción cada 200 ps. Por lo que la frecuencia máxima será de (1/200ps = 5GHz)
Esto da un rendimiento, muy bueno. Sin replicar hardware, hemos optimizado muchisimo el procesador. Lo unico que me pide el procesador es más energía.

En el siguiente ciclo, al cabo de 800ps desde el comienzo, todas las etapas están FUNCIONANDO. Por tanto, se ha alcanzado el máximo rendimiento.Hay un total de 5 instrucciones ejecutándose en paralelo, aunque todavía no se ha completado ninguna. En este estado, decimos que el pipeline está lleno

La magia de la segmentación comienza ahora. Al cabo de sólo 0.2ns (200ps) tras la finalización de la instrucción 1, ¡se ha completado la instrucción 2!. Y entra otra nueva en el pipeline (azul). A partir de ahora, dado que el pipeline está lleno y está a su máximo rendimiento, cada 200ps se ejecuta una instrucción nueva

![](https://github.com/myTeachingURJC/Arq-computadores-01/raw/main/wiki/S11/aplicacion-05.png)

Cuando tenemos varios cores (procesadores en paralelo), el rendimiento se multiplica por el número de cores. PERO es a costa de replicar los recursos

Sin embargo, con el modelo segmentando tenemos un rendimiento que es casi 5 veces el del monociclo,pero sin replicar recursos.

El rendimiento del segmentando siempre será menor que el del monociclo x 5, ya que las etapas NO están balanceadas (no ocupan lo mismo)

### Conclusión de segmentación

Mediante la segmentación logramos aumentar el rendimiento de los procesadores sin apenas coste adicional en hardware, ya que no hay que replicar recursos hardware. Un procasador segmentando en N etapas tiene un rendimiento equivalente a N procesadores en paralelo, pero usándose mucho menos hardware

Todos los procesadores modernos están segmentados

# Nano RISC-V Segmentado -> S12

El procesador NanoRisc-V lo segmentamos en 5 etapas, y esto hace que su rendimiento mejore. Sin embargo, no conseguiremos la mejora del rendimiento teórica. Este rendimiento será menor debido al balanceo de las etapas y los riesgos.

## Riesgos
En condiciones normales, el pipeline estará lleno: todas las etapas estarán ejecutando instrucciones útiles. Y por tanto tendremos el máximo rendimiento posible. Sin embargo, existen situaciones en las que la siguiente instrución NO se puede ejecutar en el siguiente ciclo de reloj. Estos eventos los denominamos riesgos. Existen tres tipos de riesgos

### Riesgos estructurales

El hardware NO puede ejecutar las instrucciones en el mismo ciclo. Esto ocurre por ejemplo si un mismo recurso se tiene que usar en dos etapas diferentes. Estos riesgos aparecen porque NO se ha diseñado adecuadamente la segmentación

El juego de instrucciones de los RISC-V se ha diseñado para que se pueda segmentar fácilmente y se eviten los riesgos estructurales.

Si por ejemplo se utilizase una única memoria (física) para el código y los datos, en vez de dos separadas como hemos hecho en nuestro Nano-RISC-V, habría un riesgo estructural: las etapas de fetch y de lectura del operando no se podrían realizar a la vez si una de las instrucciones es de load, ya que al llegar a la fase de memoria no se podría hacer Fetch de la siguiente instrucciones

### Riesgos de datos

Los riesgos de datos ocurren si una etapa debe esperar a que termine otra para poder completarse. El pipeline se debe tener en ese momento, o de lo contrario se tendrían resultados incorrectos
```
addi x1,x0,1
addi x2,x1,2
```
Hay una dependencia de datos. La segunda instrucción sólo funcionará correctamente una vez que el registro x1 tenga el valor correcto
El valor de x1 sólo se obtiene en el ciclo 5. Por tanto, hasta que no se llegue al ciclo 5, la segunda intrucción NO puede usar el valor del registro x1

¿Cómo se puede solucionar?

Hay dos soluciones, una software (A nivel del compilador) y otra Hardware

#### Soluciones software
Estas soluciones se implementan a nivel de las instrucciones de ensamblador. Añadiendo instrucciones nop para introducir ciclos de retraso o bien reoganizando su orden de ejecución

##### Introducción de retardos: nop
Siguiendo con el ejemplo anterior, logramos que el programa funcione correctamente retrasando al menos 3 ciclos la ejecución de la segunda instrucción. De esta forma garantizamos que cuando se ejecuta la segunda ya está disponible el valor correcto del registro x1

El precio a pagar es que el rendimiento cae mucho. Un programa de 2 instrucciones sin riesgo tarda 6 ciclos. Al haber riesgo de datos ahora sube a 9 ciclos!!!

##### Reorganización de instrucciones
En vez de introducir instrucción nop en algunos casos puede ser posible meter otras instrucciones del programa que sea útils, pero que no generen riesgo de datos. En esta solución se reorganiza el orden de ejecución de las instrucciones para que no haya riesgos de datos, o al menos, reducirlos

Esta reorganización del código la realiza el compilador, y no siempre será posible solucionarlo totalmente. Al final, siempre habrá algún caso en el que se tengan introduccir instrucciones nop

#### Solución Hardware: Adelantamiento
En esta solución es necesario Añadir hardware. NO se pueden solucionar todos los riesgos, pero al menos se minimizan el número de instrucciones nop a introducir
n la solución hardware no hace falta esperar a que se escriba el registro x1 en la etapa de write-back. El valor que se escribirá en x1 está disponible al final de la etapa de ejecución (ALU), que se almacena en el registro res. Este valor se puede reintroducir en la etapa de ejecución de la instrucción siguiente, si detecta que es necesario

De esta manera, se solucionaría por completo ese riesgo de datos concreto

La solución es mixta: se usa el adelantamiento pero hay que introducir una instrucción nop, en este caso
 
## Conclusiones
La implementación segmentada nos ofrece un mayor rendimiento. Sin embargo, su implementación no es tan sencilla como parecía al comienzo. La ejecución de instrucciones en paralelo presenta problemas, que se traducen en una caida del rendimiento y un aumento de la complejidad en el hardware y/o en el software (Compiladores)

# Labortatorio
# Caracteres alfanuméricos: Tabla ASCII -> L8

Para representar caracteres se usa una codificación: se asignan números para representar cada caracter. 
Vamos a usar la codificación del Código ASCII.
Donde la letra 'G' es el 71 (0x47), y la letra 'g' el 103 (0x67).
Cuando escribimos un caracter con sus comillas: 'g', en realidad nos estamos refiriendo a su código ASCII. En este caso sería el número 71.

Código ASCII asociado a caracteres del '0' al '9'
|Carácter 	|Código ASCII 	|Código ASCII (hex)|
|--|--|--|
|'0' 	|48 	|0x30|
|'1' 	|49 	|0x31|
|'2' 	|50 	|0x32|
|'3' 	|51 	|0x33|
|'4' 	|52 	|0x34|
|'5' 	|53 	|0x35|
|'6' 	|54 	|0x36|
|'7' 	|55 	|0x37|
|'8' 	|56 	|0x38|
|'9' 	|57 	|0x39|
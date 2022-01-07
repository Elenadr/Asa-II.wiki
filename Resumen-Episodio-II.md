# Indice
 * [Segmentación s11](#segmentación---s11)
 * [Nano RISC-V Segmentado -> S12](#nano-risc-v-segmentado---s12)
 * [Caracteres alfanuméricos: Tabla ASCII -> L8](#caracteres-alfanuméricos-tabla-ascii---l8)
 * [Subrutinas L9](#subrutinas---l9)
 * [CONVENIO](#convenio-de-uso-de-los-registros)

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

Tienen  \0 al final

![](https://github.com/myTeachingURJC/2019-20-LAB-AO/raw/master/wiki/L08/conversion-01.png)

### Manipulación de caracteres
Los caracteres de una cadena se pueden modificar, para sustituirlos por otros, o encontrar su posición dentro de la cadena. En todos los casos necesitamos un puntero que contenga la dirección del primer carácter. Este puntero se va incrementando para leer los caracteres (bytes) uno a uno y realizar la operación requerida
Así, si estamos usando el registro t0 como puntero, las operaciones que típicamente se realizan son:

1. Inicialización: Asignar a t0 la dirección del primer caracter de la cadena
``` la t0, etiqueta_cadena```

2. Recorrer la cadena: Para pasar al siguiente carácter hay que incrementar el puntero en 1 byte
```addi t0, t0, 1```

3. Leer carácter: Para leer el carácter usamos load-byte (lb). Una vez leído en un registro ya podemos tomar decisiones con las instrucciones de salto condicional (beq, bne, bgt...)

```lb t1, 0(t0)  #-- Leer el caracter en t1```

4. Modificación del carácter: Para cambiar el carácter actual hay que hacer un store-byte (sb). Si en el registro t1 tenemos el nuevo carácter a escribir, usamos la instrucciónn:
```sb t1, 0(t0) #-- Escribir el carácter de t1 en la posición actual de la cadena```

5. Detección del final: El final de la cadena lo detectamos bien usando el carácter de terminación '\0' o bien el carácter '\n' que se introduce siempre al final de la cadena (antes del '\0') al invocar el servicio READ_STRING. Hay que leer el carácter actual, y si es alguno de esos, hemos terminado de recorrer la cadena

# Subrutinas -> L9
Para resolver un problema complejo, dividimos el código en trozos más pequeños: las subrutinas

Las subrutinas es lo que permite que en los lenguajes de alto nivel (python, C, Ada, C++...) se implementen funciones, procedimientos o métodos. Por eso usaremos indistintamente los términos subrutina o función para referirnos al mismo concepto

Las funciones tienen dos misiones fundamentales:

Organizar y estructurar nuestro código: Aplicamos la idea de "divide y vencerás". Para resolver un problema complejo lo dividimos en pequeños trozos (funciones). Cada función realiza una operación muy concreta

Reutilizar el código: El mismo código lo podemos invocar desde difentes partes de nuestro programa, ahorrando memoria, y haciendo más fácil el mantenimiento y depuración de los programas

La magia de las subrutinas está en que al ejecutar la instrucción ret, siempre se retorna a la instrucción siguiente al jal usado para su invocación

### Paso de parámetros
Tanto el programa principal como la subrutina pueden intercambiar información. El programa principal envía información mediante los parámetros de entrada y la subrutina devuelve información mediante los valores de retorno

El convenio establecido para el paso de parámetros y de valores de retorno es el siguiente:

* El programa principal envía datos a la subrutina mediante los registros a0-a7 (¡¡¡Y SÓLO ESOS!!!). Además se hace en orden: si sólo tiene un argumento, se pasa por a0. Si tiene dos, se pasa el primero por a0 y el segundo por a1. Y así sucesivamente
* La subrutina devuelve los valores de retorno en los registros a0 y a1, también en orden. Si sólo devuelve un valor, tiene que ser por a0

# Convenio de uso de los registros

Los registros NO PODEMOS usarlos como queramos, porque hay unos convenios para que podamos reutilizar los programas. La violación de estos convenios se considera un ERROR GRAVE, y aunque el programa realice su función correctamente, sería incompatible con el código hecho por otros miembros del equipo

Sólo se pueden pasar parámetros a nuestras subrutinas mediante los registros a0-a7. NUNCA lo haremos usando otros registros
El paso de parámetros a las subrutinas se hace en orden: El primer argumento se pasa por a0, el segundo por a1, el tercero por a3, etc.
Sólo se pueden recibir valores de retorno usando los registros a0 y a1
Los valores de retorno se hacen en orden. Si la función tiene un único valor de retorno se devuelve por a0. Si tiene dos, el segundo por a1
Los registros s0-s11 son registros estáticos. Esto significa que NO se pueden modificar al ejecutar una subrutina: Su valor, antes y depués de llamar a una subrutina tiene que ser el mismo (no puede cambiar)
Los registros del t0-t6 son temporales. Esto significa que tras la llamada a una subrutina debemos suponer que HAN CAMBIADO. O dicho de otra manera, si después de llamar a una subrutina usamos los registros temporales, es OBLIGATORIO inicializarlos con algún valor (no podemos dar por supuesto que tienen el mismo valor que antes de llamar a la subrutina)
La misma regla anterior se aplica a los registros a0-a7: Se consideran temporales, aunque su uso está establecido para el paso de parámetros
Algunos consejos para no violar el convenio de uso de los registros
El convenio de uso de registros es muy sencillo, pero es traicionero. A veces pensamos que NO lo estamos violando, pero en realidad sí. Aquí exponemos algunas reglas que seguiremos en los ejercicios para garantizar que se cumple el convenio:

En el programa principal (main) usaremos los registro estáticos s0-s11 para almacenar información que necesitamos durante en el programa principal: punteros a cadenas, punteros a variables, contadores, etc. Puedes usar cualquier de ellos sin temor
En el programa principal, usaremos los registro temporales t0 - t6 entre llamadas a subrutina. Una vez que llamemos a una subrutina, DEBEMOS SUPONER que los registros temporales han perdido sus valores anteriores. Si los queremos usar, habrá que inicializarlos otra vez
Dentro de las subrutinas sólo usaremos registros temporales
Los registros a0-a7 los reservamos para el paso de parámetros
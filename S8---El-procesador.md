Ejercicios

Ejerccios para practicar y asimilar los conceptos más importantes
# Ejercicio 1

En la memoria de instrucciones de un NanoRisc-v monociclo se tiene el siguiente contenido:
|Direccion 	|Instrucción|
|--|--|
|... |	...|
|0x100 |	addi x5, x0, 20|
|0x104 |	add x5, x5, x6|
|0x108 |	beq x5, x7, 4|
|0x10C| 	beq x0, x0, 0|
|.... 	|...|

Tras la ejecución de una instrucción, el estado del procesador es:
* PC = 0x104
* x5 = 20
* x6 = 1
* Resto de registros a 0

Se pide:
###  a) Calcula el estado del procesador al llegar el siguiente franco de subida del reloj


Cuando termina el ciclo, cuando llegue el siguiente flanco, ¿Qué estado va a tener el procesador?
En el ciclo n+1, el estado será:
* PC = 0x108
* x5 = 21
* x6 = 1
* Resto de registros a 0


Vamos a mirar la información que nos dan. Miramos en la tabla la instrucción de la dirección 0x104, El estado va a ser add x5, x5, x6
x5=x5+x6
x5=20+1
x5 = 21
PC = PC + 4 //Por defecto siempre suma 4
### b) Calcula el estado del procesador al llegar otro flanco de subida de reloj tras el del apartado a


Ahora calculamos el siguiente. Miramos la tabla de la instruccion en la direccio 0x108
En el ciclo n+2:
* PC = 0x10C
* x5 = 21
* x6 = 1

* Resto de registros a 0


Ahora tenemos beq x5,x7,4 (este 4 son medias palabras)
Hay dos casos posiblesporque es condicional, si se cumple o si no se cumple la condición. 
En este caso no se cumple, luego pc = pc +4, y el resto de registros no se modifican.

Si se cumpliera la condición, se sumaria pc = pc +8
### c) Calcula el estado del procesador al llegar otro flanco de subida de reloj tras el del apartado b


La intruccion del ciclo n + 3 es beq x0, x0, 0. Si son igyales, a pc le sumamos cero
el estado siguiente será
Pc=pc+0
* PC = 0x10C
* x5 = 21
* x6 = 1

# Ejercicio 2

En un procesador NanoRisc-V monociclo se ha completado la ejecución de una instrucción y se va a proceder a ejecutar la siguiente: addi x5, x0, 20. La unidad de control genera las µ-órdenes a partir de estas tablas:
|Opcode | Inst 	|AluSrc 	|MemtoReg 	|Branch 	|RegWrite 	|MemWrite 	|AluOp|
|--|--|--|--|--|--|--|--|
|0x03 	|ld 	|1 	|1 	|0 	|1 	|0 	|00|
|0x13 	|addi 	|1 |	|0 	|0 	|1 	|0| 	00|
|0x23 	|sd 	|1 	|0 	|0 	|0 	|1 	|00|
|0x63 	|beq 	|0 	|0 	|1 	|0 	|0 	|01|
|0x33 	|Tipo R 	|0 	|0 	|0 	|1 	|0 	|10|


|AluOp| 	Funct7| 	Funct3 	|Operación |	Código Alu|
|--|--|--|--|--|
|00 	|xxxxxxx 	|xxx 	|suma 	|0010|
|01 	|xxxxxxx 	|xxx 	|resta 	|0110|
|10 	|0000000 	|000 	|Suma 	|0010|
|10 	|0100000 	|000 	|Resta 	|0110|
|10 	|0000000 	|111 	|And 	|0000|
|10 	|0000000 	|110 	|Or 	|0001|

Los retardos introducidos por los componentes de la ruta de datos del procesador son:
|Componente 	|Retardo|
|--|--|
|Memoria de instrucciones 	|400ps|
|Sumador 	|100ps|
|ALU 	|120ps|
|Memoria de datos |	350ps|
|Banco de registros| 	200ps|

Se pide
### a) Calcular el retardo de cada una de las fases: Fetch, decodificación, ejecución, lectura de memoria y escritura de resultados (write-back)
|Instrucción| 	Fetch| 	Decodif	|Eleccion |Lectura memoria| WB|Total|
|--|--|--|--|--|--|--|
|addi x6,x0,x20	|400ps|200ps 	|120ps 	|0 (no se hace lectura a memoria)| 0| 720 ps|



Conocer las distintas fases de la ejecución. 
### b) Calcular el retardo total de la instrucción


720 ps
# Ejercicio 3

Repetir el ejercicio 2, con los mismos datos, pero para las instrucciones:

### a) add x5, x5, x6

|Instrucción| 	Fetch| 	Decodif	|Ejecución |Lectura memoria| WB|Total|
|--|--|--|--|--|--|--|
|add x5,x5,x6| 400ps| 200 ps|120ps |0 | 0| 720 ps|


En decod son 200ps porque son 200ps de registro 1 y 200 segundos de r2
### b) sub x7, x7, x8

|Instrucción| 	Fetch| 	Decodif	|Eleccion |Lectura memoria| WB|Total|
|--|--|--|--|--|--|--|
|sub x5,x5,x6| 400ps| 200 ps|120ps |0 | 0| 720 ps|

### c) and x9, x10, x11

|Instrucción| 	Fetch| 	Decodif	|Eleccion |Lectura memoria| WB|Total|
|--|--|--|--|--|--|--|
|and x9,x10,x11| 400ps| 200 ps|120ps |0 | 0| 720 ps|



# Ejercicio 4

Repetir el ejercicio 2, con los mismos datos, pero para las instrucciones:

### a) ld x1, 0x100(x2)
|Instrucción| 	Fetch| 	Decodif	|Eleccion |Lectura memoria| WB|Total|
|--|--|--|--|--|--|--|
|ld x1,0x100| 400ps| 200 ps|120ps |350ps | 0| 1070 ps|
### b) ld x3, 0(x0)


|Instrucción| 	Fetch| 	Decodif	|Eleccion |Lectura memoria| WB|Total|
|--|--|--|--|--|--|--|
|ld x1,0(x0)| 400ps| 200 ps|120ps |350ps | 0| 1070 ps|


# Ejercicio 5

Repetir el ejercicio 2, con los mismos datos, pero para las instrucciones:

### a) sd x1, 0x100(x2)
|Instrucción| 	Fetch| 	Decodif	|Eleccion |Lectura memoria| WB|Total|
|--|--|--|--|--|--|--|
|sd x1,0x100(x2)| 400ps| 200 ps|120ps |0 | 0| 720 ps|

### b) sd x3, 0(x0)

|Instrucción| 	Fetch| 	Decodif	|Eleccion |Lectura memoria| WB|Total|
|--|--|--|--|--|--|--|
|sd x3,0(x0)| 400ps| 200 ps|120ps |0 | 0| 720 ps|
# Ejercicio 6

Repetir el ejercicio 2, con los mismos datos, pero para las instrucciones:

El branch es especial porqye se ne pone branch a 1. Luego hay que tener en cuenta ese retardo. 
### a) beq x5, x6, 4

|Instrucción| 	Fetch| 	Decodif	|Eleccion |Lectura memoria| WB|Total|
|--|--|--|--|--|--|--|
|beq x5, x6, 4| 400ps| 200 ps|120ps |0 | 100ps| 820 ps|

### b) beq x0, x0, 0
|Instrucción| 	Fetch| 	Decodif	|Eleccion |Lectura memoria| WB|Total|
|--|--|--|--|--|--|--|
|beq x0, x0, 0| 400ps| 200 ps|120ps |0 | 0| 820 ps|

# Ejercicio 7

Con los datos del ejercicio 2 y los cálculos realizados en los ejercicios 2, 3, 4, 5 y 6

Se pide:
### a) Completar la siguiente tabla

|Instrucción 	|Tiempo de ejecución|
|--|--|
|addi x5, x0, 20| 720ps|
|add x5, x5, x6 	|720ps|
|ld x1, 0x100(x2)|1070ps| 	
|sd x1, 0x100(x2) 	|720ps|
|beq x5, x6, 4 	|820ps|

### b) ¿Cual es la frecuencia máxima de funcionamiento?
Su frecuencia tiene que ser la del caso por para que funcione sirmpre. La instrucción crítica es la de load. 1070ps.
el ciclo de fetch, la memoria de instrucciones
Decod el tiempo banco de registros
La ejecucion, depende del tiempo d ela alu
Solo en caso de instrucciones de salto, tiempo del sumador.
# Ejercicio 8

En un NanoRisc-V monociclo se tienen los siguientes retardos para los componentes de la ruta de datos:
|Componente 	|Retardo|
|--|--|
|Memoria de instrucciones| 	400ps|
|Sumador 	|100ps|
|Memoria de datos 	|350ps|
|Banco de registros |	200ps|

La ALU tiene diferentes retardos según la operación realizada:

|Operación ALU |	Retardo|
|--|--|
|suma 	|120ps|
|Resta  |150ps|
|AND 	|80ps|
|OR 	|70ps|

Se pide

### a) ¿Cuál es la frecuencia máxima de funcionamiento del procesador?

|Instrucción| 	Fetch| 	Decodif	|Eleccion |Lectura memoria| WB|Total|
|--|--|--|--|--|--|--|
|ld x1,0x100| 400ps| 200 ps|150ps |350ps | 0| 1100 ps|


Diseñas para el caso peor, es decir en ejecucion la el tiempo de la resta.
La inversa, es la frecuencia másima F= 1/1100ps


### b) ld x3, 0(x0)

|Instrucción| 	Fetch| 	Decodif	|Eleccion |Lectura memoria| WB|Total|
|--|--|--|--|--|--|--|
|load | 400ps| 200 ps|150ps |350ps | 0| 1100 ps|


Diseñas para el caso peor, es decir en ejecucion la el tiempo de la resta.

### b) ¿Qué mejora de rendimiento se obtiene si le pedimos al ingeniero hardware que reduzca el retardo de la operación de suma de 120ps a 80ps?
Nada, no mejora. Hay que reducir la de resta.

# Ejercicio 9

En un procesador NanoRisc-V monociclo se tienen los siguientes retardos en sus componentes de la ruta de datos
|Componente 	|Retardo|
|--|--|
|Memoria de instrucciones 	|400ps|
|Sumador 	|100ps|
|ALU 	|150ps|
|Memoria de datos 	|450ps|
|Banco de registros 	|200ps|

Se pide

### a) Calcular la frecuencia máxima de funcionamiento
### b) Si ahora tenemos en cuenta los retrasos introducidos por los multiplexores, que son de 5ps y de la escritura del contador de programa (PC) que tarda 20ps... ¿Cuál es la frecuencia máxima de funcionamiento ahora?

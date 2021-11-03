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
* a) Calcula el estado del procesador al llegar el siguiente franco de subida del reloj
* b) Calcula el estado del procesador al llegar otro flanco de subida de reloj tras el del apartado a
* c) Calcula el estado del procesador al llegar otro flanco de subida de reloj tras el del apartado b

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
* a) Calcular el retardo de cada una de las fases: Fetch, decodificación, ejecución, lectura de memoria y escritura de resultados (write-back)
* b) Calcular el retardo total de la instrucción

# Ejercicio 3

Repetir el ejercicio 2, con los mismos datos, pero para las instrucciones:

* a) add x5, x5, x6
* b) sub x7, x7, x8
* c) and x9, x10, x11
# Ejercicio 4

Repetir el ejercicio 2, con los mismos datos, pero para las instrucciones:

* a) ld x1, 0x100(x2)
* b) ld x3, 0(x0)
# Ejercicio 5

Repetir el ejercicio 2, con los mismos datos, pero para las instrucciones:

* a) sd x1, 0x100(x2)
* b) sd x3, 0(x0)
# Ejercicio 6

Repetir el ejercicio 2, con los mismos datos, pero para las instrucciones:

* a) beq x5, x6, 4
* b) beq x0, x0, 0
# Ejercicio 7

Con los datos del ejercicio 2 y los cálculos realizados en los ejercicios 2, 3, 4, 5 y 6

Se pide:
* a) Completar la siguiente tabla

|Instrucción 	|Tiempo de ejecución|
|--|--|
|addi x5, x0, 20| 	|
|add x5, x5, x6 	||
|ld x1, 0x100(x2)|| 	
|sd x1, 0x100(x2) 	||
|beq x5, x6, 4 	||
* b) ¿Cual es la frecuencia máxima de funcionamiento?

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
|Resta |	150ps|
|AND 	|80ps|
|OR 	|70ps|

Se pide

* a) ¿Cuál es la frecuencia máxima de funcionamiento del procesador?
* b) ¿Qué mejora de rendimiento se obtiene si le pedimos al ingeniero hardware que reduzca el retardo de la operación de suma de 120ps a 80ps?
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

* a) Calcular la frecuencia máxima de funcionamiento
* b) Si ahora tenemos en cuenta los retrasos introducidos por los multiplexores, que son de 5ps y de la escritura del contador de programa (PC) que tarda 20ps... ¿Cuál es la frecuencia máxima de funcionamiento ahora?
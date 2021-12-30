Ejercicios
Ejercicios para practicar y asimilar los conceptos más importantes

# Ejercicio 1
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
* b) Calcular la frecuencia máxima de funcionamiento si se utiliza una implementación segmentada
* c) Se tiene un programa de prueba que ejecuta 1000 instrucciones y termina. Calcular el CPI del procesador segmentando
* d) ¿Cual es la mejora del rendimiento al pasar de la implementación monociclo a la segmentada?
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
Apartir de la primera, vamos a ejecutar una instrucción cada 200 ps.
Esto da un rendimiento, muy bueno. Sin replicar hardware, hemos optimizado muchisimo el procesador. Lo unico que me pide el procesador es más energía.

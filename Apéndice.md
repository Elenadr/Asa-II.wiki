Apéndice de ejercicios con link
# Bucles
* [Registros diferentes](https://github.com/myTeachingURJC/2019-20-LAB-AO/wiki/L7:-Practica-3#comprobando-si-dos-registros-son-diferentes)
Comrpobar si dos regsitro son iguales o diferentes
* [Imprimiendo numeros del 1 al 10](https://github.com/myTeachingURJC/2019-20-LAB-AO/wiki/L7:-Practica-3#ejemplo-imprimiendo-los-n%C3%BAmeros-de-1-al-10)
* [Contar caracteres de una cadena](https://github.com/myTeachingURJC/2019-20-LAB-AO/wiki/L7:-Practica-3#contando-los-caracteres-de-una-cadena)
* [Cambiar a por i](https://github.com/myTeachingURJC/2019-20-LAB-AO/wiki/L8:-Practica-3#manipulaci%C3%B3n-de-caracteres)
* [Incrementar](https://github.com/myTeachingURJC/2019-20-LAB-AO/wiki/L9:-Practica-4#separaci%C3%B3n-por-ficheros)

Los ejercicios de aquí abajo se encuentran resueltos en [L6](https://github.com/Elenadr/Asa-II/wiki/L6---Pr%C3%A1ctica-2)
* [L6 - Ejercicio 2](https://github.com/Elenadr/Asa-II/wiki/L6---Pr%C3%A1ctica-2)
Escribe un programa que defina las dos cadenas siguientes: "Hola\n" y "Adios\n" en tiempo de compilación, y que las imprima por la consola, de manera independiente (primero una cadena y luego la otra)

* [L6 - Ejercicio 3](https://github.com/Elenadr/Asa-II/wiki/L6---Pr%C3%A1ctica-2)
Escribe un programa que realice la suma de dos números enteros que se piden al usuario. El programa imprimirá el mensaje correspondiente en cada momento, informando al usuario de lo que debe hacer: "Introduce primer numero", "Introduce el segundo numero", y "La suma es: "

* [L6 - Ejercicio 4](https://github.com/Elenadr/Asa-II/wiki/L6---Pr%C3%A1ctica-2)
Escribe un programa que saque un mensaje pidiendo al usuario que entre un texto: "Introduce un texto: ", el usuario lo introduce y se almacena en una cadena en memoria. A continuación se escribe el mensaje "Esto es lo que has escrito: ". En la siguiente línea debe aparecer el texto introducido por el usuario

* [L6 - Ejercicio 6](https://github.com/Elenadr/Asa-II/wiki/L6---Pr%C3%A1ctica-2)Ejercicio 6
Escribe un programa en el que se defina la cadena "Hola\n" en tiempo de compilación. El programa la imprimirá en la consola. A continuación accederá a memoria y cambiará el carácter 'a' por una 'i', e imprimirá la nueva cadena. Al ejecutar el programa, en la consola deberá aparecer lo siguiente:
Hola
Holi

* [L6 - Ejercicio 7](https://github.com/Elenadr/Asa-II/wiki/L6---Pr%C3%A1ctica-2)
Escribir un programa para hacer un cifrado simple de la cadena definida en tiempo de compilación "Hola\n". Primero se imprime el mensaje original: "Hola". A continuación se incrementan los 4 caracteres en una unidad 1 (sin hacer bucles, porque todavía no sabemos). Finalmente se imprime la cadena resultante, que ya está cifrada. En la consola deberá aparecer:
Hola
Ipmb

Para incrementar cada carácter hay que cargarlo en un registro, sumarle una unidad, y volverlo a guardar en su posición

* [L6 - Ejercicio 8](https://github.com/Elenadr/Asa-II/wiki/L6---Pr%C3%A1ctica-2)
Escribir un programa que defina tres variales en la memoria, en este orden. Primero una palabra (v1), después una media palabra (v2) y finalmente un byte (v3). Deben estar inicializados con los valores 0xCADACAFE, 0xBACA y 0xEA respectivamente. El programa deberá incrementar en una unidad cada una de estas variables, y terminar

* [L6 - Ejercicio 9](https://github.com/Elenadr/Asa-II/wiki/L6---Pr%C3%A1ctica-2)
En este ejemplo vamos a manejar los dos displays de 7 segmentos: el derecho y el izquierdo. Escribir un programa que defina dos contadores, uno inicializado a 0 y otro inicializado a 1. Los valores de estos contadores se escribirán en los puertos de salida del display derecho y el izquierdo, respectivamente (recordar que son bytes). Luego se incrementan los contadores y se repite en un bucle infinito.
Para probarlo, bien bajar la velocidad de ejecución o bien colocar un breakpoint y ejecutar con el play. En los dos displays veremos ciertos segmentos encendidos y ciertos apagados.

* [L6 - Ejercicio 10](https://github.com/Elenadr/Asa-II/wiki/L6---Pr%C3%A1ctica-2) Escribe un programa para leer el código de cualquiera de las teclas de la primera fila del teclado hexadecimal. Este código se debe escribir en el puerto de salida del display de 7 segmentos izquierdo. Meterlo en un bucle infinito para que esta operación se realiza todo el tiempo. No olvidar probarlo a baja velocidad, para que se refresque el teclado y el display

Los ejercicios de aquí abajo se encuentran resueltos en [L7](https://github.com/Elenadr/Asa-II/wiki/L7---Pr%C3%A1ctica-3)

* [L7](https://github.com/Elenadr/Asa-II/wiki/L7---Pr%C3%A1ctica-3) Ejercicio 1 Escribe un programa que pida al usuario dos números enteros e imprima el mensaje "IGUALES" si son iguales y "DIFERENTES" si son distintos. 

* [L7](https://github.com/Elenadr/Asa-II/wiki/L7---Pr%C3%A1ctica-3) Ejercicio 4 Escribe un programa que pida al usuario que introduzca un número entero (n), se impriman en pantalla los números de 1 hasta n, separados por una el carácter ','y termine.

* [L7](https://github.com/Elenadr/Asa-II/wiki/L7---Pr%C3%A1ctica-3) Ejercicio 5 Escribe un programa que pida al usuario que introduzca una cadena, que calcule su longitud, la imprima en la consola y termine. El tamaño máximo de la cadena será de 1024 bytes. Ten en cuenta que el servicio READ_STRING introduce el carácter '\n' al final de la cadena. Usa este carácter para encontrar el final

* [L7](https://github.com/Elenadr/Asa-II/wiki/L7---Pr%C3%A1ctica-3) Ejercicio 6 Escribe un programa que pida al usuario dos números enteros (n1 y n2) y te indique en la pantalla cuál es la relación entre ellos, imprimiendo alguna de estas cadenas: "n1 < n2", "n1 == n2" o "n1 > n2"

* [L7](https://github.com/Elenadr/Asa-II/wiki/L7---Pr%C3%A1ctica-3) Ejercicio 7 Escribe un programa que pida números enteros al usuario, los sume, imprima el total y termine. El número 0 se utiliza como terminador: al introducirse, el programa deja de pedir números y muestra el resultado de la suma

* [L7](https://github.com/Elenadr/Asa-II/wiki/L7---Pr%C3%A1ctica-3) Ejercicio 8 Escribe un programa para calcular todos los términos de la serie de fibonacci hasta el N, donde N es una constante con el valor 10. Los dos primeros términos 0 y 1, se imprimen directamente (como la cadena "0,1,") y el resto los calcula el programa

* [L7](https://github.com/Elenadr/Asa-II/wiki/L7---Pr%C3%A1ctica-3) Ejercicio 9 Escribe un programa que pida al usuario una cadena (de tamaño máximo 1024 bytes) y cuente la cantidad de caracteres 'a' que hay en ella. 

# Cadenas 2
Los ejercicios de aquí abajo se encuentran resueltos en [L8](https://github.com/Elenadr/Asa-II/wiki/L8:-Pr%C3%A1ctica-3)

* [Ejercicio 1 - L8](https://github.com/Elenadr/Asa-II/wiki/L8:-Pr%C3%A1ctica-3)Escribir un programa que pida al usuario un número entero y que imprima por pantalla su carácter ASCII correspondiente. NOTA: Para que sea un caraćter ASCII visible, el entero deberá estar comprendido entre 33 y 126

* [Ejercicio 2 - L8](https://github.com/Elenadr/Asa-II/wiki/L8:-Pr%C3%A1ctica-3)Escribe un programa que pida al usuario que introduzca un carácter y que imprima su código ASCII. 

* [Ejercicio 3 - L8](https://github.com/Elenadr/Asa-II/wiki/L8:-Pr%C3%A1ctica-3)Escribir un programa que pida un carácter al usuario y lo convierta a su número correspondiente. El carácter debe ser un dígito '0'-'9'. Si el usuario introduce un carácter diferente, se imprimirá un mensaje de error y se volverá a pedir otro carácter Una vez que se ha introducido un carácter correcto, se convierte al número entero que representa y se imprime en la consola

* [Ejercicio 4 - L8](https://github.com/Elenadr/Asa-II/wiki/L8:-Pr%C3%A1ctica-3)Escribir un programa para realizar la conversión de una cadena de 2 caracteres en un número. Esta cadena se pide al usuario. NO se realizará comprobación de errores. Daremos por supuesto que los caracteres introducidos por el usuario son correctos. El resultado de la conversión se imprime en la consola. Usar la fórmula num = (d1 - 48) * 10 + (d0 - 48), donde d1 es el primer carácter de la cadena y d0 el segundo

* [Ejercicio 5 - L8](https://github.com/Elenadr/Asa-II/wiki/L8:-Pr%C3%A1ctica-3)Escribir un programa para pedir al usuario una cadena de como máximo 10 caracteres y convertirla a un número entero. NO se realizará una comprobación de errores. Debes implementar el algoritmo descrito en este apartado.

* [Ejercicio 7 - L8](https://github.com/Elenadr/Asa-II/wiki/L8:-Pr%C3%A1ctica-3) Escribe un programa que pida una cadena al usuario y que se almacene al comienzo del segmento de datos. Luego el programa la copiará a otra posición de memoria. Finalmente imprimirá la cadena copia en la consola

* [Ejercicio 8 - L8](https://github.com/Elenadr/Asa-II/wiki/L8:-Pr%C3%A1ctica-3) Escribe un programa que pida una cadena al usuario, la cifre y la imprima. El cifrado consistirá en sumar una constante K a cada uno de los caracteres de la cadena

* [Ejercicio 9 - L8](https://github.com/Elenadr/Asa-II/wiki/L8:-Pr%C3%A1ctica-3) Escribe un programa que pida una cadena al usuario y los caracteres que estén en minúsculas los pase a Mayúsculas. Sólo los caracteres 'a' - 'z' se pasan a mayúsculas, el resto se dejan igual

* [Ejercicio 10 - L8](https://github.com/Elenadr/Asa-II/wiki/L8:-Pr%C3%A1ctica-3) Escribe un programa que pida al usuario una cadena y la modifique para ponerla del revés. Deberá imprimir la cadena invertida

# Subrutinas
Los ejercicios de aquí abajo se encuentran resueltos en [L9](https://github.com/Elenadr/Asa-II/wiki/L9:-Pr%C3%A1ctica-4)

* [Ejercicio 1 - L9](https://github.com/Elenadr/Asa-II/wiki/L9:-Pr%C3%A1ctica-4) Se tiene este programa principal que imprime en la consola dos mensajes: Uno para indicar que comienza el programa y otro para saludar. Crea una subrutina llamada saludar, que se encargue de imprimir el mensaje del saludo.

* [Ejercicio 2 - L9](https://github.com/Elenadr/Asa-II/wiki/L9:-Pr%C3%A1ctica-4) scribe un programa que pida al usuario un número entero, al que llamaremos x. A continuación el programa imprimirán una lína con x caracteres '*' (asteriscos). Así, si se introduce el 10, el programa imprimirá la cadena: "**********" Este programa debe llamar a la subrutina línea(x) que recibe como entrada el parámetro x (número de asteriscos a imprimir) y no devuelve nada. El programa principal pide el número de caracteres al usuario, llama a la función linea y termina

* [Ejercicio 3 - L9](https://github.com/Elenadr/Asa-II/wiki/L9:-Pr%C3%A1ctica-4) Modificar el programa anterior, tanto el principal como la subrutina línea para que ahora la función línea admita dos parámetros: car,x, siendo car el carácter a repetir y x el número de repeticiones:
Este sería el propotitpo de la nueva función: void linea (char car, int x) El primer argumento es un carácter y el segundo un entero. La función No devuelve nada El programa principal deberá pedir al usuario que introduzca el carácter y la cantidad, y luego invocar a la función linea con ellos

* [Ejercicio 4 - L9](https://github.com/Elenadr/Asa-II/wiki/L9:-Pr%C3%A1ctica-4) Escribe un programa para pedir al usuario una cadena y calcular su longitud. El programa principal pide la cadena al usuario, llama a la función len, que es la encargada de calcular la longitud, y se imprime su valor en la consola La función len tiene como primer argumento el puntero a la cadena a calcular su longitud y devuelve dicha longitud. El prototipo de la función es: int len(*cad)

* [Ejercicio 5 - L9](https://github.com/Elenadr/Asa-II/wiki/L9:-Pr%C3%A1ctica-4) Escribir la subrutina count que cuenta el número de veces que aparece un cierto carácter en la cadena. Su primer argumento es el puntero a la cadena introducida por el usuario y el segundo el carácter a contador. El prototipo es: int count(*cad, car) Esta subrutina debe estar en su propio fichero Hacer un programa principal en un fichero separado que pida al usuario una cadena, y que indique la cantidad de caracteres 'a' y 'e' que hay en ella. Para hacerlo, deberá llamar dos veces a la subrutina count

* [Ejercicio 6 - L9](https://github.com/Elenadr/Asa-II/wiki/L9:-Pr%C3%A1ctica-4) Usando la función count del ejercicio 5 (en su propio fichero) y la función len del ejecicio 4 (también en su propio fichero), crear un programa principal (en otro fichero) que pida al usuario una cadena, imprima su longitud, y luego imprima el número de veces que aparece el carácter 'a' y 'e'

* [Ejercicio 7 - L9](https://github.com/Elenadr/Asa-II/wiki/L9:-Pr%C3%A1ctica-4) Escribir la función palindromo que tiene un parámetro de entrada con el puntero a la cadena a analizar y devuelve un 1 si es un palíndromo y un 0 si NO lo es. Prototipo: int palindromo(*cad)
Escribir la subrutina en un fichero separado Escribe un programa principal para probar la función palindromo, que pida al usuario una cadena e imprima un mensaje indicando si es o no un palíndromo. Esto se repite en un bucle hasta que el usuario introduzca una cadena vacía (pulsando Enter). En ese momento terminará. La cadena vacía se caracteriza porque su primer elemento es el carácter '\n'

* [Ejercicio 8 - L9](https://github.com/Elenadr/Asa-II/wiki/L9:-Pr%C3%A1ctica-4) Escribir la función cifrar, cuyo primer parámetro es el puntero a una cadena y el segundo el número K a incrementar cada carácter para realizar el cifrado. Deberá estar en su propio fichero. El prototipo de la función es: void cifrar(*cad, k) Hacer un programa principal que pida al usuario una cadena, llame a la función cifrar, imprima la cadena cifrada y finalice. Deberá estar en un fichero separado

* [Ejercicio 9 - L9](https://github.com/Elenadr/Asa-II/wiki/L9:-Pr%C3%A1ctica-4) Escribir la función upper, cuyo primer parámetro es el puntero a una cadena y no devuelve nada. Se encarga de pasar la cadena a mayúsculas. Los caracteres que no sean 'a'-'z' se dejan igual. Deberá estar en un fichero separado. El prototipo de la función es: void upper(*cad)

* [Ejercicio 10 - L9](https://github.com/Elenadr/Asa-II/wiki/L9:-Pr%C3%A1ctica-4) Escribir la función atoi, a la que se le pasa como parámetro el puntero a la cadena, que convierte a número y lo devuelve. Supondremos que la cadena es correcta, y que está formada sólo por los caracteres '0' - '9' (No se hará control de errores). Deberá estar en un fichero separado. El prototipo de la función es: int atoi(*cad)

# La Pila
Los ejercicios de aquí abajo se encuentran resueltos en [L10](https://github.com/Elenadr/Asa-II/wiki/L10:-Pr%C3%A1ctica-4)

* [Ejercicio 1 - L10](https://github.com/Elenadr/Asa-II/wiki/L10:-Pr%C3%A1ctica-4) teoricos 

* [Ejercicio 2 - L10](https://github.com/Elenadr/Asa-II/wiki/L10:-Pr%C3%A1ctica-4) teoricos

* [Ejercicio 3 - L10](https://github.com/Elenadr/Asa-II/wiki/L10:-Pr%C3%A1ctica-4) Modificar la función tarea1() para que imprima el mensaje, llame a la función tarea2(), definida en otro fichero separado, imprima de nuevo el mensaje y termine. La función tarea2() imprime el mensaje " Tarea2" y termina

* [Ejercicio 4 - L10](https://github.com/Elenadr/Asa-II/wiki/L10:-Pr%C3%A1ctica-4) Escribir un programa principal que pida al usuario un número entero y llame a la función print_int(num) que imprime este número precedido por la cadena "-->". La función print_int tiene como parámetro de entrada el número entero y no devuelve nada. Tanto el programa principal como la función print_int() deben estar en archivos separadados

* [Ejercicio 5 - L10](https://github.com/Elenadr/Asa-II/wiki/L10:-Pr%C3%A1ctica-4) Ampliar el ejemplo anterior. La función print_int() debe imprimir un carácter '\n' al final. El programa pricipal debe invocar a la función operar(num) en vez de print_int() (el resto es igual). La subrutina operar() tiene como parámetro de entrada un número entero y no devuelve nada. Debe imprimir el valor del número entero pasado, llamando a print_int(), luego debe multiplicar este número por dos, llamando a la función mult2(), y finalmente debe volver a imprimir el número original llamando otra vez a print_int()

* [Ejercicio 6 - L10](https://github.com/Elenadr/Asa-II/wiki/L10:-Pr%C3%A1ctica-4) Escribe el siguiente programa, formado por tres ficheros independientes: el programa principal, la función operar() y la función print_vec() La función print_vect(x,y) tiene dos argumentos de entrada que son números enteros: la coordenada x y la coordenada y. No tiene ningún parámetro de salida. Se imprime en la consola el vector de esta forma: "(x,y)" La función operar(x,y) tiene los mismos argumentos que print_vec. Imprime en la consola el vector original (x,y), llamando a print_vec y otro debajo con las componentes incrementadas en una unidad (x+1, y+1) (también llamando a print_vec)
El programa principal pide al usuario que introduzca las coordenadas x,y y luego llama a la función operar()

* [Ejercicio 7 - L10](https://github.com/Elenadr/Asa-II/wiki/L10:-Pr%C3%A1ctica-4) Ampliar el programa anterior para que la función operar(x,y,incx,incy) admita ahora 4 argumentos: las coordenas x,y y los incrementos de x y de y. En vez de imprimirse el vector incrementado en una unidad cada componente, debe imprimir (x,y, x+incx, y+incy) El programa principal llamará a la función operar(x,y,10,100), usando los valores constantes 10 y 100 para el incremento de la x y la y respectivamente

* [Ejercicio 8 - L10](https://github.com/Elenadr/Asa-II/wiki/L10:-Pr%C3%A1ctica-4) Escribe el siguiente programa, formado por tres ficheros independientes: el programa principal, la función box(car,anch,alt) y la función line(car,anch) La line(car,anch) tiene dos argumentos de entrada. El primer es un caracter y el segundo un entero. No tiene ningún parámetro de salida. Se imprime una línea formada por el carácter car repetido anch veces La función box(car, anch, alt) tiene tres argumentos de entrada: un carácter, la anchura y la altura. No tiene ningún parámetro de salida. Imprime un rectángulo en la consola formado por el carácter car, y con las dimensiones de altura y anchura indicadas en los parámetros El programa principal pide al usuario que introduzca el carácter, la anchura y la altura. Luego llama a box() co nestos parámetros para imprimir el rectángulo en la consola. Por último termina

* [Ejercicio 9 - L10](https://github.com/Elenadr/Asa-II/wiki/L10:-Pr%C3%A1ctica-4)
Escribe el siguiente programa, formado por dos ficheros independientes: el programa principal y la función concat(pcad1, pcad2) La función concat(pcad1, pcad2) tiene dos argumentos de entrada: son punteros a dos cadenas. No tiene ningún parámetro de salida. La cadena 2 se copia al final de la cadena 1 (los caracteres '\n' y '\0' del cadena 1 se aliminan, sobreescribiendo encima los de la cadena 2) de forma que la cadena 1 es ahora una única cadena, formada mediante la concatenación de la primera con la segunda El programa principal pide al usuario una cadena, luego un prefijo y finalmente un sufijo. Mediante llamadas a la función concat() debe construir una cadena formada por el prefijo-cadena-sufijo. Esta cadena se imprimirá en la consola

* [Ejercicio 10 - L10](https://github.com/Elenadr/Asa-II/wiki/L10:-Pr%C3%A1ctica-4)
Escribe el siguiente programa, formado por tres ficheros independientes: el programa principal, la función cifrar(pcad,k) y la función descifrar(pcad, k) La función cifrar(pcad,k) tiene dos argumentos de entrada. El primer es un puntero a la cadena a cifrar y el segundo es la clave para cifrar. Es un número entero entre 1 y 255. Es el valor que se suma a cada carácter de la cadena original para cifrar La función descifrar(pcad, k) tiene los mismos parámetros que la función cifrar() pero realiza el descifrado. Está implementanda llamando a la función de cifrar pero con la clave -k (la clave cambiada de signo) El programa principal pide al usuario que introduzca una cadena inicial y la clave. Imprime primero la cadena sin cifrar. Luego llama a cifrar() y la imprime cifrada. Después llama a descifrar() y la imprime descifrada. Finalmente termina

Los programas recursivos hay que tratarlos igual si fuesen llamadas a subrutina a funciones diferentes, que están en niveles inferiores. Hay que aplicar el mismo convenio de uso de los registros. La única diferencia es que se llama a una función con el mismo nombre. Pero no hay que olvidar que es una llamada a una subrutina en el nivel inferior, aunque tenga el mismo nombre.

La única forma de dominar la recursividad es practicarla. Haz los ejercicios. Practica. Si dominas esto, dominas todo lo que hemos hecho hasta ahora
# Ejercicio 1

Escribe un programa principal que calcule la longitud de una cadena introducida por el usuario y la imprima en la consola. Debe llamar a la función len(pcad) que recibe como argumento de entrada un puntero a la cadena y devuelve su longitud. Esta función se debe implementar de forma recursiva, siguiendo este algoritmo escrito en pseudocódigo python:

def len(cad):
  if (cad[0] == "\n"):
    return 0
  else:
    return len(cad[1:]) + 1

Donde cad([1:) es la cadena sin el primer carácter

La subrutina len() debe estar en un fichero separado
# Ejercicio 2

Escribe un programa principal que pida al usuario una cadena y la imprima del revés. Ej. Si el usuario introduce "Hola", se imprimirá "aloH". El programa principal llamará a la función print_reverse(pcad) que tiene como parámetro de entrada el puntero a la cadena a imprimir al revés. No devuelve ningún valor

La función print_reverse(pcad) se debe implementar de manera recursiva, siguiendo este algoritmo, dado en pseudocódigo python

def printn_reverse(cad):
  if (cad == “”):
    return
   else:
     print reverse(cad[1:])
     print(cad[0])

La subrutina print_reverse() debe estar en un fichero separado
# Ejercicio 3

Escribir un programa principal que pida al usuario una cadena y luego un carácter. Se debe imprimir el número de esos caracteres que hay en la cadena. Para ello el programa principal deberá llamar a la función int count_char(pcad, car), cuyo primer argumento es un puntero a la cadena y el segundo es el carácter a contar. La función devuelve el número esos caracteres que hay en la cadena

La función int count_char(pcad, car) se debe implementar usando el siguiente algoritmo RECURSIVO, descrito mediante este pseudocódigo en python:

def count_char(cad, car):
  if (cad==""):
    return 0
  else:
    #-- Contar los caracteres de la subcadena
    count = count_char(cad[1:], car)
    #-- Sumar uno si el primer caracter es el pedido   
    if cad[0]==car:
      count += 1
    return count

En esta animación se muestra en funcionamiento:

# Ejercicio 4

Escribe un programa principal que pida al usuario un número, como cadena de caracteres, que lo convierta a su correspondiente número entero y que lo imprima. Se supondrá que el usuario sólo introduce los caracteres '0'-'9', de forma que NO hay que gestionar errores

El programa principal deberá llamar a la función conv(pcad) que realiza la conversión. Esta función devuelve 2 parámetros de salida. El primero es el número convertido. Y el segundo es el peso del dígito de mayor peso: 1, 10, 100, 1000, etc... Como parámetro de entrada tiene el puntero a la cadena

La función conv(pcad) se debe implementar usando el siguiente algoritmo RECURSIVO, descrito mediante este pseudocódigo en python:

def conv(cad): 
    if cad=="": 
       return 0,0 
    n,p = conv(cad[1:]) 
    dig = ord(cad[0]) - ord('0') 
    if p == 0: 
      return dig, 1 
    else: 
      return dig*p*10+n, p*10 

En esta animación se muestra en funcionamiento:

La subrutina conv() debe estar en un fichero separado
# Ejercicio 5

Escribir un programa principal para cifrar y descifrar una cadena introducida por el usuario. Primero se pide la cadena, luego la clave y se llama a la función cifrar(pcad1, pcad2, K) para cifrarla. Se imprime la cadena cifrada, se descifra llamando a la función cifrar con el parémtro -K y se imprime

En total debe haber 3 cadenas definidas en tiempo de ejecución:

    cad1: Contiene la cadena inicial introducida por el usuario
    cad2: Contiene la cadena cifrada
    cad3: Contiene la cadena descifrada a partir de cad2. Si todo ha ido bien, debe ser igual que la cadena cad1

La función cifrar(pcad1, pcad2, K) tiene 3 parámetros de entrada. El primero es el puntero a la cadena origen. El segundo es el puntero a la cadena destino, donde almacenar la cadena cifrada. El tercer paráemtro es la clave: es el número que se suma a todos los caracteres para cifrarlos. Esta función NO devuelve ningún valor de retorno. Se debe implementar usando el siguiente algoritmo RECURSIVO, descrito mediante este pseudocódigo:

función cifrar(cad1, cad2, K): 
    Si el primer elemento de cad1 es '\n':
      Almacenar en cad2[0] '\n' y en cad2[1] '\0'
      Terminar
    Si no:
      Almacenar en cad2[0] el valor de cad1[0] + K (caracter cifrado)
      llamar a cifrar(cad1[1:], cad[1:], K) para cifrar las subcadenas

En esta animación se muestra en funcionamiento:

La subrutina cifrar() debe estar en un fichero separado
# Ejercicio 6

Escribe un programa principal que calcule el valor máximo de una serie de bytes almacenados en memoria de forma consecutiva. En el programa principal se define esta serie en tiempo de compilación usando la directiva .byte. El último byte de la serie debe ser el 0, que indica el final. Por ejemplo:

num:    5,8,112,30,42,0

El programa principal llama a la función maximo(pdatos) a la que le pasa un puntero al primer byte de la serie. Esta función devuelve el máximo. El programa principal lo imprimirá en la consola

La función maximo(pdatos) se debe implementar usando el siguiente algoritmo RECURSIVO, descrito mediante este pseudocódigo en python:

def maximo(pdat): 
    if pdat[0]==0: 
      return 0 
    else: 
      m = maximo(pdat[1:]) 
      if pdat[0] > m: 
        return pdat[0] 
      else: 
        return m                              

La subrutina maximo() debe estar en un fichero separado
# Ejercicio 7

Escribe un programa principal que pida al usuario el número del término de Fibonacci (n) a calcular y que imprima su valor. Para ello deberá llamar a la función Fibo(n), que tiene un argumento con el término a calcular y devuelve su valor. Esta función se debe implementar siguiente este algoritmo recursivo, descrito en pseudocódigo python:

def fibo(n): 
  if n <=2: 
    return 1 
  else: 
    return fibo(n-1) + fibo(n-2) 

Así, por ejempplo, si se introduce n=10, el resultado deberá ser 55

La subrutina fibo() debe estar en un fichero separado
# Ejercicio 8

El objetivo es hacer un programa principal para evaluar expresiones que sean sumas de números de un único dígito (para hacerlo más sencillo), como por ejemplo esta:

1+3+4+5+6+7+2+3+2+0

Se detectarán errores sencillos: Si donde debería haber un dígito hay otra cosa: se notificará un error. Si donde debería haber un simbolo '+' hay otra cosa, también se notificará el error

Primero crearemos la función is_digit(car), que comprueba si car es un número decimal de un dígito: '0'-'9'. La función devuelve 2 parámetros: El primer es el valor entero (car - '0') y el segundo será 0 si car es un dígito y 1 en caso de error

def is_digit(car): 
  if car < '0' or car > '9': 
    return (0, 1) 
  else: 
    return (car - '0', 0) 

Para evaluar la expresión usaremos la función evaluar(pcad), que tiene como parámetro un puntero a la expresión y devuelve dos parámetros: El primero con el valor de la expresión, si no ha habido errores, y el segundo indicando si ha habido error: 1 indica error, y 0 indica que todo ok

La función evaluar(pcad) se deberá implementar usando un algoritmo recursivo, siguiente este pseudocódigo:

def evaluar(cad): 
   #-- Leer el primer digito 
   val1, err = is_digit(cad[0]) 

   #-- Comprobar si hay error 
   if err: 
      return 0,1 

   #-- Comprobar si es el ultimo numero 
   if cad[1] == '\n': 
     return val1, 0
 
   #-- Comprobar si tras el numero hay un + 
   if cad[1] != '+': 
     return 0,1 

    #-- Calcular la subexpresion 
    val, err = evaluar(cad[2:]) 

    #-- Si hay error retornar
    if err: 
       return 0,1
 
    #-- Devolver la suma del primer digito + la subexpresion 
    return val1 + val, 0 

Asi, por ejemplo, si se prueba con la siguiente expresión:

expr:	.string "1+5+3+4+5+8+9+0+1+0+0+0+0+0+0+0\n"

El programa principal imprimirá en la pantalla el valor: 36. Todas las funciones se harán en ficheros separados
# Ejercicio 9

Queremos programar un contador ascendente, que vaya desde 1 hasta 9 en el display de 7 segmentos derecho (que se encuentra mapeado en la dirección 0xFFFF0010). Para ello necesitamos crear la función print_display(n) a la que se le pasa el número entero a mostrar en el display (0 - 9). No devuelve nada

Para implementar esta función usar una tabla de bytes en memoria, con los valores a enviar para encender los segmentos correspondientes a los dígitos 0 - 9. El primer byte contiene el valor para el dígito 0, el siguiente para el 1, etc... Si n es el número a mostrar, y base es la dirección del primer elemento de esta tabla, en base + n se encuentra el valor para representar el dígito n. Basta con hacer la suma y leer el valor de esa dirección

La función contar_up(n) realiza la cuenta hasta el número n. Tiene un parámetro de entrada, n, que indica el número al que llegar y no devuelve nada. La cuenta actual se imprimirá tanto en la consola como en el display de 7 segmentos. Se implementará usando un algoritmo recursivo, cuyo pseudocódigo es:

def contar_up(n): 
    if n > 1: 
       #-- Realizar la cuenta hasta n-1
       contar_up(n-1) 

    #-- Mostrar la cuenta actual      
    print(n) 
    print_display(n) 

El programa principal inicializa el display a 0 llamando a la función display_print(0), luego llamará a contar_up(9) y terminará. Todas las funcniones se implementarán en ficheros separados
# Ejercicio 10

Queremos hacer ahora una cuenta descendente, desde 9 hasta 1, modificando el programa del ejercicio 9. La función para realizar la cuenta descendente la hace ahora la función count_down(n), donde n indica el número desde el que comienza la cuenta. Esta función se debe implementar también de forma recursiva.

Su algoritmo recursivo es muy parecido al ascendente, pero con algún cambio. Piensa primero cómo sería el pseudo-código. Una vez que tengas claro cómo sería, programa la función en ensamblador

La función count_down(n) muestra la cuenta actual en el display de 7 segmentos llamando a la misma función print_display(n) del ejercicio anterior

El programa principal llama a count_down(9) y termina. Todas las funcniones se implementarán en ficheros separados
La única manera de dominar algo, y de comprender perfectamente todos los detalles es practicando. No hay más secretos que practicar, y practicar, y pensar, y equivocarse, y pensar en porqué no funciona y probar cómo arreglarlo. Las veces que haga falta. Cuantas más, mejor
# Ejercicio 1

Escribe un programa principal para pedir al usuario que introduzca números enteros positivos. Cada número introducido se añadirá a la lista de números Cuando se introduzca un número negativo se termina la fase de entrada de datos y se imprime la lista

Reutilizar las funciones creadas en la sesión: create() y print()

# Ejercicio 2

Utilizar el programa principal del ejercicio 1. Crear una nueva función print() que imprime al lista en sentido inverso, usando este algoritmo recursivo:

def print_inv(l):
   #-- Es una lista vacia?
   if len(l) == 0:  
     #-- Si: terminar
     return

   #-- No es una lista vaica
   else:
     #-- Imprimir la sublista en orden inverso
     print_inv(l[1:])
   
     #-- Imprimir el valor del primer nodo
     print(l[0])

     return

En esta animación se muestra en funcionamiento. Los números impresos salen en el mismo orden en que fueron introducidos

# Ejercicio 3

Escribir la función len() que calcule la longitud de una lista, usando un algoritmo iterativo. Tiene como argumento de entrada el puntero a la lista, y devuelve el número nodos que tiene. Modificar el programa principal del ejercicio 1 para que pida al usuario la lista de número, que llame a la funcion len() y que imprima la longitud de la lista

# Ejercicio 4

Implementar la función len() para calcular la longitud de una lista usando este algoritmo recursivo:

def len_list(l):
   if len(l) == 0:
      return 0
   else:
      return 1 + len_list(l[1:])

Utilizar el mismo programa principal que en el ejercicio 4
# Ejercicio 5

Implementar la función sum() que realiza la suma de todos los elementos de la lista, mediante un algoritmo iterativo. Se le pasa como argumento el puntero a la lista y devuelve su suma. Utilizar el programa principal del ejercicio 1 para introducir la lista

# Ejercicio 6

Implementar la función sum() para calcular la longitud de una lista usando este algoritmo recursivo:

def sum_list(l):
   if len(l) == 0:
      return 0
   else:
      return l[0] + sum_list(l[1:])

Utilizar el mismo programa principal que en el ejercicio 5
# Ejercicio 7

Programa la subrutina add() para añadir un número al final de la lista. Tiene como entrada dos argumentos: la lista y el número a añadir al final de la lista. El programa principal deberá crear un nodo con el número 1 (usando la función create()) y a continuación insertar los números 2 y 3. Luego se llamará a print() para imprimir la lista. En la consola aparecerá:

1
2
3

# Ejercicio 8

Implementar la función append() usando este algoritmo recursivo, descrito en pseudo-código python:

def append_list(l,n):
   #-- Si es el ultimo elemento
   if l.next == 0:
     #-- Crear nodo y enlazarlo
     #-- con la lista
     l.next = Crete(0, n)
   else:
      #-- Añadir el elemento en la sublista
      append_list(l[1:],n)

# Ejercicio 9

Queremos trabajar con cadenas en vez de con números enteros. Para ello necesitamos crear una lista enlazada que contenga cadenas. Cada nodo tiene la siguiente estructura:

    Campo STR: Contiene una cadena de caracteres como máximo. El offset del campo STR es 4
    Campo NEXT: Puntero al siguiente nodo. El offset del campo NEXT es 0

Así, el tamaño de cada nodo será de 24 bytes: 4 bytes para el campo NEXT (1 palabra>) y 20 bytes para el campo STR (5 palabras)

Se pide:

    Escribir el código de la subrutina create_str() para crear un nodo de esta lista. Tiene un parámetro de entrada que es el campo NEXT a asignar al nodo creado. En el campo STR se guarda la cadena introducida por el usuario, llamando al servicio READ_STRING. La función create_str() no imprime ninguna cadena en la consola, sólo se queda esperando a que el usuario introduzca la cadena. Se devuelve el puntero al nodo creado

    Escribir el código de la función print() que imprime todas las cadenas contenidas en la lista. Como parámetro se le pasa el puntero a la lista, y no devuelve nada

    Escribir un programa principal de prueba, que cree dos nodos enlazados de esta lista, llamando dos veces consecutivas a create_str(), y luego llamando a print() para imprimir la lista creada. La lista de dos nodos creada crece hacia la izquierda (igual que en la lista de números enteros usada en esta sesión)

En esta animación se muestra el programa en funcionamiento

# Ejercicio 10

Crear un programa principal, usando la lista del ejericicio 9, para pedir al usuario nombres de personas que se almacenarán en la lista. El usuario puede introducir todos los nombres que quiera. Finalizará cuando introduzca una cadena nula (Pulsando ENTER sin introducir ningún nombre). El programa imprimirá la lista creada llamando a print()

Un ejemplo de ejecución se muestra en esta animación:


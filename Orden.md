Creating a list with append
Creating a list from scratch
Iterating over a list of items with for
Zip?
Sorting a list
Accessing the ith member.
length of list.
for loop over lists.
lists as a funny way to name variables.

Exercises

Errors: including index out of range.
sum function
percentiles of a list
percentiles of summations of lists of random numbers.
choosing a random element of a list.
removing from list.

magic 8-ball.

## Recopilación de listas de números

Puede crear y almacenar una lista de números aleatorios como esta:
```python
from random import randint

numeros = []
for i in range(10):
    numeros.append(randint(0,100))
    
print(numeros)
```
Save this program in `caos_a.py` and run it. In this program:
* We assign `numeros` a new empty list (denoted `[]`) 
* Then, 10 times, we `append` (add to the end of the list) a random integer. 
* Finally, we print the list to the console.

Of course, we can put any numbers we like in the list. Add the following lines to `caos_a.py` and run it.
```python
mas_numeros = []
for i in range( 20 ):
    mas_numeros.append(100 - 5 * i)
    
print(mas_numeros)
```
Muy a menudo, la lista representará datos recopilados de alguna fuente y querrá analizar estos datos.
Para hacerlo, a menudo necesitamos ordenar los elementos de la lista.

## Creating lists directly

Save and run the following program in `orden_b.py`. 
```python
cosas = [2,8,3.5,14,2]
print("Las cosas son", cosas)
```
Anything that can be stored in a variable can be stored in a list.


## Listas ordenadas

La función `sorted` ("ordenado") crea una nueva lista con los mismos elementos en un orden diferente. Add
the following lines to `orden_b.py` and run it and note the output.
```python
cosas = [2,8,3.5,14,2]
cosas_en_orden = sorted(cosas)
print("Original", cosas)
print("Ordenado", cosas_en_orden)
```

## Extraer datos de una lista.

Para averiguar el número de elementos en una lista, use la función `len` (`len` es corto
para el inglés "length", que significa "longitud" en español) Y, para hallar el valor de un elemento de
lista, utilice las siguientes expresiones:
```python
cosas = [2,8,3.5,14,2]
cosas_en_orden = sorted(cosas)
longitud = len(cosas_en_orden)
print("El mas pequeno es", cosas_en_orden[0]) # primero elemento 
print("El mas grande es", cosas_en_orden[longitud - 1]) # ultimo elemento
print("El tercero numero en las lista original era", cosas[2])
```
Como puede ver, los elementos de la lista están numerados a partir de `0`, lo que hace que
`longitud - 1` el índice del último elemento de la lista. Y `cosas[2]` es el tercero
elemento de la lista original, después de `cosas[0]` y `cosas[1]`.

# Ejercicios



1. Spam. Save the following in the file `orden_1.py` 
```python
correos = ["george@aol.com", "nadie@example.com", "wilmer@juno.com", "dolores@hotmail.com"]

for email in correos:
    print( "Querido(a) ", email )
    print( "Thankyou for using our free application, which lets you watch thousands" )
    print( "of current movies while encrypting the hard drive on your computer to" )
    print( "render it useless.")
    print( "Thanks!" )
    print()
    print( "-------" )
```
    A. Add a new email address, in the second position in the list, to the list of emails.
    B.  

1. Escriba un juego de adivinación simple en el archivo `orden_1.py` comenzando con el siguiente código. Su
El juego imprimirá una sola línea de instrucciones. Luego, cuatro veces, le pedirá al usuario una pregunta 
de sí o no con `input().` Después de cada entrada, su programa imprimirá una selección 
aleatoria de la lista `respuestas` a continuación. Después de la cuarta pregunta, el programa 
debería imprimir "Hemos terminado". y punto.
    ```python
    respuestas = [
      "Sí, definitivamente.",
      "No, de ninguna manera.",
      "Quizás",
      "No puedo predecirlo en este momento.",
      "No cuentes con ello.",
      "No lo veo bien.",
      "No hay duda al respecto.",
      "No hay posibilidad.",
    ]
    ```

    B. Remove the last 3 items from the list of responses. Run the program at least 3 times. Does the program still work? 

1. En el archivo "orden_1.py", escriba un "juego" que mida la capacidad del usuario para presionar la tecla 
`Enter` en ritmo, pero que ahora le pide al usuario que presione la tecla Intro 10 veces a un ritmo 
constante. Almacene el tiempo transcurrido entre cada par de pulsaciones de teclas en una lista. Cuando termine, 
muestre la lista de tiempos entre pulsaciones, y luego también el menor y el mayor de estos valores. 
Mas o menos como esto:
    ```
    Empujar <Enter> para empezar, y presionane en ritmo 10 veces mas.
    Empujar <Enter> otra vez
    Empujar <Enter> otra vez
    Empujar <Enter> otra vez
    Empujar <Enter> otra vez
    Empujar <Enter> otra vez
    Empujar <Enter> otra vez
    Empujar <Enter> otra vez
    Empujar <Enter> otra vez
    Empujar <Enter> otra vez
    Empujar <Enter> otra vez
    Tus intervales: [0.67185378074646, 0.7783703804016113, 0.8117647171020508, 0.7129857540130615, 0.6942079067230225, 0.6790716648101807,  0.6637749671936035, 0.7210545539855957, 0.7009344100952148, 0.7096066474914551]
    El mas corto era  0.6637749671936035
    El mas largo era  0.8117647171020508
    ```

    Break into steps. Step 1, append the times to a list and print out the list. Step 2. Sort the list, and print out the longest
and smallest times. Step 3. Find the median time. Step 4 Add all then numbers in the list, and print out the average time.

2. En "orden_3.py", escriba un programa que calcule el promedio (también conocido como "media aritmética") 
de 10 números aleatorios entre 0 y 100. 


3. Más bucles anidados. Utilice el archivo "caos3.py".
    
    A. Escriba un programa que cree una lista con 100 elementos, cada uno de los cuales es el valor promedio de 5 números aleatorios entre 0 y 100. Imprime la lista.
    
    B. Extienda el programa para calcular y mostrar el promedio de estos 100 elementos. El valor debe ser algo
     cerca de 50.
    
    C. Extienda el programa para imprimir el más grande y el más pequeño de estos 100 elementos. ¿Qué tan lejos están de
     el valor que esperas?
    
    D. Debido a que tenemos una lista de 100 números, el "quinto percentil" de la lista es el quinto valor más grande,
     y el "percentil 95" es el valor 95 más grande. Amplíe su programa para imprimir los días 5, 33,
     percentil 67 y 95.
    
    E. Cambie el programa para promediar 20 números aleatorios en cada paso, en lugar de 5. ¿Alguno de los valores
     por encima de cambiar significativamente? Pruébalo y descúbrelo.

***    

> ![punchcardsorter (Phone)](https://github.com/johncroth/pythonEd2024/assets/122372203/4c3087fe-2654-40f6-b1d5-48882650497d)
> ![punchcard](https://github.com/johncroth/pythonEd2024/assets/122372203/20d36008-14b9-44c1-b3f8-620a72c24bc0)

> La clasificación es un problema fundamental en informática, ¡incluso más antiguo que las computadoras! Máquinas como esta clasificadora de tarjetas perforadas son 50 años anteriores a las computadoras digitales. Los valores se codifican en tarjetas practicando agujeros en las posiciones numeradas y la máquina puede clasificarlos mecánicamente.

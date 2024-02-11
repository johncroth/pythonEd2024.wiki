Python incluye un paquete se llama `random` que genera números aleatorios. 

Save this program in `caos_a.py` and run it 10 times. Every time it should print out a different number
```python
from random import *

print(randint(0, 100))
```
En particular, `randint(a,b)` ("random integer" es "entero aleatorio") devuelve un entero entre a y b (inculuye a, per no incluye b). 

Igualmente, `random()` devuelve un número decimal entre 0 y 1. Guarde el programa a continuación en `caos_b.py` y ejecútelo para ver 7 números decimales aleatorios.

```python
from random import *

for i in range(0,7):
    print(random())
```
Dicen que solo Dios puede hacer una elección al azar. Bueno, estos números "aleatorios" no son realmente aleatorios, pero a partir de una fórmula que calcula un nuevo número a partir del número anterior, comenzando con un número "semilla". Por lo general, la semilla se basa en el reloj de la computadora cuando se inicia el programa, pero si desea una secuencia de números "aleatorios" que es el mismo cada vez, puede configurar la semilla. Ejecute el siguiente programa `caos_c.py` varias veces para ver.

```python
from random import random, seed

seed( 8787 ) # o cualquier numero
for i in range(0,7):
    print(random())
```
Intente cambiar el número en `seed()` para ver que obtiene una serie diferente de números, aunque será la misma serie cada vez que la ejecute con la misma semilla.

Por cierto, ¿Notas esta línea?
```seed( 8787 ) # o cualquier numero``` 
Python ignora todo en cualquier línea después del signo `#`. 
Estos se llaman "comentarios" y pueden a veces hacen que el código sea más fácil de leer.

# Ejercicios

1. In the file `caos_1.py`:
    A. Write a program that prints 6 random integers between 0 and 30
    B. Change the program to print 6 random integers between 10 and 30
    C. Change the program to print 6 random even numbers between 20 and 60
    D. Change the program to print 6 random odd numbers between 25 and 65

2. This program is meant to print a fixed list of 6 different numbers every time it is run, but instead it prints the same number 6 times. Find, understand, and fix the problem.
    ```python
    from random import *
    for i in range(0,6):
        seed(21234)
        print( El número aleatorio", i, "es", random() )
    ```

1. Paseos aleatorios Utilice "caos4.py". Puedes poner cualquier código dentro de un bucle for. Incluyendo otro bucle `for`, aunque
necesita usar una variable de índice diferente. Por ejemplo:
    ```python
    for i in range(5):
        for j in range(3):
            print("Ahora i y j estan", i, "y", j)
    ```
    Escriba un programa con gráficos de "tortuga" que realice 10 movimientos hacia adelante de 20 de longitud, con un giro aleatorio hacia
    la derecha de entre 0 y 360 grados. Luego, coloca este código en un bucle `for` para dibujar 8 de estos "aleatorios".
    camina", y regresa al centro de la ventana con el comando `goto(0,0)` después de cada caminata. No olvides
    `importar tortuga` en la primera línea.
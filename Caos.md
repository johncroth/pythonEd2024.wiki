Python incluye un paquete se llama `random` que genera números aleatorios. 

Save this program in `caos_a.py` and run it 10 times. Every time it should print out a different number
```python
from random import *

print(randint(0, 100))
```
En particular, `randint(a,b)` ("random integer" es "entero aleatorio") devuelve un entero entre a y b (inculuye a, per no incluye b). 

Igualmente, `random()` devuelve un número decimal entre 0 y 1. Save the program below in `caos_b.py` and run it to see 10 random decimal numbers.

```python
from random import *

for i in range(10):
    print(random())
```
Dicen que solo Dios puede hacer una elección al azar. Bueno, estos números "aleatorios" no son realmente aleatorios, pero a partir de una fórmula que calcula un nuevo número a partir del número anterior, comenzando con un número "semilla". Por lo general, la semilla se basa en el reloj de la computadora cuando se inicia el programa, pero si desea una secuencia de números "aleatorios" que es el mismo cada vez, puede configurar la semilla. Ejecute el siguiente programa varias veces para ver.

```python
from random import randint, random, seed

seed( 8787 ) # o cualquier numero
for i in range(10):
    print(random())
```
Intente cambiar el número en `seed()` para ver que obtiene una serie diferente de números, aunque será la misma serie cada vez que la ejecute con la misma semilla.

Por cierto, ¿Notas la línea...`seed( 8787 ) # o cualquier numero`? 
Python ignora todo en cualquier línea
después del signo `#`. Estos se llaman "comentarios" y pueden
a veces hacen que el código sea más fácil de leer.

# Ejercicios

1. a. Print 5 random integers between 40 and 50. b. Print 10 random even numbers between 100 and 120. c. Print 20 random odd numbers between 100 and 120. 

1. Program with the seed call in the loop, what's the problem.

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
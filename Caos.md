Python incluye un paquete que genera números aleatorios. En particular, randint(a,b) devuelve un entero entre a y b.

from random import randint, random

for i in range(10):
    print( randint(0, 100) )

Y random() devuelve un número decimal (float) entre 0 y 1.

from random import randint, random

for i in range(10):
    print(random())

Dicen que solo Dios puede hacer una elección al azar. Bueno, estos números "aleatorios" no son realmente aleatorios, pero a partir de una fórmula que calcula un nuevo número a partir del número anterior, comenzando con un número "semilla". Por lo general, la semilla se basa en el reloj de la computadora cuando se inicia el programa, pero si desea una secuencia de números "aleatorios" que es el mismo cada vez, puede configurar la semilla. Ejecute el siguiente programa varias veces para ver.

from random import randint, random, seed

seed( 8787 ) # o cualquier numero
for i in range(10):
    print(random())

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
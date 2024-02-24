Python incluye un paquete se llama `random` que genera números aleatorios. 

Guarde este programa en `caos_a.py` y ejecútelo 10 veces. Cada vez debería imprimir un número diferente.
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

1. En el archivo `caos_1.py`:
     A. Escriba un programa que imprima 6 números enteros aleatorios entre 0 y 30
     B. Cambie el programa para imprimir 6 números enteros aleatorios entre 10 y 30
     C. Cambie el programa para imprimir 6 números pares aleatorios entre 20 y 60
     D. Cambie el programa para imprimir 6 números impares aleatorios entre 25 y 65

2. Este programa está destinado a imprimir una lista fija de 6 números diferentes cada vez que se ejecuta, pero en cambio imprime el mismo número 6 veces. Encuentre, comprenda y solucione el problema.
    ```python
    from random import *
    for i in range(0,6):
        seed(21234)
        print( "El siguinte numero aleatorio", i, "es", random() )
    ```
3. Random walks. Random colors. Random placement of objects.


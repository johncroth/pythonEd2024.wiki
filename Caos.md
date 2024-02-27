Python incluye un paquete se llama `random` que genera números aleatorios. 

Guarde este programa en `caos_a.py` y ejecútelo 10 veces. Cada vez debería imprimir un número diferente.
```python
from random import *

print(randint(0, 100))
```
En particular, `randint(a,b)` ("random integer" es "entero aleatorio") devuelve un entero entre a y b (inculuye a y b). 

Igualmente, `random()` devuelve un número decimal entre 0 y 1. Guarde el programa a continuación en `caos_b.py` y ejecútelo para ver 7 números decimales aleatorios.

```python
from random import *

or i in range(0,7):
    print(random())
```


# Ejercicios

1. En el archivo `caos_1.py`:

     A. Escriba un programa que imprima 6 números enteros aleatorios entre 0 y 30

     B. Cambie el programa para imprimir 6 números enteros aleatorios entre 10 y 30

     C. Cambie el programa para imprimir 6 números pares aleatorios entre 20 y 60

     D. Cambie el programa para imprimir 6 números impares aleatorios entre 25 y 65

2. Colors. The following turtle program draws a filled red square. The `begin_fill()` and `end_fill()` operations that
control this are part of the `turtle` package. Copy it into `caos_2.py` and run it.

     A. The square is red thanks to the `color(1,0,0)` operation. Colors are expressed as a combination
of amounts of red, green and blue light, with `1` representing all the light of that color, and 0 representing
no light of that color. Change the color command to `color(.7, 0, 0)` and describe the difference.

     B. Change the program to draw a dark blue square instead of dark red. 

     C. Change the program to draw a bright yellow square. (Yellow is a combination of red and green light.)

     D. Change the program to pick a random color, using the `random()` command to pick 3 different random
numbers between 0 and 1

     E. Enclose the principal part of the program in a `for` loop so the program to draw 10 squares of random colors, 
one on top of each other.

     F. The function `goto(x,y)` moves the turtle to a given point of the screen described by `x` and `y`. (The English phrase "Go to" could be translated as "va a")  For now, the integers x and y should be between -200 and 200. Insert a `goto` command in the program to
draw each successive square at a random point of the window.

     G. There is a line connecting each square. How can you change the program so these lines do not appear?

     H. Change the program so that each square is not just any color, but a random shade of green.

2. Random walk. The following program draws a path with 10 line segments, turning 10 degrees each time. 

    A. Modify the program so that it takes a random turn between 90 and 90 degrees each step. Run this program
several times.

    B. Add another `for` loop outside of the one above to draw 10 paths. 


3. Random color in random walk.

3. Random walks. Random colors. Random placement of objects.


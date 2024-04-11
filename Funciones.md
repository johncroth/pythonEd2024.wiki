Here's a program that draws, from left to right, a blue square, a red triangle, a blue square, a green hexagon, and another blue square, with a jump in between. Create a new file `fun_a.py`, copy the code below into it, and execute it.

```python
from turtle import *

penup()
goto(-200, 0)
pendown()

color(0, 0, 1)
for i in range(0, 4):
    forward(80)
    right(90)
penup()
forward(100)
pendown()

color(1, 0, 0)
for i in range(0, 3):
    forward(80)
    right(120)
penup()
forward(100)
pendown()

color(0, 0, 1)
for i in range(0, 4):
    forward(80)
    right(90)
penup()
forward(100)
pendown()

color(0, 1, 0)
for i in range(0, 6):
    forward(80)
    right(60)
penup()
forward(100)
pendown()

color(0, 0, 1)
for i in range(0, 4):
    forward(80)
    right(90)

```
As an experienced programmer, I do not like that there are 3 identical parts of this program. It makes it long, hard to read, and hard to
change something because I have to do it if 3 separate places.

Every programming language has provides away to avoid this kind of copying. In Python, we can "define a *function*" that does the repetitive thing. Here
is another version that does the same thing. Create `fun_b.py`, copy the code below and execute it:

```python
from turtle import *


def dibujar_cuadrado():
    color(0, 0, 1)
    for i in range(0, 4):
        forward(80)
        right(90)

penup()
goto(-200, 0)
pendown()

dibujar_cuadrado()
penup()
forward(100)
pendown()


color(1, 0, 0)
for i in range(0, 3):
    forward(80)
    right(120)
penup()
forward(100)
pendown()

dibujar_cuadrado()
penup()
forward(100)
pendown()

color(0, 1, 0)
for i in range(0, 6):
    forward(50)
    right(60)
penup()
forward(100)
pendown()

dibujar_cuadrado()

```
The block under `def dibujar_cuadrado():` is code that draws a square, but it is not executed the first time through, but instead defines 
things to be done later. After this block, we "call the function" with `dibujar_cuadrado()` to draw the square, then the triangle,
and then "call" `dibujar_cuadrado()` again to draw the second square, draw the hexagon, and then `dibujar_cuadrado()` once again.
to draw the final square.

Looking closely at the program again, we see we are repeatedly jumping 100 units to the right between a lifting and placing the pen
`penup()` and a `pendown()`. Let's put that into a function, too. Save the program below as `fun_c.py` and compare it with `fun_b.py`.
```python
from turtle import *


def dibujar_cuadrado():
    color(0, 0, 1)
    for i in range(0, 4):
        forward(80)
        right(90)


def saltar():
    penup()
    forward(100)
    pendown()


penup()
goto(-200, 0)
pendown()

dibujar_cuadrado()

saltar()

color(1, 0, 0)
for i in range(0, 3):
    forward(80)
    right(120)
saltar()

dibujar_cuadrado()

saltar()

color(0, 1, 0)
for i in range(0, 6):
    forward(50)
    right(60)
saltar()

dibujar_cuadrado()
```

## Functions are the basic building blocks of programs.

How do we draw things with `turtle`? We call certain functions with `forward(80)` or `penup()` or `color(1,0,0)`.
Now, using `def` to define functions as above, we can create combinations of these operations that we can use in the same way
over and over. We did this above with `dibujar_cuadrado()` and `saltar()`. 

Functions are a very fundamental topic, and there are other aspects to them we have not mentioned here, so we will visit them again
in more detail soon.

## Ejercicios

1. Create a file `fun_1.py` and copy the code for `fun_a.py` into it. Change the program so that all the squares are yellow `color(0,1,1)` 
instead of blue, and also so the jump between figures is only 50 units instead of 100. How many lines did you have to change?

2. Create a file `fun_2.py` and copy the code for `fun_c.py` into it. As in problem 1. above, change the program, so that all the squares are yellow instead of blue, and also so the jump between figures is only 50 units instead of 100. How many lines did you have to change this time?

3. Printing song lyrics with verses and chorus; replace chorus with function.




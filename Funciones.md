Save and execute the following program in `fun_a.py`, and then read about it below.

```python
from turtle import *
from random import *

def saltar():
    penup()
    goto( randint(-200,200), randint(-200,200) )
    pendown()

def dibujar_triangulo():
    for i in range(0,3):
        forward(80)
        right(120)

saltar()
dibujar_triangulo()
saltar()
dibujar_triangulo()
saltar()
dibujar_triangulo()
```
Of course, drawing 3 randomly placed triangles is not new for you. But there is something different here.

After importing `turtle` and `random` in the usual way, we have two *function definitions,* which are parts of code that we want to use more that once. 
They start with the word `def` and then give the *name* of the function, followed by a `:`. Our first function is `saltar()`, and the second
is `dibujar_triangulo()`. *The code block after the `def` line is not executed immediately,* it is only remembered for later use. 
As you can read, the block inside `saltar()` lifts the pen with `penup()`, jumps to a random spot, and places the pen down again with `pendown().`  
The block inside `dibujar_triangulo()` draws a triangle in the familiar way.

The second part of the program *calls* these functions in a certain order, executing the code in the `def` blocks above. First
we call `saltar()` and the turtle jumps to a random place, then `dibjar_triangulo()` to draw the triangulo, and then jump
and draw twice more, with `saltar()` and `dibujar_triangulo()`.

Once we have defined a function, we can use these just like any of the built-in Python function we have learned. For instance, add
the following lines to draw 4 more triangles.
```python
for i in range(0,4):
    saltar()
    dibujar_triangulo()
    print( "He dibujado triangulo", i)
```

## Functions are the building blocks of programs.

Let's say we want to draw pentagons as well as triangles. We can just write a function to do that. Carefully add the following lines
to `fun_a.py`. First, just below the block that defines `dibujar_triangulo()`, we will define a function to draw a pentagon:

```python
def dibujar_pentagono():
    for i in range(0,5):
        forward(60)
        right(72)
```
and then at the bottom add the following.
```python
goto(300,300)
dibujar_triangulo()
saltar()
dibujar_pentagono()
saltar()
dibujar_pentagono()
```
You'll see a triangle drawn in the lower left (with an ugly line) and two randomly placed pentagons. Obviously, it is 
simple to draw more triangles and pentagons.

Functions are a very fundamental topic, and there are other aspects to them we have not mentioned here, so we will visit them again
in more detail soon.

## Ejercicios

1. Create a file `fun_1.py` and copy the code for `fun_a.py` into it. 

   A. Change the program so that all the triangles are yellow with `color(0,1,1)` and all the pentagons are green.

   B. Add a function that draws a red filled rectangle, 

2. 

Function with errors, including indentation. Maybe mention that above.

Functions with no parameters.
square
isoceles triangle with 30degree angle.
draw house, using the two.
write a function to draw a house, and draw 3 houses 

Function to print out a verse of a song.

Using variables within functions. (But not changing them.)

return values as exercise? return a random number between -100 and 100.

randomly set color

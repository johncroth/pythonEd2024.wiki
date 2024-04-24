We can declare functions that depend on a parameter that can vary. This makes life much easier.

For example, last lesson we had:
```python
def dibujar_triangulo():
    for i in range(0,3):
        forward(80)
        right(120)
```
which drew an equilateral triangle with sides of length `80`. I guess if we want a different size triangle, we'd have to write another 
function. But there is a better way. Save and execute the following program in `param_a.py`:
```python
from turtle import *

def dibujar_triangulo( longitud ):
    for i in range(0,3):
        forward(longitud)
        right(120)

dibujar_triangulo(40)
dibujar_triangulo(60)
dibujar_triangulo(80)
dibujar_triangulo(50)
```
The "parameter" `longitud` works like a variable within the body of the function. We have to give it a specific value when 
we call the function, like `dibujar_triangulo(40)`, and the function will use the value `40` in place of `longitud`.

### Multiple parameters

We can use as many parameters as we like in the definition of the function. Save and execute the following in `param_b.py`,
which defines a function that draws a regular polygon with the given number of sides and length, and then uses it to draw 3 
different shapes.
```python
from turtle import *

def dibujar_polygon( longitud, lados):
    for i in range( lados ):
        forward( longitud )
        right( 360 / lados )

dibujar_polygon( 100, 4 )
dibujar_polygon( 40, 12 )
dibujar_polygon( 150, 5 )
```

### Nested functions

Once you have defined a function, you can call it from within other functions. 

```python
from turtle import *

def dibujar_polygon( longitud, lados):
    for i in range( lados ):
        forward( longitud )
        right( 360 / lados )

def dibujar_cuadrado( longitud ):
    dibujar_polygon( longitud, 4 )

def dibujar_triangulo( longitud ):
    dibujar_polygon( longitud, 3 )

dibujar_cuadrado( 40 )
dibujar_triangulo( 80 )
dibujar_polygon( 150, 5 )
```



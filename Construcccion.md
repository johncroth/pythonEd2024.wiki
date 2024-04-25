Up to this point, every program has been contained in one file. But this is not required. Create a file "formas.py" 
and with the following code
```python
from turtle import *

def dibujar_polygono( longitud, lados):
    for i in range( lados ):
        forward( longitud )
        right( 360 / lados )

def dibujar_triangulo( longitud ):
    dibujar_polygono( longitud, 3 )

def dibujar_cuadrado( longitud ):
    dibujar_polygono( longitud, 4 )

def saltar( x, y ):
    penup()
    goto( x, y )
    pendown()
```
And now, create and execute `constru.py` with the following code:
```python
from formas import *
from random import *

dibujar_cuadrado( 40 )
dibujar_triangulo( 60 )
for i in range(0,10):
    saltar( randint(-200, 200 ), randint(-200, 200))
    dibujar_polygono( randint(10,100), randint(3,8))
```

Finally, create and execute `constru_b.py` as follows:
```python
from formas import *

dibujar_cuadrado(40)
forward(40)
right(180)
dibujar_triangulo( 40 )
```


## Ejercicios

1. Our goal here is to write a module that translates the functions of the `turtle` package to Spanish. 

A. To begin, create the file `esp_turtle.py` and copy the following code to start:
```python
from turtle import *

def adelante( dist ):
    forward( dist )

def derecha( grados ):
    right( grados )
```
Then, in `reutil_1.py` copy and execute the following.
```python
from esp_turtle import *

for i in range(0,5):
    adelante( 80 )
    derecha( 72 )
```

B. Extend `esp_turtle`, add functions `izquierda( grados )`, `levanta_boligrafo()`, and `baja_boligrafo()` that wrap the respective
function is `turtle`. Then add, code to `reutil_1.py` that calls these functions to see they work as expected. 



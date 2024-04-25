Sometimes we want our program to take a particular action when something happens. For example,
when a user presses a key, when a timer expires, or (more advanced) when an email
arrives. The way modern languages like Python do this is to express the action as a function,
and then hand that function to a *listener,* which is another part of a program that
waits for events to occur.

With `turtle` this is pretty easy, but it can be tricky because there is a common
mistake that is hard to find.

```python
from turtle import *
from random import *

def imprimir_algo():
    print( "Hola" )

def mover_al_aleatorio():
    goto( randint(-200,200), randint(-200,200) )

onkey( imprimit_algo, "i")
onkey( mover_al_aleatorio, "x" )
listen()
```
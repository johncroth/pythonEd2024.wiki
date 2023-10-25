Cada computadora que se me ocurre tiene un reloj en su centro. (En realidad, varios relojes.) En python, podemos usar el modulo `time` (del inglés palabra para `tiempo') para ciertas cosas relacionadas con el tiempo.

Primero, la función `sleep(n)` ("dormir") le dice a la computadora que haga una pausa por `n` segundos; `n` puede ser una valor decimal.
Guarde este programa en `tiempo_a.py` y ejecútelo.

```python
from time import sleep, time

print( "Esperate..." )
sleep( 3 )
print( "Ahorita..." )
sleep( .5 )
print( "Listo, gracias." )
```

Segundo, la función `time()` devuelve un número que representa cuántos segundos han transcurrido. Guarde este programa en `tiempo_b.py` y ejecútelo.

```python
from time import time, sleep

antes = time()
print( "Antes, la hora era", antes )
sleep( 2 )
despues = time()
print( "Despues, la hora era", despues )
diff = despues - antes
print( diff, "segundos transcurridos" )
```

El valor real devuelto por `time()` es el número de segundos transcurridos desde un cierto punto de tiempo en el pasado. (Sucede que es la medianoche del 1 de enero de 1970 en Greenwich, Inglaterra). También depende de cómo se configuró el reloj de la computadora en primer lugar. Entonces no es muy confiable. Sin embargo, las *diferencias* en este valor en dos puntos de su programa pueden usarse para mostrar cuanto tiempo ha pasado entre esos dos puntos.

The program calls the function `time()` (in line 3) to get the current time, and then stores it in a *variable* named `antes`. After printing a message and waiting approximately 2 seconds (lines 4 and 5), it records the time again in a different variable named `despues` (line 6). We compute the difference of these two large numbers and store that in the variable `diff` (line 7). Finally, we print out the value of `diff` in a message in line 8. Of course, the difference should be approximately 2 seconds, because we sleep for 2 seconds.

## Ejercicios

1. La precisión de `time()`
    A. Escriba un programa `tiempo_1.py` utilizando un bucle `for` que imprima `time()` 10 veces seguidas, sin pausas entre ellas. ¿El
cambio de valor cada vez? ¿Por qué no?

    B. Agrega un `sleep(.01)` dentro del bucle. ¿Exactamente 10 milisegundos separan los diferentes tiempos?

    C. Repita con `sleep(.1)` en su lugar. ¿Están siempre separados por 100 milisegundos?

1. Write a program that asks the user to time out 5 seconds in their head, measuring. 

1. Escribe un juego realmente simple, en el archivo `tiempo_2.py`. Pídele al usuario que presione enter 3 veces en un tempo constante, 
usando 3 instrucciones `input()`. Mantener seguimiento del tiempo transcurrido. Después de la tercera pulsación, 
y muestre cuánto tiempo tardó el usuario entre cada par de pulsaciones. Vea el resultado a continuación para ver un 
ejemplo.
    ```
    Toca Enter 3 veces en tiempo constanta
    Otra vez
    Una vez mas
    0.8378393650054932 vs 0.7104668617248535
    ```

    
1. Sueño inquieto.

    A. Copia este programa a `tiempo_5.py` y verifica que imprime 10 mensajes con un retraso de 1 segundo.
    ```python
    from time import sleep, time

    empezo = time()
    for i in range( 10 ):
        print( "Parpadea la luz número 1", time() - empezo)
        sleep( 1 )
    ```
    
    B. Cambia el programa para que también imprima "Parpadea la luz número 2" (con la tiempo transcurrido) cada medio segundo, 
    como, así como los mensajes anteriores cada segundo.
    
    C. Cambie el programa para que el parpadeo de la luz número 2 no ocurra simultáneamente con el
    parpadeo de la luz 1, pero está escalonado por lo que ocurre 1/4 y 3/4 de segundo después del parpadeo de la luz
    1.
    
    D. Cambia el programa para que imprima "Parpadea la luz número 3" tres veces por segundo, así como
    todos los mensajes anteriores con su tiempo anterior. Esto será un poco tedioso. (La dificultad fundamental es que tenemos que 
    cambiar todos los tiempos con cada cambio. Aprenderemos una manera mejor más tarde.)
    

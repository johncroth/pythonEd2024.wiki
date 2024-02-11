Cada computadora que se me ocurre tiene un reloj en su centro. (En realidad, varios relojes.) En python, podemos usar el modulo `time` (del inglés palabra para `tiempo') para ciertas cosas relacionadas con el tiempo.

Primero, la función `sleep(n)` ("dormir") le dice a la computadora que haga una pausa por `n` segundos; `n` puede ser una valor decimal.
Guarde este programa en `tiempo_a.py` y ejecútelo.

```python
print( "Esperate..." )
sleep( 3 )
print( "Ahorita..." )
sleep( .5 )
print( "Listo, gracias." )
```
Vaya, eso no funciona, porque la función `sleep` pertenece a un "módulo" (paquete de código) que Python no usa a menos que se lo indiquemos. Tenga en cuenta el error que obtiene. Para solucionar este problema, agregue la siguiente línea en la parte superior del programa y ejecútelo nuevamente unas veces.
```python
from time import sleep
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

El programa llama a la función `time()` (en la línea 3) para obtener la hora actual y luego la almacena en una variable llamada `antes`. Luego de imprimir un mensaje y esperar aproximadamente 2 segundos (líneas 4 y 5), registra la hora nuevamente en una variable diferente llamada `despues` (línea 6). Calculamos la diferencia de estos dos números, ponemos el valor en la variable `diff` (línea 7), y finalmente, imprimimos el valor de `diff` en un mensaje. Por supuesto, la diferencia debe ser de aproximadamente 2 segundos, como solicitamos.

## Ejercicios

1. La precisión de `time()`
    A. Escriba un programa `tiempo_1.py` utilizando un bucle `for` que imprima `time()` 10 veces seguidas, sin pausas entre ellas. ¿El cambio de valor cada vez? ¿Por qué no?

    B. Agrega un `sleep(.01)` dentro del bucle. ¿Exactamente 10 milisegundos separan los diferentes tiempos?

    C. Repita con `sleep(.1)` en su lugar. ¿Están siempre separados por 100 milisegundos?

1. El siguiente programa le pide al usuario que presione "Entrar" y luego presione "Entrar" nuevamente 3 segundos después, e imprime averiguar el tiempo real transcurrido. Cópialo y guárdalo en `tiempo_2.py`, corrige cualquier error y ejecútalo varias veces.  
   ```python
   from time import time
   antes = time()
   input( "Presione enter y presiónelo nuevamente 3 segundos después." )
   input( "Esperando..." )
   despues = time
   differencia = antes - despues
   print( "De hecho, hubo", differencia, "segundos entre ellos" )
   ```

1. Escribe un juego realmente simple, en el archivo `tiempo_3.py`. Pídele al usuario que presione enter 3 veces en un tempo constante, usando 3 instrucciones `input()`. Mantener seguimiento del tiempo transcurrido. 
Después de la tercera pulsación, y muestre cuánto tiempo tardó el usuario entre cada par de pulsaciones. Vea el resultado a continuación para ver un ejemplo.
    ```
    Toca Enter 3 veces en tiempo constanta
    Otra vez
    Una vez mas
    0.8378393650054932 vs 0.7104668617248535
    ```
    
1. Machines often need to be reminded to do things on a schedule. Python is increasingly popular
as a language for "microcontrollers" (computers for use in small devices) that make this process
flexible.

    A. Copia este programa a `tiempo_5.py` y verifica que imprime 10 mensajes con un retraso de 1 segundo, approximatmente.
    ```python
    from time import sleep, time

    empezo = time()
    for i in range(0, 10):
        print( "Parpadea la luz número 1", time() - empezo)
        sleep( 1 )
    ```
    
    B. Cambia el programa para que también imprima "Parpadea la luz número 2" (con la tiempo transcurrido) cada medio segundo, como, así como los mensajes anteriores cada segundo.
    
    C. Cambie el programa para que el parpadeo de la luz número 2 no ocurra simultáneamente con el
    parpadeo de la luz 1, pero está escalonado por lo que ocurre 1/4 y 3/4 de 
    segundo después del parpadeo de la luz numero 1.
    
    D. Cambia el programa para que imprima "Parpadea la luz número 3" cinco veces por segundo, así como
    todos los mensajes anteriores con su tiempo anterior.

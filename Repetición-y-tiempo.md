# Repetición

Los programas de Python parecen una secuencia de instrucciones. Python proporciona una construcción para hacerlo fácil
repetir un conjunto de instrucciones un cierto número de veces.

```python
print( "Empezando el bucle" ) 
for i in range( 5 ):
    print("Hola")
    print("Que tal?")

print( "Bucle terminado.")
```
Copia este programa en `tiempo_a.py` y ejecútalo.

Una cosa importante sobre Python es que la sangría define qué declaraciones están dentro del bucle y
que están afuera. Tienes que conseguir la sangría exactamente correcta.

La variable `i` realiza un seguimiento del valor actual. Puedes elegir tu propio nombre; `i` y `j` son muy
común. Agregue las líneas a continuación al mismo archivo y ejecute el programa nuevamente para ver que `i` toma los valores de
0 a 4 en sucesión.
```python
for i in range( 5 ):
    print( "El valor de i ahora es", i )
```
Por cierto, la frase en inglés `for i in...` se lee como "para cada valor `i` en...", y "Range" en inglés significa "rango".
Entonces, puede leer la línea diciendo "Para cada valor de i en el rango de 0 a 5, haga esto..."

## Tiempo

Cada computadora que se me ocurre tiene un reloj en su centro. (En realidad, varios relojes.) En python, podemos usar el modulo `time` (del inglés palabra para `tiempo') para ciertas cosas relacionadas con el tiempo.

Primero, la función `sleep(n)` ("dormir") le dice a la computadora que haga una pausa por `n` segundos; `n` puede ser una valor decimal.
Guarde este programa en `tiempo_ejemplo2.py` y ejecútelo.

```python
from time import sleep, time

print( "Esperate..." )
sleep( 3 )
print( "Ahorita..." )
sleep( .5 )
print( "Listo, gracias." )
```

Segundo, la función `time()` devuelve un número que representa cuántos segundos han transcurrido.

```python
from time import time, sleep

antes = time()
print( "Antes, la hora era", antes )
sleep( 2 )
despues = time()
print( "Despues, las hora era", despues )
diff = despues - antes
print( diff, " segundos transcurridos" )
```

El valor real devuelto por `time()` es el número de segundos transcurridos desde un cierto punto de tiempo en el pasado. (Sucede que es la medianoche del 1 de enero de 1970 en Greenwich, Inglaterra). También depende de cómo se configuró el reloj de la computadora en primer lugar. Entonces no es muy confiable. Sin embargo, las *diferencias* en este valor en dos puntos de su programa pueden usarse para mostrar cuanto tiempo ha pasado entre esos dos puntos.

## Ejercicios

1. 
    A. Ejecute estos ejemplos copiando en un archivo `tiempo_1.py`
    ```python
    for i in range( 110, 113 ):
        print( "Ela valor de i ahora es", i )
    
    for i in range( 10, 20, 3 ):
        print( "El valor de i ahora es", i )
    ```
    
    B. Agregue código a "tiempo_1.py" con bucles for que imprimen (1) Números impares entre 17 y 24, (2)
       Los números 5, 8, 11, 14, y (3) 49, 56, 63,... terminando en un número menor a 100.

1. La precisión de `time()`
    A. Escriba un programa `tiempo_2.py` utilizando un bucle `for` que imprima `time()` 10 veces seguidas, sin pausas entre ellas. ¿El
cambio de valor cada vez? ¿Por qué no?

    B. Agrega un `sleep(.01)` dentro del bucle. ¿Exactamente 10 milisegundos separan los diferentes tiempos?

    C. Repita con `sleep(.1)` en su lugar. ¿Están siempre separados por 100 milisegundos?
    
1. Declaraciones `for` anidadas

    A. ¿Qué hará el siguiente programa? Más precisamente, (1) ¿Cuántas líneas imprimirá? (2) ¿Qué
    ¿Se verán esas líneas? Intente resolverlo usted mismo y luego ejecútelo (`tiempo_4.py`) y compruébelo.
    (Nota: `str` simplemente convierte el valor entero en un valor de cadena, por lo que podemos combinarlo con la línea).
    ```python
    for i in range(10):
        linea = "Linea " + str(i) + ": "
        for j in range(10):
            linea = linea + str(i) + str(j) + ", "
        print( linea ) 
    ```
    
    B. Cambie el programa en la parte A para que produzca el siguiente resultado:
    ```
    Linea 0: 00, 01, 02, 03, 04, 05, 06, 07, 08, 09, 
    Linea 1: 11, 12, 13, 14, 15, 16, 17, 18, 19, 
    Linea 2: 22, 23, 24, 25, 26, 27, 28, 29, 
    Linea 3: 33, 34, 35, 36, 37, 38, 39, 
    Linea 4: 44, 45, 46, 47, 48, 49, 
    Linea 5: 55, 56, 57, 58, 59, 
    Linea 6: 66, 67, 68, 69, 
    Linea 7: 77, 78, 79, 
    Linea 8: 88, 89, 
    Linea 9: 99, 
    ```
    (El truco es que el rango del bucle interno comenzará en un lugar determinado por "i", la variable del bucle externo.)

    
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
    

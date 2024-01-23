Las computadoras destacan por hacer exactamente lo mismo una y otra vez, y no es difícil
para hacer esto en Python.

Copie el siguiente programa en un nuevo archivo `repeticion_a.py` y ejecútelo.
```python
print( "Hola mundo")
for i in range(0,5):
    print( "Hola otra vez" )
print( "Basta" )
```
Deberías ver lo siguiente en la "consola:"
```
Hola mundo
Hola otra vez
Hola otra vez
Hola otra vez
Hola otra vez
Hola otra vez
Basta
```

¿Que esta pasando aqui? La línea `for i in range(0,5):` dice que se ejecute la línea debajo de ella 5 veces antes de continuar con el resto del programa.
* Puedes leer la expresión `para i en el rango(0,5)` como "para cada valor o i en el rango de 0 a 5".
* Esta construcción a menudo se denomina "bucle", porque el programa regresa a la declaración "for".
* Por supuesto, elegí "5" como ejemplo. Podríamos hacer algo 3 veces con `for i in range(0,3):` o 700 veces con
`para i en el rango(0,700):`

Ahora, intente agregar una línea al programa anterior, para que se vea exactamente así:
```python
print( "Hola mundo")
for i in range(0,5):
    print( "Hola otra vez" )
    print( "Salud" )
print( "Basta" )
```
La salida ahora será:
```
Hola mundo
Hola otra vez
Salud
Hola otra vez
Salud
Hola otra vez
Salud
Hola otra vez
Salud
Hola otra vez
Salud
Basta
```
La clave aquí es el nivel de sangría. Debido a que las dos líneas debajo de la línea `for i in range(0,5):` tienen la misma sangría,
Python incluye ambos en cada iteración del ciclo. Por otro lado, debido a que la línea `print("basta")` no tiene sangría, marca el
final del "bucle", es decir, la parte del programa que debe repetirse.

Podríamos agregar más líneas dentro del bucle. Están dentro del bucle si están en el bloque de código sangrado debajo de la línea "for".

I will explain a little more about this program in the next lesson or two, but it is time to do a couple basic exercises
first.

# Ejercicios

1. Write a program in `repeticion_1.py` that prints your name 25 times and is only 2 lines long.

2. The program below has 4 errors. Use Copy/Paste to save it in `repeticion_2.py` in this exact form. Then run it, and correct the problems 
one by one until it produces reasonable output. Notice the error messages, and what the actual problem was. If you are confused, compare it to 
one of the working programs above.
    ```python
    print "Empezando"
    for i in rango(0,7)
        print( "Que tal?" )
       print( "Hola" )
    print("Terminando")
    ```

3. A. Save the program below into `repeticion_3.py` and run it. It has exactly one error for you to correct, although 
there are couple of slightly unfamiliar things that are not errors.
    ```python
    for i in range(4,8)
        print( "Vez: " )
        print( i )
    ```

   B. The line `print( i )` is not an error, although I haven't explained it. Based on the output of the program, describe in a few words
of your own what `i` signifies, and what the line `print(i)` shows.

   C. Change the program so that it prints value between 2 and 8 instead of between 4 and 7 as it does in part A.

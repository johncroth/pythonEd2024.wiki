Comenzamos escribiendo y ejecutando este programa lo más simple posible. El punto aquí no es el programa, sino el proceso de crear y editar un archivo que contiene el código y luego ejecutar (o ejecutar) el código en ese archivo.

El programa consta de una línea de código en un archivo llamado "hola_mundo.py"

* En tu editor, crea un nuevo archivo.
* Copie y pegue la siguiente línea en el archivo:
```
print("Hola mundo")
```
* "Guardar" el archivo, usando "hola_mundo.py" como nombre del archivo.
* "Ejecuta el programa. El mensaje "Hola mundo" se imprimirá en la "consola" en la parte inferior de la pantalla. ("Print" significa "imprime", en inglés).

Si esto sucede, ¡felicitaciones! Si esto no sucedió, o ve un mensaje de error o algo más, verifique su código una vez más. Pida ayuda si aún no está claro.

Hay un par de cosas importantes que recordar.
* El nombre de un archivo Python debe terminar en `.py`
* El nombre de un archivo Python debe comenzar con una letra minúscula y luego contener solo letras minúsculas, números y el símbolo de guión bajo `_`. Nada más.
* En este curso, te pedimos que utilices ciertos nombres de archivos en los ejemplos de los ejercicios. Por favor, hazlo para que podamos evaluar tu trabajo de forma rápida y correcta.

# Errores

You will make a ton of mistakes writing programs. Even professional programmers submit code for review by their team with an average of one error in every 10 lines of code. So, don't worry about making mistakes, they don't cost anything. But make a point of finding and correcting them as quickly as possible. Python will help you with this.

Add the following 3 lines to your working `hola_mundo.py` program, so it looks like this:
```
print( "Hola mundo")
print "algo mas"
print
print( adios )
```
And run the program. You'll see
```
  File "c:\users\johnc\mu_code\hola_mundo.py", line 2
    print "algo mas"
          ^
SyntaxError: Missing parentheses in call to 'print'. Did you mean print("algo mas")?
```
Sad to say, this is in English and there is no prospect of seeing it in Spanish. Still, you can get some very good hints from this.
First, the problem was in line 2 of the file `hola_mundo.py`, and at or near the point indicated by the `^` arrow. 
Second, you can guess that "parentheses" refers to "paréntesis." And, third, the error message actually suggests a correction. 

Here, the problem is that when using `print`, the message to be printed needs to be in parentheses. Python, like almost all computer
languages, needs us to use punctuation very precisely, we have to learn and follow its rules.

Now, correct the line to read `print( "algo mas")` and run the program again. This time we see 
```
Hola mundo
algo mas
Traceback (most recent call last):
  File "c:\users\johnc\mu_code\hola_mundo.py", line 4, in <module>
    print( adios )
NameError: name 'adios' is not defined
```
It looks like the first two messages were printed, but then there was a problem in line 4. The message says, in English, that the name `adios` was not defined. What does that mean? The actual problem is a little more difficult to see here, but it is that we did not put our message "adios" in quotation marks. As a result, Python tried to interpret it in a different way--as a name for something else, which we will
understand soon-- and failed. 

The correction is simple: put quotation marks around the message. Run it again, and you should get the following output:
```
hola
algo mas
adios
```
Perfect! Except...what does the third line (`print` by itself) do? It looks like it was not run, or did nothing, and Python didn't complain. Well, Python will never find all your problems, and nothing else will either. This is code actually "correct" as far as Python is 
concerned, it is just maybe not what we intended. What I wanted is to print a blank line between "algo mas" and "adios". Change the line from `print` to `print()` and run it again, and you will see the blank line.

This process: writing a couple lines of code, running the program, looking for error messages, making corrections, and running the program again
is the basic process of writing a program. I advise you to run your program after writing every one line, and at least run it
after writing every three lines. It is a habit that takes getting used to, but will keep your work on solid ground.

# Ejercicios
1. Guarde una copia de `hola_mundo.py` en `prim_1.py`. En `prim_1.py`, agregue una segunda línea al programa que consta de
    ```python
    print("Benvenidos!")
    ```
    Ejecute el programa nuevamente y asegúrese de ver el cambio.

2. 
    A. Cree un nuevo archivo llamado `prim_2.py` que imprima el mensaje "Este programa fue escrito por Juan Rojo", excepto
con tu nombre en lugar de "Juan Rojo". Guarde el programa y ejecútelo, comprobando que el resultado sea correcto.

    B. Agregue líneas adicionales con declaraciones `print` a `prim_2.py` para que imprima esa línea 4 veces.

3. Ejecute el programa en `prim_1.py` nuevamente. (El objetivo de este ejercicio es asegurarse de que está ejecutando el programa que cree que está ejecutando.) Y despues, ejecute `prim_2.py` una vez mas.


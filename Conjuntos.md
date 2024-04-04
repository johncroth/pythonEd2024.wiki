## Lists

A variable can be assigned a list of values instead of individual values; we just put the items inside square brackets `[]`.
Copy, paste, and execute the following as `conjuntos_a.py`:

```python
cosas = [ "Comer", "Programar", "Lavar", "Dormir" ]

print( "Hoy dia, vamos a: ", cosas )

print( "Cosas para hacer:" )
for i in cosas:
    print( "-->", i )
```
Notice something new: the `for i in` loop looks familiar, but here the list is playing the role of the `range` we used before,
and the loop variable `i` takes the value of the items in the list successively.

### Individual items

If you want to use the third item in a list, you can get it like this. (Add these lines to `conjuntos_a.py`)

```python
tercera_cosa = cosas[2]
print( "La tercera cosa para hacer es", tercera_cosa )
```
Why `2` and not `3`? Because item `0` is the first item in the list. Add the following line and execute the program
to see this.
```python
print( "La primera cosa es", cosas[0] )
```

### Length

To find the length of a list, use the "built-in function" `len(x)` like this:

```python
numero_de_cosas = len(cosas)
print( "Hay", numero_de_cosas, "cosas para hacer" )
```

### Building lists one item at a time

Save and execute the following program in `conjuntos_b.py`:

```python
from random import randint

numeros = []
for i in range(0,10):
    numeros.append(randint(100))
    print("En paso", i, "tenemos", numeros)

print("Finalmente, tenemos:", numeros)
```
The English word `append` translates to "adjuntar". So, this program adds an random number to the end of the empty list `numeros` 
10 times in succession.


# Ejercicios

1. *Spam.* Save and execute the following in the file `conjuntos_1.py`:

   ```python
   correos = ["george@aol.com", "nadie@example.com", "wilmer@juno.com", "dolores@hotmail.com"]

   for email in correos:
       print("Querido(a)", email )
       print("Gracias por utilizar nuestras aplicaciones gratuitas y permitirnos")
       print("bombardearlo con anuncios. Atentamente, nosotros.")
       print("----")
    ```

    A. Add a new email address, in the second position in the list, to the list of emails.

    B. Add the line `print( "Correo electronico numero diez es", correos[10])` at the end of the program. What happens and why?

2. In `conjuntos_2.py` copy and execute the following code. Step by step, correct the following program, 
which is intended to print "Miguel," "Valentina", "Carlos", and then the whole list in alphabetical order.
```python
mi_lista_negra = [[
    "Alejandro", "maria", "Diego",, "Gabriela",
    "Carlos", Lucia, "Juan", "Sofia," "Miguel", "Valentina"
]

print( mi_lista_negra[-1] )
print( mi_lista_negra[len(mi_lista_negra)]
print( mi_lista_negra(4) )
print( mi_lista_negra.sorted )
```

3. Escriba un juego de adivinación simple en el archivo `conjuntos_2.py` comenzando con el siguiente código.
    ```python
    respuestas = [
      "Sí, definitivamente.",
      "No, de ninguna manera.",
      "Quizás",
      "No puedo predecirlo en este momento.",
      "No cuentes con ello.",
      "No lo veo bien.",
      "No hay duda al respecto.",
      "No hay posibilidad."l
    ]
    ```
    A. First, add a line that prints out an item chosen at random the list. Remember to include `from random import randint`
and use `randint(0,7)` to choose a response at random.

    B. Next, add a line before that point that uses `input()` that invites the use to ask any question about the future. 

    C. Modify the program to repeat this 4 times, and then print "Hemos terminado."

    D. Finally remove the last 3 responses from the `respuestas` list. Try the program a few times, and identify the problem.

4. A. Write a program in `conjuntos_4.py` that prints out list of random numbers between 0 and 100. The length of this list should be a random number between 5 and 10.

   B. Next, modify the program so that it prints out 5 such lists of random numbers of random lengths.

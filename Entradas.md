Python incluye una función simple `input()` que mostrará un mensaje y luego registrará lo que el usuario escribe, hasta que se presione la tecla `Enter`. Luego *devolverá* lo que el usuario escribió, para que podamos almacenarlo en una variable para usarlo más adelante.

```python
nombre_del_usuario = input("Entra tu nombre: ")
print( "Hola,", nombre_del_usuario, "Buenas tardes" )
```
Copie, pegue, guarde y ejecute este programa en `entrada_a.py`. Haga clic en el cuadro de la consola, escriba su nombre, presione `Enter` y observe la linea impresado después. Intente escribir otras cosas al lado de su nombre.

La primera línea del programa le dice a Python que recopile una línea de entrada de "la consola" y la almacene en la variable llamada (como yo elegí) `nombre_del_usuario`. (Recuarde podemos usar el nombre que elegimos para referirnos a cualquier valor que el uso haya ingresado.) Despues, el programa utiliza esta "cadena" (es decir, un trozo de texto) para imprimir un mesaje. 

La diferencia aquí es que el texto que usamos en el mensaje no se conoce antes de ejecutar el programa.

Podemos pedir dos entradas del usuario, tambien. Guarde y ejecute el programa siguiente en el archivo `entrada_b.py`:
```python
nombre_del_usuario = input( "Tu nombre, por favor:" )
nombre_del_amigo = input( "El nombre de un amigo, por favor:" )

print( nombre_del_amigo, "es un amigo de", nombre_del_usuario )
```

## Ejercicios

1. Create a program in a file `entrada_1.py` that first asks the user to enter their name, and then asks the user to enter their DNI. With this information, the program should print out the following: 
    ```
    Yo, Juan Rojo, identificado con DNI peruano número 000000000,
    Declaro solemnemente que no planeo nada bueno.

    Atentamente, Juan Rojo.
    ```
(Of course, the name and number in the output will be what was entered by the user.)

2. Save the following program in the file `entrada_2.py`, run it, and correct all the errors.
(One of the errors, which Python will not catch, is that we should use the user's favorite
color, but the program always prints "moradas.")
to is that This is a little more difficult that usual, because 
    ```python
    color = input( "¿Cuál es tu color favorito?" )
    verdura = input()
    print( Cual es tu vegetal favorito )
    print "Supongo que prefieres que tus", verdura, "sean moradas."
    ```

3. The program below is "correct," but it does not really do what we might expect. Save this program as `entrada_3.py` and run it a few times with different inputs, then explain what maybe confusing.
```python
numero_a = input( "Entra un numero: " )
numero_b = input( "Entra un otra numero: " )
total = numero_a + numero_b
print( "La suma de ellos es ", total )
```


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

1. Crea un programa en un archivo llamado `entrada_1.py` que primero solicite al usuario que ingrese su nombre y luego le pida al usuario que ingrese su DNI. Con esta información, el programa deberá imprimir lo siguiente:
    ```
    Yo, Juan Rojo, identificado con DNI peruano número 000000000,
    Declaro solemnemente que no planeo nada bueno.

    Atentamente, Juan Rojo.
    ```
(Por supuesto, el nombre y número en el resultado serán los que fueron ingresados por el usuario.)

2. Guarde el siguiente programa en el archivo `entrada_2.py`, ejecútelo y corrija todos los errores. (Uno de los errores, que Python no detectará, es que deberíamos usar el color favorito del usuario, pero el programa siempre imprime "moradas").
    ```python
    color_favorito = input( "¿Cuál es tu color favorito?" )
    vegetal_favorito = input()
    print( Cual es tu vegetal favorito )
    print "Supongo que prefieres que tus", vegetal_favorito, "sean moradas."
    ```

3. El programa de abajo es "correcto", pero realmente no hace lo que podríamos esperar. Guarde este programa como entrada_3.py y ejecútelo algunas veces con diferentes entradas, luego explique qué puede ser confuso.
```python
numero_a = input( "Entra un numero: " )
numero_b = input( "Entra un otra numero: " )
total = numero_a + numero_b
print( "La suma de ellos es ", total )
```

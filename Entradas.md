Python incluye una función simple `input()` que mostrará un mensaje y luego registrará lo que el usuario escribe, hasta que se presione la tecla `Enter`. Luego *devolverá* lo que el usuario escribió, para que podamos almacenarlo en una variable para usarlo más adelante.

```python
nombre_entrado = input("Entra tu nombre: ")
print( "Hola" )
print( nombre_entrado )
print( "Buenas tardes" )
```
Copie, pegue, guarde y ejecute este programa en `entrada_a.py`. Haga clic en el cuadro de la consola, escriba su nombre, presione Intro y observe las 3 líneas impresas después. Intente escribir otras cosas al lado de su nombre.

La primera línea del programa le dice a Python que recopile una línea de entrada y la almacene en la variable llamada `nombre_entrado`. Elegí ese nombre porque tiene sentido, pero cualquier nombre para la variable serviría. Podemos usar el nombre que elegimos para referirnos a cualquier valor que el uso haya ingresado.

Lo que se almacenará en `nombre_entrado` es una "cadena", es decir una secuencia de letras, números o símbolos individuales del teclado. De hecho, hemos estado usando "cadenas" todo el tiempo con nuestras declaraciones "imprimir", sin que yo explique nada.

Estas "cadenas" pueden manipularse y combinarse de diversas formas que vamos encontrando poco a poco. Por ahora, debemos tener en cuenta que podemos crear otra cadena agregando cadenas junto con el signo `+`. Cambie el programa anterior al siguiente.
```python
nombre = input( "Entra tu nombre" )
mensaje = "Hola " + nombre + ", buenas tardes."
print( mensaje )
```
Guarde el programa anterior en el archivo `entradas_b.py` y ejecútelo para ver una sola línea con el nombre que ingresó impreso en la consola, después de haber ingresado su nombre. ¿Qué está sucediendo? La primera línea recopila la entrada y almacena la cadena en la variable `nombre` para que podamos consultarla más tarde. La segunda línea construye una nueva cadena combinando otras 3 cadenas ("Hola", el valor de `nombre_entrado` y "buenas tardes") y almacena el resultado en una variable llamada `mensaje`. La siguiente línea imprime lo que almacenamos en la variable `mensaje`.

Añade estas líneas a `entradas_b.py`.
```python
segundo_mensaje = "Hasta luego, " + nombre
print( segundo_mensaje )
```
¿Qué piensas tú que sucederá? Decide por ti mismo, ejecuta el programa y descúbrelo.

## Ejercicios

1. Write a program `entrada_1.py` that first asks the user to enter their name, and then asks the users to enter the number of their DNI. With this, the program should print out the following: 
```
I, Juan Rojo, identified by Peruvial DNI number 000000000, 
do solemnly declare that I am up to no good. 

Sincerely, Juan Rojo.
```
(Of course, the name and number will be what was entered by the user.)

2. The behavior of the program `entrada_2.py` below might be a little confusing. Save this program as `entrada_4.py` and run it a few times with different inputs, Explain what is happening what is a possible source of the confusion.
```python
numero_a = input( "Entra un numero: " )
numero_b = input( "Entra un otra numero: " )
total = numero_a + numero_b
print( "a + b es", total )
```


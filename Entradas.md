Python includes a simple function `input()` that will display a message, and then record what the user types, until the `Enter` key is pressed. It will then *return* what the user typed, so we can store it in a variable to use later.

```python
nombre_entrado = input("Entra tu nombre: ")
print( "Hola" )
print( nombre_entrado )
print( "Buenas tardes" )
```
Copy, paste, save and run this program in `entrada_a.py`. Click in the console box, type your name, and press enter, and notice the 3 lines printed out afterward. Try typing other things beside your name.

The first line of the program tells the Python to gather a line of input, and store that line in the variable called `nombre_entrado`. I chose that name because it makes sense, but any name for the variable would do. We can use the name we chose to refer to whatever value the use entered. 

What will be stored in `nombre_entrado` is a "string," that is to say a sequence of individual letters, numbers, or symbols from the keybord. In fact, we have been using "strings" all along with our `print` statements, without me explaining anything. 

These "strings" can be manipulated and combined in various ways which we encounter little by little. For now, we need to note that we can create another string by appending strings together with the `+` sign. Change the program above to the following
```python
nombre = input( "Entra tu nombre" )
mensaje = "Hola " + nombre + ", buenas tardes."
print( mensaje )
```
Save the program above in the file `entradas_b.py` and run it to see a single line with the name you entered printed in the console, after you have entered your name. What's going on? The first line gathers input and stores the string in the variable `nombre` so we can refer to it later. The second line constructs a new string by combining 3 other strings together ("Hola", the value of `nombre_entrado`, and "buenas tardes") together and stores the result in a variable called `mensaje`. The next line prints out that thing we stored in the variable `mensaje`.

Add these lines to `entradas_b.py`.
```python
segundo_mensaje = "Hasta luego, " + nombre
print( segundo_mensaje )
```
What do you think will happen? Decide for yourself, the run the program and find out.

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


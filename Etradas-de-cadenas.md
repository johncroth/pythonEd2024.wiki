The `input()` function will display a message, and then wait until the `Enter` key is pressed. It will then *return* what the user typed, so we can store it in a variable to use later. This is called the *return value* of the function.

```python
nombre = input("Entra tu nombre:")
print( "Hola" )
print( nombre )
print( "Buenas tardes" )
```
Copy, paste, save and run this program in `entrada_a.py`. (You will have to click in the console box to type in your name.)

The variable `nombre` will contains a "string," that is to say a list of characters. In fact, we have been using string constants with our `print` statements, and I didn't need to explaining anything. Such "strings" can be manipulated in various ways, which we will learn about soon enough. For now, we need to note that we can create another string by appending strings together with the `+` sign.

```python
nombre = input( "Entra tu nombre" )
mensaje = "Hola " + nombre + ", buenas tardes."
print( mensaje )
```
Save this program above in `entradas_b.py` and run it to see `Hola [la entrada], buenas tardes` printed in the console after you enter your name. Note that I put the spaces and punctuation marks just so, nothing happened automatically.

# Ejercicios

1. Input last and first names, then display the hello message, or the declaration jurada.

2. (a) A game that asks the user to wait 5 seconds and evaluates.
   (b) The rhythm game from the old repetition and time.

3. Print statement with 3 arguments instead of string concatenation by changing the first program.

4. The program below might be a little confusing. Save this program as `entrada_4.py` and run it a few times with different inputs, Explain what is happening what is a possible source of the confusion.
```python
numero_a = input( "Entra un numero: " )
numero_b = input( "Entra un otra numero: " )
total = numero_a + numero_b
print( "a + b es", total )
```








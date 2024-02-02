There are a couple of more things to discuss with the `for i in range(0,5):` construct.

## The loop variable

The `i` in `for i in range(0,5):` is called the *loop variable.* You already explored this a little in the exercises. Python stores the current value in the `range` in this *variable.* The first time the program enters the loop, the computer stores first value in the `range(0,5)` (which is `0`) in a particular place in the computer's "memory:" the name `i` refers to that place. The next time around the loop, Python puts the second value in the `range` (which is `1`) in the same place, so the place that `i` points now contains that value. (A little more informally, we say tings like "We set the value of `i` is (or is set to) 1".) And so on for the other passes through the loop.

This is only our first meeting with a *variable* and soon we will be using them in other ways. The `print` function can show us the values of a variable, as well as the quoted messages we used earlier. Save the following program in `otra_vez_a.py` and run it and look at the output:

```python
for i in range(0,5):
    print( "Vez numero: " )
    print( i ) 
```

We can neaten this up a little bit. The `print` function can take both messages and variables and combine them on the same line, as long as we separate the parts with commas, like this:
```python
for i in range(0,5):
    print( "Vez numero", i, "en proceso" )
```
Change `otra_vez_a.py` to this form (paying close attention to the punctuation) and run it again, correcting any errors. You'll see:
```
Vez numero 0 en processo
Vez numero 1 en processo
Vez numero 2 en processo
Vez numero 3 en processo
Vez numero 4 en processo
```

## Variable names are your choice

Why the letter `i` in `for i in range(0,5):` and not some other letter? Well, there is nothing special about the letter `i` except it is the one I chose. The following is works exactly the same:
 ```python
for j in range(0,5):
    print( "Vez numero", j, "en proceso" )
```
And also equivalently:
```python
for numero_de_iteracion in range(0,5):
    print( "Vez numero", numero_de_iteracion, "en proceso" )
```
We give the "loop variable" its name in the `for ... in` construct, and then that is the name that we must use inside
the loop. It is very normal to use `i` or `j` or `k` as the name of the loop variable, but one can choose any letter or combination of letters (including the underscore `_`), but not other punctuation or spaces. The name is up to you...but then you must stick with your choice. 

## Different ranges

As you have seen in an earlier exercise the `range` can be between any two integers, and the loop variable will take on the 
respective values. The values start with the first value given to `range`, and continue to, but not including, the last 
value.

Exercises:

1. Save the program below as `otra_vez_1.py` exactly as above. Run the program. Correct the 4 errors one by one, re-running the program after each correction.
```python
for num_concursante in range(1,4):
    print( "Hola concursante numero", num_concursante )
        print( "Como se llama?" )
 
 print( "Bienvenidos a todos nuestros concursantes" )
```

2.  A. Copy the completed program above as `otra_vez_2.py` and change the name of the loop variable to `persona`. Make sure the program runs just as before!

    B. Change the message from "Hola concursante numero X" to "Jugador X el execelente." (Of course, I use `X` to stand for the number
of the player.

3. Nested loops. Usually we can choose the name of the loop variable freely, but when we have one loop inside of another, we should use different names, Save the program below to `otra_vez_3.py` and run it. (Notice our code block here includes another loop with its own code block. Not a problem; we call these the outer and inner loops in this case.)
    ```python
    for i in range( 10, 15 ):
       print( "El valor exterior es", i )
       for j in range( 0, 3 ):
           print( "El valor exterior es", i, "y el interior es", j)
    ```

    A. This program prints out two types of lines, one shorter than the other. How many lines of each type does the program print?

    B. What happens if you change the name of the loop variable in the inner loop from `j` to `i`, in conflict with the outer loop? (Remember, you  must replace `j` with `i` in two places.) Does the program run? Does it produce the same number of messages of each type? Is the output the same?

    C. Describe the disadvantage to using `i` in both loops?

4. Save and run the following program in `otra_vez_4.py`
    ```python
    for num in range(6, 11):
        print( "Ahora la variable de bucle es", num )
    ```
    Now run it, replacing the range with the following ranges one by one. Each time, read the output, and interpret what you see.

    A. `range(113, 119)`

    B. `range(1000001, 1000005)`

    C. `range(15, 5)`

    D. `range(0, 13, 3)`

    E. `range(20, 26, 2)`

    F. `range(15, 5, -1)`

    G. `range(5, 15, -1)`

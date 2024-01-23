There are a couple of more things to discuss with the `for i in range(0,5):` construct.

## The loop variable

What is the role of the `i` in `for i in range(0,5):`? You already explored this a little in the exercises. We call `i` the *loop variable.* The first time the program enters the loop, the computer stores first value in the `range` (that is, `0`) in...a place. Where? I don't know exactly, but `i` refers to the value stored in that place. The next time around the loop, Python puts the second value in the `range` (which is `1`) in the same place, so now `i` refers to that value. (To talk about this, we say things like "The value of `i` is (or is set to) 1".) And so on for the other loops through the loop.

This is only our first meeting with *variables* and we will use them in a different ways soon. The `print` function can show us the values of print use of variable, as well as the quoted messages we used earlier. Save the following program in `otra_vez_a.py` and run it and look at the output:

```python
for i in range(0,5):
    print( "Vez numero: " )
    print( i ) 
```

In fact, the `print` function can take both messages and variables at the same time, like this:
```python
for i in range(0,5):
    print( "Vez numero", i, "en proceso" )
```
Change `otra_vez_a.py` to this form, and run it again, correcting any errors. You'll see:
```
Vez numero 0 en processo
Vez numero 1 en processo
Vez numero 2 en processo
Vez numero 3 en processo
Vez numero 4 en processo
```

## Variable names are your choice

You might be surprised, or maybe not, that there is nothing special about the letter `i` there. You can try the following and see it works
exactly the same:
 ```python
for j in range(0,5):
    print( "Vez numero", j, "en proceso" )
```
And even
```python
for numero_de_iteracion in range(0,5):
    print( "Vez numero", numero_de_iteracion, "en proceso" )
```
But pay close attention: I choose the "loop variable" a name in the `for ... in` construct, and then that is the name that I must use inside
it. It is very normal to use `i` or `j` or `k` as the name of the loop variable, but it is your choice. But then you must stick with your choice. 

## Different ranges

As you have seen in an earlier exercise the `range` can be between any two integers, and the loop variable will take on the 
respective values. The values start with the first value given to `range`, and continue to, but not including, the last 
value.

Exercises:

1. Save the program below as `otra_vez_1.py` exactly as above. Run the program. Correct the 4 errors one by one, re-running the program after each correction.
```python
for num_concursante in range(1,4):
    print( "Hola concursante numero", i )
        print( "Como se llama?" )
 
 print( "Bienvenidos a todos nuestros concursantes" )
```

2.  A. Copy the completed program above as `otra_vez_2.py` and change the name of the loop variable to `persona`. Make sure the program runs just as before!

    B. Change the message from "Hola concursante numero X" to "Hola jugador X el execelente" where X is the value of the loop variable.

3. Nested loops. One example where the name of the loop variable becomes important is when a loop is inside of another loop. Save the
program below to `otra_vez_3.py` and run it.
    ```python
    for i in range( 10, 15 ):
       print( "El valor exterior es", i )
       for j in range( 0, 3 ):
           print( "El valor exterior es", i, "y el interior es", j)
    ```

    A. How many lines does this program print out in total? How many lines of each type?

    B. What happens if you change the name of the variable in the inner loop from `j` to `i`, in conflict with the outer loop? Remember, you 
must replace `j` with `i` in  two places. Does the program run? Does it produce the same number of messages of each type? Is the output the same?

    C. Why does almost every professional think it is bad to use the same loop variable in both loops, as in part B?

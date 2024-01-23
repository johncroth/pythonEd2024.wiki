There are a couple of more things to discuss with the `for i in range(0,5):` construct.

## The counter variable

What is the role of the `i` in `for i in range(0,5):`? You already explored this a little We could call `i` is the *loop variable.* The first time the program enters the loop, the computer stores first value (that is, `0`) in the `range` in...a place. Where? I don't know exactly, but `i` refers to the value stored in that place. The next time around the loop, Python puts the second value in the `range` (which is `1`) in the same place, so now `i` refers to that value. (To talk about this, we say things like "The value of `i` is now 1".) And so on for the other loops through the loop.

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
it. It is very normal to use `i` or `j` or `k` as the name of the loop variable, but it is your choice...but then you must stick with your choice. 

## Different ranges

As you have seen in an earlier exercise the `range` can be between any two integers, and the loop variable will take on the 
respective values. The values start with the first value given to `range`, and continue to, but not including, the last 
value.

Exercises:

* change of variable name
* Nested loops 
* ranges starting away from zero, and going backwards
* practice printing readable lines with variables.


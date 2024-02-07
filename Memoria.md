When you buy a computer it comes with a certain amount of RAM, or memory. Python provides a simple
way to store things in this memory--while your program is running--and read them out again.

To put something in memory, you create a name for a *variable* and store a value in it. For example,
save and run the following program in `memoria_a.py`:
```python
nombre_del_producto = "Mangos"
precio = 10
print( "El nombre del producto es", nombre_de_producto, "y el precio es", precio)
```
Here, `nombre_del_producto` is a name that refers to a certain location in the computer's memory, and 
you can store whatever value you like in this location. The first line stores a *string* (of letters) "Mangos" in 
this location. Likewise, `precio` is a name that refers to a
certain, different location in the computers memory. The second line store the value `10` in this location.

The third line prints a message, but in doing so looks up the values that were stored in these locations. We
can see this a bit more clearly if we change the values:
```python
nombre_del_producto = "Mangos"
precio = 10
print( "El nombre del producto es", nombre_de_producto, "y el precio es", precio)
nombre_del_producto = "Chirimoya"
precio = 12
print( "El nombre del producto es", nombre_de_producto, "y el precio es", precio)
```
You'll see:
```
El nombre del producto es Mangos y el precio es 10
El nombre del producto es Chrimioya y el precio es 12
```
The lines that the program prints are different, even though the two `print` statements are identical,
because the `print` statement looks up the values store in the computer's memory. Lines 4 and 5
change the values of the variables--that is to say, they put new values in place of the old ones
stored in those locations in memory.

**Review of Loop Variables

We've already seen one variable in earlier lessons: the *loop variable,* as in this program
(save and run as `memoria_b.py`)
```python
for i in range(0,5):
    print( i )
```
As before, `i` refers to a certain unique location in memory, the `for` loop successively
stores different values in this location every time it runs, and each time `print` statement reads
the value store in location `i` and prints it out.

Remember, the name of the loop variable is your choice. This is true of all variables! This program
```python
producto = "Mangos"
costo = 10
print( "El nombre del producto es", producto, "y el precio es", costo)
```
is really the same program as the first example above. The names have changed, but the output is
the same because the role of the names is identical. 

As your programs get more complicated, it is important to choose names that signifies the meaning 
of the thing that you are storing in your program, like I have done in these examples. (For a 
loop variable, it is not that important, as long as you are not using the variable outside the loop.)

** Calculations

Python makes basic math easy, and variables are a handy way to break down calculations. 
For example, suppose we are buying 6 apples at 1.5 soles each, 8 oranges at 2 soles each, and 16 bananas at 1/2 sole
each. We can calculate the total cost like this:
```python
manzanas = 1.5 * 6
naranjas = 2 * 8
platanitos = .5 * 16
total = manzanas + platanitos + naranjas
print( "Costo total es", total )
```
The `*` stands for multiplication. The first 3 lines store the cost of each type of item (doing the basic multiplication)
and the 4th line adds up the value stored in these three variables, and stores it in a fourth variable, `total.` 
We print out the value of `total` in the last line.

You can use  `-` for subtraction and `/` for division. Sometimes you need to use parentheses in your calculations, too.
Imagine that we get a 10% discount on our purchase. We can augment our program as follows:
```python
manzanas = 1.5 * 6
naranjas = 2 * 8
platanitos = .5 * 16
total = manzanas + platanitos + naranjas
print( "Costo total sin descuento es", total )
descuento = .1
total = total - total * descuento
print( "Costo total despues descuento es", total )
```
The second to last line is may look a bit strange, but it is very common in all computer languages. Everything on the right side of the `=` sign happens first: Python will read the value of `total`, subtract from it the (same) value of `total` multiplied by 10%, and then store that new value in the same place that we read `total` from. The calculation on the the right side of the `=` sign happens first; the value of `total` is *updated* only afterward.

We can take advantage of this updating to do some unusual calculations. For example, what is the sum of all the numbers between 0 and 5?
Well, it is `5 + 4 + 3 + 2 + 1 + 0` which is, um, 15. (Save and run the following as `memoria_d.py`)
```python
suma = 0
for i in range(0,6):
    suma = suma + i
print( "La suma es ", suma )
```
(Remember `range(0,6)` does not include 6.) More impressive is that we can add up all the numbers between 0 and 100, just
by modifying the range in `memoria_d.py`:
```python
suma = 0
for i in range(0,101):
    suma = suma + i
print( "La suma es ", suma )
```

# Exercises

Topics
* Errors in calculations
* Order of operations and parentheses.
* A basic multistep calculation, such as dividing party expenses 
* String values and operations
* Constants
* Power operator.
* Math package in basic way, such as PI, sqrt. Read math package documentation?


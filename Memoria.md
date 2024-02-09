A computer is made with a certain amount of memory, or RAM. Programs use this memory to do their work while they are running, 
and Python provides a simple way to store things in this memory and read them out again.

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

**Calculations

Python makes basic math easy, and variables are a great way to break down calculations in a clear way.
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
We print out the value of `total` in the last line. With a little practice, you will find it is easier to read and write
the program than the plain language explanation of the calculation.

You can also use  `-` for subtraction and `/` for division. Sometimes you need to use parentheses in your calculations, too.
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

1. You bought snacks for a meeting of 12 people: 2/3 kg of mana for 10 soles/kg, one package of chulpi for 11 soles, 3 cakes for 7 soles each,
and 12 bottles of soda for 1.5 soles each. Write a program `memoria_1.py` that print calculates and prints out the total cost of the snacks and also the cost per person. You program must use meaningful variable names so it is easy to understand, and the messages that the program prints out must be easy to read, not just numbers with no context.

2. Copy and paste the following code into a new file `memoria_2.py` (which is roughyl intended to convert an age in 
years to an age in days) and run it.
    ```python
    nombres = "Lionel Andrés"
    apellidos "Messi Cuccittini"
    edad = 37

    nombre_completo = nombres + " " + apellidos
    edad_en_dias = 365 x edad

    print( nombre_completo, "ha vivido mas que" edad_en_dias, "dias" )
    ```
    A. One-by-one, find and correct the 3 errors in the program.

    B. By reading the program and the output, explain briefly what the line `nombre_completo = nombres + " " + apellidos` does. 

3. Loan amortization. When someone borrows money (For example 100000 soles) there is an agreement that the lender will
receive interest (for example 4% annualy, accruing every month) and the borrower will pay a fixed amount (for example,
2000 soles) every month. Each month the balance of the loan decreases a certain amount. The following program does this 
computation. Save it as `memoria_3.py` and run it, then answer the following questions and make the requested modifications.

    ```python
    prestado = 100000
    pagado_mensual = 2000
    tasa_anual = .04
    tasa_mensual = tasa_anual / 12

    saldo = prestado

    for i in range(1,13):
        saldo = saldo + saldo * tasa_mensual - pagado_mensual
        print( "Despues mes", i, "el saldo es", saldo )
    ```
    A. Confirm by a direct calculation that the first 2 amounts of the output are correct. That is, from the original balance, add `.04 / 12 = .0033` percent of the balance and subtract the monthly payment of 2000 soles. Then, repeat this with the new balance.

    B. What is the balance after 1 year (that is, 12 months)?

    C. Modify the program to show the balance after 2 years. Is the loan completely paid off after 2 years?

    D. Modify the program to show the balance after 5 years. Is the loan completely paid off after this amount to time? 

    E. After exactly how many months is loan completely paid off? (The final payment is usually less than the monthly payment; how
does this show up in the output?)

    F. Suppose now the monthly payment was 2400 instead of 2000. Modify the program to reflect this difference, and run it. 
After how many months is the loan paid off? 

    G. Still using a monthly payment of 2400, what if the rate of interest were 3 percent instead of 4 percent? 
After how many months is the load paid off?

    H. What if there was no interest (that is, a rate of 0 percent.) After how many months is the loan paid off? There is a simple explanation of the answer in this case: what is it?

    I. In parts B, C, and D, we needed to modify the number of months for the program to output. That is easy enough, but the part that we 
had to change was buried a bit deep in the program, in the `range` expression. Change the program to make this process easier, as follows. Introduce a variable `numero_meses` in the first few lines of the program to store the number of months to compute. 
Then use this variable name in the `range` loop. Run the program to confirm your change.

5. Compound interest. If you put 10000 in a bank account that pays 4% simple interest, your balance at the end of one year
will be `10000 + .04 * 10000 = 10400`. 

    A. What will the balance be after 2 years, assuming you neither add nor remove any money except for the interest
that has accumulated. Just do this calculation on paper. (The answer is 10816. Why is is more than 10800?) What will the balance be after 3 years? Again, just calculate on paper.

    B. Write a Python program in `memoria_5.py` that calculates and prints the balance of the account after 1, 2, and 3 years. Do
this by storing the original value in a variable named `saldo` and updating the value with `saldo = saldo + ???` where ??? is
a simple expression based on your calculation in part A.

6. Compound interest with a loop. In `memoria_6.py`, save the code below. Then correct the program to compute compound interest
as in the previous problem, for 5 years. Check that it agrees with your answer above for the first 3 years. Then, modify it to compute the interest for 10 years. Finally, modify it to use a rate of 5% in instead of 4%.
    ```python
    saldo = 10000
    tasa = .04

    for i in range(0,5):
        saldo = saldo + 0 # Corrige esta linea
        print("Despues", i, "años, el saldo es", saldo)
    ```

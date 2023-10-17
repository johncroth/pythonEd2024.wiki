If I am dealing with more than 2 or 3 numbers, I prefer to use Python (or something similar) rather than a calculator.

Here's a calculation in Python; copy and save it to "calc_a.py", then run it.
```python
total = 15 + 13 + (20 * 2.5 + 40 + .5 * 60 + 3 * 10 ) * .9 
print(total)
```
In this program we have a *variable* `total` which stores the result of the calculation. We the use `print(total)` to print the result to the console, which is `163.0`

Variables with good names are really helpful in getting a calculation right. The calculation above is actually what I spent on a party:
* 15 soles for a table cloth and banners
* 13 soles to rent tables and chairs.
* 20 ice cream bars for 2.5 soles each
* A pack of gaseosas for 40 soles.
* 60 packages of comote chips, 50c each.
* 3 large bags of mana.
* And, I received a 10 percent discount on the food. 

It can be useful to store all these things in a variable. The program can look like this:
```python
mantel_y_banderas = 15
mesas_y_sillas = 13
cada_helado = 2.5
numero_de_helados = 20
gaseosas = 40
cada_chips = .5
numero_chips = 60
mana = 3 * 10
discuenta = .9

total_comida = cada_helado * numero_de_helados + gaseosas + cada_chips * numero_chips + mana
total_comida = discuenta * total_comida
total = mantel_y_banderas + mesas_y_sillas + total_comida

print( total )
```
The results is the same, `163`. However this is better. For example, if the price of ice cream is actually 3 soles instead of 2.5, it is clear what I need to change. Equally, it is clear where I am applying the discount I receive for my large purchase of sugary snacks.

Notice the line where I change the value of `total_comida` when applying the discount. The old value gets replaced by the new one at this moment. 

Python lets you use whole numbers or decimals, addition and subtraction (`+` and `-`), 
multiplication and division (`*` and `/`), and parentheses for indicating what operations come first.

Python lets you use just about group of characters that starts with a letter for a variable name. However, you should try to make your names sensible to the reader of the program, only use lower case letters, and use `_` if you want to use a name with more than one word, as above. Your editor will gently point out when you fail to follow this convention. Points of style like this (and using file names like that) are very important when you are working with other people.

# Ejercicios

1. Another shopping cart to build a table, with incremental changes.

* Door for table top, 200 soles
* 2 2x6 rails, 6 feet long. 
* 4 2x6 side rails, 2 feet long
* 4 2x4 legs, 3 feet long.
* 6 screws to attach legs to rails.
* 4 dowels and 4 screws per leg to attach to side rails.


2. Squares and square roots, pythag.




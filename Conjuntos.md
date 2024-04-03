## Lists

A variable can be assigned a list of values instead of individual values; we just put the items inside square brackets `[]`.
Copy, paste, and execute the following as `reunion_a.py`:

```python
cosas = [ "Comer", "Programar", "Lavar", "Dormir" ]

print( "Hoy dia, vamos a: ", cosas )

print( "Cosas para hacer:" )
for i in cosas_para_hacer:
    print( "-->", i )
```
Notice something new: the `for i in` loop looks familiar, but here the list is playing the role of the `range` we used before,
and the loop variable `i` takes the value of the items in the list successively.

### Individual items

If you want to use the third item in a list, you can get it like this. (Add these lines to `reunion_a.py`)

```python
tercera_cosa = cosas[2]
print( "La tercera cosa para hacer es", tercera_cosa )
```
Why `2` and not `3`? Because item `0` is the first item in the list. Add the following line:
```python
print( "La primera cosa es", cosas[0] )

### Length

To find the length of a list, use the "built-in function" `len(x)` like this:

```python
numero_de_cosas = len(cosas)
print( "Hay", numero_de_cosas, "cosas para hacer" )
```

### Building lists one item at a time

Save and execute the following program in `reunion_b.py`:

```python
from random import randint

numeros = []
for i in range(0,10):
    numeros.append(randint(100))
    print("En paso", i, "tenemos", numeros)

print("Finalmente, tenemos:", numeros)
```
The English word `append` translates to "adjuntar". So, this program adds an random number to the end of the empty list `numeros` 
10 times in succession.
```


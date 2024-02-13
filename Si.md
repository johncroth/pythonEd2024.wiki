Programs need to alter their behavior based on user inputs. Python does this with the
`if...else` construction. Save and run the first below example in `si_a.py`. Try
it with various passwords, including "python."

```python
entrada = input("Introduce la contraseña: ")
if entrada == "python":
   print( "Correcto, continua.")
else:
   print( entrada, "is incorrecto, chau." )
```
(The translation from English to Spanish of "if...else" would be "si ... o si no.") The tricky thing
to see in the code is the double equal sign `==`. The program looks up the value stored
in the variable `entrada` and asks if it has the value `python`; if it does, the 
code block after the `if` is run; if not, the block under the `else` is run.

The double equal sign `==` makes a comparison; it has nothing in common with the single equal sign `=` 
we have been using to give values to variables. Well, nothing except for the fact that they look 
very similar; this is a common error, so watch out.

## Comparisons with numbers

Save this as `si_b.py` and run it several times.
```python
total_small = 0
for i in range(0,1000):
    x = random()
    if x < .5:
        total_small = total_small + 1
print( total_small, "of 1000 were less than .5")
```
Remember, `random()` returns a number between 0 and 1. We check if this number is less than `.5`, and 
if so, we add one to the value of `total_small.` We expect roughly, but not exactly, half of the random
numbers will be less than .5.

You can use `<` and `>` for "less than" and "greater than", as well as `<=` and `>=` for "less than or equal to" and "greater than or equal to". You can use `==` as well, although that makes more sense 
for integers. Also note that `!=` stands for "not equals." 

# Ejercicios

1. Find and correct the errors.
`python
contraseña == "foo"
entrada = input("Introduce la contraseña: ")
if entrada = contraseña:
   print( "Correcto, continua.")
else
   print( entrada, "is incorrecto, chau." )

2. Write a program in the file `si_2.py` that counts the number of times in 1000 that `randint(0,10)` returns `2`

3. Write a program in the file `si_3.py` that counts the number of times in 1000000 that `randint(0,10) is less than or equal to `3`

4. A. Save the program below to `si_4.py`, run it, and correct the errors one by one.
    ```python
    nombres = [ "Alicia", "Benjamin", "Carlos", "Diana", "Elvis" ]
    edads = 17, 23, 16, 24, 18
    ciudades = [ "Calca", "Lamay", Lamay, "Calca", "Calca" ]


    num_personas = len(nombres)
    for i in range(0, num_personas):
        if edads[i] >= 18:
            print(nombres[i], "puede votar en", ciudades[i])
    ```

    B. The program contains the names of 5 people, and their respective ages, and cities, and prints
out those who are old enough to vote. Add two people to the program, who both live in Calca, and give 
them ages so that one can vote and the other can not.

    C. Change the program to output only the names of people in the list who can vote in Calca.

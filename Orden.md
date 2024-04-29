
Muy a menudo, una lista representará datos recopilados de alguna fuente y querrá analizar estos datos.
Para hacerlo, a menudo necesitamos ordenar los elementos de la lista.

## Listas ordenadas

La función `sorted` ("ordenado") crea una nueva lista con los mismos elementos en un orden diferente. Add
the following lines to `orden_a.py` and run it and note the output.
```python
datos = [2,8,3.5,14,2]
datos_en_orden = sorted(datos)
print("Original", datos)
print("Ordenado", datos_en_orden)
```

## Statistics

Save the following program in `orden_b.py`. This program throws 5 dice and adds the values togther; this is
a number between 5 and 30. It repeats this 1000 times, putting each total a list.

```python
from random import randint 

totals = []
for i in range(0,1000):
    total = 0
    for j in range( 0, 5 ):
        total = total + randint(1,6)
    totals.append(total)

print("Tengo", len(totals), "resultos")
```

We could print out the list of totals, but we would just see long list of numbers. Instead, to understand
what is going on, we sort the list, and ask some questions about that. Add the following:
```python
print("El mas pequeño es", en_orden[0])
print("El mas grande es", en_orden[999])
print("El mediano es", en_orden[500])
```
Because the list is sorted, we know the smallest and largest values are in the first and last entries of the list.
The "median" is not the average, but we know 500 of the values are smaller and the other
half 500 larger than the value in `en_orden[500]`.

Run the program a few times. Note that even in 1000 roles we do not always see a total of "5" or of "30", 
meaning 5 ones and 5 sixes are still rare. These "statistics" on the trial, are ways of describing the
large set of numbers. We explore this a little more in the exercise below.

# Ejercicios

1. Copy and save the program in `orden_b.py` in a new files called `orden_1.py`, so we can make some
modifications.
    A. Modify the program to throw the dice 10000 times instead of 1000. Run it a few times, and make
sure you believe the results. In 10000 throws, we should get a 5 and a 30 almost every time, right?

    B. Modify the program to throw the dice 100 times instead of 1000 or 10000.

    C. You have noticed that you have to change the indexes to compute the maximum and median when
you change the number of trials. Change the program to compute these automatically.

    D. We have 3 interesting statistics here: minimum value, median (or central) value, maximum value. Another
interesting statistic, sometimes, is the "10th percentile:" 10 percent of the values in a trial are smaller than
this. That is to say, for example, if there are 1000 trials, it is the 100th value in the sorted list. 
Add a line to print the 10th percentile.

    E. Add a line to print the 90th percentile. (For example, if there are 1000 trials, it is the 900th largest value.)


2. En el archivo "orden_2.py", escriba un "juego" que mida la capacidad del usuario para presionar la tecla 
`Enter` en ritmo, pero que ahora le pide al usuario que presione la tecla Intro 10 veces a un ritmo 
constante. Almacene el tiempo transcurrido entre cada par de pulsaciones de teclas en una lista. Cuando termine, 
muestre la lista de tiempos entre pulsaciones, y luego también el menor y el mayor de estos valores. 
Mas o menos como esto:
    ```
    Empujar <Enter> para empezar, y presionane en ritmo 10 veces mas.
    Empujar <Enter> otra vez
    Empujar <Enter> otra vez
    Empujar <Enter> otra vez
    Empujar <Enter> otra vez
    Empujar <Enter> otra vez
    Empujar <Enter> otra vez
    Empujar <Enter> otra vez
    Empujar <Enter> otra vez
    Empujar <Enter> otra vez
    Empujar <Enter> otra vez
    Tus intervales: [0.67185378074646, 0.7783703804016113, 0.8117647171020508, 0.7129857540130615, 0.6942079067230225, 0.6790716648101807,  0.6637749671936035, 0.7210545539855957, 0.7009344100952148, 0.7096066474914551]
    El mas corto era  0.6637749671936035
    El mas largo era  0.8117647171020508
    ```

    (Here is one way to break this into parts. (1) Review exercise 3 in the "Tiempo" section. (2) Write a program that measure the elapsed time and prints out the time, 3 times instead of 10. (2) If necessary, convert this to use a `for` loop. (3) Instead of printing out the times, append the times to a list, and print the list out at the end. (4) Increase the range in the loop to 10. (5) Compute the statistics by printing out the first and last elements of the sorted list.)

3. The following program almost puts the list in alphabetical order, but not quite. Fix it so it works better, but 
what do you think the issue is?
    ```python
    mi_lista_negra = [
        "Alejandro", "maria", "Diego", "Gabriela",
        "Carlos", "Lucia", "Juan", "Sofia", "Miguel", "Valentina"
    ]
    en_orden = sorted( mi_lista_negra )
    print(en_orden)
    ```

***    

> ![punchcardsorter (Phone)](https://github.com/johncroth/pythonEd2024/assets/122372203/4c3087fe-2654-40f6-b1d5-48882650497d)
> ![punchcard](https://github.com/johncroth/pythonEd2024/assets/122372203/20d36008-14b9-44c1-b3f8-620a72c24bc0)

> Poner un conjunto de cosas en un orden determinado era un problema importante, ¡incluso antes de que se inventaran las computadoras! Máquinas como esta clasificadora de tarjetas perforadas son 50 años anteriores a las computadoras digitales. Este modelo fue fabricado por la famosa impresa IBM. Los valores se codifican en tarjetas practicando agujeros en las posiciones numeradas y la máquina puede clasificarlos mecánicamente.

Python es una herramienta fantástica para realizar cálculos.

Imagine we are part of a trucking company with a route from Calca to Puno, 400km. One manager
suggest that drivers should go as fast as possible, because it saves time and therefore reduces
that cost per route. He offers this Python program to calculate the cost.

```python
distancia = 400 # km de Calca a Puno
velocidad = 80 # km / h
paga_por_hora = 30 # soles / h

tiempo = distancia / velocidad
costo_de_tiempo = paga_por_hora * tiempo

print( "Con veolcidad", velocidad )
print( "el costo del tiempo será", costo_de_tiempo )
```
Save and run this program as `nombres_a.py`. 

A few brief points of explanation:
* Python ignores everything to the right of a `#` symbol. These are called "code comments" and can help
explain your code to readers (such as your future self) but they have no effect when the program is run.
I use them to keep track of units.
* The symbols `+` and `-` are addition and subtraction, and `*` and `/` stand for multiplication and division.
* The `=` sign is "assignment." It means "let the name on the left stand for the value on the right."
We can choose the names as we like, and I chose names to suggest the meaning of each quantity, so it is easy
to understand each step in the calculation.
* When a name appears on the right side of `=`, Python puts its assigned value in that place. Thus, in line 5, `distancia / velocidad`
becomes `400 / 80` due to the lines above. Python evaluates this to 5, and assigns 5 to the name `tiempo.` Then, in the next line,
the expression `paga_por_hora * tiempo` becomes `30 * 5`, which is `150`, and that is assigned to `costo_de_tiempo.` 

*STOP HERE and do exercise 1 below.*

## Gas mileage

A colleague disagrees, saying that drivers should only drive 60 km/h, because that is the speed where
out trucks have the best gas mileage. For one reason, at high velocities the wind resistence
makes the truck less efficient. He has measured the mileage of our trucks, and has a formula to
estimate the gas mileage. He offers the following modified Python program:
```python
distancia = 400 # km de Cucsco a Puno
precio_combustible = 20 / 3.78  # soles / l
velocidad = 60 # km / h

# Fórmula para el consumo de combustible a una velocidad determinada
kilometraje = 25 * (1 - (velocidad - 60) ** 2 / 60 ** 2) # km / l

cantidad_de_combustible = distancia / kilometraje
costo_de_combustible = cantidad_de_combustible * precio_combustible

print("Con velocidad", velocidad)
print("El costo de combustible será", costo_de_combustible)
```
Save and run this program as `nombres_b.py`. 

A couple more comments for your information
* The `**` stands for "power function," so `x ** 2` is `x` squared, meaning `x * x`. But
do not worry too much about this formula for now; you can trust that it is reasonable.
* Note that the amount of gas multiplied by the gas mileage gives the distance traveled; therefore
we can compute the amount of gas we will use by dividing the distance by the mileage. 

*STOP here and go do exercise 2 below.*

## Putting it together.

You note that both of these observations are correct; the cost of gasoline and the cost of
paying the driver should both be taken into account. Combining the two programs, we have this:
```python
distancia = 400 # km de Calca a Puno
precio_combustible = 20 / 3.78  # soles / l
velocidad = 75  # km / h
paga_por_hora = 30 # soles / h

tiempo = distancia / velocidad
costo_de_tiempo = paga_por_hora * tiempo

print( "Con velocidad", velocidad)
print( "El costo de tiempo será", costo_de_tiempo )

kilometraje = 25 * (1 - (velocidad - 60) ** 2 / 60 ** 2) # km / l

combustible = distancia / kilometraje
costo_de_combustible = combustible * precio_combustible

print("El costo de combustible será", costo_de_combustible)

costo_total = costo_de_tiempo + costo_de_combustible
print( "Costo total será", costo_total )
```

# Exercises

1. Cambiando el valor de `velocidad` en `nombres_a.py`, completa la siguiente tabla. ¿Cuál de estas velocidades
tiene el menor costo de tiempo?

| Velocidad | Costo de tiempo |
|-----------|-----------------|
| 60        |       |
| 70        |       |
| 80        |       |
| 90        |       |

2.Cambiando el valor de `velocidad` en `nombres_b.py`, completa la siguiente tabla. ¿Cuál de estas velocidades
¿Tiene el costo de combustible más bajo?

| Velocidad | Costo de combustible |
|-----------|----------------------|
| 50        |       |
| 60        |       |
| 70        |       |
| 80        |       |

3. Como arriba, cambia el valor de `velocidad` en `nombres_c.py` para completar la siguiente tabla. Cual
¿De estas velocidades tiene el costo total más bajo?

| Velocidad | Costo |
|-----------|-------|
| 60        |       |
| 70        |       |
| 80        |       |
| 85        |       |
| 90        |       |
| 100       |       |

4. Supongamos que ahora solo les pagamos a los conductores 20 soles la hora. Cambie `nombres_c.py` en consecuencia y complete la tabla a continuación. ¿Cuál de estas velocidades tiene el costo total más bajo? ¿Tiene sentido que sea diferente al ejercicio 3?

| Velocidad | Costo |
|-----------|-------|
| 60        |       |
| 70        |       |
| 80        |       |
| 85        |       |
| 90        |       |
| 100       |       |

4. Supongamos que compramos 6 manzanas a 1,5 soles cada una, 8 naranjas a 2 soles cada una y 16 plátanos a 1/2 soles cada una.
cada. Podemos calcular el coste total así:
    ```python
    manzanas = 1.5 * 6
    naranjas = 2 * 8
    platanitos = 0.5 * 16
    total = manzanas + platanitos + naranjas
    print( "El costo total es", total )
    ```

    A. Guarda este programa en el archivo `nombres_4.py` y ejecútalo. ¿Cúal es el costo total?

    B. Supongamos que compramos 8 manzanas en lugar de 6. Cambie el programa para reflejar esto y ejecútelo para calcular el nuevo total.

    C. Continuando con la parte B, ¿y si las naranjas costaran 2,5 soles cada una?

    D. Finalmente queremos comprar también 1,5 kg de chirimoya a 8 soles el kg. Aumente el programa en consecuencia.

5. Compraste snacks para una reunión de 12 personas: 2/3 kg de maná a 10 soles/kg, un paquete de chulpi a 11 soles, 3 tortas a 7 soles cada una,
y 12 botellas de refresco a 1,5 soles cada una. Escribe un programa `memoria_5.py` que calcule e imprima el costo total de los snacks y también el costo por persona. Su programa debe utilizar nombres de variables significativos para que sea fácil de entender, y los mensajes que imprima el programa deben ser fáciles de leer, no solo números sin contexto.

6. Copie y pegue el siguiente código en un nuevo archivo `nombres_6.py` (que está destinado aproximadamente a convertir una edad en
años a una edad en días) y ejecutarlo.
    ```python
    nombres = "Lionel Andrés"
    apellidos "Messi Cuccittini"
    edad = 37

    nombre_completo = nombres + " " + apellidos
    edad_en_dias = 365 x edad

    print( nombre_completo, "ha vivido mas que" edad_en_dias, "dias" )
    ```
    A. Uno por uno, busque y corrija los 3 errores del programa.

    B. Leyendo el programa y el resultado, explica brevemente qué hace la línea `nombre_completo = nombres + " " + apellidos`.

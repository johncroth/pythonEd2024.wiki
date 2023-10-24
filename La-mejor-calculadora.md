Si estoy tratando con más de 2 o 3 números, prefiero usar Python (o algo similar) en lugar de una calculadora.

Aquí hay un cálculo en Python; cópielo y guárdelo en "calc_a.py", luego ejecútelo.
```python
TOTAL = 15 + 13 + (20 * 2.5 + 40 + .5 * 60 + 3 * 10 ) * .9 
print(TOTAL)
```
En este programa tenemos una "constante" `TOTAL` que almacena el resultado del cálculo. Usamos `print(TOTAL)` para imprimir el resultado en la consola, que es `163.0`. 

Las "constantes" con nombres informativos pueden resultar útiles para realizar un cálculo correcto. El cálculo anterior es en realidad lo que gasté en una fiesta:
* 15 soles por mantel y pancartas.
* 13 soles alquiler de mesas y sillas.
* 20 barras de helado a 2.5 soles cada una
*Un paquete de gaseosas por 40 soles.
* 60 paquetes de chips comote de 50c cada uno.
* 3 bolsas grandes de maná.
* Y recibí un 10 por ciento de descuento en la comida.

Puede resultar útil almacenar todas estas cosas en variables. El programa podría verse así:
```python
MANTEL_Y_BANDERAS = 15
MESAS_Y_SILLAS = 13
CADA_HELADO = 2.5
NUMERO_DE_HELADOS = 20
GASEOSAS = 40
CADA_CHIPS = .5
NUMERO_CHIPS = 60
MANA = 3 * 10
DISCUENTA = .9

total_comida = CADA_HELADO * NUMERO_DE_HELADOS + GASEOSAS + CADA_CHIPS * NUMERO_CHIPS + MANA
total_comida = DISCUENTA * total_comida
TOTAL = MANTEL_Y_BANDERAS + MESAS_Y_SILLAS + total_comida

print( TOTAL )
```
El resultado es el mismo, `163.0`. Sin embargo esto es mejor. Por ejemplo, si en realidad el precio del helado es de 3 soles en lugar de 2,5, está claro lo que necesito cambiar. Igualmente, queda claro dónde aplico el descuento que recibo por mi gran compra de snacks azucarados.

Observe la línea donde cambio el valor de `total_comida` al aplicar el descuento. El valor anterior será reemplazado por el nuevo en este momento.

Python te permite usar números enteros o decimales, sumas y restas (`+` y `-`),
multiplicación y división (`*` y `/`), y paréntesis para indicar qué operaciones vienen primero.

Python te permite usar casi cualquier grupo de caracteres para el nombre de una variable, siempre que comience con una letra. Sin embargo, un buen estilo de Python requiere que sus nombres signifiquen algo, solo use letras minúsculas y use `_` entre palabras, si desea usar más de una (como `total_comida` en el ejemplo anterior). Su editor quizas señalará suavemente cuando no sigues esta convención. Puntos de estilo como este (y el uso de nombres de archivos como ese) son muy importantes cuando trabajas con otras personas.

# Ejercicios

1. Copy the example program above into the file `calc_1.py` and then run it to ensure it still works. As it happens, each packet of chips will cost .75 soles, and each bag of mana will cost 12 soles. Change `calc_1.py` to calculate the new cost, and run it.

2. I want to build a table out of some pieces of wood. Here are the parts I need:
    * A door for table top, which costs 200 soles
    * Two frames for the legs. Each frame costs 50 soles.
    * Two long rails to attach these frames together; each is a "2x6" that is 2m long, and "2x6" costs 15 soles per meter
    * Also, we need 12 screws for each rail, .1 sole each.
    In the file `calc_2.py` write code that calculates the cost of materials, in the style of the example above.

3. We have a metal plate as shown below. It is made from a 300 by 120 mm rectangle, but two circular holes and two corners cut out at 45 degree angles, as shown. The metal weighs 3.2g per square centimeter. Write a python program that calculates the weight of the plate. Use constants with names that make sense. (Hint: To compute the area, start with area of the rectangle and then subtract the area of the parts that are removed.)
<img width="298" alt="shape_for_area" src="https://github.com/johncroth/pythonEd2024/assets/122372203/4a5291c3-337b-46bf-90a5-f3f8bee036d8">

4. The operator `**` does "exponentiation." That is to say, for example `7 ** 2` stands for `7 * 7` is 49 and `5 ** 3` stands for `5 * 5 * 5` which is 125. To take the square root of a number, we can use a fractional exponent: `36 ** .5` is 6 (because `6 ** 2` is 36) and `2 ** .5` is the number that, when multiplied by itself is 2, approximately 1.41. TODO Binary search for roots?


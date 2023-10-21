Si estoy tratando con más de 2 o 3 números, prefiero usar Python (o algo similar) en lugar de una calculadora.

Aquí hay un cálculo en Python; cópielo y guárdelo en "calc_a.py", luego ejecútelo.
```python
total = 15 + 13 + (20 * 2.5 + 40 + .5 * 60 + 3 * 10 ) * .9 
print(total)
```
En este programa tenemos una variable `total` que almacena el resultado del cálculo. Usamos `print(total)` para imprimir el resultado en la consola, que es `163.0`.

Las variables con nombres informativos pueden resultar útiles para realizar un cálculo correcto. El cálculo anterior es en realidad lo que gasté en una fiesta:
* 15 soles por mantel y pancartas.
* 13 soles alquiler de mesas y sillas.
* 20 barras de helado a 2.5 soles cada una
*Un paquete de gaseosas por 40 soles.
* 60 paquetes de chips comote de 50c cada uno.
* 3 bolsas grandes de maná.
* Y recibí un 10 por ciento de descuento en la comida.

Puede resultar útil almacenar todas estas cosas en variables. El programa podría verse así:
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
El resultado es el mismo, `163.0`. Sin embargo esto es mejor. Por ejemplo, si en realidad el precio del helado es de 3 soles en lugar de 2,5, está claro lo que necesito cambiar. Igualmente, queda claro dónde aplico el descuento que recibo por mi gran compra de snacks azucarados.

Observe la línea donde cambio el valor de `total_comida` al aplicar el descuento. El valor anterior será reemplazado por el nuevo en este momento.

Python te permite usar números enteros o decimales, sumas y restas (`+` y `-`),
multiplicación y división (`*` y `/`), y paréntesis para indicar qué operaciones vienen primero.

Python te permite usar casi cualquier grupo de caracteres para el nombre de una variable, siempre que comience con una letra. Sin embargo, un buen estilo de Python requiere que sus nombres signifiquen algo, solo use letras minúsculas y use `_` entre palabras, si desea usar más de una (como `total_comida` en el ejemplo anterior). Su editor quizas señalará suavemente cuando no sigues esta convención. Puntos de estilo como este (y el uso de nombres de archivos como ese) son muy importantes cuando trabajas con otras personas.

# Ejercicios

1. Copy the program above into `calc_1.py` and run it to ensure it still works. As it happens, each packet of chips will cost .75 soles, and each bag of mana will cost 12 soles. Change `calc_1.py` to calculate the new cost.

2.  I want to build a table out of some pieces of wood. Here are the parts I need:
    * A door for table top, which costs 200 soles
    * Two frames for the legs. Each frame needs a pair of "2x6" rails that are 66 cm long, and a pair of "2x4" legs, 1m long. Also
4 screws and 4 dowels. 
    * Two long rails to attach these frames together; each is a "2x6" that is 2m long. Also, we need 12 screws for each rail.
    * "2x6" boards costs 15 soles per meter, and "2x4" boards costs 12 soles per meter. Screws cost .1 sole, and dowels are 1 sole each.

    In the file `calc_2.py` write code that calculates the cost of materials, in the style of the example above.

2. The operator `**` does "exponentiation." That is to say, for example `7 ** 2` stands for `7 * 7` is 49 and `5 ** 3` stands for `5 * 5 * 5` which is 125. To take the square root of a number, we can use a fractional exponent: `36 ** .5` is 6 (because `6 ** 2` is 36) and `2 ** .5` is the number that, when multiplied by itself is 2, approximately 1.41. TODO




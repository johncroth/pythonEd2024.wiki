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

1. Another shopping cart to build a table, with incremental changes.

* Door for table top, 200 soles
* 2 2x6 rails, 6 feet long. 
* 4 2x6 side rails, 2 feet long
* 4 2x4 legs, 3 feet long.
* 6 screws to attach legs to rails.
* 4 dowels and 4 screws per leg to attach to side rails.


2. Squares and square roots, pythag.




Una computadora contiene una cierta cantidad de memoria. Los programas utilizan esta memoria para hacer su trabajo mientras se ejecutan.
En Python, es sencillo almacenar cosas en parte de esta memoria y leerlas nuevamente más tarde.

Para poner algo en la memoria, crea un nombre para una *variable* y "almacena" un valor en ella usando el signo `=`. Por ejemplo,
guarde y ejecute el siguiente programa en `memoria_a.py`:
```python
nombre_del_producto = "Mangos"
precio = 10
print( "El nombre del producto es", nombre_de_producto, "y el precio es", precio)
```
Aquí, `nombre_del_producto` es un nombre que hace referencia a una determinada ubicación en la memoria de la computadora, y
Puedes almacenar cualquier valor que desees en esta ubicación. La primera línea almacena una *cadena* (de letras) "Mangos" en
este lugar. Asimismo, `precio` es un nombre que hace referencia a un
ubicación determinada y diferente en la memoria de la computadora. La segunda línea almacena el valor "10" en esta ubicación.

La tercera línea imprime un mensaje, pero al hacerlo busca los valores que se almacenaron en estas ubicaciones. Nosotros
Podemos ver esto un poco más claro si cambiamos los valores:
```python
nombre_del_producto = "Mangos"
precio = 10
print( "El nombre del producto es", nombre_de_producto, "y el precio es", precio)
nombre_del_producto = "Chirimoya"
precio = 12
print( "El nombre del producto es", nombre_de_producto, "y el precio es", precio)
```
Verás:
```
El nombre del producto es Mangos y el precio es 10
El nombre del producto es Chrimioya y el precio es 12
```
Las líneas que imprime el programa son diferentes, aunque las dos declaraciones `print` son idénticas,
porque cada vez que la declaración "imprimir" busca los valores almacenados en la memoria de la computadora. Líneas 4 y 5
cambian los valores de las variables, es decir, ponen nuevos valores en lugar de los antiguos
almacenados en esos lugares de la memoria.

### Revisión de variables de bucle

Ya hemos visto una variable en lecciones anteriores: la *variable de bucle*, como en este programa.
(guardar y ejecutar como `memoria_b.py`)
```python
for i in range(0,5):
    print( i )
```
Como antes, `i` se refiere a una determinada ubicación única en la memoria, el bucle `for` sucesivamente
almacena diferentes valores en esta ubicación cada vez que se ejecuta, y cada vez que se lee la declaración "imprimir"
el valor almacenado en la ubicación `i` y lo imprime.

Recuerde, el nombre de la variable del bucle es su elección. De hecho, ¡esto es cierto para todas las variables! Este programa
```python
producto = "Mangos"
costo = 10
print( "El nombre del producto es", producto, "y el precio es", costo)
```
Es realmente el mismo programa que el primer ejemplo anterior. Los nombres han cambiado, pero el resultado es
lo mismo porque los diferentes nombres desempeñan roles idénticos en el programa.

A medida que sus programas se vuelven más complicados, es importante elegir nombres que signifiquen el significado.
de lo que está almacenando en su programa, como lo he hecho yo en estos ejemplos. Tu variable
Los nombres deben constar de letras minúsculas y un guión bajo (`_`) si su nombre incluye más de
una palabra.

## Cálculos

Python facilita las matemáticas básicas y las variables son una excelente manera de desglosar los cálculos de forma clara.
Por ejemplo, supongamos que compramos 6 manzanas a 1,5 soles cada una, 8 naranjas a 2 soles cada una y 16 plátanos a 1/2 soles cada una.
cada. Podemos calcular el coste total así:
```python
manzanas = 1.5 * 6
naranjas = 2 * 8
platanitos = 0.5 * 16
total = manzanas + platanitos + naranjas
print( "El costo total es", total )
```
El `*` significa multiplicación. Las primeras 3 líneas almacenan el costo de cada tipo de artículo (haciendo la multiplicación básica)
y la cuarta línea suma el valor almacenado en estas tres variables y lo almacena en una cuarta variable, "total".
Imprimimos el valor de "total" en la última línea. Con un poco de práctica, descubrirás que es más fácil leer y escribir.
el programa que la explicación en lenguaje sencillo del cálculo.

También puedes usar `-` para restar y `/` para dividir. A veces también es necesario utilizar paréntesis en los cálculos.
Imaginemos que obtenemos un 10% de descuento en nuestra compra. Podemos aumentar nuestro programa de la siguiente manera:
```python
manzanas = 1.5 * 6
naranjas = 2 * 8
platanitos = 0.5 * 16
total = manzanas + platanitos + naranjas
print( "El costo total sin descuento es", total )
descuento = .1
total = total - total * descuento
print( "El costo total despues del descuento es", total )
```
La penúltima línea puede parecer un poco extraña, pero es muy común en todos los lenguajes informáticos. Todo lo que está en el lado derecho del signo `=` sucede primero: Python leerá el valor de `total`, le restará el (mismo) valor de `total` multiplicado por 10% y luego almacenará ese nuevo valor en el mismo lugar desde donde leemos "total". El cálculo en el lado derecho del signo `=` ocurre primero; el valor de "total" se *actualiza* sólo después.

Podemos aprovechar esta actualización para hacer algunos cálculos inusuales. Por ejemplo, ¿cuál es la suma de todos los números entre 0 y 5?
Bueno, es `5 + 4 + 3 + 2 + 1 + 0` que es, um, 15. (Guarde y ejecute lo siguiente como `memoria_d.py`)
```python
suma = 0
for i in range(0,6):
    suma = suma + i
print( "La suma es ", suma )
```
(Recuerde que `rango(0,6)` no incluye 6.) Lo más impresionante es que podemos sumar todos los números entre 0 y 100, solo
modificando el rango en `memoria_d.py`:
```python
suma = 0
for i in range(0,101):
    suma = suma + i
print( "La suma es ", suma )
```

# Ejercicios

1. Compraste snacks para una reunión de 12 personas: 2/3 kg de maná a 10 soles/kg, un paquete de chulpi a 11 soles, 3 tortas a 7 soles cada una,
y 12 botellas de refresco a 1,5 soles cada una. Escribe un programa `memoria_1.py` que calcule e imprima el costo total de los snacks y también el costo por persona. Su programa debe utilizar nombres de variables significativos para que sea fácil de entender, y los mensajes que imprima el programa deben ser fáciles de leer, no solo números sin contexto.

2. Copie y pegue el siguiente código en un nuevo archivo `memoria_2.py` (que está destinado aproximadamente a convertir una edad en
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

    B. Leyendo el programa y el resultado, explica brevemente qué hace la línea `nombre completo = nombres + " " + apellidos`.

3. *Amortización del préstamo.* Cuando alguien pide dinero prestado (Por ejemplo 100000 soles) existe un acuerdo de que el prestamista
recibirá intereses (por ejemplo, 4% anual, que se acumula cada mes) y el prestatario pagará una cantidad fija (por ejemplo,
2000 soles) cada mes. Cada mes el saldo del préstamo disminuye una determinada cantidad. El siguiente programa hace esto
cálculo. Guárdelo como `memoria_3.py` y ejecútelo, luego responda las siguientes preguntas y realice las modificaciones solicitadas.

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
    A. Confirme mediante un cálculo directo que las 2 primeras cantidades de la salida son correctas. Es decir, del saldo original se suma `.04/12 = .0033` por ciento del saldo y se resta el pago mensual de 2000 soles. Luego, repita esto con el nuevo equilibrio.

    B. ¿Cuál es el saldo después de 1 año (es decir, 12 meses)?

    C. Modifique el programa para mostrar el saldo después de 2 años. ¿El préstamo se cancela por completo después de 2 años?

    D. Modifique el programa para mostrar el saldo después de 5 años. ¿El préstamo está completamente cancelado después de este 
período de tiempo? Después exactamente
¿En cuántos meses se liquida completamente el préstamo? (¿Cómo aparece esto en el resultado?)

    E. Supongamos ahora que el pago mensual fuera 2500 en lugar de 2000. Modifique el programa para reflejar esta diferencia y ejecútelo.
¿Después de cuántos meses se liquida el préstamo?

    F. Aún utilizando un pago mensual de 2500, ¿qué pasaría si la tasa de interés fuera del 3 por ciento en lugar del 4 por ciento?
¿Después de cuántos meses se liquida la carga?

    G. ¿Qué pasa si no hubiera intereses (es decir, una tasa del 0 por ciento)? ¿Después de cuántos meses se liquida el préstamo? Hay una explicación sencilla de la respuesta en este caso: ¿qué es?

    H. En las primeras preguntas había que modificar el número de meses computados. Esto no fue demasiado difícil, pero la cantidad de meses
está un poco oculto en la expresión "rango". Mejore esto de la siguiente manera: introduzca una variable `numero_meses` en las primeras líneas del programa para almacenar el número de meses a calcular. Luego use esta variable en la expresión `rango`. Ejecute el programa para confirmar que el cambio funciona, pero
no modifica la salida.

5. Supongamos que depositas 10000 en una cuenta bancaria que paga un 4% de interés no compuesto. 
Entonces, al final de un año, tu saldo sería de 10000 + 10000 * 0.04 = 10400.

    A. ¿Cuál será el saldo después de 2 años, suponiendo que no agregue ni retire dinero excepto los intereses?
que se ha acumulado. Simplemente haga este cálculo en papel. (La respuesta es 10816. ¿Por qué es más de 10800?) ¿Cuál será el saldo después de 3 años? Nuevamente, simplemente calcule en papel. (Nosotros dicimos que es "interés compuesto," porque
estamos ganando interés del deposito original y tambien del interés de los años anteriores.) ()

    B. Escriba un programa Python en `memoria_5.py` que calcule e imprima el saldo de la cuenta después de 1, 2 y 3 años. Hacer
esto almacenando el valor original en una variable llamada `saldo` y actualizando el valor con `saldo = saldo + ???` donde ??? es
una expresión simple basada en el cálculo de la parte A.

6. Interés compuesto con bucle. En `memoria_6.py`, copie y guarde el siguiente código. Luego ajuste el programa para calcular el interés compuesto .
como en el problema anterior, durante 5 años. Verifique que concuerde con su respuesta anterior durante los primeros 3 años. Luego, modifíquelo para calcular el interés a 10 años. Finalmente, modifíquelo para utilizar una tasa del 5% en lugar del 4%.
    ```python
    saldo = 10000
    tasa = .04

    for i in range(0,5):
        saldo = saldo + 0 # Corrige esta linea
        print("Despues", i, "años, el saldo es", saldo)
    ```

From ChatGPT

Interés compuesto con bucle. En el archivo memoria_6.py, copie y guarde el siguiente código. Luego, ajuste el programa para calcular el interés compuesto durante 5 años, tal como se hizo en el problema anterior. Verifique que coincida con su respuesta previa para los primeros 3 años. Posteriormente, modifíquelo para calcular el interés a lo largo de 10 años. Finalmente, realice otra modificación para utilizar una tasa del 5% en lugar del 4%.
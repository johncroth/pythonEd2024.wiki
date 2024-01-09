En la última lección, usamos `print("Hola mundo")` para escribir un mensaje en la "consola", la ventana en la parte inferior de nuestro editor. Llamamos a "imprimir" una "función" o un "operador". En esta lección, presentamos algunos operadores más que hacen cosas diferentes. En particular, aprenderemos operadores para hacer que una "tortuga" imaginaria (en realidad un puntero) gire y se mueva, dibujando una línea a medida que avanza. Aquí hay un pequeño programa que dibuja dos segmentos de línea en ángulo recto.

```python
from turtle import *

forward(80)
right(90)
forward(80)
input("Enter para continuar")
```

Cree un nuevo archivo "tortuga_a.py", use "copiar" y "pegar" para colocar el programa anterior en el archivo, guardarlo y ejecutarlo. Presione enter cuando desee que se detenga el programa.

Quizás te resulte un poco difícil leer el programa al principio si no sabes inglés, así que vamos a explicarlo todo.

En la primera línea dice que tenemos la palabra "from" (que es "de") e "import" que es el verbo "importar". El significado de la línea es declarar que nuestro programa utilizará cualquier operación definida en el paquete "tortuga". Estas operaciones no están integradas en Python como la operación "imprimir", por lo que tenemos que indicar de esta manera si queremos utilizar estas operaciones.

A continuación tenemos "forward", que significa "adelante". Esta función mueve la tortuga hacia adelante 80 puntos, dibujando a medida que avanza. Luego tenemos "derecha" que significa "derecha". Entonces "derecha (90)" hace que la tortuga gire 90 grados hacia la derecha. Y luego avanzamos otros 80 puntos.

Finalmente, tenemos una operación que hace que el programa espere hasta que presiones enter. Aprenderemos más más adelante.

Podemos hacer cualquier combinación de giros y movimientos hacia adelante. Terminemos de dibujar un cuadrado agregando algunos pasos más. Inserte las líneas siguientes en el programa, todas encima de la línea con "entrada".
```
right(90)
forward(80)
right(90)
forward(80)
right(90)
forward(80)
right(90)
```
Guarde y ejecute el programa nuevamente. Deberías ver el puntero moverse y girar mientras dibuja un cuadrado.

## Ejercicios

1. En "tortuga_1.py", escribe un programa que dibuje un octágono. Avanzará 80 puntos, luego girará a la derecha 45 grados y luego repetirá esto 8 veces.

2. En "tortuga_2.py", escribe un programa que dibuje un hexágono. ¿Cuántos grados necesitas girar en cada paso? Mas que 90 or menos? Mas que 45 or menos?

3. En "tortuga_3.py", copia el programa que dibuja un cuadrado. Luego cámbielo el programa para dibujar un rectángulo donde
la parte superior e inferior son 3 veces más largas que los lados.

4. En "tortuga_4.py", escribe un programa que dibuja un paralelogramo con lados de longitud 100 y 30, y con un ángulo interior de 55 grados.
en la esquina superior derecha.

5. Las funciones `penup()` y `pendown()` ("levanta la pluma" y "baja la pluma") hacen que la tortuga deje de dibujar (por lo que solo cambian las posiciones) y reanude el dibujo.

    A. En `tortuga_5.py` use estas funciones para dibujar dos segmentos de línea horizontales de longitud 40 con un espacio de 10 unidades entre ellos.

    B. Amplíe este programa para dibujar un solo segmento de línea horizontal de longitud 90 que es 10 puntos directemente debajo de los dos segmentos de línea.

6. Write a program `tortuga_6.py` that draws a square 40 by 40, and then a second square of the same size 10 units to the right of 
the first square. Remember that you can use `penup()` and `pendown()`.

7. A. Write a program `tortuga_7.py` that draws an equilateral triangle with the tip pointing downward. (How far do you need to turn `right`?) 

   B. Extend the program to draw a second equilateral triangle to the left of the first, but this time with the tip pointing upward.





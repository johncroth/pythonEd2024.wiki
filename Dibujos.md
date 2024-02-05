En la primera lección, usamos `print("Hola mundo")` para escribir un mensaje en la "consola", la ventana en la parte inferior de nuestro editor. Llamamos a `print` una "función" o un "operador". En esta lección, presentamos algunos "funciónes" más que hacen dibujos. Vamos a controlar un "tortuga" imaginaria que puede gire y se mueva, dibujando una línea a medida que avanza. 

Aquí hay un pequeño programa que dibuja dos segmentos de línea en ángulo recto. Cree un nuevo archivo "dibujos_a.py", use "copiar" y "pegar" para colocar el programa anterior en el archivo, guardarlo y ejecutarlo. Presione enter cuando desee que se detenga el programa.

```python
from turtle import *

forward(80)
right(90)
forward(80)
input("Enter para continuar")
```

Quizás te resulte un poco difícil leer el programa al principio si no sabes inglés, así que vamos a explicarlo todo.
* `forward` significa "adelante" unos puntos.
* `right` significa "(gire al la) derecha unos grados.
* Aprenderemos sobre `input` más adelante; aquí es necesario evitar que la ventana desaparezca.
Entonces el programa abre una ventana, dibuja una flecha (que es "la tortuga") avanza 80 unidades, gira 90 grados y avanza otras 80 unidades. 
Tambien, podemos ver el proceso, y la ultima direccion de la tortuga.

Muy a menudo, necesitaremos decirle a Python que use un "paquete" de código adicional. Esta es la función de la primera línea:
```python
from turtle import *
````
que significa usar la paqeta de codigo se llama `turtle` ("torguga.") Sin esta lina, las funciones `forward` "adelante" y `right` "derecha" no tienen significado para Python.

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

1. En "dibujos_1.py", escribe un programa que dibuje un octágono. Avanzará 80 puntos, luego girará a la derecha 45 grados con `right(45)` en vez de `right(90)`, y luego repetirá esto 8 veces.

2. En "dibujos_2.py", escribe un programa que dibuje un hexágono. ¿Cuántos grados necesitas girar en cada paso? Mas que 90 or menos? Mas que 45 or menos?

3. En "dibujos_3.py", copia el programa que dibuja un cuadrado. Luego cámbielo el programa para dibujar un rectángulo donde
la parte superior e inferior son 3 veces más largas que los lados.

4. En "dibujos_4.py", escribe un programa que dibuja un paralelogramo con lados de longitud 100 y 30, y con un ángulo interior de 55 grados.
en la esquina superior derecha.

5. La "tortuga" incluye funciones `penup()` y `pendown()` ("levanta la pluma" y "baja la pluma") hacen que la tortuga deje de dibujar (por lo que solo cambian las posiciones) y reanude el dibujo.

    A. En `dibujos_5.py` use estas funciones para dibujar dos segmentos de línea horizontales de longitud 40 con un espacio de 10 unidades entre ellos.

    B. Amplíe este programa para dibujar un solo segmento de línea horizontal de longitud 90 que es 10 puntos directemente debajo de los dos segmentos de línea.

6. Escribe un programa `dibujos_6.py` que dibuje un cuadrado de 40 por 40, y luego un segundo cuadrado del mismo tamaño 10 unidades a la derecha de el primer cuadrado. Recuerda que puedes usar `penup()` y `pendown()`. Tambien, 

7. En `dibujos_7.py`, guarde y ejecute el siguiente código. 
    ```python
    from turtle import *
    left(90)
    forward(80)
    left(90)
    forward(80)
    left(90)
    forward(80)
    left(90)
    ```
    Deberías ver a la tortuga dibujar un cuadrado. ¿Cuál es la diferencia con el programa anterior? ¿Qué significa la palabra `left`
de ingles en español?

8.  A. Escribe un programa `dibujos_8.py` que dibuje un triángulo equilátero con la punta apuntando hacia abajo. (¿Hasta dónde necesitas girar?)

    B. Extiende el programa para dibujar un segundo triángulo equilátero a la izquierda del primero, pero esta vez con la punta apuntando hacia arriba.

    C. Extiende el programa para dibujar un tercero triángulo a la izquierda del segundo, con la punta apuntando hacia abajo.

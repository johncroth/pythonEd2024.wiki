# Dibujando con tortugas

In the last lesson, we used `print( "Hola mundo")` to write a message to the "console," the window at the bottom of our editor. We call `print` a "function" or and "operator." In this lesson, we introduce some more operators that do different things.

In particular, we will learn operators to make an imaginary "turtle" (really a pointer) rotate and move, drawing a line as it goes. Here is a small program that draws two line segments at a right angle.

```python
from turtle import *

forward(80)
right(90)
forward(80)
input("Enter para continuar")
```

Create a new file "tortugas_uno.py", use "copy" and "paste" to put the program above into the file, save it, and run it. Press enter when you want the program to stop.

It maybe a bit hard to read the program at first if you don't know English, so lets explain everything. 

In the first line says we have the word "from" (which is "de") and "import" which is the verb "importar". The meaning of the line is to declare that our program will use any operation defined in the "turtle" package. These operations are not built into python like the `print` operation, so we have to indicate in this manner if we want to use these operations.

Next, we have "forward" which means "adelante." This function moves the turtle forward by 80 dots, drawing as it goes. Then we have "right" which means "derecha." So `right(90)` causes the turtle to turn 90 degrees to the right. And then we move `forward` adelante another 80 dots. 

Finally, we have an operation that makes the program wait until you press enter. We'll learn more later.

We can do any combination of turns and forward movements. Let's finish drawing a square by adding some more steps. Insert the lines below into the program, all above the line with `input`.
```
right(90)
forward(80)
right(90)
forward(80)
right(90)
forward(80)
```
Save and run the program again. You should see the pointer move and turn as it draws a square.

# Ejercicios

1. In "tortuga_1.py", write a program that draws an octagon. You will move 80 dots forward, then turn right 45 degrees, and then repeat this 8 times.

2. In "tortuga_2.py", write a program the draws a hexagon. How many degrees do you need to turn at each step?

3. In "tortuga_3.py", copy the program that draws a square. Then change it the program to draw a rectangle where the
top and bottom are 3 times longer than the sides. 

4. In "tortuga_4.py", draw a parallelogram with sides of length 100 and 30, and with an interior angle of 55 degrees
in the top right corner.




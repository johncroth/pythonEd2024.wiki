Computers excel at doing the exact same thing over and over again. It's easy to do this in Python. 

Copy the program below into a new file `repeticion_a.py` and run it.
```python
print( "Hola mundo")
for i in range(0,5):
    print( "Hola otra vez" )
print( "Basta" )
```
You should see the following in the console:
```
Hola mundo
Hola otra vez
Hola otra vez
Hola otra vez
Hola otra vez
Hola otra vez
Basta
```
What is going on here? The line `for i in range(0,5):` says to run the line below it 5 times before proceeding with the rest of the program. 
* You can read the expression `for i in range(0,5)` as "for each value or i en the range from 0 to 5."
* This construction is often called a "loop," because the program returns back to `for` statement. 
* Of course I chose `5` for an example. We could do something 3 times with `for i in range(0,3):` or 700 times with 
`for i in range(0,700):` 

Now, try adding a line to the program above, so it looks exactly like this:
```python
print( "Hola mundo")
for i in range(0,5):
    print( "Hola otra vez" )
    print( "Salud" )
print( "Basta" )
```
The output now will be:
```
Hola mundo
Hola otra vez
Salud
Hola otra vez
Salud
Hola otra vez
Salud
Hola otra vez
Salud
Hola otra vez
Salud
Basta
```
The key here is the level of indentation. Because the two lines below the `for i in range(0,5):` line are indented by the same amount,
Python includes both in each iteration of the loop. On the other hand, because the line `print("basta")` is not indented, it marks the 
end of the "loop," that is to say, the part the program which is meant to be repeated.

We could add more lines inside the loop. They are inside the loop if they are in the indented block of code below the `for` line.

### The counting variable

What is the role of the `i` in `for i in range(0,5):`? Well, it counts the number of times we have complete the loop. Try this in a new file `repeticion_b.py`:

```python
print( "Hola mundo")
for i in range(0,5):
    print( "Hola otra vez" )
    print( "Vez numero: " )
    print( i )   
print( "Basta" )
```

TODO:
* Defer discussion of the iterator variable to another section?
* Before or after turtle graphics?
*
* Exercise: Print your name 7 times, in a way ultimately involving a code block of 3 lines
* Exercise: Explore indentation options and other errors like omitting the colon, parentheses, etc..
* Exercise: explore iterator and different start/end for range. Catch is that we don't really print variables yet.


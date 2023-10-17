Dealing with mistakes is the main problem when writing code. 

* Approximately, when writing code, professionals make 2 corrections in every line of code they write. 
* On average, when a progammer thinks their code is read, it still has approximately 7 errors in every 100 lines of code. 
* On average, 5 or 6 of these errors are then discovered in testing. This leaves the customer to ultimately deal with 1 or 2 errors for every 100 lines of code. That's a lot. 
* Unfortunately, this rate of errors has been the same, more or less, over the entire history of programming, despite much effort.
* Fortunately, 100 line of code can do much more than they used to, so there is hope.

Clearly, finding and correcting errors is a key activity for any programmer. Fortunately, Python helps us. Let's see how.

Copy and paste this simple program into a file "errors_a.py":
```python
print( "Hola mundo" )
print( Que tienes? )
print( "Cual es tu problema?' )
```
Save the file and run the program. You should see a message a lot like this:
```
 File "c:\users\johnc\mu_code\errors_a.py", line 2
    print( Que tienes? )
               ^
SyntaxError: invalid syntax
```
Unfortunately, these messages are almost always in English and no one is willing to improve this. However, if you notice certain things you can find and fix the problem rapidly.
1. You are told the error ocurred in line 2. 
2. There a pointer to a point where python gave up trying to understand the program. 
3. There is a message describing the type of error, here a "SyntaxError". This is a common error--it means you did not
follow Python's rules when writing code.

The real problem is that what you put in a `print` statement needs to be in quotation marks. So change line 2 to 
```python
print("Que tienes?")
```
then save the file and runt it again.

Now, I see 2 lines printed out, as well as the following error message:
```
File "c:\users\johnc\mu_code\errors_a.py", line 3
    print( "Cual es tu problema?' )
                                  ^
SyntaxError: EOL while scanning string literal
```
We know the problem is in line 3, and near the end. We notice that we started the message with quotation marks and ended the
message with a single quote; that doesn't work. So change the `'` to a `"` and run the program again. You should see
the three lines printed out.

This is a simple program; as you proceed with the course, your errors will get harder and harder to fine. The first step is always to read the error message and look for the line number(s) and other hints in the error message.

# Exercises

1. Copy the following program into the file "errors_1.py". Run it, then find and fix the errors in each line, one by one. Run the program again after each line.

TODO the program.
TODO decide place in the lesson plan first.

2. Copy the following program into the file "errors_2.py". Run it, then find and fix the errors in each line. 
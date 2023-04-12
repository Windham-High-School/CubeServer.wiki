# Programming in CircuitPython

## Imports
In Python, import statements are used to bring in functionality from other modules or libraries. For example, if you want to use the math module to perform mathematical operations, you can import it like this:

```python
import math
```
After importing the math module, you can use its functions in your code. For example, you can use the sqrt function to compute the square root of a number like this:

```python
import math

x = 16
y = math.sqrt(x)
print(y) # Output: 4.0
```

## Boolean Expressions
In Python, a boolean expression is an expression that evaluates to either True or False. Boolean expressions are often used to make decisions in programs.

Here are some common boolean operators in Python:
```
 == (equals)
 != (not equals)
 <  (less than)
 >  (greater than)
 <= (less than or equal to)
 >= (greater than or equal to)
```


Here's an example of using a boolean expression in a program:

```python
x = 5
y = 10
if x < y:
    print("x is less than y")
else:
    print("x is greater than or equal to y")
```

## While Loops
A while loop is used to repeat a block of code as long as a certain condition is true. Here's an example of a while loop:

```python
x = 0
while x < 10:
    print(x)
    x += 1
```

This program will print the numbers 0 to 9, because the condition x < 10 is true as long as x is less than 10.

## For Loops
A for loop is used to iterate over a sequence of elements. Here's an example of a for loop:

```python
fruits = ["apple", "banana", "cherry"]
for fruit in fruits:
    print(fruit)
```
This program will print each element in the fruits list: "apple", "banana", and "cherry".

Another way to use a for loop is with a range of numbers. The range() function generates a sequence of numbers, which you can use to iterate over a range of values. Here's an example of using a for loop with a range of numbers:

```python
for i in range(5):
    print(i)
```
This program will print the numbers 0 to 4.

You can also specify a starting value for the range, like this:

```python
for i in range(2, 5):
    print(i)
```
This program will print the numbers 2 to 4.

## Functions
A function is a reusable block of code that performs a specific task. Functions can take input arguments and return output values. Here's an example of a function:

```python
def add_numbers(x, y):
    result = x + y
    return result

sum = add_numbers(3, 4)
print(sum) # Output: 7
```
In this example, the add_numbers function takes two arguments (x and y) and returns their sum. The sum variable is assigned the value returned by the function when called with arguments 3 and 4.

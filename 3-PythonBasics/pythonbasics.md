# Python Fundamentals

## Basic Characteristics of Python

- **Interpreted language**
- **Strongly typed**
- **Dynamically typed**
- **Object-oriented**

## Comments

Use `#` to write a single-line comment.

```python
# This is a single-line comment
```

Triple-quoted strings are commonly used for documentation and multi-line text. Technically, they are string literals rather than comments. When placed at the beginning of a module, class, or function, they can serve as docstrings.

```python
"""
This is a multi-line string.
It can span multiple lines.
"""

'''
This is also a multi-line string.
It can span multiple lines.
'''
```

## Data Types

| Category | Type | Literals | Description |
|---|---|---|---|
| Numeric | `int` | `1`, `2`, `-3`, `0` | Integers can have arbitrary precision. |
| Numeric | `float` | `1.5`, `-0.3`, `2e10` | Typically implemented as 64-bit double-precision floating-point numbers. |
| Numeric | `complex` | `1+2j`, `3-4j` | `j` represents the imaginary unit, where \(j^2 = -1\). |
| Boolean | `bool` | `True`, `False` | `bool` is a subclass of `int`: `True` behaves like `1`, and `False` behaves like `0` in numeric operations. |
| String | `str` | `"hello"`, `'world'` | Represents text. |
| Null value | `NoneType` | `None` | Represents the absence of a value. |
| Container | Various types | Introduced later | Includes `list`, `tuple`, and other container types. |

**Basic built-in types:** `int`, `float`, `complex`, `bool`, `str`, and `NoneType`.

**Container types:** `list`, `tuple`, and others.

```python
# Integers (different number bases)
print(42)       # Decimal
print(0b1010)   # Binary = 10
print(0o52)     # Octal = 42
print(0x2A)     # Hexadecimal = 42

# Floating-point numbers (different formats)
print(3.14)     # Decimal notation
print(-0.5)     # Negative number
print(2.5e10)   # Scientific notation = 25000000000.0
print(1.2e-3)   # Negative exponent = 0.0012

# Boolean values
print(True)     # True
print(False)    # False

# Strings (single and double quotes are equivalent)
print("hello")  # Double quotes
print('world')  # Single quotes
print('''Hello
world''')       # Multi-line string
print("""Hello
world""")       # Multi-line string

# None
print(None)     # Represents the absence of a value
```

## The `type()` Function

The `type()` function returns the type of an object.

```python
# Integers
print(type(42))       # <class 'int'>
print(type(0b1010))   # <class 'int'>
print(type(0o52))     # <class 'int'>
print(type(0x2A))     # <class 'int'>

# Floating-point numbers
print(type(3.14))     # <class 'float'>
print(type(-0.5))     # <class 'float'>
print(type(2.5e10))   # <class 'float'>
print(type(1.2e-3))   # <class 'float'>

# Boolean values
print(type(True))     # <class 'bool'>
print(type(False))    # <class 'bool'>

# Strings
print(type("Hello"))  # <class 'str'>
print(type('World'))  # <class 'str'>

# None
print(type(None))     # <class 'NoneType'>
```

**Note:** The `type()` function returns a type object, not a string.

```python
print(type(42) == int)  # True
```

## Variables

### Defining Variables

Python is dynamically typed, so you do not need to declare a variable's type before assigning a value to it.

```python
# Assigning values to variables
name = "Alice"      # String
age = 25            # Integer
pi = 3.14159        # Floating-point number
is_valid = True     # Boolean
```

### Variable Naming Rules

| Rule | Description | Examples |
|---|---|---|
| Start with a letter or underscore | A variable name must begin with a letter or an underscore. | `name`, `_value` |
| Case-sensitive | `Name` and `name` are different variables. | `Name = 1`, `name = 2` |
| Cannot be a keyword | Python reserved keywords cannot be used as variable names. | `if`, `for`, `class` |
| Use only letters, digits, and underscores | Variable names cannot contain spaces or characters such as hyphens. | `user_name`, `value2` |

**Python keywords**

Keywords are reserved words with special meanings in Python. They cannot be used as ordinary variable names.

Common keywords include:

`False`, `None`, `True`, `and`, `as`, `assert`, `async`, `await`, `break`, `class`, `continue`, `def`, `del`, `elif`, `else`, `except`, `finally`, `for`, `from`, `global`, `if`, `import`, `in`, `is`, `lambda`, `nonlocal`, `not`, `or`, `pass`, `raise`, `return`, `try`, `while`, `with`, `yield`

You can check the keywords supported by your Python version with the `keyword` module:

```python
import keyword

print(keyword.kwlist)
```

```python
# Valid variable names
user_name = "Alice"
_age = 25
MAX_SIZE = 100
value2 = 3.14

# Invalid variable names (these would cause syntax errors)
# 2value = 10       # Cannot start with a digit
# user-name = "a"   # Cannot contain a hyphen
# class = 5         # Cannot use a keyword
```

### Naming Conventions

Python's common naming conventions are:

| Name | Convention | Examples |
|---|---|---|
| Variables | Lowercase letters with words separated by underscores (`snake_case`) | `user_name`, `total_count` |
| Constants | Uppercase letters with words separated by underscores | `MAX_SIZE`, `PI` |
| Classes | Capitalize the first letter of each word (`PascalCase`) | `UserInfo`, `DataModel` |
| Internal or non-public variables | Start with an underscore | `_internal`, `__private` |

A leading underscore is a naming convention, not a strict access-control mechanism. Double-leading underscores in class attributes also trigger name mangling.

### Multiple Assignment

Python supports assigning values to multiple variables in one statement.

```python
# Assign values to multiple variables
a, b, c = 1, 2, 3

# Swap variable values
x, y = 10, 20
x, y = y, x  # x = 20, y = 10

# Assign the same value to multiple variables
a = b = c = 0  # a = 0, b = 0, c = 0
```

### Type Conversion

You can convert values from one type to another using built-in functions such as `int()`, `float()`, `str()`, and `bool()`.

```python
# Convert a string to an integer
age_str = "25"
age_int = int(age_str)      # 25

# Convert an integer to a string
num = 100
num_str = str(num)          # "100"

# Convert an integer to a floating-point number
x = 5
x_float = float(x)          # 5.0

# Convert a floating-point number to an integer (truncates the decimal part)
y = 3.9
y_int = int(y)              # 3, not 4

# Convert values to Boolean
print(bool(0))      # False
print(bool(1))      # True
print(bool(""))     # False
print(bool("hi"))   # True
```

**Important:** `int()` truncates a floating-point value toward zero. It does not round to the nearest integer.

## String Formatting with f-Strings

F-strings, also known as formatted string literals, were introduced in Python 3.6. They provide a concise and readable way to include variables and expressions in strings.

Add `f` or `F` before the opening quotation mark. Then place variables or expressions inside curly braces `{}`.

```python
name = "Alice"
age = 25

print(f"Name: {name}, Age: {age}")  # Name: Alice, Age: 25

# Include expressions directly
a, b = 3, 5
print(f"{a} + {b} = {a + b}")       # 3 + 5 = 8
```

## Operators

### Arithmetic Operators

| Operator | Name | `int` | `float` | `str` | `bool` | `NoneType` |
|---|---|---|---|---|---|---|
| `+` | Addition | Adds numbers | Adds numbers | Concatenates strings | `True` = 1, `False` = 0 | Not supported |
| `-` | Subtraction | Subtracts numbers | Subtracts numbers | Not supported | `True` = 1, `False` = 0 | Not supported |
| `*` | Multiplication | Multiplies numbers | Multiplies numbers | Repeats strings | `True` = 1, `False` = 0 | Not supported |
| `/` | Division | Returns a `float` | Returns a `float` | Not supported | `True` = 1, `False` = 0 | Not supported |
| `//` | Floor division | Floor division | Floor division | Not supported | `True` = 1, `False` = 0 | Not supported |
| `%` | Modulo | Returns the remainder | Returns the remainder | Not supported | `True` = 1, `False` = 0 | Not supported |
| `**` | Exponentiation | Raises a number to a power | Raises a number to a power | Not supported | `True` = 1, `False` = 0 | Not supported |

Examples:

```python
# int
print(5 + 3)        # 8
print(5 - 3)        # 2
print(5 * 3)        # 15
print(5 / 3)        # 1.666...
print(5 // 3)       # 1
print(5 % 3)        # 2
print(5 ** 3)       # 125

# float
print(5.0 + 3.0)    # 8.0
print(5.0 - 3.0)    # 2.0
print(5.0 * 3.0)    # 15.0
print(5.0 / 3.0)    # 1.666...
print(5.0 // 3.0)   # 1.0
print(5.0 % 3.0)    # 2.0
print(5.0 ** 3.0)   # 125.0

# str
print("Hello" + "World")  # "HelloWorld"
print("Hi" * 3)           # "HiHiHi"

# bool (True = 1, False = 0)
print(True + True)   # 2
print(True * 5)      # 5
print(False * 10)    # 0

# NoneType: arithmetic operations are not supported
# print(None + 1)    # TypeError
```

**Note:** `//` performs floor division, which rounds the result down toward negative infinity. For positive numbers, this is equivalent to discarding the fractional part. For negative numbers, the distinction matters.

### Comparison Operators

Comparison operators compare two values and return a Boolean result (`True` or `False`).

| Operator | Name | `int` | `float` | `str` | `bool` | `NoneType` |
|---|---|---|---|---|---|---|
| `==` | Equal to | Numeric comparison | Numeric comparison | Compares contents | `True == 1`, `False == 0` | `None == None` |
| `!=` | Not equal to | Numeric comparison | Numeric comparison | Compares contents | `True != 0` | `None !=` a non-`None` value |
| `<` | Less than | Numeric comparison | Numeric comparison | Lexicographic comparison | `False` = 0, `True` = 1 | Not supported |
| `>` | Greater than | Numeric comparison | Numeric comparison | Lexicographic comparison | `False` = 0, `True` = 1 | Not supported |
| `<=` | Less than or equal to | Numeric comparison | Numeric comparison | Lexicographic comparison | `False` = 0, `True` = 1 | Not supported |
| `>=` | Greater than or equal to | Numeric comparison | Numeric comparison | Lexicographic comparison | `False` = 0, `True` = 1 | Not supported |

```python
# int
print(5 == 5)       # True
print(5 != 3)       # True
print(5 > 3)        # True

# float
print(5.0 == 5.0)   # True
print(5.0 != 3.0)   # True
print(5.0 > 3.0)    # True

# str
print("abc" == "abc")     # True
print("abc" != "def")     # True
print("abc" < "def")      # True
print("A" < "a")          # True

# bool
print(True == 1)          # True
print(False == 0)         # True
print(True > False)       # True

# NoneType
print(None == None)       # True
print(None != 0)          # True
print(None != False)      # True
# print(None > 0)         # TypeError
```

**Important notes:**

- String comparisons are lexicographical and use Unicode code points. They are not limited to ASCII.
- `bool` is a subclass of `int`, so `True == 1` and `False == 0` evaluate to `True`.
- Use `is None` or `is not None` when checking whether a value is `None`. For example, write `value is None` rather than `value == None`.
- `None` does not support ordering comparisons such as `None > 0`.

### Chained Comparisons

Python supports chained comparisons, allowing you to write multiple comparison operators in a way that resembles mathematical notation.

```python
x = 5

# A conventional approach
print(x > 1 and x < 10)   # True

# Python's chained comparison syntax
print(1 < x < 10)         # True
print(1 < x <= 5)         # True
print(5 <= x < 10)        # True
print(1 < x < 3)          # False

# More complex chained comparisons
print(1 < x < 10 < 100)   # True
```

**Equivalent expression:** `a < b < c` is equivalent to `a < b and b < c`. The middle expression, `b`, is evaluated only once.

### Assignment Operators

Assignment operators provide shorter ways to update the value of a variable.

| Operator | Example | Equivalent expression | Supported types |
|---|---|---|---|
| `=` | `a = 5` | — | All types |
| `+=` | `a += 3` | `a = a + 3` | `int`, `float`, `str` |
| `-=` | `a -= 3` | `a = a - 3` | `int`, `float` |
| `*=` | `a *= 3` | `a = a * 3` | `int`, `float`, `str` |
| `/=` | `a /= 3` | `a = a / 3` | `int`, `float` |
| `//=` | `a //= 3` | `a = a // 3` | `int`, `float` |
| `%=` | `a %= 3` | `a = a % 3` | `int`, `float` |
| `**=` | `a **= 3` | `a = a ** 3` | `int`, `float` |

```python
# int
a = 10
a += 5    # a = 15
a -= 3    # a = 12
a *= 2    # a = 24
a /= 4    # a = 6.0; /= produces a floating-point result

# str
s = "Hello"
s += " World"  # s = "Hello World"
s *= 2         # s = "Hello WorldHello World"
```

### The Walrus Operator (`:=`)

Python 3.8 introduced the **assignment expression**, commonly known as the walrus operator (`:=`). It allows you to assign a value to a variable as part of an expression.

```python
# Traditional approach: assign first, then check the condition
line = input("Enter text: ")

while line != "quit":
    print(f"You entered: {line}")
    line = input("Enter text: ")

# Using the walrus operator: assign and check in one expression
while (line := input("Enter text: ")) != "quit":
    print(f"You entered: {line}")
```

**Note:** The walrus operator was introduced in Python 3.8. It is not supported in earlier versions.

### Logical Operators

| Operator | Description | Return-value behavior |
|---|---|---|
| `and` | Logical AND | Returns the first falsy operand; otherwise, returns the second operand. |
| `or` | Logical OR | Returns the first truthy operand; otherwise, returns the second operand. |
| `not` | Logical NOT | Returns `True` or `False`. |

**Truthiness of common built-in values:**

- `int`: `0` is falsy; other integers are truthy.
- `float`: `0.0` is falsy; other floating-point values are truthy.
- `str`: `""` is falsy; non-empty strings are truthy.
- `bool`: `False` is falsy; `True` is truthy.
- `NoneType`: `None` is falsy.

```python
# int
print(0 and 5)        # 0 (0 is falsy, so and returns 0)
print(3 and 5)        # 5 (3 is truthy, so and returns 5)
print(0 or 5)         # 5 (0 is falsy, so or returns 5)
print(3 or 5)         # 3 (3 is truthy, so or returns 3)
print(not 0)          # True
print(not 5)          # False

# float
print(0.0 and 5.0)    # 0.0
print(3.0 and 5.0)    # 5.0
print(not 0.0)        # True

# str
print("" and "hello")       # "" (an empty string is falsy)
print("hi" and "hello")     # "hello"
print(not "")               # True
print(not "hello")          # False

# bool
print(True and False)       # False
print(True or False)        # True
print(not True)             # False

# NoneType
print(None and True)        # None
print(None or True)         # True
print(not None)             # True
```

**Important:** `and` and `or` do not necessarily return Boolean values. They return one of their operands. This behavior is called short-circuit evaluation.

### Conditional Expressions (Ternary Expressions)

A conditional expression is a concise way to write an `if-else` expression. It selects one of two values based on a condition.

**Syntax:**

```python
result = value_if_true if condition else value_if_false
```

Example:

```python
score = 85

# Traditional approach
if score >= 60:
    result = "Pass"
else:
    result = "Fail"

# Conditional expression (more concise)
result = "Pass" if score >= 60 else "Fail"
print(result)  # Pass

# Nested conditional expression (avoid excessive nesting)
age = 25
category = "Young adult" if age < 40 else ("Middle-aged" if age < 60 else "Older adult")
```

**Note:** Conditional expressions work best for simple decisions. For more complex logic, use a traditional `if-else` statement to keep your code readable.

## Input and Output

### Output with `print()`

The `print()` function displays output in the console.

```python
# Print a string
print("Hello, World!")

# Print multiple values separated by spaces
print("Age:", 25)

# Specify a custom separator
print("a", "b", "c", sep="-")  # a-b-c

# Specify a custom ending (the default is a newline)
print("Hello", end=" ")
print("World")  # Hello World
```

### Input with `input()`

The `input()` function reads user input and always returns a string.

```python
# Get input from the user
name = input("Enter your name: ")
print("Hello,", name)

# input() returns a string
age_str = input("Enter your age: ")
age = int(age_str)  # Convert the string to an integer
print("Next year, you will be", age + 1)
```

## Control Flow

### Conditional Statements

| Syntax | Description |
|---|---|
| `if condition:` | Executes the code block when the condition is `True`. |
| `elif condition:` | Checks another condition if all preceding conditions were `False`. |
| `else:` | Executes the code block if all preceding conditions were `False`. |

```python
# Basic if-else statement
age = 18

if age >= 18:
    print("Adult")
else:
    print("Minor")

# if-elif-else statement
score = 85

if score >= 90:
    grade = "A"
elif score >= 80:
    grade = "B"
elif score >= 60:
    grade = "C"
else:
    grade = "D"

print(f"Grade: {grade}")

# Single-line if-else (conditional expression)
result = "Pass" if score >= 60 else "Fail"
```

**Note:** Python uses indentation (typically four spaces) to define code blocks instead of curly braces.

### The `pass` Statement

The `pass` statement is a placeholder that performs no operation. It is useful when Python syntax requires a statement, but you have not implemented the logic yet.

```python
# Placeholder inside a loop
i = 0

while i < 5:
    pass  # No operation for now
    i += 1

# Placeholder inside a conditional block
if True:
    pass  # TODO: Implement this later
```

### Loops

#### The `while` Loop

A `while` loop repeatedly executes a block of code as long as its condition remains `True`.

```python
# Basic while loop
count = 0

while count < 5:
    print(count)
    count += 1

# A while loop that continues until the user enters "quit"
user_input = ""

while user_input != "quit":
    user_input = input("Enter 'quit' to exit: ")
    print(f"You entered: {user_input}")
```

#### Loop Control Statements

| Statement | Description |
|---|---|
| `break` | Immediately terminates the entire loop. |
| `continue` | Skips the rest of the current iteration and proceeds to the next iteration. |

```python
# break: Stop when the first number greater than 5 is found
num = 1

while num <= 10:
    if num > 5:
        print(f"Found a number greater than 5: {num}")
        break
    num += 1

# continue: Skip odd numbers and print only even numbers
num = 0

while num < 10:
    if num % 2 != 0:
        num += 1
        continue

    print(num)  # 0, 2, 4, 6, 8
    num += 1
```

#### The Loop `else` Clause

A loop can have an `else` clause. The `else` block executes when the loop finishes normally, meaning it was not terminated by a `break` statement.

```python
# while loop with an else clause
count = 0

while count < 3:
    print(count)
    count += 1
else:
    print("The while loop completed normally")

# A common use case: searching for an item
num = 1

while num <= 9:
    if num == 4:
        print("Found: 4")
        break
    num += 2  # Simulate iterating over odd numbers: 1, 3, 5, 7, 9
else:
    print("Not found: 4")  # Executes because 4 is not in the sequence
```

**Key distinction:**

- If a loop terminates because of `break`, its `else` block does **not** execute.
- If a loop finishes normally, its `else` block **does** execute. This includes cases where `continue` was used.

## Exercises

Solutions are available in the `./answers` directory.

### Exercise 1: Predict the Output

Read the following code and predict the output of every `print()` statement. Write your answers in comments.

```python
# Variable definitions
a = 10
b = 3.5
c = "Python"
d = True
e = None

# 1. Data types and the type() function
print(type(a))
print(type(b))
print(type(c))
print(type(d))
print(type(e))
print(type(a) == int)

# 2. Type conversion
print(int(b))
print(float(a))
print(str(a) + c)
print(bool(0))
print(bool(""))
print(bool("hello"))

# 3. Arithmetic operators
print(a + 5)
print(a / 4)
print(a // 4)
print(a % 4)
print(a ** 2)
print(c * 2)

# 4. String formatting (f-strings)
name = "Alice"
age = 25

print(f"Name: {name}, Age: {age}")
print(f"Next year, you will be {age + 1}")
print(f"{a} + {5} = {a + 5}")

# 5. Comparison operators and chained comparisons
print(a > 5)
print(a == 10)
print(5 < a < 20)
print(c == "python")
print("A" < "a")

# 6. Logical operators
print(True and False)
print(True or False)
print(not d)
print(0 and 5)
print(3 or 5)
print("" and "hello")
print("hi" or "hello")
print(not None)

# 7. Conditional expressions
score = 85

result = "Pass" if score >= 60 else "Fail"
print(result)

level = "A" if score >= 90 else ("B" if score >= 80 else "C")
print(level)

# 8. Assignment operators
x = 10
x += 5
print(x)

x -= 3
print(x)

x *= 2
print(x)

x /= 4
print(x)

s = "Hi"
s += " Python"
print(s)

s *= 2
print(s)
```

### Exercise 2: Predict the Output of Loops and Conditional Statements

Read the following code and predict the output of every `print()` statement. Write your answers in comments.

```python
# 1. while loop + if-else
n = 1
result = 0

while n <= 5:
    if n % 2 == 0:
        result += n
    else:
        result -= n
    n += 1

print(result)

# 2. continue and break
num = 1

while num <= 10:
    if num == 3:
        num += 1
        continue

    if num == 7:
        break

    print(num)
    num += 1

# 3. Loop else clause
i = 0

while i < 3:
    print(i)
    i += 1
else:
    print("end")

# 4. Nested conditions
x = 15

if x < 10:
    print("A")
elif x < 20:
    if x % 2 == 0:
        print("B")
    else:
        print("C")
else:
    print("D")

# 5. Combined practice
a = 1
b = 0

while a <= 5:
    if a == 3:
        b += 10
    elif a % 2 == 0:
        b += a * 2
    else:
        b += a
    a += 1

print(b)
```

### Exercise 3: BMI Calculator

Write a BMI calculator that meets the following requirements.

1. **Get user input:** Use the `input()` function to get the user's height in meters and weight in kilograms.

2. **Calculate BMI:** Use the following formula:

   \[
   BMI = \frac{\text{Weight (kg)}}{\text{Height (m)}^2}
   \]

3. **Classify the result:** Determine the BMI category using the following reference ranges for Chinese adults:

   - BMI less than 18.5: Underweight
   - 18.5 ≤ BMI less than 24: Normal weight
   - 24 ≤ BMI less than 28: Overweight
   - BMI greater than or equal to 28: Obese

4. **Display the result:** Use an f-string to display the user's BMI and classification.

5. **Provide health suggestions:** Display a suggestion based on the classification. For example:

   - **Underweight:** Consider improving nutritional intake and engaging in appropriate physical activity.
   - **Normal weight:** Maintain healthy lifestyle habits.
   - **Overweight or obese:** Consider a balanced diet and increased physical activity.

**Example output:**

```text
Enter your height (meters): 1.75
Enter your weight (kilograms): 70
Your BMI is: 22.86
Category: Normal weight
Suggestion: Maintain healthy lifestyle habits. Keep it up!
```

### Exercise 4: Prime Number Finder

A **prime number** is a natural number greater than 1 that has exactly two positive divisors: 1 and itself.

For example, 2, 3, 5, 7, and 11 are prime numbers, while 4, 6, 8, and 9 are not.

Write a program that meets the following requirements.

1. **Get user input:** Use the `input()` function to get a starting number and an ending number.

2. **Validate the input:**
   - Both inputs must be positive integers (greater than 0).
   - The ending number must be greater than the starting number.
   - If the input is invalid, display an appropriate message and ask the user to enter the values again.

3. **Check for prime numbers:** Use loops to determine which numbers in the specified range are prime.

4. **Display the results:** Print all prime numbers in the range and count how many prime numbers were found.

**Example output:**

```text
Enter the starting number: 10
Enter the ending number: 50

Prime numbers between 10 and 50:
11 13 17 19 23 29 31 37 41 43 47

Total prime numbers: 11
```

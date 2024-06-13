# Definitions
constants

docker

environment

namespace statement

typedefs

function prototypes

function definition


# Introduction
A style guide is a set of mandatory requirements for layout and formatting. Uniform style makes it easier for you to read other’s code, and for others to read yours. A style guide makes you a more productive programmer because it reduces gratuitous choice. If you don’t have to make choices about trivial matters, you can spend your energy on the solution of real problems. [From Horstmann.]

# General Script Layout
Each script is a collection of lines of code, functions, and sometimes other files. Organize the material in each file as follows:

- a comment explaining the purpose of this file, along with your full preferred name and date
- the docker command or the environment setup needed to run script
- includes, if any
    - a namespace statement, if used
    - typedefs, defines, and global constants, if any
    - function prototypes (with documentation)
    - the main function definition, if present
    - other function definitions, if present

# Lexical Issues

## Naming Conventions
- All variable and function names start with a lowercase letter. Research shows that lower case with underscores (`first_player`) cause fewer errors than CamelCase (`firstPlayer`).

- All constants are in uppercase with UNDER_SCORE characters; for example, `CLOCK_RADIUS`.

Names must be long enough to be descriptive. Use first_player instead of fp. Local variables that are loop control variables that have no other meaning can be single letters (eg., i). Otherwise, do not use names such as `ctr`, `c`, `cntr`, `cnt`, `c2` for variables. Surely these variables all have specific purposes and can be named to explain their purpose (for example, `counter`, `score_counter`, and `student_counter`).

## Indentation and White Space

Use two spaces for indenting, with no tab characters.

Use blank lines freely to separate sections of code that are logically distinct.

Use a blank space around every binary operator (except the selection operators -> and . which we’ll study later).

```python
x.value=(-b-sqrt(b*b-4*a*c))/(2*a)  # bad 
x.value = (-b - sqrt(b * b - 4 * a * c)) / (2 * a)  # good
```

Do not leave a blank space between a unary operator (operators that perform operations on a single operand to produce a new value) and its argument.

```python
a = 1
b = ++ a  # bad
b = ++a  # good
```

Leave a blank space after, but not before, each comma or semicolon, before an open parenthesis, and after a close parenthesis in an expression. Do not leave a space after a (, {, or [ or before a ), }, or ] in an expression.

Leave a space before but not after the opening parenthesis of `if`, `while`, and `for` statements. Do not leave a space before the opening parenthesis of function calls.

```python
if (x == 0):
    y = 0

foo(a, (b + 2) / 3)

```
The maximum length for any line is 78 characters. If you must break a statement, add at least one indentation level for the continuation line(s), and end the previous line with an operator if possible

```python
a[n] = .................................................. +
       .................
```

## Braces
In Python, use indentation to define code blocks, instead of braces. Make sure each code block is indented consistently.

```
while i < n: 
    print(a[i]) 
    i += 1  # good
```

However in other languages, such as R, Opening and closing braces must line up vertically in line with the control construct whose block they form. On any line there can be at most one brace.

```R
while (i < n) { print(a[i]); i <- i + 1 }  # bad

while (i < n) {  # good
   print(a[i])
   i <- i + 1
} 
```  
  
## If-Else and While
The if, else, and any additional elif should be aligned, each by itself on a line.

```python
if x == 0:
    foo()  # good
elif x == 1:
    bar()
else:
    foobar()  
```
    
The while structure should be formatted this way:

```
while True:
    foo()
    if x != 0:
        bar()
```

## Unstable Layout
Some programmers take pride in lining up certain columns in their code:

```python
first_record = some_value
last_record  = some_other_value
cutoff       = a_third_value
```

This is superficially neat, but the layout is not stable under change. A new variable name that is longer than the preallotted number of columns requires that you move all entries around:

```python
first_record          = some_value
last_record           = some_other_value
cutoff                = a_third_value
marginal_fudge_factor = one_more_value
```

This is a trap that leads you to decide to use a short variable name like `mff`. Instead use a simple layout that is easy to maintain as your program changes.

```
first_record = some_value
last_record = some_other_value
cutoff = a_third_value
marginal_fudge_factor = one_more_value
```

Every function must have a comment explaining the purpose of the function and should be in docstring format. Start with triple quotes """, document every parameter and the return value, and finish with triple quotes """.

```python
def get_rand_in_range(low, high):
    """
    Get a random value between low and high
    
    :param low: the smallest random value
    :param high: the largest random value
    :return: a random value between low and high
    """
```

Parameter names must be explicit and obvious:

```python
def remove(d, s):  # bad
def remove(department, severance_pay):  # good
```

# Variables and Constants

Do not define all variables at the beginning of a block. Instead, define each variable just before it is used.

```python
def example_function():
    # Don't
    x_old = 0.0
    x_new = 0.0
    done = False
    ...
```

```ptyhon
def example_function():
    # OK
    ...
    x_old = foo(input)
    done = False
    while not done:
        x_new = (x_old + a / x_old) / 2
        ...
    ...
```

Constants should be declared at the top of the function in which they are used, or globally if they will be used in more than one function. A constant should be declared only once in a file.

Do not define two or more variables in one definition. Instead, use two separate definitions.

```python
dimes, nickels = 0, 0  # Don't
dimes = 0  # OK
nickels = 0
```

Do not initialize variables unnecessarily. If the first use of a variable sets its value, it does not need to be initialized.

```python
foo = 0  # useless, immediately overwritten
while not done:
    foo = input()
    ...
```

Do not use magic numbers. A magic number is a numeric constant embedded in code, without a constant definition. Except in rare cases (e.g., using 3 to determine whether a number is divisible by 3), every number except –1, 0, 1, and 2 is considered magic. Sometimes even these are magic, if used as codes standing for some value. Use named constants instead.

** This is especially relevant when you are setting cutoffs in Bioinformatics, make sure that your cutoffs are clearly defined and documented**

```python
if p.get_x() < 300:  # Don't
WINDOW_WIDTH = 300
...
if p.get_x() < WINDOW_WIDTH:  # OK
if strategy == 1:  # No clue what 1 means
if strategy == SMART_MODE:  # Much better
```
Even the most seemingly reasonable cosmic constant is going to change one day. You think there are 365 days per year? Your customers on Mars are going to be pretty unhappy about your silly prejudice. Make a constant so that you can easily produce a Martian version without trying to find all the 364s, 365s, and 366s in your code.

```
DAYS_PER_YEAR = 365
```

# Control Flow

## The for Statement

Do not use the for loop for weird constructs, especially with side effects. Make such a loop into a while loop. That way, the sequence of instructions is much clearer.

```python
for a in range(2, iterations):
    a *= 2
    print(x_new)  # Don't
```

```python
a *= 2
while count < ITERATIONS:  # OK
    ...
    print(x_new)
```

## Nonlinear Control Flow

Use the switch statement sparingly, for a number of reasons. Normally, use if - else instead.
The break and continue statements are almost always a sign of sloppy thinking. Use another bool variable to control the execution flow. And NEVER break from the middle of a for loop.

## Empty if Clauses

```python
if x == 0:
    # do nothing -- this is bad
else:
    average = y / x
```   

```python
if x != 0:
    average = y / x  # no else clause -- much better
```

# Directory Structure 
1. never puts spaces in directory names

Inspire by: Jon Beck
Note: This type guide was originally written for C++
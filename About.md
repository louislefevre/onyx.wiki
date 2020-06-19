## What is the Onyx Compiler?
The Onyx Compiler is a program created to parse and compile Onyx syntax, or to put it simply, its what allows users to run code and produce an output. On the other hand we have Onyx, which is the name of the programming language that the code is written in.

## Who is it for?
The compiler is designed to be used by beginner programmers who are looking to learn the basics of programming, regardless of age. The idea is that it uses clear terminology to help users better understand what each piece of functionality does, with detailed error message feedback for guiding learners when solving problems. The goal is that once a user can implement simple programs in this language and understand how it works, they have successfully learned the foundational concepts of programming. 

## What are its features?
The language is limited to the main features found in common programming languages: variable assignments, simple data types, mathematical operators, conditionals, and loops. In order to keep things simple and avoid learning the differences between features with similar functionality, each one is used only in a single context and kept minimal as possible. For example:
- Variables
  - Variables do not need to be declared and may be assigned different types.
  - Doesn't support use of different types together.
- Data Types
  - Supports int, double, boolean and string.
  - Doesn't support have float, char, short, byte, long.
- Operators
  - Supports equals, plus, minus, divide, multiply, modulo, power, and all the assignment variations).
  - Doesn't support increment and decrement.
- Conditionals
  - Supports if statements.
  - Doesn't support switch/case statements.
- Loops
  - Supports for-style loops.
  - Doesn't support while loops or for-each loops.

## Example
```
a = 10
b = 20
c = true
d = false
e = "string"
var = 0

if a <= b  # if a is less than or equal to b
{
    loop i from 1 to 10  # inclusive
    {
        var += i
        if i == 10
            var *= 5
    }
}
else
{
    var = 10
}

var  # prints var
```
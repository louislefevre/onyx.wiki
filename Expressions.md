## What are expressions?
An expression refers to any code that results in a value. For example, the sum of two numbers would be an expression, or even just a single value on its own would also be an expression. Here are some examples:
```
* 20
* 5 + 10
* "my string"
* "my" + "string"
* true
* false
```

## Can expressions be written on their own?
In Onyx, an expression cannot be written on its own and can only be used within a statement. This is because writing an expression on its own without doing anything with it is a waste, since the value isnt being stored or printed in any way. If you wish to print the value of an expression out, you'll have to assign it to a variable first.

Note that this is not the case in the REPL.

## What makes expressions different from statements?
An expression is part of what makes up a statement. A single statement may contain multiple expressions, each of which represents an individual piece. For example, here is a statement that contains multiple expressions:
```
var = 10 + 20
```
In this example, '10 + 20' is an individual expression, which in this case represents the two values being added together. The entire line, however, is whats known as an assignment statement, as we are assigning the result of '10 + 20' to the variable 'var'.

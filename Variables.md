## What are variables?
Variables are used to store values and represent them in expressions. For example, by storing the value '5' in a variable named 'var', that variable can now be used to represent the number 5. Once a value has been assigned to a variable, they can be used within expressions. Here are some examples of variables being assigned, and then used in an expression: 
```
var = 5
my_var = 10
result = var + my_var
result

15
```
The values contained within the variables 'var' and 'my_var' are added together, with the sum being stored in a third variable called 'result'. We can print the value of 'result' by simply writing the name of the variable on its own.
```
aaa = "my string"
new_text = aaa + " is great!"
new_text

my string is great!
```
Variables can store text in the form of strings as well as numbers. This example shows how the variable 'aaa', which contains the text "my string", has the text " is great!" added to the end of it. The outcome is a single piece of text, containing both the strings added together.
```
bbb = true
bbb

true
```
A variable can also just be printed on its own, and no mathematical operations are required for variable assignments. Again, simply just write out the name of the variable and its value will be printed.

## What can I name my variables?
A variable can have any name that uses only regular letters in the alphabet, as well as underscores. However, numbers cannot be used as part of a variables name.
### Valid Names
* a
* var
* my_var
* this_is_my_variable
### Invalid Names 
* var1
* var_2
* $$$
* @var

## Can I reassign a variable?
Yes! A variable can be reassigned to any other value, regardless of what it contained before. However, keep in mind you can only use the regular equals operator when doing this, and cannot use an assignmenting operator.
### Valid Reassignment
```
var = 10
var = "string"
```
### Invalid Reassignment
```
var = 10
var += "string"
```

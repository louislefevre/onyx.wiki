## What are data types?
Every value has a data type, which describes what kind of value it is. For example, you can have numbers or text, both of which are values but with different types. The follow describes each of the individual data types used in Onyx.

### Integers
An integer is any whole number, as in one that doesn't contain a decimal point. So whilst 10 would be an integer, 10.0 would not be. This also applies to negative numbers, so -20 would be an integer whilst -20.5 would not.

Note that an integer value has a limit of 2,147,483,647 for positive numbers, and -2,147,483,648 for negative numbers. Any higher or lower, and an error will occur.

### Double
A double is the opposite of an integer - it is any number that does contain a decimal point. So 10.0 would be a double, but 10 would not be. Again -20.5 would be a double, but -20 is not.

Note that a double in Onyx is only capable of storing up to a maximum of 15 decimal digits. Any more than this and an error will occur.

### Boolean
A boolean can only be two values: true or false. So to use the value true you simply write 'true', and for the value false you simply write 'false'.

### String
Strings are used to represent any piece of text. If you wanted to use the sentence "this is my text" in your program, you simply write it out as is and include quotation marks at the beginning and end. The opening quotes represent the start of the string, whilst the closing quotes represent the end. Both of these are necessary, otherwise an error will occur.

Its worth noting that you are not limited by what you can enter as a string, and every character on your keyboard can be represented.

## Are data types compatible?
Data types in Onyx are not compatible with one another, and values can only be used with values of the same type. For example, you can add two integers together, but cant add an integer and a double together. If you wish to do this, change the code so that the data types used match.

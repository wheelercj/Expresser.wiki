Welcome to the Expresser wiki!

This wiki explains the basics of how the program is implemented, not how to use it.

## Data types
The program takes a std::string as each of its inputs. For the input, there are three data types: numbers, operators, and alpha characters. Defined alpha characters and strings of alpha characters are collectively named "symbols". Currently, the program cannot yet do anything with symbols that are undefined. There are three different types of symbols: variables, functions, and macros. Variables are self-explanatory, and can be created by users. Functions and macros both fit the mathematical definition of "function" and are both referred to in README.md as functions, but are implemented in different ways. "Function" here and in the code refers to C++ functions that can be called by name by users; users cannot create this type of function. "Macros" are symbols associated with a formula expressed as a string, and act basically the same as [text-substitution macros](https://en.wikipedia.org/wiki/General-purpose_macro_processor); these can be created by users.

## How input is processed
Each time the program finds a character of one of the three basic data types (numbers, operators, and symbols), it will then check all following characters until it finds one of a different data type or the end of the input. How this substring of the input string is handled depends on its data type. The number and operator data types each get their own stack where they wait for operator precedence. When a variable is found in the input string, the program deletes the variable name and replaces it with its number value. If a macro or function is found, any arguments following its name are processed first. If the symbol is a macro, the resulting arguments are then defined as variables named by their parameters, and then the macro is expanded. If the symbol is a function, the simplified arguments are sent to C++ functions that can change their data types to whatever the symbol's corresponding C++ function needs before being sent to that particular C++ function. The result(s) of the program's functions could be printed out onto the screen or they could be returned to the input string, depending on how each function is written. Whether the symbol is a function or macro, its name and any following arguments are deleted from the input string and replaced by any returned value.

As of now, the program uses a lot of recursion. Whenever a macro or function is called with arguments by the user, almost the entire program is called again for each argument to simplify those arguments. In future updates, it would probably be best to change this to a stack-based approach for several reasons.

[Here's](https://www.lucidchart.com/invitations/accept/2ae1adcf-cd44-4052-8beb-5c5858ab059f) how some of the files in this program should probably be organized once [design patterns](https://en.wikipedia.org/wiki/Software_design_pattern) are used.

## Order of Operations
PEMDAS is a helpful guide for learning the order of operations, but is not precise enough for a computer. Here's this program's order of operations:
1. Operators within parentheses
2. Factorial
3. Exponent
4. Negation
5. Multiplication and Division
6. Addition and Subtraction
7. Modulo
8. Equality and Inequality
9. Assignment

Most operators' precedence with themselves is from left to right (e.g. `2/3/4` = `(2/3)/4`, not `2/(3/4)`), except for the exponent and assignment operators, e.g. `2^3^4` = `2^(3^4)`. Multiple assignments are possible in one input, i.e. `a = b = 5` will assign the value `5` to both variables `a` and `b`.
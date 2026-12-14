# Variables 

A variable stores a value. In C++, a variable is created with:
* Type
* Name
* Starting value

## Types

Here are the basic types:
```cpp
int // Stores a whole number
float // Stores a decimal
double // A more precise decimal
bool // Stores a boolean (true/false)
char // Stores a single character 
```

For example, creating a variable with the name 'x' with the type of 'int' makes x store a whole number.

## Declaration syntax

You can declare a variable with the following syntax:
```text
<type> <name> = <starting_value>;
```

You can also create a variable without initializing it to a starting value:
```text
<type> <name>;
```
But keep in mind that this variable now contains **uninitialized garbage**, which can lead to undefined behavior. 

Another way to create a variable with **default values** is:
```text
<type> <name>{ };
```
For example, the default value of each type:
* int -> 0
* float -> 0.0f ('f' is put after decimal values)
* bool -> false
* char -> '\0' (null character)

## Naming Conventions

The C++ community **doesn't enforce or use only one naming system**, meaning that you can use whatever naming you want! The most important thing is to **stay consistent**.
Common conventions include:
* PascalCase for structs, types, or classes (and sometimes functions)
* UPPER_SNAKE_CASE for macros or compile-time constants
* camelCase for variables, parameters, and sometimes functions
* snake_case used heavily by the standard library for functions

You can choose whatever style you want, but there's a few you shouldn't choose because they could lead to bugs/undefined behavior, or are just bad:
* Using names that are unclear to people reading you code 
* Leading underscores + first letter capital are reserved for the compiler/language in many contexts

## Practice

Look at this line of code:
```cpp
int x = 10;
float y = 3.5;
```
Then think about these questions:
* What is the difference between the x and y variable?
* What are the values of both variables?

<details>
<summary>Click to reveal answers</summary>

- **Difference:** `x` is an `int` (whole numbers), and `y` is a `float` (decimal numbers). Bonus catch: `3.5` without `f` is a `double` converted to `float`.
- **Values:** `x` is `10`, and `y` is `3.5`.

</details>

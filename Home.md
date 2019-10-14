Welcome to the fcal wiki!


## Basic Arithmetic operation

| Operation      | Operator | Phrases                     | Example                         |
| -------------- | -------- | --------------------------- | ------------------------------- |
| Addition       | +        | PLUS, AND, WITH, ADD        | `1 + 24`, `1 plus 3 plus 5`     |
| Subtraction    | -        | MINUS, SUBTRACT, WITHOUT    | `0.234 - 3.14`, `23 without 10` |
| Multiplication | \*       | TIMES, x, MULTIPLIEDBY, MUL | `1234 * 100`, `6665.01 MUL 001` |
| Division       | /        | DIVIDE, DIVIDEBY            | `(1+23)/(0.01)`                 |
| Power          | ^        | POW                         | `2 ^ 2 ^ 2 pow 23`              |
| Modulus        | mod      |                             | `134 mod 13`                    |
| Percentage     | of       |                             | `25% of 1024`, `10 of 234`      |

### Percentage operation

For general percentage operations like adding or subtracting percent of value, you can do
`12 + 24%`, `1230 - 23.23%`

## Variables

You can declare variables using `=` or `:` operator, you can also reassign them

> please note that you can't use variable names which is being used for phrases in operations and units

```sh
radius : 20cm
PI*radius^2
```
### Constants

| Variable name | Value                      |
| ------------- | -------------------------- |
| E             | 2.718281828459045235360287 |
| PI            | 3.141592653589793238462645 |
| PI2           | 6.28318530718              |

## Functions

You can use default
[functions](https://github.com/5anthosh/fcal/wiki/Functions)

```sh
abs(-23) + log(123)
```


## Units

you can convert one unit into another. Fcal will automatically convert units to perform operations if it's needed during conversion.

```sh
23day in sec
100min + 34sec + 1day + 10% of 100 day
```

you can find supported units here [Units](https://github.com/5anthosh/fcal/wiki/Units)
Lox is a:
- high-level
- dynamically typed
- object-oriented
- automatic memory managed

programming language

## Data Types

- **booleans** `true` and `false`
- **numbers** double-precision floating point (nothing else)
- **strings** enclosed within double quotes (and can be empty)
- **nil** represents nothing (`nil`)

## Expressions

### Binary Infix

- `+` addition
- `-` subtraction
- `*` multiplication
- `/` division
- `<` less than
- `<=` less than or equal
- `>` greater than
- `>=` greater than or equal
- `==` equality
- `!=` inequality
- `and` logical conjunction
- `or` logical disjunction

### Unary Prefix
- `-` arithmetic negation
- `!` logical negation

## Statements

- `print` - evaluates a single expression and displays the result to the user.
- expression statement - an expression followed by a semicolon.
- _block_ - zero or more statements encapsulated between `{` and `}`

## Variables

- declared via `var` statements (default value is `nil` if initializer is omitted)
- reassignment to any type can occur after declaration
- scoping: all variables have scope

## Control Flow

- `if` -- branch
- `while` -- pre-test loop
- `for` (c-style)

## Functions

- declaration via `fun`
- call via `name()`

### Closures

- can accept functions as parameters
- can return functions
- must be able to hold (or close over) referenced variables

## Classes

- have a name
- have any number of functions
- may provide an `init` function

### Inheritance

- done via `<` symbol with declaration
- `super` refers to the "parent" class

## Standard library

- `print`
- `clock()` - tracks time
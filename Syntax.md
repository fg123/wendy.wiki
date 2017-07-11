## Expressions

Expression grammar is defined in [ast.h](https://github.com/fg123/wendy/blob/master/headers/ast.h#L10):
    
    // WendyScript Syntax Grammar is defined as follows:
    //  expression_list ->  assignment | assignment "," expression_list
    //  expression      ->  assignment
    //  assignment      ->  or (("=" | "=>" | "+=" | "-=" | "*=" | "/=" | "\=") or)*
    //  or              ->  and (("or") and)*
    //  and             ->  comparison (("and") comparison))*
    //  comparison      ->  range (("in" | "!=" | "==" | "<" | ">" 
    //                              | "<=" | ">=" | "~") range)*
    //  range           ->  comparison (("->") comparison)*
    //  term            ->  factor (("-" | "+") factor)*
    //  factor          ->  unary (("*" | "/" | "\" | "%") unary)*
    //  unary           ->  ("-" | "!" | "~") unary | member
    //  member          ->  array "." member | array
    //  array           ->  function_call | function_call ("[" expression "]")*
    //  function_call   ->  primary | primary ("(" expression_list ")")*
    //  primary         ->  NUMBER | STRING | TRUE | FALSE | NONE | IDENTIFIER |
    //                      "(" expression ")" | "[" expression_list "]" |
    //                      "#:" "(" identifier_list ")" "{" statement_list "}" 
    // Inspired by https://lambda.uta.edu/cse5317/notes/node26.html

Grammar is parsed via a right-recursive descent parser into an abstract syntax tree. 

[ast.c](https://github.com/fg123/wendy/blob/master/src/ast.c#L37) shows the different types of expressions.
* **Literal Expression** (Primary Expression)
    ```
    "Hello"                         // String Literal
    10.23                           // Number Literal
    true | false | none             // Keyword Literal
    identifier                      // Identifier Literal
    [ PRIMARY, ... ]                // List Literal (generates a List Expression)
    ( EXPRESSION )                  // Parenthesized Expression
    #: (IDENTIFIER, ...) STATEMENT  // Lambda Literal (generates a Function Expression) 
    ```
* **Binary Expression**
* **Unary Expression**
* **Call Expression**

    Function call in the form of `IDENTIFIER(arg, ...)`.

* **List Expression**

    Generated from a List Literal

* **Function Expression**

    Either generated from a Lambda Literal or from a function identifier bind:
    ```
    let fn => (IDENTIFIER, ...) STATEMENT // which is equivalent to
    let fn = #:(IDENTIFIER, ...) STATEMENT
    ```

## Statements
Statements can be classified into three primary groups: 

1. **Expression Statements**
    
    These are simply expressions that sit on the top level of the code, which will be printed to the screen.
    ```
    "Hello World!"  // will print to the screen
    ```

2. **Block Statements**
    
    A list of statements can be used in place of a single STATEMENT by wrapping them in curly braces:
    ```
    { 
        STATEMENT
        STATEMENT
        STATEMENT
    }
    ```
    Semicolons are optional and the primary source file is parsed by default as a list of statements.
3. **Control Flow Statements**

### Control Flow Statements
[parse_statement() in ast.c](https://github.com/fg123/wendy/blob/master/src/ast.c#L338) shows the different statements and their syntax.

* **LET** Statement

    Binds an expression to an identifier.
    ``` 
    let IDENTIFIER = EXPRESSION
    let IDENTIFIER => (IDENTIFIER, ...) STATEMENT
    ```

* **IF** Statement

    Conditionally runs a block of code.
    ```
    if EXPRESSION STATEMENT 
    if EXPRESSION STATEMENT else STATEMENT
    ```

* **FOR** Statement

    ```
    for EXPRESSION STATEMENT
    ```
    Executes `STATEMENT` as long as `EXPRESSION` returns `true`.

    ```
    for IDENTIFIER:EXPRESSION STATEMENT
    ```
    Declares the `IDENTIFIER`. Iterates through EXPRESSION (which must be a List, String, or Range), sets `IDENTIFIER` to each element of the collection before executing `STATEMENT`
    and stops when each element of the collection has been visited. Modifying the collection during the loop may cause undefined behaviour.

* **STRUCT** Statement

    Defines a Structure to create Objects
    ```
    struct IDENTIFIER => (INSTANCE_MEMBER, ...) [STATIC_MEMBER, ...]
    struct IDENTIFIER:PARENT_IDENTIFIER => (INSTANCE_MEMBER, ...) [STATIC_MEMBER, ...]
    ```

* **INC** Statement

    Increments a Number variable by 1. 
    ```
    inc IDENTIFIER
    ```

* **DEC** Statement

    Decrements a Number variable by 1.
    ```
    dec IDENTIFIER
    ```

* **INPUT** Statement

    Prompts for user input and stores the inputted value in the given variable. If the input can be parsed as a Number, it will be stored as such, otherwise a String.
    ```
    input IDENTIFIER
    ```

* **@** Statement

    Prints the next expression but without appending a NEWLINE character.
    ```
    @EXPRESSION
    ```

* **RET** Statement

    Returns a value to the caller of the function.
    ```
    ret EXPRESSION
    ```

    
    
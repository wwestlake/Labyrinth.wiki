# LabLang Language Specification

## Overview

LabLang is a domain-specific language (DSL) designed for expressing commands and control structures in a fictional environment. This specification defines the syntax and semantics of LabLang, covering data types, expressions, commands, and control flow constructs.

## Data Types

LabLang supports several primitive and composite data types:

- IntType: Represents an integer.
- FloatType: Represents a floating-point number.
- StringType: Represents a string.
- BoolType: Represents a boolean value.
- ListType<DataType>: Represents a list of elements of a given DataType.
- FunctionType<DataType list, DataType>: Represents a function type that takes a list of DataType as parameters and returns a DataType.

## Directions

LabLang includes specific directional data types to represent movement directions:

- North
- South
- East
- West
- Up
- Down

## Expressions

Expressions in LabLang are used to represent computations, variables, control structures, and data manipulations. The following are the types of expressions supported:

- Literal(obj): Represents a literal value of any type.
- Variable(string): Represents a variable name.
- BinaryOp(string, Expression, Expression): Represents a binary operation (e.g., addition, subtraction).
- UnaryOp(string, Expression): Represents a unary operation (e.g., negation).
- FunctionCall(string, Expression list): Represents a function call with a name and a list of argument expressions.
- Lambda(string list, Expression): Represents a lambda function with parameters and a body expression.
- Conditional(Expression, Expression, Expression option): Represents an if-then-else conditional expression.
- Loop(LoopType, Expression, Expression): Represents a loop structure (while or for) with a condition and body.
- Let(string, Expression, Expression): Represents a let binding for variable declarations.
- List(Expression list): Represents a list of expressions.
- Map(Expression, Expression): Represents a map operation over a list with a function.
- Fold(Expression, Expression, Expression): Represents a fold operation over a list with an accumulator and a function.

## Loop Types

Loops in LabLang are represented with specific types to distinguish between while and for loops:

- While: Represents a while loop.
- For: Represents a for loop.

## Commands

Commands are the primary means of interaction in LabLang, defining actions to be executed. The following are the commands supported:

- Expr(Expression): Represents an expression command.
- DefineFunction(string, string list, Expression): Defines a function with a name, parameters, and a body.
- TryCatch(Expression, Expression): Represents a try-catch block with a try expression and a catch expression.
- Move(Direction): Represents a move command in a specific direction.
- Look: Represents a look command to observe the surroundings.
- LookAt(string): Represents a command to look at a specific target.
- PickUp(string): Represents a command to pick up an item.
- Drop(string): Represents a command to drop an item.
- Open(string): Represents a command to open something.
- Close(string): Represents a command to close something.
- Say(string): Represents a command to say something aloud.
- Whisper(string, string): Represents a command to whisper to someone.
- Attack(string): Represents a command to attack a target.
- Cast(string, string): Represents a command to cast a spell on a target.

## Syntax Definitions

### Literal Expressions

Literal ::= number | string | boolean

### Variable Expressions

Variable ::= identifier

### Binary Operations

BinaryOp ::= operator Expression Expression

### Unary Operations

UnaryOp ::= operator Expression

### Function Calls

FunctionCall ::= identifier '(' Expression (',' Expression)* ')'

### Lambda Expressions

Lambda ::= 'lambda' '(' identifier (',' identifier)* ')' '->' Expression

### Conditional Expressions

Conditional ::= 'if' Expression 'then' Expression ('else' Expression)?

### Loop Expressions

Loop ::= 'while' Expression 'do' Expression | 'for' identifier 'in' Expression 'do' Expression

### Let Expressions

Let ::= 'let' identifier '=' Expression 'in' Expression

### List Expressions

List ::= '[' (Expression (',' Expression)*)? ']'

### Map and Fold Operations

Map ::= 'map' Expression 'over' Expression

Fold ::= 'fold' Expression 'with' Expression 'over' Expression

### Commands

Command ::= Expr(Expression)
          | DefineFunction(string, string list, Expression)
          | TryCatch(Expression, Expression)
          | Move(Direction)
          | Look
          | LookAt(string)
          | PickUp(string)
          | Drop(string)
          | Open(string)
          | Close(string)
          | Say(string)
          | Whisper(string, string)
          | Attack(string)
          | Cast(string, string)

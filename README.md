# ANTLR-Interpreter
This project develops an interpreter for a simple, custom-designed programming language using ANTLR (Another Tool for Language Recognition). It features a grammar specification with support for typed variable declarations, expressions, functions, and control flow constructs.

## Grammar/Syntax Rules
The grammar specifies the core syntactic elements of the language:
* typed_idfr: Represents typed identifiers, such as int a.
* init_expr: Handles variable declarations that include an initial assignment.
* exp: Captures expressions, including arithmetic, logical, block, and control structures.
* dec: Defines functions and their associated signatures.
* body, block: Represent executable code blocks or function bodies.

In addition, the language provides support for:
* Primitive types: Integer, Boolean, and Unit
* Variable handling: Declaration and initialization mechanisms
* Expressions: Arithmetic and logical computations
* Control structures: Conditional (if–then–else) and iterative (while, repeat–until) constructs
* Functions: Definition and invocation
* Basic I/O: Operations such as print, space, and newline

## Structure of Repository
```
├── Codebase
│   ├── 278894
└── README.md
```

## Procedure
* Defined the language's syntax using context-free grammar, enabling ANTLR to automatically generate a parser for syntactic analysis.
* Constructed parse trees from user code and performed semantic analysis to ensure correctness, catching type mismatches, undeclared variables, and other logical errors.
* Implemented execution for valid code, alongside detailed error reporting to guide users in correcting invalid input.

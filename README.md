## Go interpreter written using go programming language go-in-go
higher order functions - functions that take other functions as arguments
REPL - 

## Parts of our interpreter
 1. the lexer
 2. the parser
 3. the Abstract Syntax Tree(AST)
 4. the internal object system
 5. the evaluator

 ## Why go
 Go is really easy to read and subsequently understand.With Go universal formatting style thanks to gofmt and a testing framework built-in, we can concetrate on our interpreter and not worry about 3rd party libraries,tools and dependencies
 The go code maps closely to other and possibly more low-level languages, like C,C++ and Rust.

 ## Lexical Analysis
 In order for us to work with source code we need to turn it into a more accessible form.
 We are going to change the representation of our source code two times before we evaluate it:
 The first transformation from source code to tokens is called lexical analysis or lexer for short.It is done by a lexer(also called tokenizer or scanner -some use one word or the other to denote subtle differences in behaviour, which we can ignore)

 Tokens themselves are small, easily categorizable data structures that are then fed to the parser, which does the second transformation and turns the tokens into an "Abstract Syntax Tree"

 White space charcters dont show up as tokens

```text
┌──────────────┐
│  sourcecode  │  
└──────────────┘
        |
┌──────────────┐
│  Tokens      │
└──────────────┘
        |
┌───────────────────────┐
│Abstract Syntax Tree   │
└───────────────────────┘
```

A `production lexer` might also attach the line number,column number and filename to a token.Why/ For example, to later output more useful error messages in the parsing stage.Instead of "error: expected semicolon token" it can output:

``error:expected semicolon token. line 42, column 23, program.monkey"``

## Defining our tokens
The first thing is to define the tokens our lexer is going output
Lets define our token data structure.Which fields does it need? As we just saw, we definititely need a "type" attribute, so we can distinguish between "intergers" and "right bracket" for example.And it also needs a field that holds the literal value of the token,so we can reuse it later and the information whether a "number" token is a 5 or a 10 doesnt get lost.

## The Lexer

it will take the source code as input and output the tokens that represent the source code.
It will go through its input and then output the next token it recognizes.
It doesnt need to buffer or save tokens, since there will only be one method called NextToken(), which will output the next token.
That means, we will initialize the lexer with our source code and then repeatedly call NextToken() on it to go through the source code,token by token, character by character. 
IN production it makes sense to attach filenames and line numbers to tokens, to better track down lexing and parsing errors.So it would be better to initialize the lexer with an io.Reader and the filename.
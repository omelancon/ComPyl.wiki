Let's get started with a simple example to give the user an idea of the syntax, basic features and capabilities of ComPyl. We will create a simple language, let's call it MiniPy, that will allow basic operations such as arithmetic, loops, booleans operations and printing.

## Lexer

First we need to write down the rules to convert a string (code) into tokens (keywords).


`from ComPyl import Lexer`

`rules = [`
    `(r"for", "FOR"),`
    `(r"if", "IF"),`
    `(r"else", "ELSE"),`
    `(r"print", "PRINT"),`
    `(r"\(", "L_PAR"),`
    `(r"\)", "R_PAR"),`
    `(r":", "SEMICOLON"),`
    `(r"/--_*--/", COMMENT, "non_greedy"),`
    `(r"\"[a-zA-Z0-9]*\"", "STRING"),`
    `(r"[a-zA-Z]+", "ID"),`
    `(r"[1-9][0-9]*", "INT"),`
    `(r"\053", "PLUS"),`
    `(r"\x2d", "MINUS"),`
    `(r"=", "ASSIGN"),`
    `(r"==", "EQ"),`
    `(r"[ \t]+", None)`
`]`
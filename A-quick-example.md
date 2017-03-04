Let's get started with a simple example to give the user an idea of the syntax, basic features and capabilities of ComPyl. We will create a simple language, let's call it MiniPy, that will allow basic operations such as arithmetic, loops, booleans operations and printing.

## Lexer

First we need to write down the rules to convert a string (code) into tokens (keywords). The rules are given as a list of tuples; the first element is the regular expression to be matched; the second is the token returned when a match is found; the third element is optional and allows to give some special instructions to the lexer, such as matching a rule non-greedily.


```
rules = [
    (r"for", "FOR"),
    (r"if", "IF"),
    (r"else", "ELSE"),
    (r"print", "PRINT"),
    (r"[a-zA-Z]+", "ID"),
    (r"[1-9][0-9]*", "INT"),
    (r"\(", "L_PAR"),
    (r"\)", "R_PAR"),
    (r":", "SEMICOLON"),
    (r"\053", "PLUS"),
    (r"\x2d", "MINUS"),
    (r"=", "ASSIGN"),
    (r"==", "EQ"),
    (r" ", None),
    (r"/--_*--/", None, "non_greedy")
]

lexer = Lexer(rules=rules)
lexer.set_line_rule("\n")
lexer.build()
```
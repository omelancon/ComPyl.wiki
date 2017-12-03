By now, you probably have a working [Lexer](https://github.com/omelancon/ComPyl/wiki/Lexer:-A-quick-example) that can output a stream of Tokens from a string. We will now demonstrate of to link this Lexer to a Parser to obtain a compiler that recognize an LR(1) grammar.

For the sake of the example, let's define a simple Lexer with the following rules:

```
rules = [
    (r"if", "IF"),
    (r"then", "THEN"),
    (r"else", "ELSE"),
    (r"end", "END"),
    (r"=", "EQUAL"),
    (r"[0-9]+", "INT"),
    (r"[a-zA-Z]+", "VAR")
]

lexer = Lexer(rules=rules)
lexer.set_line_rule("\n")
lexer.build()
```


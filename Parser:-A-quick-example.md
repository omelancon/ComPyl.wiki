By now, you probably have a working [Lexer](https://github.com/omelancon/ComPyl/wiki/Lexer:-A-quick-example) that can output a stream of Tokens from a string. We will now demonstrate of to link this Lexer to a Parser to obtain a compiler that recognize an LR(1) grammar.

For the sake of the example, let's use this simple Lexer with the following rules:

```python
from compyl.lexer import Lexer

rules = [
    (r"if", "IF"),
    (r"then", "THEN"),
    (r"else", "ELSE"),
    (r"end", "END"),
    (r"=", "EQUAL"),
    (r"[0-9]+", "INT"),
    (r"[a-zA-Z]+", "VAR"),
    (r" ", None)
]

lexer = Lexer(rules=rules)
lexer.set_line_rule("\n")
lexer.build()
```

## Parser

### Creating the parser

We first write down the rules our parser should accept. Rules are given as a `dict` which keys are the token to which the parser will reduce our stream and values are lists of rules given as tuples. Note that contrary to a lexer, a parser attempts to reduce a stream of token to an abstract syntax tree, so we need to provide it functions to build the nodes of such a tree. A good way to do this is to define classes which elements will be our nodes and pass the constructors to the parser.

```python
from compyl.parser import Parser

class Code:
    def __init__(self, stats):
        self.stats = stats

class If:
    def __init__(self, *args)
        self.cond = args[1]
        self.if_stat = args[3]
        self.else_stat = args[4]

class Declaration:
    def __init__(self, *args):
        self.var = args[0]
        self.value = int(args[2])

rules = {
    'code': [
        ('stats', Code)
    ],
    'stats': [
        ('stat', lambda x: x),
        ('stat stats', lambda x, y: [x] + y)
    ],
    'stat': [
        ('IF VAR THEN stat else_block? END', IF),
        ('VAR EQUAL INT', DECLARATION)
    ],
    'else_block : [
        ('ELSE stat', lambda x, y: y)
    ]
}

parser = Parser(rules=rules, terminal='code')
parser.build()
```

Hopefully this grammar contains no error and the Parser object is now ready to parse.

### Optional Token

You might have noticed that we wrote `else_block?` in the reduction rule for `stat`. The `?` indicates the token is optional.

If an optional token is not present in the pattern, the reducer function will be passed `None` instead. In that specific example it means that whenever we reduce `IF VAR THEN stat END`, then the function `If` is given `None` as fifth argument and the value of `END` is passed as sixth argument.

### Using the parser

We will now link the lexer we defined earlier to the parser and test it on some code.

```python
buffer = """
x = 1
if x then y = 1 else y = 4 end
if y then x = 2 end
"""

lexer.read(buffer)
token = lexer.lex() # Token object

while token:
    parser.parse(token)
    t = lexer.lex() # Token object

output = parser.end() # Code object
```

Here, `parser.end()` indicates to the parser that we reached the end of the stream/string/file, making it output the result if it is syntactically correct.

## Saving the Parser for later

In the same way as for the Lexer object, you can save and load the Parser. For that it suffices to use the `save` method of `Parser`.

```python
parser.save("my_parser.p")
```

Then it is possible to load back the parser.

```python
from compyl.parser import Parser

loaded_parser = Parser.load("my_parser.p")
```

ComPyl uses the `Dill` library to store the `Parser` object in a file and load it.
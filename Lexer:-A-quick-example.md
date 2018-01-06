Let's get started with a simple example to give the user an idea of the syntax, basic features and capabilities of ComPyl's Lexer. We will create a simple language, that will allow basic operations such as arithmetic, loops, booleans operations and printing.

## Lexer

### Creating the lexer

First we need to write down the rules to convert a string (code) into tokens (keywords). The rules are given as a list of tuples; the first element is the regular expression to be matched; the second is the token returned when a match is found; the third element is optional and allows to give some special instructions to the lexer, such as matching a rule non-greedily.


```python
from compyl.lexer import Lexer

rules = [
    (r"for", "FOR"),
    (r"break", "BREAK"),
    (r"if", "IF"),
    (r"else", "ELSE"),
    (r"print", "PRINT"),
    (r"[a-zA-Z]+", "ID"),
    (r"0|([1-9][0-9]*)", "INT"),
    (r"\(", "L_PAR"),
    (r"\)", "R_PAR"),
    (r":", "COLON"),
    (r"\+", "PLUS"),
    (r"-", "MINUS"),
    (r"=", "ASSIGN"),
    (r"==", "EQ"),
    (r"[ \t]", None),
    (r"/--_*--/", None, "non_greedy")
]

lexer = Lexer(rules=rules)
lexer.set_line_rule("\n")
lexer.build()
```

That's it! We created our lexer, it is ready to tokenize strings. But before actually lexing, let's explain some features that were used here.

### Some features

If everything in the above example seemed crystal clear to you, go ahead to using the lexer already!

First, you might have noticed that the two last rules do not have a string as token, but are given `None` instead. This is the way the lexer is informed that while you want to accept these pattern, they should be ignored and not return anything. Here we use them for skipping spaces and comments. In addition to a `str` or `None`, the second argument can be a `function`, [see later sections](https://github.com/omelancon/ComPyl/wiki/Lexer:-Building-the-rules) for more details.

Second, speaking of comments, the last instruction has been given the `non_greedy` tag as third argument. This tells the lexer that this rule should return at the first possible match. Otherwise the `_*` would consume even the `--/` that we want to use as the end of our comments.

Finally, ComPyl has a special way of implementing the rule for linebreaks. While it would be ok to simply add the pattern `"\n"` in the rules, we have the problem that our multi-line comment rule would consume some linebreaks and we couldn't trigger a line incrementer. Of course, there are ways around this, but ComPyl can do all the job for you if you use `set_line_rule` to give it the pattern you want to be considered as the linebreak. It will then increment the line number even if encountered inside other patterns.

### Using the lexer

Once the lexer is built with `build`, we want to feed it a string. Whoever already used a lexing tool should be familiar with the way this is done. We use `read` to feed a string to the lexer and then `lex` to return tokens until `None` is returned.

```python
buffer = """
x = 0

for:
    if x == 10:
        break;
    else:
        /-- We can comment a bit here --/
        print x;
"""

lexer.read(buffer)

tk = lexer.lex()

while tk:
    print(tk)
    tk = lexer.lex()
```

This will print the following

```
<Token ID line 2>
<Token ASSIGN line 2>
<Token INT line 2>
<Token FOR line 4>
<Token COLON line 4>
<Token IF line 5>
<Token ID line 5>
<Token EQ line 5>
<Token INT line 5>
<Token COLON line 5>
<Token BREAK line 6>
<Token SEMICOLON line 6>
<Token ELSE line 7>
<Token COLON line 7>
<Token PRINT line 9>
<Token ID line 9>
<Token SEMICOLON line 9>
```

### Saving the lexer for later

Building a lexer can be costly time wise and space wise, thus we want to be be able to save the lexer once we built it so we can load it later. For that it suffices to use the `save` method of `Lexer`.

```python
lexer.save("my_lexer.p")
```

Loading the lexer is done as easily.

```python
from compyl.lexer import Lexer

loaded_lexer = Lexer.load("my_lexer.p")
```

ComPyl uses the `Dill` library to store the `Lexer` object in a file and load it.
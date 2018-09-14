Let's get started with a simple example to give the user an idea of the syntax, basic features and capabilities of ComPyl's Lexer. We will create a simple language, that will allow basic operations such as arithmetic, loops, booleans operations and printing.

## Lexer

### Creating the lexer

A lexer is created by inheriting from `compyl.lexer.Lexer` and defining a set of rules. Attributes of the class define the rules to break a string into tokens. Attribute names are used as token names. Rules are then provided as regular expressions. Some optional arguments can also be associated to a rule, this will [be discussed in later sections](https://github.com/omelancon/ComPyl/wiki/Lexer:-Building-the-rules).

A lexer is an instance of the class defined this way.

```python
import compyl

class Lexer(compyl.Lexer):
    line_rule('\n')

    FOR = r'for'
    BREAK = r'break'
    IF = r'if'
    ELSE = r'else'
    PRINT = r'print'
    ID = r'[a-zA-Z]+'
    INT = r'0|([1-9][0-9]*)'
    L_PAR = r'\('
    R_PAR = r'\)'
    COLON = r':'
    PLUS = r'\+'
    MINUS = r'-'
    ASSIGN = r'='
    EQ = r'=='
    
    _ = r'[ \t]'
    _ = r'/--_*--/', 'non_greedy'

lexer = Lexer()
```

That's it! We created our lexer, it is ready to tokenize strings. But before actually lexing, let's explain some features that were used here.

### Some features

If everything in the above example seemed crystal clear to you, go ahead to using the lexer already!

First, you might have noticed that the two last rules are given the special name `_`. This is the way the lexer is informed that while you want to accept these pattern, they should be ignored and not return anything. Here we use them for skipping spaces and comments. In addition to a `str`, a `function` can be provided as extra argument, [see later sections](https://github.com/omelancon/ComPyl/wiki/Lexer:-Building-the-rules) for more details.

Second, speaking of comments, the last instruction has been given the `non_greedy` tag as second argument. This tells the lexer that this rule should return at the first possible match. Otherwise the `_*` would consume even the `--/` that we want to use as the end of our comments.

Finally, ComPyl has a special way of implementing the rule for linebreaks. While it would be ok to simply add the pattern `'\n'` in the rules, we have the problem that our multi-line comment rule would consume some linebreaks and we couldn't trigger a line incrementer. Of course, there are ways around this, but ComPyl can do all the job for you if you use `line_rule` to give it the pattern you want to be considered as the linebreak. It will then increment the line number even if encountered inside other patterns.

### Using the lexer

Once the lexer is instantiated, we want to feed it a string. Whoever already used a lexing tool should be familiar with the way this is done. We use `read` to feed a string to the lexer and then `lex` to return tokens until `None` is returned.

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
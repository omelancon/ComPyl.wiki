Similarly to a Lexer, a Parser is defined by writing a class inheriting from `compyl.Parser` where attributes are token names and values are reduction rules. Once you know how to write down your rules, your parser is ready to parse, provided your grammar has no [conflicts](https://github.com/omelancon/ComPyl/wiki/Parser:-Grammar-Errors).

# Rules

Reduction rules must be passed to the parser as a `list` of tuples of the form `(pattern, reducer)`. An example of rules under the correct format would look like this. A `pattern` is a string defining a sequence of token types to be reduced and a `reducer` is a callable returning a reduced value from the tokens.

```python
import compyl

class Parser(compyl.Parser, terminal='start'):
    imp = 'IMPORT PATH', lambda _, path: path
    start = 'imports? statements', my_reducer
    statement =\
        ('VAR EQUAL NUMBER', my_declaration_reducer),\
        ('PRINT VAR', my_print_reducer)
    statements =\
        ('statement statements', lambda s, sx: [s] + [sx]),\
        ('statement', lambda s: s)
    imports =\
        ('imp imports', lambda i, ix: [i] + [ix]),\
        ('imp', lambda i: i)
```

## Pattern

A pattern is a string that represents a sequence of tokens that can be reduced.

Token types as written in the patterns can only be formed of letters, numbers and underscore characters. This is to avoid collision with token types used internally by ComPyl.

Notice that in the above example we used uppercases for lexer tokens, that is token that were formed by the lexer and are not product of a reduction, and lowercases for parser tokens. This is a good practice to make your grammar more readable.

## Reducer

A reducer is a function that takes the values associated to the tokens in a given `pattern` as arguments and returns a value to associate with the new token. Let's have an example with one of the rules seen above.

```python
statement = 'VAR EQUAL NUMBER', my_reducer
```

Here `my_reducer` is a function that takes three arguments, the value behind the token `VAR`, the value behind `EQUAL` and the value behind `NUMBER`. It then outputs the value to associate with the token `statement` that is created by reducing. 

In this example `VAR`, `EQUAL` and `NUMBER` being capitalised indicates they are atomic tokens from the lexer, thus `my_reducer` will receive a `Token`.

The return value can be anything, thus the following would be valid reducers:

```python
def reducer1(var, _, num):
    return [var, num]

def reducer2(*args):
    return args

def reducer3(var, eq, num):
    return {'var': var, 'eq': eq, 'num': num}

# It would be also practical to use a lambda and declare it inline in the rules
lambda *args: len(args)
```

### Lexer's Token

The values associated to the tokens in the pattern that are reduced will be the one passed to the reducer provided in the rules. Although atomic tokens that come from a Lexer were never reduced and thus they will provide a Token object.

A Token has the following attributes: `type`, `value`, `pos`, `end_pos`, `lineno `and `params`.

We can thus make a reducer that recovers specific attributes of those Tokens.

```python
def declaration_reducer(var, eq, num):
    return {
        var: var.value,
        value: int(num.value),
        lineno: var.lineno
    }
```

You can read more about Tokens [here](https://github.com/omelancon/ComPyl/wiki/Lexer:-Token).

### Optional tokens

In the opening example we saw that we can have patterns of the form `'imports? statements'`. The `?` indicates that the token `import` is optional.

For our grammar this is equivalent to having two reduction patterns: `'imports statements'` and `'statements'`.

Although this does not mean that the reducer receives less arguments when the token is not present, instead the corresponding positional argument will be `None`.

### Class constructor as reducer

A neat way to define reducer is to declare a class and use its constructor.

```python
class IfStatement:
    def __init__(if_token, cond, _, if_stat, __):
        self.lineno = if.lineno
        self.cond = cond
        self.if_stat = if_stat

class Parser(compyl.Parser):
    ...
    if_statement = 'IF cond THEN stat END', IfStatement
```

## Terminal token

To define a grammar, at least one terminal token must also be provided with the rules. A string is accepted in a grammar only if after being fully reduced it yields a terminal token. A terminal token is provided as keyword argument.

```python
import compyl

class Parser(compyl.Parser, terminal='start'):
    ...

parser = Parser()
```

Although it is also possible to provide multiple terminal tokens.

```python
import compyl

class Parser(compyl.Parser, terminal=('start', 'other_start')):
    ...

parser = Parser()
```
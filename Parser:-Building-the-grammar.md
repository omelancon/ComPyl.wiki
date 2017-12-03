A Parser is defined by a set of reduction rules and a terminal token (or more). Once you know how to write down your rules, your parser is redy to parse, provided your grammar has no conflicts.

## Rules format

Rules must be passed to the parser as a `dict` with keys being the token to which patterns are reduced and values are a list of tuples. These tuples take the shape `(pattern, reducer)`. An example of rules under the correct format would look like this.

```
{
    'start': [
        ('imports? statements', my_reducer),
    ],
    'imports': [
        ('import imports', lambda i, ix: [i] + [ix]),
        ('import', lambda i: i)
    ]
    'import': [
        ('IMPORT PATH', lambda _, path: path)
    ],
    'statements': [
        ('statement statements', lambda s, sx: [s] + [sx]),
        ('statement', lambda s: s)
    ]
    'statement': [
        ('VAR EQUAL NUMBER', my_declaration_reducer)
        ('PRINT VAR', my_print_reducer)
    ]
}
```

### Pattern

A pattern such as `'VAR EQUAL NUMBER'` represents a sequence of token that can be reduced (to `statement` in this case). A pattern can be either given as a list of tokens as strings, but it is cleaner and more readable to write it as a single string where token types are separated by spaces.

Token types as written in the patterns can only be formed of letters, numbers and underscore characters. This is to avoid collision with token types used internally by ComPyl.

Notice that in the above example we used uppercases for lexer tokens, that is token that were formed by the lexer and are not product of a reduction, and lowercases for parser tokens. This is a good practice to make your grammar more readable.
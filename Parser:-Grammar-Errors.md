If a grammar has errors, either reduction cycles or conflicts, ComPyl will raise a `GrammarError` exception. The error message will provide information about the kind of error present in the grammar and try to help you locate it.

# Conflicts

Conflicts are the most common error encountered by a LR(1) parser. A conflict indicates that the grammar is ambiguous and that there exists a sequence of tokens after which the parser will not know which action to take.

When the parser fails to build the grammar due to conflicts, it will raise a `GrammarError` which message will list and explain all existing conflicts.

## shift/reduce
At every step the parser takes, it can only know about one token ahead. Thus it is possible that the parser is unable to know, with a single lookahead, what action should be taken after having encountered a sequence of tokens. There are two types of conflict: `shift/reduce` conflicts mean that the parser could reduce right away or shift to the next token in hope of reducing later, while `reduce/reduce` conflicts mean that the parser knows it should reduce, but it has more than one rule of reduction for the encountered sequence of tokens.

## reduce/reduce

# Reduction cycles

Reduction cycles happen when the parser could, through one or more steps, reduce a token to itself and cause an infinite loop. This kind of error will only happen if there is a chain of one-to-one reduction of the form `A -> B -> C -> ... -> A`, thus it is easy to identify and fix.

```python
rules = {
    'A': [('B', reducerA)],
    'B': [('C', reducerB)],
    'C': [('A', reducerC)]
}
parser = Parser(rules=rules, terminal='A')
parser.build()
```

This will raise a `GrammarError` exception with the following message.

```
Grammar errors detected | 1 reduce cycle
reduce cycle: the following reduction will never terminate
              A -> B -> C -> A
```

Notice that when a reduce cycle error exists the parser will not attempt to generate the parsing table for the grammar. So the grammar may still have conflicts but will not attempt to search for them.
If a grammar has errors, either reduction cycles or conflicts, ComPyl will raise a `GrammarError` exception. The error message will provide information about the kind of error present in the grammar and try to help you locate it.

# Conflicts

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

Notice that when a reduce cycle error exist the parser will not attempt to generate the parsing table for the grammar. So the grammar may still have conflicts but will not attempt to search for them.
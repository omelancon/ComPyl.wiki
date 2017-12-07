If a grammar has errors, either reduction cycles or conflicts, ComPyl will raise a `GrammarError` exception. The error message will provide information about the kind of error present in the grammar and try to help you locate it.

# Conflicts

Conflicts are the most common error encountered by a LR(1) parser. A conflict indicates that the grammar is ambiguous and that there exists a sequence of tokens after which the parser will not know which action to take.

When the parser fails to build the grammar due to conflicts, it will raise a `GrammarError` which message will list and explain all existing conflicts in the following format.

```
Grammar errors detected | x reduce/reduce | y shift/reduce
[A LIST OF reduce/reduce CONFLICTS]
[A LIST OF shift/reduce CONFLICTS]
```

## shift/reduce

A shift/reduce conflict means that there exist a sequence of tokens after which the parser will not know whether it should reduce or consume more tokens to reduce later. This often happen when the priority of some operation is not well defined such as in the dangling else problem.

```
rules = {
    'stat': [
        ('IF stat ELSE stat', if_else_statement_reducer),
        ('IF stat', if_statement_reducer)
    ]
}

parser = Parser(rules=rules, terminal='state')
parser.build()
```

This will raise a `GrammarError` with the following message

```
Grammar errors detected | 1 shift/reduce
shift/reduce: IF IF stat . ELSE  can shift or reduce to
              IF stat . ELSE
```

What this means is that when encountering a nested if-else statement, the parser cannot decide if the upcoming else block belong to the outer or to the inner if-else statement.

There are different language design choices that can solve the issue. One would be to make the else block mandatory, indicating that the else block will always belong to the inner if-else statement.

Another commonly used choice is to add a closing token to the if-else statement

```
rules = {
    'stat': [
        ('IF stat ELSE stat SEMICOLON', if_else_statement_reducer),
        ('IF stat SEMICOLON', if_statement_reducer)
    ]
}

parser = Parser(rules=rules, terminal='state')
parser.build()
```

This grammar will be built without conflicts.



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
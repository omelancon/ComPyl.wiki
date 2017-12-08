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

A shift/reduce conflict means that there exist a sequence of tokens after which the parser will not know whether it should reduce or consume more tokens to reduce later. Here are common examples of shift/reduce conflicts.

### Dangling else conflict

One of the most common `shift/reduce` arises when the priority of some operation is not well defined such as in the dangling else problem.

```python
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

```python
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

### Priority of arithmetic operations

Another common `shift/reduce` is caused by not defining an order of operations when parsing arithmetic.

```python
rules = {
    'exp': [
        ('exp PLUS exp', PlusReducer),
        ('exp TIMES exp', TimesReducer),
        ('LEFT_PAR exp RIGHT_PAR', ParenthesesReducer),
        ('NUMBER', Number),
        ('VARIABLE', Variable)
    ]
}

parser=Parser(rules=rules, terminal='exp')
parser.build()
```

In this example, the string `x + y * 10` is syntactically correct, but it is ambiguous whether we meant `x + (y * 10)` of `(x + y) * 10` as rules allow to reduce to both of these. That is why we receive multiple errors regarding `shift/reduce` conflicts.

```
Grammar errors detected | 8 shift/reduce
shift/reduce: LEFT_PAR exp PLUS exp . PLUS  can shift or reduce to
              LEFT_PAR exp . PLUS
shift/reduce: LEFT_PAR exp PLUS exp . TIMES  can shift or reduce to
              LEFT_PAR exp . TIMES
shift/reduce: LEFT_PAR exp TIMES exp . PLUS  can shift or reduce to
              LEFT_PAR exp . PLUS
shift/reduce: LEFT_PAR exp TIMES exp . TIMES  can shift or reduce to
              LEFT_PAR exp . TIMES
shift/reduce: exp PLUS exp . PLUS  can shift or reduce to
              exp . PLUS
shift/reduce: exp PLUS exp . TIMES  can shift or reduce to
              exp . TIMES
shift/reduce: exp TIMES exp . PLUS  can shift or reduce to
              exp . PLUS
shift/reduce: exp TIMES exp . TIMES  can shift or reduce to
              exp . TIMES
```

To fix that problem, we must provide an order of operations through our rules like so.

```python
rules = {
    'exp': [
        ('factor PLUS factor', Addition),
        ('factor', lambda x: Factor)
    ],
    'factor': [
        ('atomic TIMES atomic', Multiplication),
        ('atomic', Atomic)
    ],
    'atomic':[
        ('NUMBER', Number),
        ('VARIABLE', Variable),
        ('LEFT_PAR exp RIGHT_PAR', lambda _, e, __: e)
    ]
}

parser=Parser(rules=rules, terminal='exp')
parser.build()
```

What the previous rules do is make sure that to reduce a `'exp'` token, in the string, say `x + (y * 10)`, it must previously have passed by the step allowing the reduction comprising the `'TIMES'` token, thus giving priority to the multiplication as desired. This grammar then builds without error.

## reduce/reduce

A reduce/reduce conflict is a more serious grammar error. It means that after seeing a sequence of token, the parser knows it must reduce, but it has multiple rules to do so at this given state. Here are some examples and ways to fix them.

### A basic example

Let's start with a basic example where two rules obviously reduce on the same pattern to see what happens.

```python
rules = {
    'start': [('a', start_reducer),
              ('b', start_reducer)],
    'a': [
        ('A B C', a_reducer)
    ],
    'b': [
        ('A B C', b_reducer)
    ]
}

parser = Parser(rules=rules, terminal='start')
parser.build()
```

As expected, we get a `GrammarError` explaining that the pattern `'A B C'` can be reduced either to an `a` or to a `b`

```
Grammar errors detected | 1 reduce/reduce
reduce/reduce: A B C .  can reduce to
               a .
               b .
```

### Empty lists

Suppose the following grammar is used to parse a list that either contains letters or numbers and is allowed to be empty.

```python
rules = {
    'list': [
        ('list_of_letters', reduce_list_of_letters),
        ('list_of_numbers', reduce_list_of_numbers)
    ],
    'list_of_letters': [
        ('', lambda: []),
        ('LETTER list_of_letters', lambda hd, tl: [hd] + tl)
    ],
    'list_of_numbers': [
        ('', lambda: []),
        ('NUMBER list_of_numbers', lambda hd, tl: [hd] + tl)
    ]
}

parser = Parser(rules=rules, terminal='list')
parser.build()
```

The parser informs us that the language is ambiguous.

```
Grammar errors detected | 1 reduce/reduce
reduce/reduce: .  can reduce to
               list_of_numbers .
               list_of_letters .
```

What this means is that when encountering an empty list, it is ambiguous whether it is an empty list of letters or an empty list of numbers. Since this should not be relevant to the parser, we solve the issue by moving the pattern for empty lists up to the `list` rule.

```python
rules = {
    'list': [
        ('', reduce_empty_list)
        ('list_of_letters', reduce_list_of_letters),
        ('list_of_numbers', reduce_list_of_numbers)
    ],
    'list_of_letters': [
        ('LETTER', lambda hd: [hd]),
        ('LETTER list_of_letters', lambda hd, tl: [hd] + tl)
    ],
    'list_of_numbers': [
        ('NUMBER', lambda hd: [hd]),
        ('NUMBER list_of_numbers', lambda hd, tl: [hd] + tl)
    ]
}
```

These rules build without error.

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
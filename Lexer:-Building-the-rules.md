Building the lexer revolves mostly around writing down its rules. Once this is done, the lexer can be built and used to tokenize a string.

# Pattern rules

The rules are passed to the lexer as a list of tuples `(pattern, instruction, [tag])`. In this section we will examine the `instruction` and `tag` arguments, the `pattern` are regular expression which are discussed in [another section](https://github.com/omelancon/ComPyl/wiki/Lexer:-Regular-Expressions), but have a relatively straightforward syntax.

## Instruction
The second element in a rule-as-tuple is what we call the instruction. It tells the lexer what to do when the lexer finds a match. It can be of three types, `string`, `None` or `function`.

### Instruction as string

When the lexer finds a match and the instruction is a `string`, it simply return a `Token` of `type`  set to instruction. The string entirely define how the `Token` is recognized by the later, thus the two following rules are equivalent:

```python
# rules1 and rules2 behave identically

rules1 = [
    ("foo", "ID"),
    ("bar", "ID")
]

rules2 = [
    ("(foo)|(bar)", "ID")
]
```

In general, we recommend using only capital letters and underscores for instructions, as a convention. In particular, avoid using spaces, tabs or linebreaks as they will probably be forbidden later on.

### Instruction as None
When the instruction is `None`, the lexer will ignore the matched string. This means it will accept it as part of the language, but will simply continue tokenizing the string without returning a token.

### Instruction as function
When the instruction is a function, its return value is taken as token type, thus it can be either a `string` or `None` which then behave as described above. Although, it allows to execute some code to act on the `Lexer` before returning the token type.

Optionally, a second value can be returned. This value is directly stored in the `Token` as attribute `params` and can take any value even if `dict` is the natural choice to store parameters. This feature is intended to allow giving sub-types to the `Token` or counting anything else than the line number (by example, indentation level). Do not store the matched string or the line number in `params` as they are respectively accessible as `value` and `lineno`.

The function should not be used to compute the token type to be returned, to return two different values, use two different rules, this is way more efficient.

The function must take two arguments, a `LexerController` object and the matched string. The `LexerController` is a intermediate that gives a certain access to the lexer. See below for more details.

### LexerController
The first argument of an instruction as function is a LexerController object. It provides read-only access to the following values of the `Lexer`:

**init_lineno**: the line number of the starting character of the matched string.
 
**lineno**: the current line number of the lexer.

**init_pos**: the starting position of the matched string

**pos**: the current position of the lexer in the string, this will always be one ahead of the last character consumed and can be out of range.

**buffer**: the whole buffer that is being tokenized

To get the matched pattern you can thus do `t.buffer[t.init_pos:t.pos]` where `t` is the `LexerController` object and similarly you can get the length of a matched string with `t.pos - t.init_pos`

The controller also provides methods to do basic changes to the `Lexer` without having access to the inner logic.

**increment_line([i])**: increments the line number of the lexer by `i` or by 1 if no argument is given

**increment_pos([i])**: increments the position of the lexer by `i` or by 1 if no argument is given. Be aware that this will change the behavior of the lexer as it skips characters. It has little conceivable uses, so if you are using this method extensively you are either doing something wrong, or doing something pretty funky.

In both cases `i` must be an `int` and can be a negative value.

Finally, the `LexerController` has a **params** attribute of type `dict`. It can be directly mutated to update the global parameters of the lexer.  A word on the fact that `params` is entirely accessible and actually points to the Lexer: we allow this instead of providing functions for reading/updating the params because it doesn't play a role in the inner logic of the lexer, thus it is ok to directly mutate it.


## Tags
The optional third argument of a rule, called a tag, is a string that can take specific values recognized by the lexer to change the behaviour of the rule. The allowed tags are the following.

### "non_greedy"

Tells the lexer to match the pattern lazily. This means that whenever the consumed string could match the pattern of the rule, then the instruction is executed to return a token. The main use of such a tag is to create matching that can consume arbitrary amount of characters, but are interrupted by a bounding sequence, this is often the case of comments. By example, if we wanted to implement a language which multi-line comments were enclosed by "(--" and "--)", we can easily write the rule as follows:

```python
rule = [
    ("\(--_*--\)", None, "non_greedy")
...
]
```

Without the "non_greedy" tag a string such as `"(-- some comment --) code"` would be entirely consumed an return a syntax error. With the "non_greedy" tag, the lexer immediately returns on the ")".

### "trigger_on_contain"
This tag completely changes the behaviour of the rule. Instead of returning a token, the rule will instead trigger a function that acts on the `Lexer` when a pattern is encountered within another. The obvious use of such a tag would be to allow counting line break inside a multi-line pattern such as the multi-line comment showed above. This is in fact what the `set_line_rule` method of the lexer does:

```python
def set_line_rule(self, line_rule):
        def line_incrementer(t, v): t.increment_line()

        self.add_rules([
            (line_rule, None),
            (line_rule, line_incrementer, "trigger_on_contain")
        ])
```

The function behaves the same way as the usual instruction function, but its return value is ignored and so it should not return.

***Caveats***: while the "trigger_on_contain" may seem quite powerful, the lexer is using a Deterministic Finite Automata to tokenize the string and so the behaviour has its limits.

Namely, the sub-patterns will trigger the instruction even if they intersect.

```python
rule = [
    ("a+b+", "MY_TOKEN"),
    ("a+b+" , my_instruction, "trigger_on_contain")
]

buffer = "aabbb
```

In the above example, only one token "MY_TOKEN" will be returned, but `my_instruction` will be triggered three times, when encountering "aab", "aabb" and "aabbb". Although, it can only trigger once by character and so it will not trigger twice on the first "b" even tough it encountered "aab" and "ab". That being said, two different instructions can be triggered on the same character with "trigger_on_contain".

The conclusion is that "trigger_on_contain" should be used carefully, but is safe when using short patterns not using repetition operators.

## Rules priority

Whenever two non-tagged rules conflict, the rule given first has priority. By given first, we mean it was earlier on the list of rules. If for some reason two rules were given on separate calls of `Lexer.add_rules`, then the first given rule has priority.

This is true for non-tagged rules, but tagged rules cannot follow priority the same way because "trigger_on_contain" cannot conflict, as multiple different instructions can be called on a same position.

In the case of a "non_greedy" tagged rule, it will always have priority over a non-tagged rule. Although, relative to other tagged rules, it is triggered in the order the rules were given. In particular, since the "non_greedy" tag makes the lexer return, it can overshadow a "trigger_on_contain" tagged rule.

To avoid confusion, you should always write "trigger_on_contain" rules first, followed by the "non_greedy" rules and finally by the non-tagged rules. Here is an example of how you would usually want to order your rules:

```python
rules = [
    ("\n", line_counter, "trigger_on_contain"),
    ("\t", tab_counter, "trigger_on_counter"),
    ("#_*\n, None, "non_greedy"),
    ("foo", "FOO"),
    ("bar", "BAR")
]
```

That last example allows us to inspect the last corner case regarding rule priority. Notice that if you initialize the lexer with these rules and then set a line rule, the line rule will have been given after the comment "non_greedy" and so any "\n" at the end of a comment line will be omitted by the line rule, recall that `set_line_rule` uses a "trigger_on_contain" tagged rule.

We can overcome this in two ways. First if we initialize the lexer by both giving rules and the line rule, it is automatically assumed that the line rule has priority.

```python
lexer = Lexer(rules=rules, line_rule="\n")
```

Otherwise, if you want to precisely control the priority of the line rule you can use `add_rules` to add the line rule between two lists of rules.

```python
from compyl.lexer import Lexer

# Our rules are split in two lists
rules1 = [ some rules ]
rules2 = [ some more rules ]

# Initialize an empty lexer
lexer = Lexer()

# Add the line rule between rules1 and rules2
lexer.add_rules(rules1)
lexer.set_line_rule("\n")
lexer.add_rules(rules2)
```

# Terminal action
A terminal action is a different kind of rule as it is not linked to a pattern to match. Instead a terminal action is a function called each time a token is returned, to act on the state of the lexer. It can either be set using `Lexer.add_terminal_actions` or at initialization with the `terminal_actions` keyword argument. In both case a list of functions is expected, these are executed in order.

A terminal action is a function that takes a `LexerController` as argument and has no return value. Its main use is to reset the state of the lexer after every match, in particular if you want to keep a count of certain patterns inside matched strings.

By default, the terminal action will be triggered each time a match is found, excluding "trigger_on_contain". If the desired behaviour is to trigger only on ignored pattern or on the opposite to avoid triggering after ignored patterns, you can optionally pass the terminal action as a tuple `(function, string)` where the second element can be either `"only_tokens"`, `only_ignored"` or `"always"`.

Here is an example of a terminal action used to count vowels inside words.

```python
from compyl.lexer import Lexer

def vowel_counter(t, v):
    t.params['vowels'] += 1

def reset_lexer_params(t):
    t.params['vowels'] = 0

def WORD(t, v):
    return "WORD", {'vowels': t.params['vowels']}

rules = [
    (r"[aeiouy]", vowel_counter, "trigger_on_contain"),
    (r"[a-z]+", WORD),
    (r"/--_*--/", "COMMENT", "non_greedy"),
    (r" ", None)
]

terminal_actions = [
    # We use the "always" tag for clarity, it is not necessary as this is the default
    (reset_lexer_params, "always")
]

lexer = Lexer(
    rules=rules,
    line_rule="\n",
    terminal_actions=terminal_actions,
    params={'vowels': 0}
)

lexer.build()
```
This lexer will match any word composed of lower case letters and the returned token will have information about the number of vowels in the word. The terminal action not only reset the number of vowels seen after words, but also after comments. This is especially useful when a large number of rules are given and writing a function instruction to reset `Lexer.params` for each would be long and not very elegant.
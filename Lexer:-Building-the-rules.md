A lexer is created by defining a class of rules. The lexer object which will be used for lexing is then instantiated from this class.

# Rules

Rules are defines as class attributes of the form `TOKEN = pattern[, instruction][, tag]`. In this section we will examine the `instruction` and `tag` arguments, the `pattern` are regular expression which are discussed in [another section](https://github.com/omelancon/ComPyl/wiki/Lexer:-Regular-Expressions), but have a relatively straightforward syntax.

## Token

Tokens' format directly follow Python's identifier syntax as they are class attributes. The only special case is for a sequence of underscores such as `_` which is interpreted as accepted but ignored patterns.

Additionally, any token flagged as [trigger_on_contain](https://github.com/omelancon/ComPyl/wiki/Lexer:-Building-the-rules#trigger_on_contain) is interpreted differently and does not return a token. Thus, it is good practice to use `_` in that case.

## Instruction
The first optional element in a rule is what we call the instruction. It executes additional instructions when the lexer finds a match. It can be a `function` or any callable.

The function must take a `LexerController` object as argument. The `LexerController` is an interface to the current state of the lexer. Its return value is stored in the `params` attribute of the created token.

### LexerController
The argument of an instruction function is a `LexerController` object. It provides read-only access to the following values of the `Lexer`:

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
The second optional argument of a rule, called a tag, is a string that can take specific values recognized by the lexer to change the behaviour of the rule. The allowed tags are the following.

### 'non_greedy'

Tells the lexer to match the pattern lazily. This means that whenever the consumed string could match the pattern of the rule, then the instruction is executed to return a token. The main use of such a tag is to create matching that can consume arbitrary amount of characters, but are interrupted by a bounding sequence, this is often the case of comments. By example, if we wanted to implement a language which multi-line comments were enclosed by "(--" and "--)", we can easily write the rule as follows:

```python
class Lexer(compyl.Lexer):
    ...
    _ = r'\(--_*--\)', 'non_greedy'
```

Without the 'non_greedy' tag a string such as `'(-- some comment --) code'` would be entirely consumed an return a syntax error. With the 'non_greedy' tag, the lexer immediately returns on the ')'.

### 'trigger_on_contain'
This tag completely changes the behaviour of the rule. Instead of returning a token, the rule will instead trigger a function that acts on the `Lexer` when a pattern is encountered within another. The obvious use of such a tag would be to allow counting line break inside a multi-line pattern such as the multi-line comment showed above. This is in fact what the `line_rule` method of the `compyl.Lexer` does:

```python
def line_incrementer(t): t.increment_line()

class Lexer(compyl.Lexer):
    # accepts and ignores linebreaks
    _ = r'\n'

    # trigger then line_incrementer on linebreaks
    _ = r'\n', line_incrementer, 'trigger_on_contain'
```

The above is equivalent to...

```python
class Lexer(compyl.Lexer):
    line_rule('\n')
```

Since the 'trigger_on_contain' is meant to execute some instructions, its associated token name is simply ignored. Thus is it good practice to set it to `_`.

***Caveats***: while the 'trigger_on_contain' may seem quite powerful, the lexer is using a Deterministic Finite Automata to tokenize the string and so the behaviour has its limits.

Namely, the sub-patterns will trigger the instruction even if they intersect.

```python
class Lexer(compyl.Lexer):
    MY_TOKEN = r'a+b+'
    _ = r'a+b+', my_instruction, 'trigger_on_contain'

lexer = Lexer()

buffer = "aabbb
```

In the above example, only one token "MY_TOKEN" will be returned, but `my_instruction` will be triggered three times, when encountering "aab", "aabb" and "aabbb". Although, it can only trigger once by character and so it will not trigger twice on the first "b" even tough it encountered "aab" and "ab". That being said, two different instructions can be triggered on the same character with 'trigger_on_contain'.

The conclusion is that 'trigger_on_contain' should be used carefully, but is safe when using short patterns not using repetition operators.

## Rules priority

Whenever two non-tagged rules conflict, the rule given first has priority. By given first, we mean its attribute was provided first in the class body.

This is true for non-tagged rules, but tagged rules cannot follow priority the same way because 'trigger_on_contain' cannot conflict, as multiple different instructions can be called on a same position.

In the case of a 'non_greedy' tagged rule, it will always have priority over a non-tagged rule. Although, relative to other tagged rules, it is triggered in the order the rules were given. In particular, since the 'non_greedy' tag makes the lexer return, it can overshadow a 'trigger_on_contain' tagged rule.

To avoid confusion, you should always write "trigger_on_contain" rules first, followed by the "non_greedy" rules and finally by the non-tagged rules. Here is an example of how you would usually want to order your rules:

```python
class Lexer(compyl.Lexer):
    _ = r'\n', line_counter, 'trigger_on_contain'
    _ = r'\t', tab_counter, 'trigger_on_contain'
    _ = r'#_*\n', 'non_greedy'
    FOO = r'foo'
    BAR = r'bar'
```

# Terminal action
A terminal action is a different kind of rule as it is not linked to a pattern to match. Instead a terminal action is a function called each time a token is returned, to act on the state of the lexer. It can be set by passing a list as keyword argument `terminal_actions` when subclassing `compyl.Lexer`. Elements of `terminal_actions` must be callables or a `tuple` of the form `(terminal_action, tag)`.

A terminal action is a function that takes a `LexerController` as argument and has no return value. Its main use is to reset the state of the lexer after every match, in particular if you want to keep a count of certain patterns inside matched strings.

By default, the terminal action will be triggered each time a match is found, excluding "trigger_on_contain". If the desired behaviour is to trigger only on ignored pattern or on the opposite to avoid triggering after ignored patterns, you can optionally pass the terminal action as a tuple `(function, string)` where the second element can be either `"only_tokens"`, `only_ignored"` or `"always"`.

Here is an example of a terminal action used to count vowels inside words.

```python
from compyl.lexer import Lexer

def vowel_counter(t):
    t.params['vowels'] += 1

def reset_lexer_params(t):
    t.params['vowels'] = 0

def store_vowels(t):
    return {'vowels': t.params['vowels']}

class VowelLexer(Lexer, 
                 line_rule='\n',
                 params={'vowels': 0},
                 # The 'always' tag is optional as it is the default value
                 terminal_actions=[(reset_lexer_params, 'always')]):

    _ = r'[aeiouy]', vowel_counter, 'trigger_on_contain'
    WORD = r'[a-z]+', store_vowels
    COMMENT = r'/--_*--/', 'non_greedy'
    _ = ' '

lexer = VowelLexer()
```
This lexer will match any word composed of lower case letters and the returned token will have information about the number of vowels in the word stored in its `params` attribute. The terminal action not only reset the number of vowels seen after words, but also after comments. This is especially useful when a large number of rules are given and writing a function instruction to reset `Lexer.params` for each would be long and not very elegant.
As discussed in [another section](https://github.com/omelancon/ComPyl/wiki/Lexer:-Building-the-rules), rules must be passed as list of tuple `(pattern, rule, [tag])`. Here we discuss the `pattern` in the rule.

The pattern is a string describing a regular expression. As a rule of thumb, the syntax is very similar to that of the [Python's re library](https://docs.python.org/3/library/re.html).

Only ascii values are supported.

# Regular expressions

## Using raw string
First of all, it should be said that the patterns should always be written down as a raw strings. The reason for that is that doing otherwise leads to ambiguous escape patterns. By example, if given `"\s"` or `"\\s"`, Python will form the string `"\\s"` in both case. That is because "\s" is not a special escape sequence in Python's strings. But it is for the lexer, which will not know if you meant that we must match a slash followed by an s or match the escape sequence "\s".

That ambiguity is solved when forming string using the [`r` prefix](https://docs.python.org/3/reference/lexical_analysis.html#string-and-bytes-literals), the lexer will then handle all escape sequences, including Python usual escaped characters.

## Basic operator

Python's `re` library allows the formation of patterns that go beyond regular expressions. Since ComPyl use a Deterministic Finite Automata for fast lexing, it cannot implement all the `re` operations. Although, for those which can be implemented, the syntax is the same.

`.` matches any character except the linebreak `\n`

`_` matches any character, including the linebreak

`*` matches 0 or more repetitions of the preceding token, matching as many as possible.

`+` matches 1 or more repetitions of the preceding token, matching as many as possible.

`?` matches 0 or 1 of the preceding token

`{m,n}` matches from m to n repetitions of the preceding token, matching as many as possible without exceeding n

`{m}` matches exactly m repetitions of the preceding token

`|` or operator, the regexp `A|B` will match if it sees either A or B, which can be regular expression themselves.

`[]` matches any character from a set. See below for sets.

`[^]` the inverse operator `^` is only a special character if placed right after a `[`, it matches anything except the given set.

`()` matches the regular expression inside the parenthesis. By example `ab|c` matches "ab" or "ac" while `(ac)|b` matches "ac" or "b".

`\` either escape a special character, allowing to match characters such as `*`, `?` or `(`, or signal a special sequence, discussed below.


## Sets

Sets can either be normal sets `[]` or inverse sets `[^]`. Inside a set, special characters lose their meaning, thus `+`, `?`, `(` and other listed above do not need to be escaped. The only special characters inside a set are the following

`^` as stated before, the caret only has a special meaning when it directly follow  the opening `[`. An inverse set matches any character that is not contained in the set. By example `[^abc]` matches any character but "a", "b" or "c".

`\` the backslash behaves the same way as outside sets, except that it is not needed to escape operators such as `*` or `(` which have no meaning in sets. It can although be used to escape a `]`, a `-` or indicate an escape sequence. If used to indicate a special sequence (see below), the set is extended with the corresponding set.

`-` A dash indicates a range of characters by ascii values, it must be placed in between two characters (that can be escaped or not), anything else is an error. By example, to match any lowecase you can use `[a-z]`. In general `X-Y` will match any character which ascii value ranges from the ascii of X to the ascii of Y. Multiple ranges can be used in a same set.

## Escape sequences

Whenever the `\` is encountered, it looks at the next character and does one of the following.

### Standard escapes

If the next character is one of the standard escapes supported by Python string literals, it is parsed accordingly. The standard escapes are `\a`, `\b`, `\f`, `\n`, `\r`, `\t`, `\v`, and `\\`.

### Special sequence

ComPyl recognizes the Python special sequences that correspond to sets of characters. These recognized special sequences are the following

`\s` matches any whitespace character, equivalent to `[ \t\n\r\f\v]`

`\S` matches anything but a whitespace character, equivalent to `[^ \t\n\r\f\v]`

`\w` matches any alphanumerical or the underscore, equivalent to `[a-zA-Z0-9_]`

`\W` matches anything but an alphanumerical or the underscore, equivalent to `[^a-zA-Z0-9_]`

`\d` matches any decimal number, equivalent to `[0-9]`

`\D` matches anything but a decimal, equivalent to `[^0-9]`

### Ascii values

`\x##` matches the ascii character `##` in hexadecimal, by example `\x61` will match "a" and `\x7C` will match "|". Whenever `\x` is encountered, the two next characters are expected to be from 0 to f (uppercase allowed), anything else is an error.

### And else

If the escaped character is not specified in the above list, then the regular expression will simply match the character normally. By example `\$` will simply match `$`

## Non greedy matching

A Deterministic Finite Automaton, what is used by ComPyl for lexing, cannot implement the look-ahead and look-behind features offered by `re`. Although, in the absence of being able to match sub-patterns non-greedily,  ComPyl's lexer can match a whole pattern non-greedily using the optional "non_greedy" tag. This is discussed more in details in the [rules section](https://github.com/omelancon/ComPyl/wiki/Lexer:-Building-the-rules#non_greedy).

## A word on regexp length

Each regular expression has a minimal and a maximal length, which can be unbounded. By example `abc?` length can range from 2 to 3 while `x+` can take any length above 1.

Before building the Deterministic Finite Automaton, the lexer will calculate the minimal length and raise an exception if the minimal length of a rule's pattern is 0. That means as regexp cannot be composed only of the `?` and `*` operators, otherwise it could match the empty string which is explicitly forbidden.

# Example

One never has enough examples, so here is a set of rules using most of the above features to implement a lexer for a relatively simple language. This should of course not be used for a language as it uses some pretty bad choices patterns for the sake of the example.

```python
from compyl.lexer import Lexer

rules = [
    (r"for", "FOR"),
    (r"while", "WHILE"),
    (r"if", "IF"),
    (r"[a-zA-Z_]\w*" "ID"), # This regexp corresponds to what python's allowed variable names
    (r"0|(-?[1-9][0-9]*)", "NUM"), # Here we decided the minus sign to be part of integers
    (r"\x2b", "PLUS"), # Alternate way to escape the + operator
    (r"=|(<-)", "ASSIGN"), # If we want to allow = or <- to assign to variables
    (r"={2}", "EQ),
    (r":", "COLON"),
    (r";", "SEMICOLON"),
    (r"\s+", None), # Ignores any white space character
    (r"\(--_*--\)", None, "non_greedy"), # A multi-line comment, we use "non_greedy" so that _* does not consume the "-))"
    (r"#.*", None), # Pattern for pythonic comments, will match until the end of the line
]

# Note that even tough the rules already ignore all white spaces, adding the line_rule will correctly increment lineno
lexer = Lexer(rules=rules, line_rule="\n+")

lexer.build()
lexer.save()

```
As discussed in [another section](https://github.com/omelancon/ComPyl/wiki/Lexer:-Building-the-rules), rules must be passed as list of tuple `(pattern, rule, [tag])`. Here we discuss the `pattern` in the rule.

The pattern is a string describing a regular expression. As a rule of thumb, the syntax is very similar to that of the [Python's re library](https://docs.python.org/3/library/re.html).

# Regular expressions

## Using raw string
First of all, it should be said that the patterns should always be written down as a raw string. The reason for that is that doing otherwise leads to ambiguous escape patterns. By example, if given `"\s"` or `"\\s"`, Python will form the string `"\\s"` in both case. That is because "\s" is not a special escape sequence in Python's strings. But it is for the lexer, which will not know if you meant that we must match a slash followed by an s or match the escape sequence "\s".

That ambiguity is solved when forming string using the [`r` prefix](https://docs.python.org/3/reference/lexical_analysis.html#string-and-bytes-literals), the lexer will then handle all escape sequences, including Python usual escaped characters.

## Basic operator

Python's `re` library allows the formation of patterns that go beyond regular expressions. Since ComPyl use a Deterministic Finite Automata for fast lexing, it cannot implement all the `re` operations. Although, for those which can be implemented, the syntax is the same.

`*` match 0 or more repetitions of the preceding token, matching as many as possible.

`+` match 1 or more repetitions of the preceding token, matching as many as possible.

`?` match 0 or 1 of the preceding token

`{m,n}` match from m to n repetitions of the preceding token, matching as many as possible without exceeding n

`{m}` match exactly m repetitions of the preceding token

`|` or operator, the regexp `A|B` will match if it sees either A or B, which can be regular expression themselves.

`[]` match any character from a set. See below for sets.

`[^]` the inverse operator `^` is only a special character if placed right after a `[`, it matches anything except the given set.

`()` match the regular expression inside the parenthesis. By example `ab|c` matches "ab" or "ac" while `(ac)|b` matches "ac" or "b".

`\` either escape a special character, allowing to match characters such as `*`, `?` or `(`, or signal a special sequence, discussed below.


## Sets

## Escape sequences

Whenever the `\` is encountered, it looks at the next character and does one of the following.

### Standard escapes

If the next character is one of the standard escapes supported by Python string literals, it is parsed accordingly. The standard escapes are `\a`, `\b`, `\f`, `\n`, `\r`, `\t`, `\v`, and `\\`.

### Special sequence
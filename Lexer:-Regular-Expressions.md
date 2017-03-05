As discussed in [another section](https://github.com/omelancon/ComPyl/wiki/Lexer:-Building-the-rules), rules must be passed as list of tuple `(pattern, rule, [tag])`. Here we discuss the `pattern` in the rule.

The pattern is a string describing a regular expression. As a rule of thumb, the syntax is very similar to that of the [Python's re library](https://docs.python.org/3/library/re.html).

# Regular expressions

## Using raw string
First of all, it should be said that the patterns should always be written down as a raw string. The reason for that is that doing otherwise leads to ambiguous escape patterns. By example, if given `"\s"` or `"\\s"`, Python will form the string `"\\s"` in both case. That is because "\s" is not a special escape sequence in Python's strings. But it is for the lexer, which will not know if you meant that we must match a slash followed by an s or match the escape sequence "\s".

That ambiguity is solved when forming string using the [`r` prefix](https://docs.python.org/3/reference/lexical_analysis.html#string-and-bytes-literals), the lexer will then handle all escape sequences, including Python usual escaped characters.

## Basic operator

Python's `re` library allows the formation of patterns that go beyond regular expressions. Since ComPyl use a Deterministic Finite Automata for fast lexing, it cannot implement all the `re` operations. Although, for those which can be implemented, the syntax is the same.

**\***
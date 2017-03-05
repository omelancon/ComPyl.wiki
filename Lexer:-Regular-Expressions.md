As discussed in [another section](https://github.com/omelancon/ComPyl/wiki/Lexer:-Building-the-rules), rules must be passed as list of tuple `(pattern, rule, [tag])`. Here we discuss the `pattern` in the rule.

The pattern is a string describing a regular expression. As a rule of thumb, the syntax is very similar to that of the Python's [re library](https://docs.python.org/3/library/re.html).
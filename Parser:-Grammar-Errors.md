If a grammar has errors, either reduction loops or conflicts, ComPyl will raise a `GrammarError` exception. The error message will provide information about the kind of error present in the grammar and try to help you locate it.

# Conflicts

# Reduction loops

Reduction loops happen when the parser could, through one or more steps, reduce a token to itself. This kind of error will only happen if there is a chain of one-to-one reduction of the form `A -> B -> C -> ... -> A`, thus it is easy to identify and fix.
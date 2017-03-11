ComPly is under development, this is an incomplete todo list of ideas and features to be implemented

### Visual Lexer
* Upgrade Visual module to use plotly and igraph instead of networkx, right now it is ugly.
* Output dot file instead of png to make graph that can be zoomed in and zoomed out and navigated easily

### Parser

* Infer token types in the parser rules by first recovering the parser tokens and then traversing the rules and recovering the lexer tokens (those which have not been seen as parser tokens)
* Ponder on whether or not we want to allow parser rules as functions. This is what we did in lexer and would be more consistent.
* Reason not to do the above: in Parser, rules can be nested and recursive, which is not the case in the lexer
* Since we cannot recover parser and lexer tokens, we can suggest that the user gives function the name of the returned token and try to recover it this way. Otherwise, we can simply enforce that used tokens be declared.

### Parser syntax
* Inner logic idea: ["ID", kleene(["COMMA", "ID"]), "ASSIGN", "EXP"]
* Allow to pass rules as inner logic, but add syntax sugar by allowing string form as follows: "ID (COMMA ID)* ASSIGN EXP"
* Also use + and ?, ex: "ID EQ L_PAR (EXP COMMA)+ R_PAR"
* Rules can be dict of list of tuples.
* As last argument each rule must be given a function that returns the value of the created Token, or None if it has no value
* Such functions take as argument the return value of each of the word, the token in the case of a lexer token
* If we use the string syntactic sugar, we must force lexer and parser tokens to be composed only of upper, lower and underscore

### General
* More exception subclass with for details
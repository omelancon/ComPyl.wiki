ComPly is under development, this is an incomplete todo list of ideas and features to be implemented

### Visual Lexer
* Upgrade Visual module to use plotly and igraph instead of networkx, right now it is ugly.
* Output dot file instead of png to make graph that can be zoomed in and zoomed out and navigated easily

### Lexer
* CRITICAL: Redo regexp parsing with re module, as priority of operation is messed up right now

### Parser syntax
* Inner logic idea: ["ID", kleene(["COMMA", "ID"]), "ASSIGN", "EXP"]
* Allow to pass rules as inner logic, but add syntax sugar by allowing string form as follows: "ID (COMMA ID)* ASSIGN EXP"
* Also use + and ?, ex: "ID EQ L_PAR (EXP COMMA)+ R_PAR"
* Rules can be dict of list of tuples.

### General
* More exception subclass with for details
* Write a `re` based lexer to rewrite lexer and parser rules formatting
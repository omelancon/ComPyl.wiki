ComPly is only a beta, here are the features that will be implemented before v1.0

### Features for v1.0

* Support utf-8 characters, for now ComPyl only supports ascii characters
* Drop `dill` dependency to implement ComPyl own format to save lexing and parsing tables
* Improve exception messages
* Class syntax for Lexer and Parser
* Allow all imports to be done as `from compyl import Lexer`

### Features after v1.0

These are planned ComPyl features that will probably not be developped for the v1.0 release.

* Implement a `Visual` module for rendering graph of the lexer and parser DFA's using `plotly` and `igraph`

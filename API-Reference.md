# API Reference

## Define Grammar
_defined in 'maitreya/grammar'_

#### `defineGrammar(name?, func)`
Define a grammar. You can call`def`, `ref` and parser combinators in func to describe the grammar.

#### `def(id, symbolOrSymbols, action?)`
Define a production with nonterminal id, a symbol or a sequence of symbol and an opional reduce action.
Action signature is `action(elements)`. Return `reject(error)` to reject, otherwise return a reduced result.

#### `ref(id)`
Reference the nonterminal by id.

#### `any`
Accept any terminal.

#### `reject(error)`
Reject with error in an action.

## Parser Combinators
_defined in 'maitreya/grammar'_

#### `bind(symbolOrSymbols, action)`
Bind an action to target symbol or sequence of symbols.
Action signature is `action(element)`. Return `reject(error)` to reject, otherwise return a reduced result.

#### `skip(symbol)`
Skip the result of symbol

#### `position()`
Return current token index as result.

#### `choice(...symbols)`
Accept one of the symbols.

#### `many(symbol)`
Accept zero more symbol.

#### `many1(symbol)`
Accept one more symbol.

#### `optional(symbol)`
Optional accept symbol. When given symbol is not accepted, result is null.

#### `sepBy(symbol, sepSymbol)`
Accept sequence of symbols separated by sepSymbol. Result do not contain sepSymbol reduced result.

#### `string(literal)`
Accept a string. In other word, Accept a sequence of characters. Result is the string.

#### `regex(regexp)`
Accept a character which match the given regexp.

#### `struct(class_?, symbols)`
Build struct of class_ as result based on symbols described.

#### `field(key, symbol)`
Describe the result as a field of struct.

## Interpretation
_defined in 'maitreya/interpret'_

#### `new GLRParser(grammar, tokenToTerminal?)`
Create a GLRParser instance with given grammar. 
Optional pass a tokenToTerminal function to specify how to transform a token to the terminal grammar used.

#### `GLRParser#feed(stream)`
Feed token stream to parser. Any iterable object is able to be used as stream.

#### `GLRParser#results`
The results which GLRParser produced. Note this is an array of results of all the accepted cases.

#### `GLRParser#errors`
When parse failed, the errors is produced. 
It will contain the errors you rejected by call `reject(error)` while parser is going to be failed.

## Code Generation
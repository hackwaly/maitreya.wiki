# API Reference

## Define Grammar
defined in 'maitreya/grammar'

#### `defineGrammar(name?, func)`

#### `def(id, symbols, action)`

#### `ref(id)`

## Parser Combinators
defined in 'maitreya/grammar'

#### `any`

#### `bind(symbolOrSymbols, action)`

#### `choice(...symbols)`

#### `many(symbol)`

#### `many1(symbol)`

#### `optional(symbol)`

#### `sepBy(symbol, sepSymbol)`

## Interpretation

#### `GLRParser(grammar)`

#### `GLRParser#feed(stream)`

#### `GLRParser#results`

## Code Generation

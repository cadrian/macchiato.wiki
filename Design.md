This section contains more technical stuff.

# Formal syntax

The language syntax has many influences: C, Python, Go, Eiffel… There are
quite strict conventions (notably, blocks are mandatory in some
cases).

```
Ruleset ::= (Import | Def | Class | Filter)*

Import ::= "import" Identifier ManifestString ";"

Def ::= "def" Identifier FormalArgs (Requires)? (Ensures)? (Block | ";")

Requires ::= "requires" Expression

Ensures ::= "ensures" Expression

Class ::= "class" Identifier Inheritance (Invariant)? ClassBlock

Inheritance ::= ("(" (Parent ("," Parent)*)?  ")")?

Parent ::= Identifier ("." Identifier)*

Rename ::= Identifier "as" Identifier

Invariant ::= "where" Expression

ClassBlock ::= "{" (Field | Def)* "}"

Field ::= Identifier ";"

Identifier ::= /[A-Za-z_][0-9A-Za-z]*/

FormalArgs ::= "(" (Identifier ("," Identifier)*)? ")"

Filter ::= Condition Block

Condition ::= "BEGIN" "SEQUENCE"
           |  "BEGIN" "TRACK"
           |  "END" "SEQUENCE"
           |  "END" "TRACK"
           |  Expression

Instruction ::= Block
             |  Call
             |  Emit
             |  For
             |  If
             |  Local
             |  Next
             |  While
             |  ("Result" | Identifier) (InstructionTarget)* InstructionSuffix

InstructionTarget ::= "[" Expression "]"
                   |  "." Identifier

InstructionSuffix ::= ProcedureCall
                   |  Assignment

Block ::= "{" (Instruction)* "}"

ProcedureCall ::= "(" (Expression ("," Expression)*)? ")" ";"

Assignment ::= "=" Expression

CallName ::= Identifier ("." Identifier)*

If ::= "if" Expression "then" Block ("else" (If | Block))?

While ::= "while" Expression Block ("else" Block)?

For ::= "for" Identifier ("," Identifier)? "in" Expression Block

Local ::= "local" Identifier ("=" Expression);

Emit ::= "emit" (Expression ("at" Expression)?)? ";"

Next ::= "next" ";"

Expression ::= OrLeft (OrRight)*

OrLeft ::= AndLeft (AndRight)*

OrRight ::= ("or" | "xor") OrLeft

AndLeft ::= ComparatorLeft (ComparatorRight)*

AndRight ::= "and" AndLeft

ComparatorLeft ::= AdditionLeft (AdditionRight)*

ComparatorRight ::= ("~" | "=" | "!=" | "<" | "<=" | ">" | ">=") ComparatorLeft

AdditionLeft ::= MultiplicationLeft (MultiplicationRight)*

AdditionRight ::= ("+" | "-") AdditionLeft

MultiplicationLeft ::= PowerLeft (PowerRight)*

MultiplicationRight ::= ("*" | "/" | "\") MultiplicationLeft

PowerLeft ::= Unary

PowerRight ::= "^" PowerLeft

Unary ::= ("not" | "+" | "-") Unary
       | AtomicExpressionWithSuffix

AtomicExpressionWithSuffix ::= AtomicExpression IdentifierSuffix ("exists")?

AtomicExpression ::= ManifestString
                  |  ManifestRegex
                  |  ManifestArray
                  |  ManifestDictionary
                  |  ManifestNumber
                  |  Identifier (FunctionCall)?
                  |  "Result"
                  |  "false"
                  |  "true"
                  |  "(" Expression ")"
                  |  "old" Expression

IdentifierSuffix ::= ("[" Expression "]" | "." Identifier (FunctionCall)?)*

FunctionCall ::= "(" (Expression ("," Expression)*)? ")"

ManifestString ::= /"([^"]|\\.)*"/

ManifestRegex ::= /\/([^/]|\\.)*\//

ManifestArray ::= "[" (Expression ("," Expression)*)? "]"

ManifestDictionary ::= "{" (Expression ":" Expression ("," Expression ":" Expression)*)? "}"

ManifestNumber ::= /[0-9]+/
```

# Technical design

Macchiatto is split in two parts:
1. The parser
2. The interpreter

## The parser

It is a simple descending parser. There is an ambiguity in the grammar
(see identifiers with dots: assignment vs call).

Its design is a blend of the "tokenizer" and the "analyzer". The
analyzer drives the tokenizer, which is more flexible than traditional
tokenizers that work without knowledge from the analyzer.

## The interpreter

The interpreter runs in two stages:
1. Simplify
2. Run

### Simplify

This stage simplifies the AST as much as possible, trying to discover
constant things and inlining them.

There is much work that can be done in this stage (loop unrolling and
such).

For the moment the work is minimal: removing dead branches wherever
possible, executing operations on known static data (such as
concatenating constant strings, or doing arithmetic operations on
numeric constants).

### Run

In this stage the MIDI file is opened and the filters are run on each
MIDI event.

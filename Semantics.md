This page will provide some advanced discussion on how the Macchiato
language works.

Be sure to first refer to the [Syntax](Syntax) page which gives some
basic understanding of how the language is put together.

# Events and event filters

The first _raison d'être_ of Macchiato is to manipulate MIDI events
and output either the same ones, or transformed events depending on
some decisions.

So it is normal to begin with those.

Macchiato files normally contain at least event filters. Those filters
are comprised of:
* an expression
* an execution block

The Macchiato interpreter runs through those filters for each MIDI
event from the MIDI input file.

Although the expression could be any boolean expression, it usually
filters on the current MIDI event. For instance: filter on NOTE_ON
events with a non-zero velocity:

```
(event.Type == NOTE_ON) and (event.Velocity > 0) {
    // An execution block...
}
```

The known MIDI events and their properties are detailed below.

# MIDI Events

By convention, MIDI events are upper-case. The known events are:

MIDI event | role
---------- | ---------
`CHANNEL_PREFIX` | not yet implemented
`CHANNEL_PRESSURE` | channel pressure
`CONTROL_CHANGE` | control change
`COPYRIGHT` | copyright text
`CUE_POINT` | CUE point
`END_OF_TRACK` | end of track
`INSTRUMENT_NAME` | instrument change
`KEY_SIGNATURE` | key signature
`LYRICS` | lyrics text
`MARKER_TEXT` | marker text
`MODULATION` | modulation
`NOTE_OFF` | stop playing a note
`NOTE_ON` | start playing a note
`PITCH_BEND` | change the note frequency
`POLY_PRESSURE` | poly-pressure
`PROGRAM_CHANGE` | program change
`SEQUENCE_NUMBER` | sequence number
`TEMPO` | tempo
`TEXT` | some text
`TIME_SIGNATURE` | time signature
`TRACK_NAME` | track name text

### Event value

The `Event` system variable contains all the information necessary to
identify the event currently being treated. It contains the following
information:

Identifier | Content
---------- | --------
`Event.Tick` | The MIDI tick at which the event happens
`Event.Type` | The type of the event, either a meta message event: `SEQUENCE_NUMBER`, `TEXT`, `COPYRIGHT`, `TRACK_NAME`, `INSTRUMENT_NAME`, `LYRICS`, `MARKER_TEXT`, `CUE_POINT`, `CHANNEL_PREFIX`, `END_OF_TRACK`, `TEMPO`, `TIME_SIGNATURE`, `KEY_SIGNATURE`; or a short message event: `NOTE_OFF`, `NOTE_ON`, `POLY_PRESSURE`, `CONTROL_CHANGE`, `PROGRAM_CHANGE`, `CHANNEL_PRESSURE`, `PITCH_BEND`.
`Event.Sequence` | Only for `SEQUENCE_NUMBER` events: the sequence number
`Event.Text` | Only for text meta events (i.e. `TEXT`, `COPYRIGHT`, `TRACK_NAME`, `INSTRUMENT_NAME`, `LYRICS`, `MARKER_TEXT`, `CUE_POINT`): the text string
`Event.Bpm` | Only for `TEMPO` events: the number of beats per minute
`Event.Numerator` | Only for `TIME_SIGNATURE` events: the signature numerator
`Event.Denominator` | Only for `TIME_SIGNATURE` events: the signature denominator
`Event.Metronome` | Only for `TIME_SIGNATURE` events: the signature metronome, i.e. the number of MIDI ticks per metronome beat (usually 24)
`Event.Ticks` | Only for `TIME_SIGNATURE` events: the signature ticks, i.e. the number of 32ths that happen per quarter note (usually 8)
`Event.KeySig` | Only for `KEY_SIGNATURE`events: the key signature, between -7 and 7 (Cb to C# major, or Ab to A# minor)
`Event.Mode` | Only for `KEY_SIGNATURE`events: the key mode, 0 for major and 1 for minor
`Event.Channel` | Only for short message events (i.e. `NOTE_OFF`, `NOTE_ON`, `POLY_PRESSURE`, `CONTROL_CHANGE`, `PROGRAM_CHANGE`, `CHANNEL_PRESSURE`, `PITCH_BEND`): the channel to which the event applies
`Event.Velocity` | Only for `NOTE_ON` and `NOTE_OFF` events: the velocity of the note being resp. pushed or released
`Event.Pitch` | Only for `NOTE_ON` and `NOTE_OFF` events: the pitch of the note being resp. pushed or released
`Event.Pressure` | Only for `POLY_PRESSURE` and `CHANNEL_PRESSURE` events: the pressure to apply
`Event.Mpc` | Only for `CONTROL_CHANGE` events: the type of Multi-Point Controller: either sliding controllers: `BANK`, `MODULATION_WHEEL`, `BREATH`, `FOOT`, `PORTAMENTO_TIME`, `CHANNEL_VOLUME`, `BALANCE`, `PAN`, `EXPRESSION`, `EFFECT_1`, `EFFECT_2`, `GENERAL_PURPOSE_1`, `GENERAL_PURPOSE_2`, `GENERAL_PURPOSE_3`, `GENERAL_PURPOSE_4`, `FINE_BANK`, `FINE_MODULATION_WHEEL`, `FINE_BREATH`, `FINE_FOOT`, `FINE_PORTAMENTO_TIME`, `FINE_CHANNEL_VOLUME`, `FINE_BALANCE`, `FINE_PAN`, `FINE_EXPRESSION`, `FINE_EFFECT_1`, `FINE_EFFECT_2`, `FINE_GENERAL_PURPOSE_1`, `FINE_GENERAL_PURPOSE_2`, `FINE_GENERAL_PURPOSE_3`, `FINE_GENERAL_PURPOSE_4`; or switch controllers: `DAMPER_PEDAL`, `PORTAMENTO`, `SOSTENUTO`, `SOFT_PEDAL`, `LEGATO_PEDAL`, `NRPN_MSB`, `NRPN_LSB`, `RPN_MSB`, `RPN_LSB`, `PARAMETER_VALUE`, `FINE_PARAMETER_VALUE`
`Event.Value` | For `CONTROL_CHANGE` events: the value of the Multi-Point Controller (either a number between 0 and 127 for sliding controllers; or a boolean for switch controllers); for `PITCH_BEND` events: the value of the pitch bend (between -8192 and 8191); for `MODULATION` events: the value of the modulation wheel (between 0 and 127)
`Event.Patch` | Only for `PROGRAM_CHANGE` events: the patch number

### Event functions

New events can be emitted. Those events are built using the following functions:

Function name | Arguments
------------- | ---------
`CHANNEL_PREFIX` | not yet implemented
`CHANNEL_PRESSURE` | `channel` the event channel; `pressure`: the pressure between 0 and 127
`CONTROL_CHANGE` | `channel` the event channel; `mpc`: the Multi-Point Controller (either sliding controllers: `BANK`, `MODULATION_WHEEL`, `BREATH`, `FOOT`, `PORTAMENTO_TIME`, `CHANNEL_VOLUME`, `BALANCE`, `PAN`, `EXPRESSION`, `EFFECT_1`, `EFFECT_2`, `GENERAL_PURPOSE_1`, `GENERAL_PURPOSE_2`, `GENERAL_PURPOSE_3`, `GENERAL_PURPOSE_4`, `FINE_BANK`, `FINE_MODULATION_WHEEL`, `FINE_BREATH`, `FINE_FOOT`, `FINE_PORTAMENTO_TIME`, `FINE_CHANNEL_VOLUME`, `FINE_BALANCE`, `FINE_PAN`, `FINE_EXPRESSION`, `FINE_EFFECT_1`, `FINE_EFFECT_2`, `FINE_GENERAL_PURPOSE_1`, `FINE_GENERAL_PURPOSE_2`, `FINE_GENERAL_PURPOSE_3`, `FINE_GENERAL_PURPOSE_4`, or switch controllers: `DAMPER_PEDAL`, `PORTAMENTO`, `SOSTENUTO`, `SOFT_PEDAL`, `LEGATO_PEDAL`, or MIDI parameters: `NRPN_MSB`, `NRPN_LSB`, `RPN_MSB`, `RPN_LSB`, `PARAMETER_VALUE`, `FINE_PARAMETER_VALUE`); `value`: either a number between 0 and 127 (for sliding controllers and MIDI parameters) or a boolean (for switch controllers)
`COPYRIGHT` | `text`: the text string
`CUE_POINT` | `text`: the text string
`END_OF_TRACK` | no arguments
`INSTRUMENT_NAME` | `text`: the text string
`KEY_SIGNATURE` | `keysig`: the key signature, between -7 and 7 (Cb to C# major, or Ab to A# minor); `mode`: 0 for major or 1 for minor
`LYRICS` | `text`: the text string
`MARKER_TEXT` | `text`: the text string
`MODULATION` | `value`: the modulation wheel value between 0 and 127
`NOTE_OFF` | `channel` the event channel; `velocity`: the velocity between 0 and 127; `pitch` the note pitch netween 0 and 127
`NOTE_ON` | `channel` the event channel; `velocity`: the velocity between 0 and 127; `pitch` the note pitch netween 0 and 127
`PITCH_BEND` | `channel` the event channel; `value`: the pitch bend value between -8192 and 8191
`POLY_PRESSURE` | `channel` the event channel; `pressure`: the pressure between 0 and 127
`PROGRAM_CHANGE` | `channel` the event channel; `patch`: the patch number between 0 and 127
`SEQUENCE_NUMBER` | `sequence`: number between 0 and 127
`TEMPO` | `bpm`: number of beats per minute
`TEXT` | `text`: the text string
`TIME_SIGNATURE` | `numerator`: the signature numerator; `denominator`: the signature denominator; `metronome`: the number of MIDI ticks per metronome beat; `ticks`: the number of 32ths that happen per quarter note
`TRACK_NAME` | `text`: the text string

# Native functions and objects

Apart from events (see above), Macchiato provides a number of native
tools in the form of native functions and objects.

## Native data structures and methods

Macchiato defines a few native data structures with some
methods. Methods are functions with a target (typically, at the left
side of a dot). Some objects provide native methods.

### Numbers

Numbers are scalar objects. Only integer values are known to
Macchiato.

### Strings

Strings are sequences of any characters.

_Manifest strings_ are strings directly written in the source
code. Thay are written using double quotes.

### Regular expressions

Regular expression patterns are well-formed regular expression that
can be matched against a string.

_Manifest patterns_ are patterns directly written in the source
code. They are written using forward slashes.

Type | Method | Usage
-----|--------|------
Pattern | `Matcher` | Return a Matcher that matches a given string
Matcher | `Matches` | Return true if the string matches the pattern
Matcher | `Group` | Return the content of a group. The argument is either a number (n-th group) or a string (named group).

Note: there is also the `~` operator which natively matches a Pattern
to a String.

### Arrays

Arrays are an ordered collection of data. Each value is assigned to an
index. Iterating through the array is done in ascending index order.

_Manifest arrays_ are arrays directly written in the source code. They
are written using square brackets. In that case the indices are
consecutive, ascending, starting from zero.

Arrays are sparse: it is possible to add elements at any index (even
negative) without intervening indices.

Method | Usage
-------|------
`Size` | Return the number of existing elements in the array (note: non-assigned entries are not counted)
`Has` | Return true if the value at the given index exists
`ForEach` | Run a function for each element in the array
`Map` | Run a function for each element in the array, given a seed, and returns the consolidated result
`Sort` | Sort the values, indexes are reset to successive values starting from 0

### Dictionaries

Dictionaries are an unordered collection of data. Each value is
assigned to a _key_ which must be a string. Iterating through the
dictionary is done in no particular order (the only certain thing is
that all values will be handled).

_Manifest dictionaries_ are dictionaries directly written in the
source code. They are written using curly brackets.

Method | Usage
-------|------
`Size` | Return the number of existing elements in the dictionary
`Has` | Return true if the value at the given key exists
`ForEach` | Run a function for each element in the dictionary
`Map` | Run a function for each element in the dictionary, given a seed, and returns the consolidated result

### Methods

Methods are objects too! More on that below: see _functional programming_.

Method | Usage
-------|------
`Invoke` | Run the function or method object with the provided arguments.

## Native variables

Macchiato provides a few standard objects:

Variable name | Scope | Usage
--------------|-------|------
`Event` | Global | See above: the current MIDI event.
`Arguments` | Global | An array of strings: all the arguments passed to Macchiato after the double-hyphen.
`Result` | Def local | This variable holds what is returned from the def. May stay undefined for a procedure.

## Native functions

Macchiato provides a small native toolbox, available as methods of the `System` object:

Function name | Arguments
------------- | ---------
`System.Random`      | `max`: the upper bound of the random to draw. The value actually returned will be between 0 and `max`-1 inclusive.
`System.GaussRandom` | `range`: half-width of the Gauss bell
`System.Read`        | `file`: the file name. The returned value is the content of the file, which must be a valid object.
`System.Write`       | `file`: the file name. `value`: the object to write. Nothing is returned.
`System.ToString`    | `value`: the value to convert. The returned value is a string that contains the serialized object.
`System.FromString`  | `data`: the serialized value to convert. The returned value is the deserialized object.
`System.Print`       | `string`: the string to be printed on the console.

Notes:
 * `System.Read` and `System.Write` handle file writing of complete
   objects. The notation used is similar to (yet different from)
   JSON. The main difference is that the array indexes are also
   recorded (because they are sparse arrays). There is also no `null`.
 * `System.ToString` and `System.FromString` work in a similar way;
   but the data is kept in a string instead of being read from /
   written to a file.

# Defs

"Defs" are what Macchiato calls named functions and procedures.

Those defs have the following particularities:
* They have a name
* They take arguments
* They can return a value (by assigning it to the `Result` local variable)
* They can have local variables, introduced by the `local`
  keyword. Note that event filter execution blocks cannot have local
  variables.

Defs also have what some call "contracts": a def contract is how it
declares its behaviour is:
* What it expects when called — this is called the _precondition_ and
  is introduced by the `requires` keyword
* What it provides — this is called the _postcondition_ and is
  introduced by the `ensures` keyword

The precondition and postcondition can be:
* A simple boolean: it must be true
* An array: all the values must be true
* A dictionary: all the values must be true

Any other kind of expression is refused and will raise an error.

# Modules

Modules can be viewed as a _coherent unit of computation_. They are
simply reified as separate Macchiato rule files.

Modularity helps organize the program. It provides a simple
encapsulation mechanism: when importing a module, _only the public
defs and classes_ can be accessed. A def or a class is public if its
name starts with an upper-case letter. Everything else is private to
the module.

An `import` clause is used to import a module with a given
name. Access to that module is done by prefixing a public object of
that module with the import name and a dot.

Those files can contain filters. In that case, the filters are
imported in order, and before those of the importing module.
Note: `import` clauses cannot be defined after filters (but they can
be mixed with `def` clauses).

Imports can be nested, the same rules apply recursively. As always,
nested imports are accessible only if their name is public (i.e. start
with an upper-case letter).

# Object-Oriented Programming

Although less frequently used, Macchiato allows quite advanced usage
of Object-Oriented techniques. Its semantics is a blend of Go, Python,
and Eiffel.

In Macchiato it is possible to declare classes. Those classes allow
usual object-oriented programming, and have the following
characteristics:

* Public members (fields and methods) are those with a name starting
  by an upper-case letter. Every other member is private (accessible
  only by the class and its descendants). Note that an object cannot
  access private members of another object _even if it is of the same
  class_.

* Methods can be abstract: simply end them with a semi-colon instead of a
  block.

* Multiple inheritance is possible. Name clashes must be resolved
  (more on that below).

* Classes can have contracts too:
  * Class methods must honor _their postcondition and all the
  postconditions of their precursors_
  * Class methods must honor _any of their precondition and their
    precursors'_
  * Classes themselves can have _invariants_, introduced by the
    `where`keyword. The invariant must hold at all time.

## Name clash resolution

Class fields have unique names. When there is multiple inheritance,
all the fields from all the parents must have distinct names.

Class methods are joined. The junction will happen if:
* They all have the same number of arguments
* They are all abstract, except one; or there is a redefinition in the
  class

All other junctions are disallowed and will raise an error.

# Functional programming

In Macchiato functions and methods are objects of their own kind, and
can be handed around. Such an object can be executed by invoking it
with the right parameters, using the `Invoke` method.

See for instance the `Map` and `ForEach` methods of the Array and
Dictionary native data structures.

# Last but not least… about object existence

There is no `null`. By design.

But there is a way to detect a value that does not exist: the `exists`
operator. That operator detects access to a non-existent index in an
array, to a non-existent key in a dictionary, but also if a variable
or class field that is non-initialized or not yet assigned.

Once a variable or a field is assigned, it cannot be unassigned; but
it can be reassigned.

*Note*: a non-existent value cannot be passed as parameter.

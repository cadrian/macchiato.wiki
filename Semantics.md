This page will explain how the different elements of the Macchiato
language work together.

For now please refer to the [Syntax](Syntax.md) page which gives some
basic understanding of how the language is put together.

Below is copied from the old README file. It needs to be cleaned up
and organized.

## Language semantics notes

 * Arrays are sparse: it is possible to add elements at any index
   (even negative) without intervening indices. Manifest arrays don't
   have indices: they are created starting from index 0, with
   incrementing indices. When iterating on sparse arrays, the values
   are given in ascending index order.
 * The `result` reserved identifier is used to assign a value that
   will be returned from a `def` function.
 * The `import` clauses help modularize complex rulesets. They import
   sub-rulesets within a specific scope. The identifier identifies the
   scope within the importing ruleset, and must be unique. The string
   is the path of the ruleset to import. The `import` clauses cannot
   be defined after filters (but they can be mixed with `def`
   clauses).  The functions `def`ined in the scope are callable via
   their name prefixed with the scope identifier and a dot. The
   filters are imported in order, and before those of the importing
   ruleset. Imports can be nested, the same rules apply recursively.
 * `local` variables have meaning only in `def` functions, not in
   filters.
 * There is no `null`. By design. But there is a way to detect a value
   that does not exist: the `exists` operator. That operator detects
   access to a non-existent index in an array, to a non-existent key
   in a dictionary, but also if a variable is null or non-initialized.
   *Note*: a non-existent value cannot be passed as parameter.
 * Comments are either bash-style (lines starting with a hashtag) or
   C-style (`//` and `/*`…`*/`)

## Native values and functions

Some functions and values are provided natively by the interpreter.

### Global variables

The `arguments` variable is predefined and returns an array of the
strings passed to the program.

### Event value

The `event` variable contains all the information necessary to
identify the event currently being treated. It contains the following
information:

Identifier | Content
---------- | --------
`event.tick` | The MIDI tick at which the event happens
`event.type` | The type of the event, either a meta message event: `SEQUENCE_NUMBER`, `TEXT`, `COPYRIGHT`, `TRACK_NAME`, `INSTRUMENT_NAME`, `LYRICS`, `MARKER_TEXT`, `CUE_POINT`, `CHANNEL_PREFIX`, `END_OF_TRACK`, `TEMPO`, `TIME_SIGNATURE`, `KEY_SIGNATURE`; or a short message event: `NOTE_OFF`, `NOTE_ON`, `POLY_PRESSURE`, `CONTROL_CHANGE`, `PROGRAM_CHANGE`, `CHANNEL_PRESSURE`, `PITCH_BEND`.
`event.sequence` | Only for `SEQUENCE_NUMBER` events: the sequence number
`event.text` | Only for text meta events (i.e. `TEXT`, `COPYRIGHT`, `TRACK_NAME`, `INSTRUMENT_NAME`, `LYRICS`, `MARKER_TEXT`, `CUE_POINT`): the text string
`event.bpm` | Only for `TEMPO` events: the number of beats per minute
`event.numerator` | Only for `TIME_SIGNATURE` events: the signature numerator
`event.denominator` | Only for `TIME_SIGNATURE` events: the signature denominator
`event.metronome` | Only for `TIME_SIGNATURE` events: the signature metronome, i.e. the number of MIDI ticks per metronome beat (usually 24)
`event.ticks` | Only for `TIME_SIGNATURE` events: the signature ticks, i.e. the number of 32ths that happen per quarter note (usually 8)
`event.keysig` | Only for `KEY_SIGNATURE`events: the key signature, between -7 and 7 (Cb to C# major, or Ab to A# minor)
`event.mode` | Only for `KEY_SIGNATURE`events: the key mode, 0 for major and 1 for minor
`event.channel` | Only for short message events (i.e. `NOTE_OFF`, `NOTE_ON`, `POLY_PRESSURE`, `CONTROL_CHANGE`, `PROGRAM_CHANGE`, `CHANNEL_PRESSURE`, `PITCH_BEND`): the channel to which the event applies
`event.velocity` | Only for `NOTE_ON` and `NOTE_OFF` events: the velocity of the note being resp. pushed or released
`event.pitch` | Only for `NOTE_ON` and `NOTE_OFF` events: the pitch of the note being resp. pushed or released
`event.pressure` | Only for `POLY_PRESSURE` and `CHANNEL_PRESSURE` events: the pressure to apply
`event.mpc` | Only for `CONTROL_CHANGE` events: the type of Multi-Point Controller: either sliding controllers: `BANK`, `MODULATION_WHEEL`, `BREATH`, `FOOT`, `PORTAMENTO_TIME`, `CHANNEL_VOLUME`, `BALANCE`, `PAN`, `EXPRESSION`, `EFFECT_1`, `EFFECT_2`, `GENERAL_PURPOSE_1`, `GENERAL_PURPOSE_2`, `GENERAL_PURPOSE_3`, `GENERAL_PURPOSE_4`, `FINE_BANK`, `FINE_MODULATION_WHEEL`, `FINE_BREATH`, `FINE_FOOT`, `FINE_PORTAMENTO_TIME`, `FINE_CHANNEL_VOLUME`, `FINE_BALANCE`, `FINE_PAN`, `FINE_EXPRESSION`, `FINE_EFFECT_1`, `FINE_EFFECT_2`, `FINE_GENERAL_PURPOSE_1`, `FINE_GENERAL_PURPOSE_2`, `FINE_GENERAL_PURPOSE_3`, `FINE_GENERAL_PURPOSE_4`; or switch controllers: `DAMPER_PEDAL`, `PORTAMENTO`, `SOSTENUTO`, `SOFT_PEDAL`, `LEGATO_PEDAL`, `NRPN_MSB`, `NRPN_LSB`, `RPN_MSB`, `RPN_LSB`, `PARAMETER_VALUE`, `FINE_PARAMETER_VALUE`
`event.value` | For `CONTROL_CHANGE` events: the value of the Multi-Point Controller (either a number between 0 and 127 for sliding controllers; or a boolean for switch controllers); for `PITCH_BEND` events: the value of the pitch bend (between -8192 and 8191); for `MODULATION` events: the value of the modulation wheel (between 0 and 127)
`event.patch` | Only for `PROGRAM_CHANGE` events: the patch number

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

### Other functions

Other functions are natively defined by the interpreter:

Function name | Arguments
------------- | ---------
`random`      | `max`: the upper bound of the random to draw. The value actually returned will be between 0 and `max`-1 inclusive.
`read`        | `file`: the file name. The returned value is the content of the file, which must be a valid object.
`write`       | `file`: the file name. `value`: the object to write. Nothing is returned.
`toString`    | `value`: the value to convert. The returned value is a string that contains the serialized object.
`fromString`  | `data`: the serialized value to convert. The returned value is the deserialized object.
`print`       | `string`: the string to be printed on the console.

Notes:
 * `read` and `write` handle file writing of complete objects. The
   notation used is similar to (yet different from) JSON. The
   difference is that the array indexes are also recorded (because
   they are sparse arrays); and, still, no `null`.
 * `toString` and `fromString` work in a similar way; but the data is
   kept in a string instead of being read from / written to a file.

## Methods

Methods are functions with a target (typically, at the left side of a dot). Some objects provide native methods:

Object type   | Method
------------- | ---------
Array | `size`: return the number of existing elements in the array (note, if the array is sparse, non-assigned entries are not counted
Array | `has`: return true if the value at the given index exists
Array | `forEach`: run a function for each element in the array
Array | `map`: run a function for each element in the array, given a seed, and returns the consolidated result
Dictionary | `size`: return the number of existing elements in the dictionary
Dictionary | `has`: return true if the value at the given key exists
Array | `forEach`: run a function for each element in the dictionary
Array | `map`: run a function for each element in the dictionary, given a seed, and returns the consolidated result
Pattern | `matcher`: return a matcher that matches a given string
Matcher | `matches`: return true if the string matches the pattern
Matcher | `group`: return the content of a group. The argument is either a number (n-th group) or a string (named group).

## Functional programming

A method or a function can be used as an object and passed around, for
instance to the `forEach` array method.

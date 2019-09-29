# Presentation

The Macchiato language is a full programming language with standard
constructs, some object facilities (but not all… yet), and specific
constructs for MIDI event reaction.

A usual Macchiato rule file contains two kinds of statements:
1. Imports
1. Rule definitions
   1. Local functions
   1. MIDI event rules

Note that the statements may be mixed, but usually imports are
gathered at the beginning of the file.

Some examples are available in the ``Macchiato/src/examples``
directory.

# Overall syntax

Some syntax elements encompass the whole file definition. They are
specified here.

A small yet important part of the Macchiato (well… of any) language is
comments: Macchiato allows both shell-style (``# ...``) and C-like
(``// ...`` and ``/* ... */``).

In the Macchiato language, instructions are usually ended by a
semi-colon. In most cases it is not mandatory, except when there is an
ambiguity.

# Imports

A Macchiato program may be split into several files. This allows some
level of reuse of common behaviours.

The import syntax is:

```
import world "/multiverse/universe/milkyway/earth.mac";
```

This statement imports all the functions defined in the
``/multiverse/universe/milkyway/earth.mac`` file. To access those
functions, simply prefix their name with the name given in the
statement (here: ``world``) and a dot.

For instance, if ``earth.mac`` contains a function named ``hello``,
that function may be called using ``world.hello()``.

# Rule definitions

## Instructions syntax

Macchiato is built around the concept of acting on MIDI events. To do
that, Macchiato provides several ways to describe the actions to
perform.

### Instructions

The basic action is called an _instruction_. An instruction does
something: more precisely, it takes several data (known as
_expressions_) and transforms them into something to keep (e.g. in
memory or on disk…) or to give away (e.g. print it…).

The instructions are:
* A block: several instructions in a row, grouped together between curly brackets
* A function call: a name (possibly with dots, see that later on), parentheses, and expressions into those parentheses, separated by commas
* An assignment: give an expression a name
* A condition: if an expression then do something, else do something else
* A loop: while some condition holds, do something; or do something that many times
* The specific ``emit`` keyword: emit a MIDI event
* The specific ``next`` keyword: don't evaluate anything more for the current event (skip to the next event and start again). Special meaning in the _BEGIN TRACK_ filter: in that case, don't evaluate the track at all and skip to the next track.

Example instruction |What it does
--------------------|------------
``System.Print("Hello world!");`` | Displays ``Hello world!``
``brew_coffee();`` | Calls a function that seemingly brews coffee (note: it is a good practice to rightly name your functions…)
``world.spin(faster);`` | Calls a function in either the object or the imported file names ``world``; passes the ``faster`` expression. The function does whatever it should do with that data.
``bpm = 112;`` | Assigns the expression ``112`` (a number, then) to the variable named ``bpm``. From now on and until the next assignment, the ``bpm`` will be replaced by its value ``112``.
``{ inst1; inst2; … }`` | This is called a block: a group of instructions that work together. The instructions are executed one at a time, starting from the first until the last.
``if this then { that(); }`` | A conditional instruction: if ``this`` is _true_, then the following block is called. Otherwise, nothing is done. Note: ``then`` is always followed by a block (even if there is only one instruction).
``if this then { foo(); } else { bar(); }`` | Another conditional instruction. This time, if ``this`` is false, the second block is called. Note: ``else`` is also always followed by a block (even if there is only one instruction).
``while this_is_true() { run_me(); }`` | Execute the block as long as the ``this_is_true`` function returns _true_. Note: the instructions to perform are always gathered in a block (even if there is only one instruction).
``for val in cont { do_something(val); }`` | Execute the block once per value in the ``cont`` container. If the container is an array, the values are the content of the array, dispatched by index order. If the container is a dictionary, the values are the values of the dictionary, in no particular order.
`` for k, v in cont { do_something_else(k, v); }`` | Execute the block once per key–value pair in the ``cont`` container. If the container is an array, the keys are the indices and the values are the content of the array, dispatched by index order. If the container is a dictionary, the keys and values are those of the dictionary, in no particular order.

### Expressions

An _expression_, on the other hand, is data: either basic data (such
as a string, a number…), more complex data (suach as a MIDI event,
which contains several basic data), or a kind of recipe that describes
how to transform some data into some other data.

Example expression |What it does
-------------------|------------
``174213`` | The number _174213_.
``"Hello world!"`` | The string _Hello world!_
``bpm`` | A variable named ``bpm``. Note: that variable must have been assigned to (except in some specific cases).
``bpm exists`` | One important case where the variable does not need to exist: this expression is _true_ if and only if the variable was assigned to.
``bpm + 12`` | An expression that adds _12_ to the ``bpm`` variable
``(bpm * 7) + 12`` | A more complex expression, note the parentheses that force the operator precedence.
``this_is_true()`` | This function, seen in some previous example, is an expression because it returns a value.
``this_is_true`` | This is a more advanced kind of expression: if this is still our good ol' function, it can be given around to be executed later.

Some specific expressions are statements that involve two data
combined into a resulting value. Those are called _binary
expressions_. The expressions are separated by an _operator_. The
known operators are:

Binary operator |Behaviour
----------------|---------
``or`` | Combines two boolean expressions, the resulting value is _true_ if either is _true_
``and`` | Combines two boolean expressions, the resulting value is _true_ if both are _true_
``xor`` | Combines two boolean expressions, the resulting value is _true_ if exactly one is _true_
``~`` | The left expression must be a string, the right one a pattern; the resulting value is _true_ if the string matches the pattern
``=``, ``!=`` | Both values must be of the same type; the resulting value is _true_ if both values are resp. equal, not equal
``<``, ``<=``, ``>``, ``>=`` | Both values must be comparable (strings, numbers); the resulting value is _true_ if the first value is resp. smaller than, smaller or equal to, greater then, or greater or equal to the second value
``^``, ``*``, ``/``, ``\``, ``-``, ``+`` | Standard arythmetic operators; both values must be numbers
``+`` | In the case of additions, both values can also be strings; in that case the resulting value is the concatenation of both (i.e. the first one followed by the second one)

There are also a few _unary_ operators, which work on one expression
only:

Unary operator |Behaviour
---------------|---------
``+`` | Must be followed by a numeric expression; the resulting value is simply the expression itself
``-`` | Must be followed by a numeric expression; the resulting value is the negated value of that expression
``not`` | Must be followed by a boolean expression; the resulting value is the opposite value of that expression
``exists`` | Must be _preceded_ by an expression; the resulting value is _true_ if and only if the expression computes to something valid (for instance, all the variables were previously assigned…)

At last, there are a few basic data that act as seeds into building more complex expressions. Those basic expressions are:

Basic expression |Behaviour
-----------------|---------
A figures string | A _number_. Note: currently Macchiato only supports _integer_ numbers.
A characters string enclosed between double quotes | A _string_.
A characters string enclosed between slashes | A _pattern_ (or "regular expression").
A characters string with only letters and figures, starting with a letter, without delimiters | An _identifier_, for instance a variable name.
Expressions between square brackets, separated by commas | An _array_.
Pairs of expressions between curly brackets; the expressions in a pair are separated by a colon; pairs are separated by commas | A _dictionary_.

## Function definitions

A function is a named sequence of instructions. It is introduced with
the ``def`` statement.

The ``def`` keyword must be followed by the function name, a pair of
parentheses containing zero, one, or more argument names (separated by
commas), and a block that describes what happens when the function is
called with the right number of arguments.

If the function assigns a value to the special ``Result`` variable,
that value becomes the resulting value of the function when it
ends. That allows a function to act as an expression.

Example:

```javascript
def hello(name) {
    System.Print("Hello, " + name + "!");
}
```

Such a function would be called this way, for instance:

```javascript
hello("World");
```

This would produce the following output:

```
Hello, World!
```

## Rule definitions

Rule definitions are the core of Macchiato. They are the fundamental
parts that react on MIDI events.

They are defined by an expression followed by a block.

The expression describes on what kind of event the block should be
triggered.

Example:

```javascript
(Event.type == NOTE_ON) and (Event.velocity > 0) {
    velocity[Event.channel][Event.pitch] = Event.velocity;
    emit;
    next;
}
```

In this example, each time a MIDI note starts to play a non-muted
note, its velocity is kept into a two-dimension array named
``velocity``. Note that the array does not need to exist beforehand;
the assignment handles the array creation.

There are four special expressions that are valid only as rule
expressions: ``BEGIN SEQUENCE``, ``END SEQUENCE``, ``BEGIN TRACK``,
and ``END TRACK``. Those expressions are _true_ resp. at the start of
the MIDI sequence (i.e. only once, at the start of the evaluation), at
the end of the MIDI sequence (i.e. only once, after having looped
through all the MIDI events), at the start of a MIDI track, and at the
end of a MIDI track. Those special expressions are useful to
initialize or re-initialize data (the _BEGIN_ expressions), and to
make some bookkeeping (the _END_ expressions).

You can create custom effects and expressions to create reusable blocks of code. Custom syntax may be used across scripts, but they can only be used after they are parsed, so take care to ensure that scripts containing custom syntax declarations are loaded first.

Custom syntax has a couple advantages over Skript functions:
* They look more like other Skript effects and expressions
* They behave well with delays and the change effect

## Creating custom effects
Custom effects can be created using the following syntax:
```
effect <syntax>:
  # code
```
For example:
```
effect greet the world:
  broadcast "Hello, world!"
```
This creates a custom effect `greet the world` that broadcasts "Hello, world!"

The syntax may use any pattern elements that Skript uses, even nested expressions:
```
effect greet [the] world %number% times:
  loop expression-1 times:
    broadcast "Hello, world"
```
Expressions may be accessed with the following syntax: `[the] expr[ession][s](-| )%*number%`

Pluralizing the expression allows you to accept multiple values. Notice, the following code uses `expressions-1` **NOT** `expression-1`.
```
effect greet %strings%:
  loop expressions-1:
    broadcast "Hello, %loop-expression%"
```
If the effect does not complete immediately (e.g. there is a wait statement or an asynchronous effect), you must declare that the effect has a delay before the delay is executed. You must also `continue` (**NOT** `stop`) after the effect is complete to indicate that the calling code can continue.
```
effect greet [the] world slowly:
  delay the current effect
  broadcast "Hello"
  wait 10 seconds
  broadcast "World"
  continue
```
For custom effects, having a `continue` is only necessary for delayed effects.

## Creating custom expressions
Custom expressions are created in a similar way. Expressions must always `continue`, optionally with a return value.
```
get expression <syntax>:
  # code
  continue <return value>
```
This is an expression that always returns 6.28.
```
get expression tau:
  continue 6.28
```
If an expression always has the possibility of returning multiple values, it must be defined as such:
```
get plural expression %number% random numbers:
  loop expression-1 times:
    add 4 to {_output::*}
  continue {_output::*}
```
In some cases, you will have an expression that returns multiple values if multiple values are passed to it and only a single value if a single value is passed to it. You may prefix that parameter with a `$` to indicate that its amount determines whether the expression may return multiple values.
```
get expression just %$strings%:
  continue expressions-1

# allows you to write both
set {single} to just "a single value"
set {multiple::*} to just "many", "different", "values"
```
There is also a shortcut for writing property expressions in the form of `[the] <what> of %$type%"` and `%$type%'[s] <what>`. The expression passed to `%type%` is always stored in `expression-1` and any expressions in `<what>` are stored in the subsequent expressions.
```
# [the] charisma of %player%
# %player%'[s] charisma
get player property charisma:
  continue {charisma::%expression-1%}
```

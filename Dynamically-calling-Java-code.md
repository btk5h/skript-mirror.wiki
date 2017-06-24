Methods, fields, and constructors may be invoked even if the descriptor is not known at parse-time.

## Calling Methods
`%object%..%string%([%objects%])`

```
player.."sendMessage"("hi!");
player..{_someMethod}();
```

## Calling fields
`%object%..%string%!`

```
set {_test} to player.."health"!
set player..{_someField}! to {_test}
```

## Calling constructors
Because Java classes are already expressions, constructors may already be called dynamically.
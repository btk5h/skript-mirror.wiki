## Calling instance methods
`%objects%.<method descriptor>([%objects%])`

A `<method descriptor>` is the name of the method. The descriptor may also be prefixed with the name of the class in brackets. A class prefix is recommended (and, in certain cases, is required) if the method is private. If you include a class prefix, Skript will error at parse-time if the method does not exist.

```
set {_test} to "test".toUpperCase()
set {_test} to "test".[java.lang.String]toUpperCase()
```

Arguments may be passed within the brackets.

```
set {_test} to "test".charAt(1)
```

If you want to execute a method without using as an expression (you're calling the method as an effect), you have to end the line with a semicolon.

```
player.setDisplayName("Notch");
```

If multiple object targets are passed, the method will be executed on each object.

```
all players.setDisplayName("Notch");
```

## Calling instance fields
`%objects%.<field descriptor>!`

A `<field descriptor>` is the name of the field. The descriptor may also be prefixed with the name of the class in brackets. A class prefix is recommended (and, in certain cases, is required) if the field is private. If you include a class prefix, Skript will error at parse-time if the field does not exist.

```
set {_test} to player.health!
set {_test} to player.[org.bukkit.craftbukkit.entity.CraftPlayer]health!
```

Fields may be set or deleted.

```
set player.health! to 0
delete player.conversationTracker!
```

If multiple objects targets are passed, the expression will return all possible values.

```
set {_test::*} to all players.health!
```

## Import syntax
`import %string% [as %variable%]`

The below samples require a reference to a Java type, which can be obtained using the Java type expression `[the] [java] (class|type) %string%`. For convenience, skript-mirror provides import syntax to save a Java type to a variable.

```
# set {String} to the java class "java.lang.String"
import "java.lang.String"

# set {MyStringType} to the java class "java.lang.String"
import "java.lang.String" as {MyStringType}
```

## Calling static methods
Calling static methods is the same as calling instance methods, but using a Java type as the target object.

```
{System}.exit(0);
```

## Calling static fields
Calling static fields is the same as calling instance fields, but using a Java type as the target object.

```
{System}.out!.println();
```

## Calling constructors
`new %javatype%([%objects%])`

```
set {_test} to new {String}("copy of another string")
```
By default, skript-mirror will emit warnings whenever a Java call does not complete successfully. If you would rather these errors fail silently, you may prefix a Java call with `try` to ignore the warnings.

```
message "%try {Math}.max("")%" # ignores a warning about incorrect argument types
message try {Math}.max(1, 2)   # ignores a warning about inconvertible return types
try me.invalidMethod();        # ignores a warning about a non-existent method
```

Prefixing a Java call with `try` suppresses warnings for all chained Java calls, but not for any Java calls passed as arguments.

```
try {System}.out!.println({Math}.max("")); # {Math}.max("") emits a warning about incorrect argument types
{System}.out!.println(try {Math}.max("")); # ignores a warning about incorrect argument types
```
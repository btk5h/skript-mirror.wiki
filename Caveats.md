While skript-mirror is a powerful addon, there are still serveral limitations and quirks that prevent it from completely replacing Java.

## Code is run after Skript loads
This is a Skript limitation. Scripts are not run during the server startup phase, meaning code that needs to run during that period will not work. Because of this limitation, new syntax cannot be registered using skript-mirror.

## skript-mirror cannot extend classes
Some methods require the implementation of an interface or class, such as `Runnable`.
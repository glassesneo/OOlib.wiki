# Basic usage

## `class` macro

```nim
import oolib

# create Human type via `class` macro
class Human:
  var
    name*: string
    age*: int = 0


let
  tony = newHuman("Tony")
  steve = newHuman("Steve", 100)


doAssert tony.name == "Tony"
doAssert tony.age == 0

doAssert steve.name == "Steve"
doAssert steve.age == 100
```

### modifiers
Modifiers such as `pub`, `of` and `distinct` can be passed as first argument and each has its own following role.
#### `pub`
It's instead of `*`.

### Auto definition of constructor
`class` macro defines constructor from the result of parsing member variables.

A member variables of class can be set to default values.

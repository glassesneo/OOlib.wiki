# oolib.class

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

## modifiers
Like type definitions, `class` can have some modifiers.
### `pub`
It's instead of `*`.

example:
```nim
# `A` is accessible from other modules
class pub A:
  discard

# `B` is not accessible
class B:
  discard
```

### Inheritance
In the case of type definition, inheritance can be done like `type B = object of A`.
However, in the case of `class`, this is done as follows:
```nim
class A {.open.}:
  discard

class B of A:
  discard

class B(A): # error!
  discard

# isn't marked with `{.open.}`
class C:
  discard

class D of C: # error!
  discard
```
Superclass must be marked with `{.open.}`.

Note: For now, only object can be inherited.

### Distinct
Grammer is as follows:
```nim
class B(distinct A):
  discard
```


## Member variables and constructor
`class` macro defines constructor from the result of parsing member variables.
A member variables of class start with `var` and can be set to default values.

example:
```nim
class A:
  var a: int
  var b: string

class B:
  var
    c: string = "default"
    d: float = 1.5
```

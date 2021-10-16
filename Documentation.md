# oolib.class

```nim
import oolib

# create Human type via `class` macro
class Human:
  var
    name*: string
    age* = 0


let
  tony = newHuman("Tony")
  steve = newHuman("Steve", 100)


doAssert tony.name == "Tony"
doAssert tony.age == 0

doAssert steve.name == "Steve"
doAssert steve.age == 100
```

## modifiers
Like type definitions, `class` have some modifiers.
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

class B(A): # This will be classified as Alias
  discard

# isn't marked with `{.open.}`
class C:
  discard

class D of C: # error!
  discard
```
Superclass must be marked with `{.open.}`.

### Distinct
example:
```nim
class B(distinct A):
  discard
```

### Alias
example:
```nim
class A(int):
  discard
# It's same as `type A = int`
```


## Member variables and constructor
`class` macro generates constructor from the result of parsing member variables.
Member variables of class start with `var` and can be set to default values.

example:
```nim
class A:
  var a: int
  var b: string

class B:
  var
    c = "default"
    d = 1.5
```
It works well without type annotations!

# oolib.isClass
It returns whether a type is class or not.
example:
```nim
class A:
  discard

let a = A()

# Both are available
assert A.isClass()
assert a.isClass()
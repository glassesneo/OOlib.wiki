# class
```nim
import oolib

# create Human type with `class` macro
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


## Export
`pub` is instead of `*`.

example:
```nim
# `A` is exported
class pub A:
  discard

# `B` is not exported
class B:
  discard
```


## Member variables and constructor
`class` macro auto-generates constructor from member variables in the class body.<br>
they start with `var` and can be set to default values.

example:
```nim
class A:
  var a: int
  var b: string

class B:
  # infer types from default values
  var
    c = "default"
    d = 1.5

let
  a = newA(5, "five")
  b1 = newB("not default", 4)
  b2 = newB()
```

### Assistance with constructor definition



## procedures
`class` macro supports `proc`, `func`, `method`, `iterator`, `converter`, and `template`, with the only exception being `macro`.<br>
For these, `self` is automatically inserted as the first argument.


## Inheritance
Inheritance is done as follows:
```nim
# Mark {.open.} to be inheritable
class A {.open.}:
  discard

class B of A:
  discard

# This will be parsed as Alias
class B(A):
  discard

# This is not inheritable
class C:
  discard

class D of C: # error!
  discard
```
Superclass must be marked with `{.open.}`.


### `super`
In methods of class, `super` keyword is defined to access superclass.
```nim
from typetraits import name

class A {.open.}:
  method abstractMethod {.base.} =
    echo &"Abstract method of {self.type.name}!!!"

class B of A:
  concreteMethod =
    super.abstractMethod()
    echo &"Concrete method of {self.type.name}!!!"
```


## Distinct
example:
```nim
class B(distinct A):
  discard
```


## Alias
example:
```nim
class A(int):
  discard
# It's same as `type A = int`
```


# isClass
It returns whether a type is class or not.
example:
```nim
class A:
  discard

let a = A()

# Both are available
assert A.isClass()
assert a.isClass()
# class
```nim
import oolib

# create Human type with `class` macro
class Person:
  var
    name*: string
    age* = 0

let
  tony = Person.new("Tony")
  steve = Person.new("Steve", 100)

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
class pub A

# `B` is not exported
class B
```

## Member variables
`class` can define member variables starting with `var` and they can be set to default values.
```nim
class A:
  var a: int
  var b: string

class B:
  # infer types from default values
  var
    c = "default"
    d = 1.5
```

## Data constants
Data constants are constants that can be accessed from both a type and an instance.
they start with `const` and their value must be set when a class is defined.
```nim
class MoneySymbol:
  const JPY = "¥"
  const US = "$"
```

## Constructor
`class` defines constructor automatically from definition of member variables in its body. Once a class is exported, a constructor is also exported.

example:
```nim
class Sword:
  var offence: int

  proc attack() =
    echo "attack!"

# `Sword.new is automatically defined.
let sword = Sword.new(9)
```

### Assistance with constructor definition
```nim
class Gun:
  var
    capacity: uint
    bullets: uint
  proc `new`(capacity: uint) =
    self.capacity = capacity
    self.bullets = capacity

  proc shoot() =
    if self.bullets > 0:
      self.bullets = self.bullets - 1
    else:
      echo "Out of bullets!"

let gun = Gun.new(6)
```

## routines
`class` macro supports `proc`, `func`, `method`, `iterator`, `converter`, and `template`, with the only exception being `macro`.<br>
For these, `self` is automatically inserted as the first argument.

## Inheritance
Inheritance is done as follows:
```nim
# Mark {.open.} to be inheritable
class A {.open.}

class B of A

# This will be parsed as Alias
class B(A)

# This is not inheritable
class C

# error!
class D of C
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
class Dollar(distinct int):
  proc `+`(v: Dollar): Dollar {.borrow.}
  proc `$`: string {.borrow.}

echo 100.Dollar + 50.Dollar
```

## Alias
example:
```nim
# It's same as `type A = int`
class A(int)
```

# isClass
It returns whether a type is class or not.
example:
```nim
class A

let a = A()

# Both are available
assert A.isClass()
assert a.isClass()
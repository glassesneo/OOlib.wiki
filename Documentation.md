# Basic usage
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

## Auto definition of constructor
`class` macro defines constructor from the result of parsing member variables.<br/>
A member variable of class can be set to default value.

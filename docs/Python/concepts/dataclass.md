## Concepts
(self.mass doesn't exist in the class body)

class Particle: 
mass: float = 1.0
inv_mass: float = 1/self.mass #here self.mass doesn't exist in class body, only exist in methods i.e. `__init__`

code: 
it's like __init__(self,mass, inv_mass = 1/self.mass) #here self.mass doesn't exist


## Methods

### `__post_init__`

(`__post_init__`{instance method}) {only associated with @dataclass}
`__post_init__` is for the extra work for example like 

```python
@dataclass
class Particle: 
    mass: float = 1.0
    velocity: Vec3 = field(default_factory = Vec3)
    position: Vec3 = field(default_factory = Vec3)

    def __post_init__(self): #self allows the method to access and modify the attributes belonging to the particular object being created.
        self.momentum = self.mass * self.velocity

```


## Functions

### field()


#### field parameters(default_factory, init, etc.)
A setting on a function or decorator i.e. default_factory,init....etc.

##### 1: field parameter(init)

field(init = False)

@dataclass
class Particle: #1st way without: declaring it
    `position: Vec3 = field(default_factory = Vec3)`
```python
def __post_init__(self):
    self.prev_position: Vec3 = self.position.copy()
```    

This will work but now prev_position is not the official field of the particle class.

The self object will have two attributes position and prev_position but when you ask the official attributes in the Particle class prev_position not be included. 



```python
#2nd way with field(init=False)
class Particle: 
    position: Vec3 = field(default_factory = Vec3)
    prev_position: Vec3 = field(init = False)
```
```python
def __post_init__(self):
    self.prev_position: Vec3 = self.position.copy()
```

now the self obejct has 2 official attribute of particle class, position and prev_position. 

*** if the attribute is important part of the class then declare the attribute using field(init=False).

##### 2: field parameter (factory_default)

```python
class Particle:
    position: Vec3 = field(default_factory = Vec3)
```


> if Vec3 is not present, then give it a default Vec3(), this would be a separate object. 
if you give __init__(pos: Vec3 = Vec3) then it would create an object when the class is defined,
and then every instance of this class would point at the same Vec3() object in the memory.

or 

> @dataclass
    pos: Vec3 = Vec3() # this will create an object when the class is defined.
if multiple object share the same default, they would share the same object.

(default_factory needs a function not an object)
```python
class Particle: 
velocity: Vec3 = field(default_factory = Vec3<s>(0.0,0.0,0.0)</s>) #<s> </s>(strike through) default_factory needs a function that makes a new object each time
```
here,
`Vec3(0.0,0.0,0.0)` is already an object.** so this would not work!!!!!!!
** user can provide the value and user can omit(leave something out) the value.

> same concept in `__init__`
```python
def __init__(self,pos:Vec3 = None) #ternary operator, giving it Vec3() if pos is none
    position = pos if pos is not None else Vec3()

```



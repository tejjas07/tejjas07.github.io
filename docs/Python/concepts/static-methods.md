
When no need to use the instance attribute or class attribute i.e. `self.x` or `self.y` or a value inside self (from the object),
the method only checks the supplied value. It doesn't need anything from the object.

it's just a method inside the class which don't need self, just like a function outside a class. 

!!! tip
    if a method never used `self`, make it a `@staticmethod`.

## Validate Input
<u>using `_validate_input` inside of the class</u>
```python
class Vec3:
    def __init__(self,x:float = 0.0):
        self.x = self._validate_input(x)
        
    def _validate_input(self, value):
        if not isinstance(value,(int, float)):
            raise TypeError(f"{value}: must be a number")
        
        return value
```
<u>or (using static method)</u>
```python
class Vec3:
    def __init__(self,x:float = 0.0):
        self.x = self._validate_input(x) 
    
    @staticmethod    
    def _validate_input(value):
        if not isinstance(value,(int, float)):
            raise TypeError(f"{value}: must be a number")
        
        return value
```
<u>or: outside the class</u>

```python
def validate_input(value):
    if not isinstance(value,(int, float)):
        raise TypeError(f"{value}: must be a number")
    return value

class Vec3:
    def __init__(self,x:float = 0.0):
        self.x = validate_input(x)
```

A decorator is a line starting with @ placed above a function or class that changes how it behaves.


## Setter(@attribute.setter)
```python
@x.setter
def x(self,value):
    self._x = self._validate_input(value) #red lines means undefined attribute or value
```

`self._x` will be the internal value and when `self.x` will be called, `@property` will be called

```python
@property
def x(self):
    return self._x
```

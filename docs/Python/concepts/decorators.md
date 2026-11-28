# Setter

```python
@x.setter
def x(self,value):
    self._x = self._validate_input(value) #red lines means undefined attribute or value
```
and the self._x will be the internal value and when self.x will be called, @property will be called
```python
@property
def x(self):
    return self._x
```

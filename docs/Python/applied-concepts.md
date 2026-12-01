## Using _validate_iput & @______.setter

<u>in this case, if you put any method (self._celsius = self._validate_input(value)) it will go to the method, but 
if you put **`self.celcius`** = celsius (this will go to the `celcius.setter`)</u> HERE Self.celsius is must, that's why it goes to the setter. 

```python

class Temperature:
    def __init__(self,celsius):
        self.celsius = celsius

    @staticmethod
    def _validate_input(celsius):
        if not isinstance(celsius,(int, float)):
            raise TypeError(f"{celsius}: must be a number")
        return celsius
    
    @property 
    def celsius(self):
        return self._celsius
    
    @celsius.setter
    def celsius(self, value):
        value = self._validate_input(value)
        if value <-273.15: 
            raise ValueError("something")
        self._celsius = value #if you put self.celsius here then it will run the loop of calling the setter again and agian.
```

this is important distinction:
when you use getter and setters, the self._celsius is at two places.

1: it is at the @property where you read it 
```python
@property
def celsius(self):
    return self._celsius #where this self._celsius will come from the setter
```

2: the return value from the setter (return self._celsius)
```python
@celsius.setter
def celsius(self,value):
    if value <-273.15:
        raise ValueError("someting")
    self._celsius = value #this value you will read from the getter @property (because @property will read the self.celsius, self.celsius will trigger 
    # the @celsius.setter and then stores the value in the self._celsius
```

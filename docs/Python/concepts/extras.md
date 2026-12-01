## Emitter for Particle


first example is just to create a simple emitter of these particle at a simple one location.
```python
def create_particles(num_particles):
    empty_list = []

    for n in range(num_particles):
         p = Particle()

        empty_list.append(p)
    
    return empty_list
```
<u>or you can use the function inside the Emitter class.</u>

class Particle:
pass

```python
class Emitter:
    def __init__(self, num_particles):
        self.particles = []
        self.create_particles(num_particles)
    
    
    def create_particles(self,numbers):
        empty_list = []

        for n in range(numbers):
            p = Particle()

            self.particles.append(p)
    
        return empty_list
    
emitter = Emitter(10)
```    

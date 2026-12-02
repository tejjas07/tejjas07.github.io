## PBD

### Concepts






#### inverse mass = 1/mass = w
f = ma, a = f * (1/m = w) 
light particle(1 kg): w = 1/1 = 1.0 (moves easily)
heavy particle(4 kgs): w = 1/4 = 0.25 (4x harder to move)
pinned/immovable particle(infinite kgs): w = 1/infinite = 0.0 (never moves)


### Classes
#### Particle class


```python
@dataclass
class Particle: 
    position: Vec3 = field(default_factory = Vec3)
    velocity: Vec3 = field(default_factory = Vec3)
    mass: float = 1.0
    is_pinned: bool = False
    prev_position: Vec3 = field(init = False)
    inv_mass: float = field(init = False)

    def __post_init__(self):
        if self.is_pinned or self.mass <= 0.0: 
            self.inv_mass = 0.0

        else: 
            self.inv_mass = 1/self.mass


        self.prev_position = Vec3(self.position.x, self.position.y, self.position.z)


    def predict_position(self,dt: float, gravity: Vec3):

        if self.is_pinned or self.inv_mass <= 0.0:
            return
        else: 
            
            self.prev_position = Vec3(self.position.x, self.position.y, self.position.z)
            
            self.velocity = self.velocity + (gravity * dt)
            self.position = self.position + (self.velocity * dt)
```
> why we use self.prev_position in predict_position()?
  because, `__post_init__` only runs one time when the particle is being created so at the frame 01, `prev_position` will be `Vec3`, but after frame 02, if we don't update the `prev_position` then it will say the same as the position it had when the particle was created.
  So when we say `predict_position`, then first we are storing that position into the `prev_position` and for the next frame the prev_position will be same as the `self.position`

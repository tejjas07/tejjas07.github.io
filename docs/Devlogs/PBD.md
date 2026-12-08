## logs

### 2 Dec 2026

wrote the particle class for self.position and self.velocity with the semi implict eular equation

and then created the 2 particle simulation under gravity with target length 1.0.

```python
from xpbd_solver.Vec3 import Vec3
from xpbd_solver.particle import Particle


def solve_distance(target: float, p1: Particle, p2: Particle):

    vector = p1.position - p2.position
    length = vector.length()
    norm_vector = vector/length

    if length <= 1e-8:
        return

    error =  length - target

    total_mass = p1.inv_mass + p2.inv_mass

    #change the position
    p1.position = p1.position - norm_vector * (error * (p1.inv_mass/total_mass))
    p2.position = p2.position + norm_vector * (error * (p2.inv_mass/total_mass))



p1 = Particle(mass = 1.0, is_pinned = True)
p2 = Particle(position = Vec3(1.0,0.0,0.0), mass = 2.0, is_pinned = False)

dt = 1.0/60.0
target = 1.0
gravity = Vec3(0.0,-9.8,0.0)

for frame in range(60):
    p1.predict_position(dt,gravity)
    p2.predict_position(dt,gravity)

#fix distance
    solve_distance(target,p1,p2)

    p1.update_velocity(dt)
    p2.update_velocity(dt)


    print(p2.position)
```


## PBD
step 1: 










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



## Accuracy of the motion

in PBD each snapshot fixes some fraction of the error, a number you pick. if you take more snapshots, or solve more times per snapshot, the total fix over one second is bigger, so the same constraint feels stiffer. your material didn't change, but your step count did, and that's the bug. 


### to check the substeps accuracy

```python
def fall(substeps: int, dt: float = 1.0, gravity: float = -10.0):
    v = 0.0
    dt = dt/substeps
    s = 10.0

    for r in range(substeps):
        v += gravity * dt
        s += v * dt

    return s 


for n in range(1,2,10,100):
    print(n, fall(n))
    
```
<img width="929" height="236" alt="Screenshot 2026-12-08 at 5 05 49 PM" src="https://github.com/user-attachments/assets/8c1f6098-6f16-4045-bb97-51bd1b3605e8" />

> The exact answer is 5.0, and each run gets closer as the substeps go up


### stiffness in PBD
Distance we want like 1 unit apart is hardcode rule, but for stiffness there is a knob k that PBD adds when you want a soft rule. 

take your bead, 0.2 outside of the circle (now the bead is 0.2 (error {vector.length() - radius}))

RIGID PBD: move the bead back by the full 0.2, it's exactly on the wire.

SOFT PBD: add a knob k between 0 to 1. and move the bead back by (k * 0.2) with k = 0.5 it moves by 0.1. The bead stays 0.1 outside, so the wire feels stretchy. 

`f` is the fraction.
same `f` will give a different stiffness whenever your step count changes. 

## code (the_wire)

```python
from ncca.ngl import Vec3
from xpbd_solver.particle import Particle

def the_wire(radius: float, center:Vec3, bead: Particle):
    vector = center - bead.position
    dis = float(vector.length())
    if dis <= 1e-8: #1e-8 is 0.00000001 
        return 0.0
    direction = vector/dis

    #error
    error = dis - radius

    bead.position = bead.position +(direction * error)

    return error
```

## code (bead on the wire) 
This is the work in action.
```python
from ncca.ngl import Vec3 
from xpbd_solver.particle import Particle
from xpbd_solver.wire_for_bead import the_wire


radius = 1.0
center = Vec3(0.0,0.0,0.0)
gravity = Vec3(0.0,-9.8,0.0)

dt = 1/60
substeps = 100
sub_dt = dt/substeps

p1 = Particle(Vec3(radius,0.0,0.0),mass = 1.0, is_pinned = False)


for r in range(60):
    for _ in range(substeps):
        p1.predict_position(sub_dt, gravity)
        last_error = the_wire(radius, center, bead = p1)
        p1.update_velocity(sub_dt)

        print(f"Frame {r}: pos:{p1.position} vel:{p1.velocity}, dis: {p1.position.length():.4f}")
```


### steps
1. we are using first the the_wire function which will give us vector from bead to the centre. centre position and radius.
2. it will return the position, it will update the self.position according to the radius and put the bead on the wire at each frame.
   > we are using substeps, so for each frame which is dt = 1/frame there will be 100 calculations for each dt and each calculation will be minor calculations between frame but in the end, the calculation in the end will be given to the frame.
   

## substeps (in the devlogs also PBD)

IN PBD "stay on the circle is a rule" how stiff the wire feels then depends on how many times per second you enforce it, and that's a bug. because the material should not change when you change the substeps. 

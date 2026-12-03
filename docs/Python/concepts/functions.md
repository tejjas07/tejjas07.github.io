## enumerate()

```python
for i,f in enumerate(range(60)):
  print(f"{i},{f}")
```
or 
masses = `[1.0,1.0,1.0,1.0]`
spacing = 0.1
particles = []
```python
for i, mass in enumerate(masses):
  pos = Vec3(i * spacing,0.0,0.0)
  is_pinned = (i==0) # is_pinned only when (i==0)
  particles.append(Particle(position = pos, mass=mass,is_pinned = is_pinned)

```

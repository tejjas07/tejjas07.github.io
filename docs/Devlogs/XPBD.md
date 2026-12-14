## SUBSTEP ISSUE IN PBD
C = distance from centre - radius (from the bead on the wire example)

### THE PROBLEM
PBD only let's you fix only a fraction of C each time to make it a rule soft. but then the stiffness depends on how many fixes you do in one second, which depends on your substeps and iterations. (more substeps the more stiff the constraint will be)

### what XPBD solves
instead of `f` as made-up fraction that only acts like stiffness in PBD. XPBD describes a constraint as a spring and give it one physical number `⍺` (compliance).

 > compliance is the inverse of the stiffness `K_s`

`⍺`: inverse of stiffness. `⍺` = 0 is rigid, and bigger is softer.
spring stiffness `k_s` : force per unit of stretch: force = `k_s` * stretch(dx) {dx: change in distance}

<img width="933" height="152" alt="Screenshot 2026-12-08 at 6 36 48 PM" src="https://github.com/user-attachments/assets/e75b7b0a-1c21-49d7-9f02-59fc7ea01bbc" />



## how it works 
> in PBD we have the constraint that tell how much you have to stay separate.

step 01: 
in XPBD each constraint will get a number `C`

in spring force:

> Force = -k_s * stretch
> Force/-k_s = stretch
> stretch(C) = - ⍺ * Force

`C = -⍺ * force` {C: Stretch}

`C = distance - rest_length = 1.2 - 1.0 = 0.2`

### stretch 
if ⍺ is high, is the force is low? `C = -⍺ * force` `force = -C/⍺`

CASE 1: hole the stretch fixed, stretch two springs with C = 0.1:

<img width="951" height="191" alt="Screenshot 2026-12-08 at 6 39 42 PM" src="https://github.com/user-attachments/assets/0a94d0ba-7b95-4c78-ac89-10b573b16027" />

> if ⍺ is high that means K_s is low then force will be low. 
> A soft spring pulls weakly for the same stretch, so a higher ⍺ means a lower force.

CASE 2: hold the force fixed. gravity (we have two spring hanging from pinned particles, the hanging particles have mass = 1.0)

<img width="920" height="189" alt="Screenshot 2026-12-08 at 6 46 00 PM" src="https://github.com/user-attachments/assets/28e936bc-4685-4b6f-9a4c-32d88cb7589d" />

> The force is the same the higher ⍺ gives more stretch because then K_s will be low, soft spring. Stretch will be more.


<img width="738" height="455" alt="Screenshot 2026-12-08 at 6 49 02 PM" src="https://github.com/user-attachments/assets/13ac20b5-2ce3-462e-a667-0b303a8ba444" />




step 02: 
`λ` 
substeps = 100
h = dt/sudsteps

acceleration = w * f (w  = 1/mass)
V_new = V_old a * h {semi implicit euler}
P_new = P_old + V_new * h {semi implicit euler}



> in one substep the force move the particle by dP = w * f * h²

XPBD wants every position update to look the same: move each particle with `w * (something) * direction` something: `f * h² = λ`

`λ = f * h²`
`dP = w * λ * direction` (f moves the particle on each substep)

> λ = f * h², f = λ/h²

dλ (if λ changes)


step 03:
C = -⍺ * force (force = λ/h²)
C = -⍺ * λ/h²

`C = -α̃ * λ`


## dλ (change in lamda)
the strength of the spring's pull. The force the spring needs to pull the particle back, multiplied by `h²` so it can be turned into a distance by w. 


> `f * h² = λ`

### what it does? 
It tells particle to how far to move.

p2 moves by w2.dlam (here dlam is the change in lam, with one solve there is only one value, and the change is measured from 0.) λ starts at 0 at every substep.

λ before the solve = 0 
λ after the solve = -0.0667
dλ = -0.0667-0 = -0.667


in second solve in the same substep, the `dλ` is how much the total moves again. (if there is an existing pull now you are saying that for this solve how much do you need more that's `dλ`)












## SOLVE
one solve is one pass of applying the constraint correction.

```python
dt = 1
substeps = 100
sub_dt = dt/substeps

for r in range(60): #60 frames together they make one second
  for _ in range(substeps): #100 substeps inside each frame
    p1.predict_position(sub_dt,gravity)
    the_wire(radius,center,bead = p1)
    p1.update_velocity(sub_dt)
```

for _ in range(substeps):  #100 subsetps inside each frame
the_wire(radius,center,bead = p1) #this is one solve


## Why inverse mass is not biased in XPBD
if we have two particles: 
p1 moves by w1 * λ
p2 moves by w2 * λ

the force is not biased on the particles because it's a spring so both will have the same force pulling them. 

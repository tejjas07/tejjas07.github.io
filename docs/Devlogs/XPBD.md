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

> lam is the pull this constraint has already applied during this substep. you can't get it from the distance, it's value is 0.0 at the beginning of every substep, and each solve adds it's dλ the change per solve.
> if `λ` is 0.00 that means "first solve of this substep, nothing applied yet."  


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



## the main equation

`-α̃ * λ` this is the error the spring allows to stay, given the pull so far.

the error after the pull has to match what the spring says it should be `-α̃ * λ` (the soft constraint) so the two must equal. 
`λ_old` = the total pull before this solve
`λ_new` = the total pull after this solve
`dλ(dlam)` = the change = λ_new - λ_old 

> `C + W_sum.λ_new = -α̃ * λ_new`




## the steps

particles: p1, p2, w1 = w2 = 1, α̃ = 1

STEP 01: the particle moves under gravity, as if there were no constraint. Predict step. Now `p1 = 0` and `p2 = 1.2` 

STEP 02: measure the error C = 1.2 - 1.0 = 0.2 (error)

STEP 03: ask "how much the total pull does the spring give" 
> the pull of size λ moves the two particle together by `w_sum * λ`
> p1 = w1 * λ
> p2 = w2 * λ

because after the move there is some force left we call it `λ_new` because it's not equal to the `λ`


a soft spring doesn't remove all the error, what remains must be equal to `-α̃ * λ`

> it's some distance error that is left, the spring allows a leftover error, and it's size is set by the pull: leftover = `-α̃ * λ_new`

force moves the particles by `w * F * h² = C` and `λ = F * h²` and the FORCE is negative so `λ` is negative (this is the first move)

> the error left after the first move is `C + w_sum * λ` (here we are adding the w_sum * λ because λ is negative so the value will be decreased from C)

`0.2 + 2 * λ_new = -1.λ_new` (`λ_new` is the new pull after the movement, and `dλ` is the change in pull per solve)
`0.2 = -3.λ_new`
`λ_new = -0.0667`

STEP 04: dλ (how it works?)

λ_old = 0 at the start of the substep, so `dλ = λ_new - λ_old = -0.0667 - 0 = -0.0667`

STEP 05: move the particle by `w * dλ`  p2 moves by `1 * (-0.0667)` and p1 the other way, 
the new distance is 1.0667 and the C is 0.0667

> check C = -α̃ *  λ = 0.0667 = -1 * (- 0.0667)


we want a new total pull `λ_new` such that the error left equals what the spring allows. but we don't calculate `λ_new` it's comes from the formula 
> the function returns `λ_new = λ_old + dλ`


STEP 06: save λ = -0.0667 in the second solve, in the same substep, the same question is asked again: "what should be the total pull be now?" if nothing changed the answer is again -0.0667, so dλ = -0.0667 - (-0.0667) = 0

the formula = dλ = (-C -α̃ * λ_old) / (w_sum + α̃) on the first solve (λ_old = 0),it gives -0.0667 (same as step 04)


## COMPLIANCE `⍺`
compliance is chosen by us, how stretchy the spring is, it describes the material. 

> why not give `α̃ value` directly in the code?
> because `α̃` depends on the substeps `α̃ = α/h²` so if we increase the substeps the value will change.




## how to calculate the lam_new without the formula
the error left after the move by `λ` must be equal to the error we want

> we want `c = -α̃ * λ_new`
> what we will have after the move `c = c + w_sum * (dλ = λ_new - λ_old)` # that means now we need to push or pull these points to move the position that can give us our desired error `c = -α̃ * λ_new`
> c + w_sum * (λ_new - λ_old) =  -α̃ * λ_new
>  λ_new = (w_sum * λ - c) / (w_sum + alpha_tiled)
> dλ = λ_new - λ



 
## FINAL WORDING

### update velocity comes after the solve
We are using the other method for this solve, and the method involve finding the `λ_new` and then find the `dλ` and the update the velocity with the `dλ`

> we know that the error after the solve by `dλ` must be equal to the desired error that we want for the softness
STEP 01:
that means the move by both the particle will be `C + w_sum * dλ`

STEP 02: 
this will be equal to the desired error: 
`C + w_sum * dλ = -α̃ * λ_new `
`C + w_sum * (λ_new - λ_old) = -α̃ * λ_new `

### `C = -α̃ * λ`
C is the error we want to be left, not the error we have. the allowed leftover is leftover = `-α̃ * λ_new`

Right after predict we have `C` = 0.2. After the solve, the error should be reduced to the allowed `leftover = -α̃ * λ_new` 
the RULE: the final error = the error allowed





###


## CODE

### to get the `λ_new` value without the formula (the whole code without the -c formula, it's with lam_new)

```python
from ncca.ngl import Vec3
from xpbd_solver.particle import Particle

def solve_distance_xpbd(p1,p2,rest_length,sub_dt,compliance,lam):

    h = sub_dt

    w_sum = float(p1.inv_mass + p2.inv_mass)
    if w_sum <= 1e-8:
        return lam

    vector = p2.position - p1.position
    distance = float(vector.length())
    if distance <= 1e-8:
        return lam
    direction = vector.normalized()

    #error
    c = distance-rest_length

    #alpha tiled
    alpha_tiled = compliance/(h * h)

    #to find lam_new (we will compare both error after solve and error we want)
    lam_new = (w_sum * lam - c )/(w_sum + alpha_tiled)

    #dlam
    dlam = lam_new - lam

    #move position if c is positive dlam is -ve
    p2.position += direction * p2.inv_mass * dlam
    p1.position -= direction * p1.inv_mass * dlam

    return lam_new
```

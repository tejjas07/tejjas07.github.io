## SUBSTEP ISSUE IN PBD
C = distance from centre - radius (from the bead on the wire example)

### THE PROBLEM
PBD only let's you fix only a fraction of C each time to make it a rule that stay x distance apart. but then the stiffness depends on how many fixes you do in one second, which depends on your substeps and iterations. (more substeps the more stiff the constraint will be)

### what XPBD solves
instead of `f` as a fraction and stiffness in the PBD. XPBD describes a constraint as a spring and give it one physical number `⍺` (compliance).

`⍺`: inverse of stiffness. `⍺` = 0 is rigid, and bigger is softer.
spring stiffness `k_s` : force per unit of stretch: force = `k_s` * stretch(dx) {dx: change in distance}


## how it works 
> in PBD we have the constraint that tell how much you have to stay separate.


in XPBD each constraint will get a number `C`

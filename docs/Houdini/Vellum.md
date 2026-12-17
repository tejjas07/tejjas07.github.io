## Falling vellum sim

### the code to read from in the `vopattributewrangle`

`popwrangle`

```vex
# vex
# point(input,"attribute name", point number)
point(0,"mask",@ptnum)
```
> wrangle in point mode runs every point for each point the value, and @ptnum will give it's own value!

input: which socket of this wrangle to read from?
@ptnum is which point's value you want? 

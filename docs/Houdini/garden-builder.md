## PROBLEMS
### I have a square and i want to select the corner points and move that corner point along the custom vector tan.

```vex
int nb[] = neighbour(0, @ptnum);
```
asks what points connected to this point by an edge, and it will run on every point in the geo and put in in the list int nb[].


```vex
int nb[] = neighbours(0,@ptnum);

if(len(nb)==2) {

  vector a = point(0, "P", nb[0]);
  vector b = point(0, "P", nb[1]);


  a = normalize(a);
  b = normalize(b);

  if(dot(a,b) == 0)
    i@ group_corner = 1;

}


```


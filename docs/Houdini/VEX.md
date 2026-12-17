## RULES
### RULE 01
> if you want to replace a vector or an attribute don't say the type again:
example:

```vex
#wrong code
int nb[] = neighbour(0,@ptnum);
vector a =
 @P - point(0,"P",nb[0]);
vector a = normalize(a);
```
```vex
#right code
int nb[] = neighbour(0,@ptnum);
vector a = @P - point(0,"P",nb[0]);
a = normalize(a); #remove vector
```



## Functions (name followed by bracket not space)
example: chf(), chi(), addpoint(), point()

### point()
reads an attribute from any point you choose, not just the one the wrangle is currently working on. 

#### syntex
`point(geometry, "attribute_name", point_number)

```vex
# vex
if len(nb)==2) {}



```



### addpoint() 
`addpoint(0,pos)` 
0 is the input geo.
```vex
#vex
vector pos = set(0,1,0);
int pt = addpoint(0,pos); #pos = set(0,0,0);
 ```
or 
```vex
#vex
vector pos = set(0,1,0);
int pt = addpoint(0,@P + pos)
```
<img width="294" height="289" alt="Screenshot 2026-12-05 220401" src="https://github.com/user-attachments/assets/f2598faf-a69f-4854-9f9a-2e837f6545e9" />
<img width="574" height="188" alt="Screenshot 2026-12-05 220449" src="https://github.com/user-attachments/assets/eebea4c0-aad7-410f-8553-17a163181915" />
<img width="608" height="444" alt="Screenshot 2026-12-05 220452" src="https://github.com/user-attachments/assets/8c7ed2bb-bbf8-4ddd-ac42-dd488f31fe8c" />


vs python

```python
#python
node = hou.pwd()
geo = node.geometry()

for i in range(5):
  pt = geo.createPoint()
  pt.setPosition(0,i * 0.2,0)
```
### set()
set takes numbers and builds a value from them. With three numbers, it builds a vector(x,y,z)

it's explicit, it takes three numbers and returns a vector. 
```vex
vector v = set(0,1,0);
vector v2 = {0,1,0}; #this is 3 number array but it's a vector, because we have defined vector.
```

## array types
int pts[]; #empty list of integers
float pts[]; #empty list of floats
vector positions[]; #empty list of vectors

```vex
int pts[] = {5,7,9}; #here this is an int array, separate 3 values, they are not x, y, z
append(pts,11); #add one: now 5,7,9,11
int first = pts[0]; 
float a[] = {0,1,0}; #list of 3 separate floats
vector v = {0,1,0}; #a vector, one value with 3 parts (x,y,z), because we have defined it's a vector v
```












## Statements
like if, for


### foreach
`foreach` closest vex statement as python for <u>x in list.</u> 



### for statement (for ())

first: start, where does the counter begin? once, before anything else
second: condition, should i another round? before every round
third: step, How does the counter change? after every round

```vex
// Run Over: Detail (only once)
int count = 0; 
int numbers = chi("numbers");
for(int i = 0; i <= numbers; i++)
{count += 1;}

i@result = count; 
```
#### compare to python
```python
for i in range(50):
  print(i)

```
&

```vex
#vex
for (int = 0; i < 50; i++)
{
// code
}
```
first: int i = 0, starts at 0, (python build into range, range gives you value from 0 to ..... and it starts by 0 by default)
second: i < 50, stop before 50, (python range(50) goes from 0 to 49)
third: i++, add 1 each round, (python range, which steps by 1 by default)

examples: PYTHON | VEX 
1. range(50) | for(int i = 0; i < 50; i++){code;}
2. range(2,8) | for(int i = 2; i < 8; i++){code;}
3. range(0,10,2) | for(int i = 0; i <10; i+= 2){code;}
4. range(5,0,-1) | for(int i = 5; i > 0; i--){code;}


staircase example: 

<img width="914" height="481" alt="image" src="https://github.com/user-attachments/assets/2526ddc6-b31c-4c5e-a819-0e3e076cec90" />
Create 4 points through for statement

<img width="894" height="470" alt="image" src="https://github.com/user-attachments/assets/6e917ce1-8d4a-48cb-a9be-62da5e44dbb9" />
only when i<@ptnum; then the loop will work, it's like only if the condition is true

```vex
float z = chf("z_value"); 
float y = chf("y_value");

for (int i = 1; i<@ptnum; i+=2)
{
@P += set(0,y,z);
}

```
or Custom values:
```vex
#vex, run on Points
for (int i = 0; i<@ptnum; i++)
{
if (i == 0) {@P += set(0,0,1);}
if (i == 2) {@P += set(0,0,5);}
}
```
1. now this will run on each points, so only on points if i value matches with the number, it will move.

<img width="918" height="321" alt="Screenshot 2026-12-06 at 2 43 45 PM" src="https://github.com/user-attachments/assets/1b0312f6-bdbd-462c-bed5-e2f6394483f0" />



<img width="1039" height="512" alt="image" src="https://github.com/user-attachments/assets/4d3336b1-9f93-4f9c-81eb-def401b3d3b5" />

and you can add another condition for example
```vex
int pointNum = chi("pointNum");
float yMultip = chf("yMultip");

for (int i = 0; i==@custom; i ++)
{
addpoint(0,set(0,i*yMultip,0));
}
```
> here it will work only if i == f@custom and you can give custom like anything.





## Read attributes from other nodes or levels

### VEX read point attributes
```vex
# vex
# int value = point(input or node, "attribute name", point number)

int value = point(0, "class", @ptnum);
int value02 = point(../../path, "name", @ptnum);

```

if you say 

```vex
# vex
float value = point(0,"name", 1);
```
> this will only read the value from the `ptnum = 1` for every point but if you say `@ptnum` that means for the point number it's own value. 




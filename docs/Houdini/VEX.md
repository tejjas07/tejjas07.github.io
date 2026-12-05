## for each loop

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

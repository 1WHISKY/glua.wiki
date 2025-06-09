## Description

Functionality is equal to [timer](https://wiki.facepunch.com/gmod/timer).  
Requires [cqueues](https://github.com/wahern/cqueues) and thus only works on linux.

Make sure you call [async.Loop](async.Loop) at the end of you script  

## Example

```lua
timer.Create("id", 1, 5, function() print("timer") end)
timer.Simple(3, function() print("3s") end)

async.Loop()
```

Output:  
```
timer
timer
3s
timer
timer
timer
```
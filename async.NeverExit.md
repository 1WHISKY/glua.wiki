____

[![Linux only](https://raw.githubusercontent.com/1WHISKY/glua/refs/heads/main/wiki/client.png)](Compatability) $\quad$    $\quad$ **[async](async).NeverExit( [boolean](https://wiki.facepunch.com/gmod/boolean) shouldExit )**  
[Search Github](https://github.com/search?q=repo%3A1WHISKY%2Fglua%20async.NeverExit&type=code)   $\quad$   [View Source](../../glua/tree/main/glua/glua/async.lua#L74)  

-----

## Description
Prevents the program from terminating once [async.Loop](async.Loop) is done with all tasks


## Arguments

1. **[boolean](https://wiki.facepunch.com/gmod/boolean) shouldExit**  
  Whether [async.Loop](async.Loop) should be blocking forever  
  
## Example
```lua
timer.Simple(3, function() print("done") end)
async.NeverExit(true) -- Without this the program would terminate after 3 seconds
async.Loop()  -- This will run forever
```
____

[![Linux only](https://raw.githubusercontent.com/1WHISKY/glua/refs/heads/main/wiki/client.png)](Compatability) $\quad$  **[boolean](https://wiki.facepunch.com/gmod/boolean)  $\quad$ [async](async).Loop()**  
[Search Github](https://github.com/search?q=repo%3A1WHISKY%2Fglua%20async.Loop&type=code)   $\quad$   [View Source](../../glua/tree/main/glua/glua/async.lua#L90)  

-----

## Description
Start executing [async](async) tasks. You probably want to put this at the bottom of your script.  

> [!NOTE]
> The program will be terminated once this function is done (if there are no more events to process)  
> Use [async.NeverExit](async.NeverExit) if this is not desired.

## Returns
1. **[boolean](https://wiki.facepunch.com/gmod/boolean)**  
    True if all tasks were executed, false if there was an error or if the [async](async) system could not be initialized
    
## Example

```lua
timer.Simple(3, function() 
	print("Hello World!") 
end)

print(async.Loop())
```

Output:
```
Hello World!
true
```
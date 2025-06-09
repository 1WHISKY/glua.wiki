____

[![Linux only](https://raw.githubusercontent.com/1WHISKY/glua/refs/heads/main/wiki/client.png)](Compatability) $\quad$ **[boolean](https://wiki.facepunch.com/gmod/boolean) $\quad$ [async](async).Add( [function](https://wiki.facepunch.com/gmod/function) task  )**  
[Search Github](https://github.com/search?q=repo%3A1WHISKY%2Fglua%20async.Add&type=code)   $\quad$   [View Source](../../glua/tree/main/glua/glua/async.lua#L85)  

-----

## Description
Adds a task to be asynchronously executed. 

## Arguments

1. **[function](https://wiki.facepunch.com/gmod/function) task**  
  The task to execute
  
## Returns

1. **[boolean](https://wiki.facepunch.com/gmod/boolean)**  
  True on success, false if there was a problem initializing the [async](async) system  
  
## Example
Loop with a sleep, basically a [timer](timer)
```lua
local last = CurTime()

async.Add( function()
	for i = 1, 5 do
    	print("Hello World", CurTime() - last)
        last = CurTime()
        async.Sleep(1)
    end
end)

async.Loop()
```

Output:
```
Hello World     1.1208998330403e-05
Hello World     1.0008740140001
Hello World     1.0009643800004
Hello World     1.0009891320005
Hello World     1.0009521799984
```

<br/>

Make sure your task is not blocking
```lua
timer.Simple(1, function()	-- this will never execute
    print("timer executed")
end)

async.Add( function()
    print("starting infinite loop")
	while true do end
    print("infinite loop done")
end)

async.Loop()
```

Output:
```
starting infinite loop
```
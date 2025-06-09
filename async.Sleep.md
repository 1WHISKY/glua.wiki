____

[![Linux only](https://raw.githubusercontent.com/1WHISKY/glua/refs/heads/main/wiki/client.png)](Compatability) $\quad$ **[boolean](https://wiki.facepunch.com/gmod/boolean) $\quad$ [async](async).Sleep( [number](https://wiki.facepunch.com/gmod/number) seconds  )**  
[Search Github](https://github.com/search?q=repo%3A1WHISKY%2Fglua%20async.Sleep&type=code)   $\quad$   [View Source](../../glua/tree/main/glua/glua/async.lua#L150)  

-----

## Description
Sleep for the specified amount of seconds

## Arguments

1. **[number](https://wiki.facepunch.com/gmod/number) seconds**  
  The amount of seconds to sleep for
  
## Returns

1. **[boolean](https://wiki.facepunch.com/gmod/boolean)**  
  False if there was a problem initializing the [async](async) system  
  
## Example
Sleep 1 second in the main task
```lua
print("Before")
async.Sleep(1)
print("1 second later")
```

Output:
```
Before
1 second later
```

<br/>

Sleeping in a separate task
```lua
print("Before")

async.Add( function()
	async.Sleep(1)
    print("1 second later")
end)

print("Also before")

async.Loop()
```

Output:
```
Before
Also before
1 second later
```
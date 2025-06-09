____

[![Linux and Windows](https://raw.githubusercontent.com/1WHISKY/glua/refs/heads/main/wiki/server_client.png)](Compatability) $\quad$  **[number](https://wiki.facepunch.com/gmod/number)   $\quad$   [thread](thread).Count()**  
[Search Github](https://github.com/search?q=repo%3A1WHISKY%2Fglua%20thread.Count&type=code)   $\quad$   [View Source](../../glua/tree/main/glua/glua/thread.lua#L61)  

-----

## Description
Returns the number of actively running threads

## Returns
1. **[number](https://wiki.facepunch.com/gmod/number)**  
    Number of actively running threads
    
## Example
Show thread count while thread is running and after its done

```lua
thread.New(function()
    timer.Simple(1, function()
        print("thread done")
    end)
end)

print(thread.Count())
timer.Simple(2, function() print(thread.Count()) end)

async.Loop()
```

Output:


```
1
thread done
0 
```
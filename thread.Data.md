____

[![Linux and Windows](https://raw.githubusercontent.com/1WHISKY/glua/refs/heads/main/wiki/server_client.png)](Compatability) $\quad$  **[userdata](https://wiki.facepunch.com/gmod/userdata)   $\quad$   [thread](thread).Data()**  
[Search Github](https://github.com/search?q=repo%3A1WHISKY%2Fglua%20thread.Data&type=code)   $\quad$   [View Source](../../glua/tree/main/glua/glua/thread.lua#L55)  

-----

## Description
Returns a table to store data shared between all threads

> [!NOTE]
> Keep your data structures simple as all data is parsed and copied to other threads. [See details](https://github.com/effil/effil#important-notes).

## Returns
1. **[userdata](https://wiki.facepunch.com/gmod/userdata)**  
    A object where you can store your global data or nil if threads are unavailable.
    
## Example
Increment value across threads

```lua
thread.New(function()
    timer.Simple(1, function()
        local data = thread.Data()
        print(data.example)
        data.example = data.example + 1
    end)
end)

thread.New(function()
    timer.Simple(2, function()
        local data = thread.Data()
        print(data.example)
    end)
end)

thread.Data().example = 1

async.Loop()
```

Output:


```
1
2
```
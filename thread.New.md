____

[![Linux and Windows](https://raw.githubusercontent.com/1WHISKY/glua/refs/heads/main/wiki/server_client.png)](Compatability) $\quad$  **[userdata](https://wiki.facepunch.com/gmod/userdata)   $\quad$   [thread](thread).New( [function](https://wiki.facepunch.com/gmod/function) func, [any](https://wiki.facepunch.com/gmod/any) data = nil )**  
[Search Github](https://github.com/search?q=repo%3A1WHISKY%2Fglua%20thread.New&type=code)   $\quad$   [View Source](../../glua/tree/main/glua/glua/thread.lua#L26)  

-----

## Description
Runs a function in a separate thread


> [!TIP]
> `require("glua")` and `async.Loop` are automatically called in the new thread

> [!NOTE]
> Lua 5.4 is not supported due to [effil#179](https://github.com/effil/effil/issues/179)  

## Arguments
1. **[function](https://wiki.facepunch.com/gmod/function) func**  
  The function to run in a new thread
  
2. **[any](https://wiki.facepunch.com/gmod/any) data** = nil  
  Data to pass to the new thread


## Returns
1. **[userdata](https://wiki.facepunch.com/gmod/userdata)**  
    A thread object or nil if thread could not be created. See [effil](https://github.com/effil/effil#thread-handle)
    
## Example
Running blocking operations in a separate thread
```lua
timer.Create("timer", 0.5, 5, function() print("Timer") end)

thread.New(function(message)
    for i = 1, 1000000000 do
        if i % 200000000 == 0 then
            print(message)
        end
    end
end, "Hello from thread")

async.Loop()
```

Output:


```
Hello from thread
Timer
Hello from thread
Hello from thread
Timer
Hello from thread
Hello from thread
Timer
Timer
Timer
```
____

[![Linux only](https://raw.githubusercontent.com/1WHISKY/glua/refs/heads/main/wiki/client.png)](Compatability) $\quad$  **[boolean](https://wiki.facepunch.com/gmod/boolean)   $\quad$   [console](console).IsActive()**  
[Search Github](https://github.com/search?q=repo%3A1WHISKY%2Fglua%20console.IsActive&type=code)   $\quad$   [View Source](../../glua/tree/main/glua/glua/console.lua#L9)  

-----

## Description
Indicates whether the stdin [console](console) is active.

## Returns
1. **[boolean](https://wiki.facepunch.com/gmod/boolean)**  
    True if the console is currently active and ready to be used
    
## Example
Check if console is active

```lua
print(console.IsActive())
console.Disable()
print(console.IsActive())
```

Output:
```
true
false
```
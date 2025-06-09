____

[![Linux only](https://raw.githubusercontent.com/1WHISKY/glua/refs/heads/main/wiki/client.png)](Compatability) $\quad$  **[console](console).Disable()**  
[Search Github](https://github.com/search?q=repo%3A1WHISKY%2Fglua%20console.Disable&type=code)   $\quad$   [View Source](../../glua/tree/main/glua/glua/console.lua#L970)  

-----

## Description
Disable the stdin [console](console).  
It can not be enabled after it has been disabled.
    
## Example
Disable the console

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
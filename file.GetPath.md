____

[![Linux and Windows](https://raw.githubusercontent.com/1WHISKY/glua/refs/heads/main/wiki/server_client.png)](Compatability) $\quad$  **[string](https://wiki.facepunch.com/gmod/string)   $\quad$   [file](https://wiki.facepunch.com/gmod/file).GetPath( [string](https://wiki.facepunch.com/gmod/string) gamepath )**  
[Search Github](https://github.com/search?q=repo%3A1WHISKY%2Fglua%20file.GetPath&type=code)   $\quad$   [View Source](../../glua/tree/main/glua/glua/file.lua#L159)  

-----

## Description
Returns the absolute path used for a gamepath

## Arguments
1. **[string](https://wiki.facepunch.com/gmod/string) gamepath**  
  the gamepath to resolve

## Returns
1. **[string](https://wiki.facepunch.com/gmod/string)**  
    The path used for the gamepath or nil if gamepath is invalid or can't be created
    
## Example
Get DATA path

```lua
print(file.GetPath("DATA"))
```

Output:


```
/root/.glua/data/
```
____

[![Linux](https://raw.githubusercontent.com/1WHISKY/glua/refs/heads/main/wiki/client.png)](Compatability) $\quad$  **[string](https://wiki.facepunch.com/gmod/string) or [boolean](https://wiki.facepunch.com/gmod/boolean)   $\quad$   [file](https://wiki.facepunch.com/gmod/file).IsSymlink( [string](https://wiki.facepunch.com/gmod/string) filename, [string](https://wiki.facepunch.com/gmod/string) gamepath = "DATA" )**  
[Search Github](https://github.com/search?q=repo%3A1WHISKY%2Fglua%20file.GetPath&type=code)   $\quad$   [View Source](../../glua/tree/main/glua/glua/file.lua#L159)  

-----

## Description
Returns whether the given file is a symlink

## Arguments
1. **[string](https://wiki.facepunch.com/gmod/string) filename**  
  name of the file or symlink

1. **[string](https://wiki.facepunch.com/gmod/string) gamepath**  
  gamepath to read from

## Returns
1. **[string](https://wiki.facepunch.com/gmod/string) or [boolean](https://wiki.facepunch.com/gmod/boolean)**  
    The path the symlink points to or `false` if its not a symlink  
    Returns `nil` if an error occured e.g. permission denied
    
## Example
Reading a symlink

```lua
print(file.IsSymlink("/tmp/a/b", "ROOT"))
```

Output:


```
/tmp/b
```
<br/>

Reading a normal file

```lua
print(file.IsSymlink("/etc/passwd", "ROOT"))
```

Output:


```
false
```  
<br/>

Reading a invalid file

```lua
print(file.IsSymlink("/does/not/exist", "ROOT"))
```

Output:


```
nil
```
____

[![Linux or Windows](https://raw.githubusercontent.com/1WHISKY/glua/refs/heads/main/wiki/server_client.png)](Compatability) $\quad$  **[table](https://wiki.facepunch.com/gmod/table)  $\quad$   [file](https://wiki.facepunch.com/gmod/file).Details( [string](https://wiki.facepunch.com/gmod/string) filename, [string](https://wiki.facepunch.com/gmod/string) gamepath = "DATA" )**  
[Search Github](https://github.com/search?q=repo%3A1WHISKY%2Fglua%20file.Details&type=code)   $\quad$   [View Source](../../glua/tree/main/glua/glua/file.lua#L188)  

-----

## Description
Returns details of a file  
See [lfs.symlinkattributes](https://lunarmodules.github.io/luafilesystem/manual.html#symlinkattributes)

## Arguments
1. **[string](https://wiki.facepunch.com/gmod/string) filename**  
  name of the file

1. **[string](https://wiki.facepunch.com/gmod/string) gamepath**  
  gamepath to read from

## Returns
1. **[table](https://wiki.facepunch.com/gmod/table)**  
    Details about the file or `nil` if its invalid
    
## Example
Details of a symlink

```lua
PrintTable(file.Details("/tmp/symlink", "ROOT"))
```

Output:

```
["access"]      =       1766286416
["blksize"]     =       4096
["blocks"]      =       0
["change"]      =       1766286416
["dev"] =       44
["gid"] =       1001
["ino"] =       2110
["mode"]        =       link
["modification"]        =       1766286416
["nlink"]       =       1
["permissions"] =       rwxrwxrwx
["rdev"]        =       0
["size"]        =       9
["target"]      =       symlink_target
["uid"] =       1000
```
<br/>

Details of a normal file

```lua
PrintTable(file.Details("/tmp/file", "ROOT"))
```

Output:


```
["access"]      =       1766224802
["blksize"]     =       4096
["blocks"]      =       8
["change"]      =       1766224802
["dev"] =       44
["gid"] =       1001
["ino"] =       23
["mode"]        =       file
["modification"]        =       1766224802
["nlink"]       =       1
["permissions"] =       rw-r--r--
["rdev"]        =       0
["size"]        =       11
["uid"] =       1000
```  
<br/>

Details of a invalid file

```lua
print(file.Details("/does/not/exist", "ROOT"))
```

Output:

```
nil
```

<br/>

Details of a device file

```lua
PrintTable(file.Details("/tmp/file", "ROOT"))
```

Output:


```
["access"]      =       1766287603
["blksize"]     =       4096
["blocks"]      =       0
["change"]      =       1766224797
["dev"] =       6
["gid"] =       5
["ino"] =       11
["mode"]        =       char device
["modification"]        =       1766287603
["nlink"]       =       1
["permissions"] =       rw-rw-rw-
["rdev"]        =       1280
["size"]        =       0
["uid"] =       0
```  
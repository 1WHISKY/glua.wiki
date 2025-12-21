## Description
[View Source](../../glua/tree/main/glua/glua/file.lua)  
  
File operations work as described in [file](https://wiki.facepunch.com/gmod/file).   
Files will be stored and read from `~/.glua/...` or `%LOCALAPPDATA%/.glua/...`  
Should also work on windows, but is untested.
  
> [!NOTE]
> The [luafilesystem](https://luarocks.org/modules/hisham/luafilesystem) module is optional, but recommended and installed by default.  
> It is required for [file.Find](https://wiki.facepunch.com/gmod/file.Find), [file.Details](../file.Details) and [file.Time](https://wiki.facepunch.com/gmod/file.Time)   
## Changes
- Most restrictions won't apply, e.g. you can create files with any extension  
- The `gamePath` parameter is optional and will default to `"DATA"`  
- The gamePath `"ROOT"` has been added, allowing reading and writing data anywhere  
    - files will be accessed relative to you current working directory, unless you provide a absolute path  

## Example
Write file  

```lua
file.Write("test.txt", "Hello World!\n")
```

Result:
```bash
$ cat ~/.glua/data/test.txt 
Hello World!
```  
  
  
Read file from root gamePath
```lua
print( file.Read("/etc/passwd", "ROOT") )
```
  
Result:
```
root:x:0:0:root:/root:/bin/sh
bin:x:1:1:bin:/bin:/sbin/nologin
daemon:x:2:2:daemon:/sbin:/sbin/nologin
lp:x:4:7:lp:/var/spool/lpd:/sbin/nologin
sync:x:5:0:sync:/sbin:/bin/sync
shutdown:x:6:0:shutdown:/sbin:/sbin/shutdown
halt:x:7:0:halt:/sbin:/sbin/halt
mail:x:8:12:mail:/var/mail:/sbin/nologin
news:x:9:13:news:/usr/lib/news:/sbin/nologin
uucp:x:10:14:uucp:/var/spool/uucppublic:/sbin/nologin
cron:x:16:16:cron:/var/spool/cron:/sbin/nologin
ftp:x:21:21::/var/lib/ftp:/sbin/nologin
sshd:x:22:22:sshd:/dev/null:/sbin/nologin
games:x:35:35:games:/usr/games:/sbin/nologin
ntp:x:123:123:NTP:/var/empty:/sbin/nologin
guest:x:405:100:guest:/dev/null:/sbin/nologin
nobody:x:65534:65534:nobody:/:/sbin/nologin
```  

Write file to root gamePath 

```lua
file.Write("/tmp/test.txt", "Hello World!\n", "ROOT")
```

Result:
```bash
$ cat /tmp/test.txt
Hello World!
```  
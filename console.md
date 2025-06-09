## Description
[View Source](../../glua/tree/main/glua/glua/console.lua)  

The console allows you to interact with the lua state using stdin.  
Requires [cqueues](https://github.com/wahern/cqueues).  

The console will be automatically active if it is available and will indicate a prompt `> `  
The console will not prevent the process to end if the execution is done.  
If you want the console to stay up make sure the program doesn't end e.g. by setting [async.NeverExit](async.NeverExit).

You can run commands added with [concommand.Add](https://wiki.facepunch.com/gmod/concommand.Add) or modify [ConVars](https://wiki.facepunch.com/gmod/Global.CreateConVar).  
The following commands are available by default:  

help  
find  
lua_run  
lua_run_cl  
exit  
quit  
echo  

## Example
```
] find lua_run
"lua_run"     
 - Run a Lua command
"lua_run_cl"  
 - Run a Lua command
] lua_run print("hello world")
hello world                   
>
```
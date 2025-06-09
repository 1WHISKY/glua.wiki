Mysql functionality is provided by [LuaSQL](https://github.com/lunarmodules/luasql).  
The functions are designed to work like the [sql](https://wiki.facepunch.com/gmod/sql) functions.  

All mysql functions are blocking and do not work with the async system.   
Use a separate [thread](thread) if you are moving a lot of data.
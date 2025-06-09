## Description
[View Source](../../glua/tree/main/glua/glua/thread.lua)   
  
Threading functionality is added by [effil](https://github.com/effil/effil).  
It works by creating an entirely new lua state in a new thread.  

For data exchange between threads see [thread.Data](thread.Data).  
See [thread.New](thread.New) for example usage.

> [!NOTE]
> Lua 5.4 is not supported due to [effil#179](https://github.com/effil/effil/issues/179)  
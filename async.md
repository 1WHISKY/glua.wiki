## Description
[View Source](../../glua/tree/main/glua/glua/async.lua)  

Adds async functionality for use with things like [timers](timer) and [http](http).  
Requires [cqueues](https://github.com/wahern/cqueues) and thus only works on linux.  


> [!NOTE]
> Todo: add [luv](https://github.com/luvit/luv) support as fallback?  

Make sure you call [async.Loop](async.Loop)  at the end of your script if you use async functionality.  
See [async.Add](async.Add) for example usage.
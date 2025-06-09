____

[![Linux only](https://raw.githubusercontent.com/1WHISKY/glua/refs/heads/main/wiki/client.png)](Compatability) $\quad$  **[boolean](https://wiki.facepunch.com/gmod/boolean)     $\quad$      [http](https://wiki.facepunch.com/gmod/http).CloseServer( [table](https://wiki.facepunch.com/gmod/table) server )**  
[Search Github](https://github.com/search?q=repo%3A1WHISKY%2Fglua%20http.CloseServer&type=code)    $\quad$   [View Source](../../glua/tree/main/glua/glua/http.lua#L842)  

-----

## Description
Stops the specified server

## Arguments

1. **[table](https://wiki.facepunch.com/gmod/table) server**  
  The server to close


## Returns

1. **[boolean](https://wiki.facepunch.com/gmod/boolean)**  
  Whether the server was closed successfully
  
## Example
Close the Server after 5 seconds


```lua
function callback(req)
    print("got request")
    return { status = 200, body = "Hello World!\n" }
end

local srv = http.Server({
    host = "0.0.0.0",
    port = 80,
    onrequest = callback,
})

timer.Simple(5, function() 
	http.CloseServer(srv)
end)

async.Loop()
```
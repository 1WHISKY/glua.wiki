____

[![Linux only](https://raw.githubusercontent.com/1WHISKY/glua/refs/heads/main/wiki/client.png)](Compatability) $\quad$  **[table](https://wiki.facepunch.com/gmod/table)     $\quad$      [http](https://wiki.facepunch.com/gmod/http).WebSocket( [string](https://wiki.facepunch.com/gmod/string) host, [table](https://wiki.facepunch.com/gmod/table) callbacks = nil, [table](https://wiki.facepunch.com/gmod/table) headers = nil, [table](https://wiki.facepunch.com/gmod/table) cookiejar = nil )**  
[Search Github](https://github.com/search?q=repo%3A1WHISKY%2Fglua%20http.WebSocket&type=code)    $\quad$   [View Source](../../glua/tree/main/glua/glua/http.lua#L848)  

-----

## Description
Connect to a Websocket server  
> [!NOTE]
> This is only a Websocket client. For Websocket server see the [http.Server](http.Server) websocket option  

## Arguments

1. **[string](https://wiki.facepunch.com/gmod/string) host**  
  The server to connect to  
  Make sure to prefix the url with `ws://` or `wss://`
  
2. **[table](https://wiki.facepunch.com/gmod/table) callbacks**  
  Callbacks for the Websocket. See [Structure WSCallbacks](#structure-wscallbacks)

3. **[table](https://wiki.facepunch.com/gmod/table) headers**  
  KeyValue table of HTTP headers for the initial request
  
4. **[table](https://wiki.facepunch.com/gmod/table) cookiejar**  
  Cookies to send. See [http.CookieJar](http.CookieJar)

## Returns

1. **[table](https://wiki.facepunch.com/gmod/table)**  
  The [WebSocket Object](#websocket-object).
  
## Example
Send a message to a echo websocket server  


```lua
local ws = http.WebSocket("wss://echo.websocket.org/", {
    onerror = function(err) print("error: ") PrintTable(err) end,
    onclose = function(ws, code, message) print("closed: ", code, message) end,
    onmessage = function(ws, msg, type) print("msg: ", msg, "type: ", type) end,

    onconnect = function(ws, headers, status)
        print("connected: ", headers, status)
        PrintTable(headers)

        ws:Send("Hello!")
    end,
})

timer.Simple(2, function()
    ws:Send("Goodbye!", "binary")
    ws:Close()
end)

async.Loop()
```

Output  

```
connected:      table: 0x7b62f84d11c8   101
["connection"]        =       Upgrade
["upgrade"]     =       websocket
["sec-websocket-accept"]        =       1HcGfsEZDano/kevZ3lYfX8Qv9c=
["via"] =       1.1 fly.io, 1.1 fly.io
msg:    Request served by 732876653b5e85        type:   text
msg:    Hello!  type:   text
msg:    Goodbye!        type:   binary
closed:         1000    nil
```

## Structure WSCallbacks

**[function](https://wiki.facepunch.com/gmod/function) onerror**  
$\quad$ Called whenever a error occurs during communication or in callback functions you provided.  
$\quad$ Function argument(s):   
$\quad$ 1. **[table](https://wiki.facepunch.com/gmod/table) error**  - error object:   
$\quad$ $\quad$ **[string](https://wiki.facepunch.com/gmod/string) error** - Error message  
$\quad$ $\quad$ **[string](https://wiki.facepunch.com/gmod/string) error_function** - Function that caused the error. e.g. `onconnect`  
$\quad$ $\quad$ **[table](https://wiki.facepunch.com/gmod/table) request** - Request that caused the error. `nil` if the error occurred before a request could be captured   
$\quad$ $\quad$ **[table](https://wiki.facepunch.com/gmod/table) server** - [WebSocket object](#websocket-object) where the error occurred   
$\quad$ $\quad$ **[table](https://wiki.facepunch.com/gmod/table) stream** - Socket that caused the error    

**[function](https://wiki.facepunch.com/gmod/function) onconnect**  
$\quad$ Called after successfully connecting to the server.  
$\quad$ Function argument(s):   
$\quad$ 1. **[table](https://wiki.facepunch.com/gmod/table) ws**  - [WebSocket object](#websocket-object) passed for convenience  
$\quad$ 2. **[table](https://wiki.facepunch.com/gmod/table) headers**  - KeyValue table of HTTP response headers    
$\quad$ 3. **[number](https://wiki.facepunch.com/gmod/number) status_code**  - HTTP status code returned by the server  
  
**[function](https://wiki.facepunch.com/gmod/function) onmessage**  
$\quad$ Called after receiving a message from the server.  
$\quad$ Function argument(s):   
$\quad$ 1. **[table](https://wiki.facepunch.com/gmod/table) ws**  - [WebSocket object](#websocket-object) passed for convenience  
$\quad$ 2. **[string](https://wiki.facepunch.com/gmod/string) data**  - Data received from the server    
$\quad$ 3. **[string](https://wiki.facepunch.com/gmod/string) type**  - Type of data received. Either `"text"` or `"binary"`  

**[function](https://wiki.facepunch.com/gmod/function) onclose**  
$\quad$ Called whenever the socket was disconnected. Also called if the initial connection failed or if you close the connection.    
$\quad$ Function argument(s):   
$\quad$ 1. **[table](https://wiki.facepunch.com/gmod/table) ws**  - [WebSocket object](#websocket-object) passed for convenience  
$\quad$ 2. **[number](https://wiki.facepunch.com/gmod/number) code**  - Close code e.g. `1000`. May be `nil` if the connection was closed unexpected.    
$\quad$ 3. **[string](https://wiki.facepunch.com/gmod/string) msg**  - Close message provided by the server. May be `nil` if the connection was closed unexpected.    

## WebSocket Object
### Fields

**[table](https://wiki.facepunch.com/gmod/table) WS.request**  
$\quad$ This is only available for websocket servers.   
$\quad$ Contains information about the initial HTTP request a client sent to connect to the server.   

### Functions

**[boolean](https://wiki.facepunch.com/gmod/boolean) WS:IsConnected()**  
$\quad$ Returns true if the socket is currently connected.  

**[boolean](https://wiki.facepunch.com/gmod/boolean) WS:IsClosed()**  
$\quad$ Returns true if the socket has been closed after a connection has been established.  
$\quad$ Returns false immediately after creation, even though the socket is not connected yet.     

**[boolean](https://wiki.facepunch.com/gmod/boolean), [string](https://wiki.facepunch.com/gmod/string) WS:Close( [number](https://wiki.facepunch.com/gmod/number) code = 1000, [string](https://wiki.facepunch.com/gmod/string) message = nil )**  
$\quad$ Closes the websocket and returns success + errormessage.  

**[boolean](https://wiki.facepunch.com/gmod/boolean), [string](https://wiki.facepunch.com/gmod/string) WS:Send( [string](https://wiki.facepunch.com/gmod/string) message, [string](https://wiki.facepunch.com/gmod/string) type = "text" )**  
$\quad$ Send data to the server and return success + errormessage. Type is either `"text"` or `"binary"`
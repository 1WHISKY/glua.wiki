____
[![Linux only](https://raw.githubusercontent.com/1WHISKY/glua/refs/heads/main/wiki/client.png)](Compatability) $\quad$  **[table](https://wiki.facepunch.com/gmod/table)     $\quad$      [http](https://wiki.facepunch.com/gmod/http).Server( [table](https://wiki.facepunch.com/gmod/table) settings )**  
[Search Github](https://github.com/search?q=repo%3A1WHISKY%2Fglua%20http.Server&type=code)    $\quad$   [View Source](../../glua/tree/main/glua/glua/http.lua#L409)  

-----

## Description  
Starts a HTTP Server

> [!NOTE]
> It is recommended to put your server behind a reverse-proxy like nginx

## Arguments

1. **[table](https://wiki.facepunch.com/gmod/table) settings**  
  Settings for the server. See [HTTPServerSettings structure](#structure-httpserversettings).

## Returns
1. **[table](https://wiki.facepunch.com/gmod/table)**  
  A server object or `nil` on error. Used for [http.CloseServer](http.CloseServer)

## Example

A simple echo server

```lua
function callback(req)
    print("got request:")
    PrintTable(req)

    local body = "method: " .. req.method .. "\npath: " .. req.path .. "\nbody: " .. req.body .. "\n"
    return { status = 200, body = body }
end

function err(e)
    print("error:")
    PrintTable(e)
end

http.Server({
    host = "0.0.0.0",
    port = 80,
    onrequest = callback,
    onerror = err
})

async.Loop()
```
Output:
```
got request:
["body"]        =       test
["headers"]:
                ["accept"]      =       */*
                ["content-length"]      =       4
                ["content-type"]        =       application/x-www-form-urlencoded
                ["user-agent"]  =       curl/8.12.1
["method"]      =       POST
["path"]        =       /
["scheme"]      =       http
["src_ip"]      =       127.0.0.1
["src_port"]    =       38556
["useragent"]   =       curl/8.12.1
["version"]     =       1.1
```

Websocket echo server

```lua
http.Server({
    host = "0.0.0.0",
    port = 80,

    onrequest = function(req)
        return { status = 200, body = "Please connect to /ws using websockets!" }
    end,

    websocket = {
        path = "/ws",
        onclose = function(ws, code, msg) print("close: ", code, msg) end,

        onconnect = function(ws, request)
            print("connected: ", request.src_ip)
            ws:Send("Welcome to the websocket echo server!")
        end,

        onmessage = function(ws, msg, type)
            print("msg: ", msg, "type: ", type)
            ws:Send(msg, type)
        end,
    }
})

async.Loop()
```

Output

```
Client:
Welcome to the websocket echo server!
Hello

Server:
connected:      127.0.0.1 
msg:    Hello   type:   text
```

## Structure HTTPServerSettings

**[string](https://wiki.facepunch.com/gmod/string) host**  
$\quad$ Interface to listen to  
$\quad$ `127.0.0.1` to only allow connections from localhost  
$\quad$ `0.0.0.0` to listen to all ipv4  
$\quad$ **Default:** `"127.0.0.1"`  


**[number](https://wiki.facepunch.com/gmod/number) port**  
$\quad$ The port to bind to. `0` to pick a random port  
$\quad$ **Default:** `0` 


**[string](https://wiki.facepunch.com/gmod/string) path**  
$\quad$ Unix socket path to bind to. This will override host/port if set.   
$\quad$ Warning: The socket created file does not seem to be removed after the server is closed.  

**[function](https://wiki.facepunch.com/gmod/function) onrequest**  
$\quad$ Callback to handle incoming requests  
$\quad$ Function argument(s):   
$\quad$ 1. **[table](https://wiki.facepunch.com/gmod/table) request**  - HTTP request object:   
$\quad$ $\quad$ **[string](https://wiki.facepunch.com/gmod/string) path** - Requested path e.g. `/`   
$\quad$ $\quad$ **[string](https://wiki.facepunch.com/gmod/string) body** - Request body  
$\quad$ $\quad$ **[string](https://wiki.facepunch.com/gmod/string) useragent** - Useragent of client   
$\quad$ $\quad$ **[table](https://wiki.facepunch.com/gmod/table) headers** - KeyValue table of HTTP headers   
$\quad$ $\quad$ **[string](https://wiki.facepunch.com/gmod/string) scheme** - Used scheme e.g. `http` or `https`   
$\quad$ $\quad$ **[string](https://wiki.facepunch.com/gmod/string) src_ip** - IP address of client  
$\quad$ $\quad$ **[number](https://wiki.facepunch.com/gmod/number) src_port** - Port of client   
$\quad$ $\quad$ **[string](https://wiki.facepunch.com/gmod/string) method** - Request method used e.g. `GET`   
$\quad$ $\quad$ **[string](https://wiki.facepunch.com/gmod/string) version** - HTTP version used e.g. `1.1`  
$\quad$ $\quad$ **[string](https://wiki.facepunch.com/gmod/string) referer** - Referer header  
  
$\quad$ Function return value(s):   
$\quad$ 1. **[table](https://wiki.facepunch.com/gmod/table) response**  - HTTP response object:   
$\quad$ $\quad$ **[number](https://wiki.facepunch.com/gmod/number) status** - Status code to return e.g. `200`   
$\quad$ $\quad$ **[string](https://wiki.facepunch.com/gmod/string) body** - Response body  
$\quad$ $\quad$ **[table](https://wiki.facepunch.com/gmod/table) headers** - KeyValue table of HTTP headers response   
$\quad$ $\quad$ **[string](https://wiki.facepunch.com/gmod/string) contenttype** - content-type to respond with. Defaults to `text/html`   


**[function](https://wiki.facepunch.com/gmod/function) onerror**  
$\quad$ Callback to handle errors. This is mainly used for error logging.  
$\quad$ Be careful with what you choose to log, bots and crawlers can quickly fill up your logs!
$\quad$ Function argument(s):   
$\quad$ 1. **[table](https://wiki.facepunch.com/gmod/table) error**  - error object:   
$\quad$ $\quad$ **[string](https://wiki.facepunch.com/gmod/string) error** - Error message  
$\quad$ $\quad$ **[string](https://wiki.facepunch.com/gmod/string) error_function** - Function that caused the error. `"onstream"` means the error probably occured in your onrequest function  
$\quad$ $\quad$ **[table](https://wiki.facepunch.com/gmod/table) request** - Request that caused the error. `nil` if the error occurred before the request could be captured   
$\quad$ $\quad$ **[table](https://wiki.facepunch.com/gmod/table) server** - Server object where the error occurred   
$\quad$ $\quad$ **[table](https://wiki.facepunch.com/gmod/table) stream** - Client that caused the error   
  
  
**[string](https://wiki.facepunch.com/gmod/string) proxyheader**  
$\quad$ The header that provides the real IP of the client if behind a reverse-proxy  
$\quad$ This has to be set if you want to get the client's real IP  
  
**[boolean](https://wiki.facepunch.com/gmod/boolean) trustlocalproxies**  
$\quad$ Trust the `proxyheader` coming from any local ip address  
$\quad$ **Default:** `true`   
  
**[table](https://wiki.facepunch.com/gmod/table) trustedproxies**  
$\quad$ Trust the `proxyheader` coming from any of these ip address  

**[any](https://wiki.facepunch.com/gmod/any) tls**   
$\quad$ Set to `true` to generate a self-signed certificate or pass a table with `key_file` and `cert_file` (relative to "MOD" directory)  
$\quad$ **Default:** `false`   


**[table](https://wiki.facepunch.com/gmod/table) websocket**  
$\quad$ Enables the websocket server if this table is passed. Can contain the following values:    
$\quad$ **[string](https://wiki.facepunch.com/gmod/string) path**  
$\quad$ $\quad$ Which path websocket clients are allowed to connect to. Allows connecting to any path if this is `nil`.  
$\quad$ **[function](https://wiki.facepunch.com/gmod/function) onerror**  
$\quad$ $\quad$ Called when an error occurred either during connection or when calling other websocket callbacks you provided.  
$\quad$ $\quad$ Function argument(s):   
$\quad$ $\quad$ 1. **[table](https://wiki.facepunch.com/gmod/table) error**  - error object:   
$\quad$ $\quad$ $\quad$ **[string](https://wiki.facepunch.com/gmod/string) error** - Error message  
$\quad$ $\quad$ $\quad$ **[string](https://wiki.facepunch.com/gmod/string) error_function** - Function that caused the error. e.g. `"onrequest"`  
$\quad$ $\quad$ $\quad$ **[table](https://wiki.facepunch.com/gmod/table) request** - Request that caused the error. `nil` if the error occurred before the request could be captured   
$\quad$ $\quad$ $\quad$ **[table](https://wiki.facepunch.com/gmod/table) server** - Server object where the error occurred   
$\quad$ $\quad$ $\quad$ **[table](https://wiki.facepunch.com/gmod/table) stream** - Client that caused the error   
$\quad$ **[function](https://wiki.facepunch.com/gmod/function) onrequest**  
$\quad$ $\quad$ Called when a client attempts to connect to this websocket.  
$\quad$ $\quad$ Allows everyone to connect if this function is omitted.   
$\quad$ $\quad$ Function argument(s):   
$\quad$ $\quad$ 1. **[table](https://wiki.facepunch.com/gmod/table) request**  - HTTP request object:   
$\quad$ $\quad$ $\quad$ **[string](https://wiki.facepunch.com/gmod/string) path** - Requested path e.g. `/`   
$\quad$ $\quad$ $\quad$ **[string](https://wiki.facepunch.com/gmod/string) body** - Request body  
$\quad$ $\quad$ $\quad$ **[string](https://wiki.facepunch.com/gmod/string) useragent** - Useragent of client   
$\quad$ $\quad$ $\quad$ **[table](https://wiki.facepunch.com/gmod/table) headers** - KeyValue table of HTTP headers   
$\quad$ $\quad$ $\quad$ **[string](https://wiki.facepunch.com/gmod/string) scheme** - Used scheme e.g. `http` or `https`   
$\quad$ $\quad$ $\quad$ **[string](https://wiki.facepunch.com/gmod/string) src_ip** - IP address of client  
$\quad$ $\quad$ $\quad$ **[number](https://wiki.facepunch.com/gmod/number) src_port** - Port of client   
$\quad$ $\quad$ $\quad$ **[string](https://wiki.facepunch.com/gmod/string) method** - Request method used e.g. `GET`   
$\quad$ $\quad$ $\quad$ **[string](https://wiki.facepunch.com/gmod/string) version** - HTTP version used e.g. `1.1`  
$\quad$ $\quad$ $\quad$ **[string](https://wiki.facepunch.com/gmod/string) referer** - Referer header  
$\quad$ $\quad$ Function return value(s):    
$\quad$ $\quad$ 1. **[boolean](https://wiki.facepunch.com/gmod/boolean) allow**  - `true` to allow the client to connect or `false` to deny  
$\quad$ $\quad$ 2. **[table](https://wiki.facepunch.com/gmod/table) headers**  - KeyValue table of HTTP headers to respond with (optional)   
$\quad$ **[function](https://wiki.facepunch.com/gmod/function) onconnect**  
$\quad$ $\quad$ Called when a client successfully connected.      
$\quad$ $\quad$ Function argument(s):   
$\quad$ $\quad$ 1. **[table](https://wiki.facepunch.com/gmod/table) ws**  - [WebSocket object](http.WebSocket#websocket-object)  
$\quad$ $\quad$ 2. **[table](https://wiki.facepunch.com/gmod/table) request**  - Information about the initial HTTP request of the client:   
$\quad$ $\quad$ $\quad$ **[string](https://wiki.facepunch.com/gmod/string) path** - Requested path e.g. `/`   
$\quad$ $\quad$ $\quad$ **[string](https://wiki.facepunch.com/gmod/string) body** - Request body  
$\quad$ $\quad$ $\quad$ **[string](https://wiki.facepunch.com/gmod/string) useragent** - Useragent of client   
$\quad$ $\quad$ $\quad$ **[table](https://wiki.facepunch.com/gmod/table) headers** - KeyValue table of HTTP headers   
$\quad$ $\quad$ $\quad$ **[string](https://wiki.facepunch.com/gmod/string) scheme** - Used scheme e.g. `http` or `https`   
$\quad$ $\quad$ $\quad$ **[string](https://wiki.facepunch.com/gmod/string) src_ip** - IP address of client  
$\quad$ $\quad$ $\quad$ **[number](https://wiki.facepunch.com/gmod/number) src_port** - Port of client   
$\quad$ $\quad$ $\quad$ **[string](https://wiki.facepunch.com/gmod/string) method** - Request method used e.g. `GET`   
$\quad$ $\quad$ $\quad$ **[string](https://wiki.facepunch.com/gmod/string) version** - HTTP version used e.g. `1.1`  
$\quad$ $\quad$ $\quad$ **[string](https://wiki.facepunch.com/gmod/string) referer** - Referer header  
$\quad$ **[function](https://wiki.facepunch.com/gmod/function) onmessage**  
$\quad$ $\quad$ Called when a client sends a message.    
$\quad$ $\quad$ Function argument(s):   
$\quad$ $\quad$ 1. **[table](https://wiki.facepunch.com/gmod/table) ws**  - [WebSocket object](http.WebSocket#websocket-object)  
$\quad$ $\quad$ 2. **[string](https://wiki.facepunch.com/gmod/string) data**  - The message sent by the client  
$\quad$ $\quad$ 3. **[string](https://wiki.facepunch.com/gmod/string) type**  - Message type, either `"text"` or `"binary"`  
$\quad$ **[function](https://wiki.facepunch.com/gmod/function) onclose**  
$\quad$ $\quad$ Called when a client disconnects. Either intentionally or by losing connection. Also called if you close the connection.        
$\quad$ $\quad$ Function argument(s):   
$\quad$ $\quad$ 1. **[table](https://wiki.facepunch.com/gmod/table) ws**  - [WebSocket object](http.WebSocket#websocket-object)  
$\quad$ $\quad$ 2. **[number](https://wiki.facepunch.com/gmod/number) code**  - Close code sent by the client (e.g. `1000`) or `nil` if the connection was closed unexpectedly   
$\quad$ $\quad$ 3. **[string](https://wiki.facepunch.com/gmod/string) message**  - Closing message sent by the client or `nil` if the connection was closed unexpectedly    


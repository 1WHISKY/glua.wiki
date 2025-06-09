____

[![Linux only](https://raw.githubusercontent.com/1WHISKY/glua/refs/heads/main/wiki/client.png)](Compatability)  $\quad$ **[http](https://wiki.facepunch.com/gmod/http).HeadersAsTables( [boolean](https://wiki.facepunch.com/gmod/boolean) enable )**  
[Search Github](https://github.com/search?q=repo%3A1WHISKY%2Fglua%20http.HeadersAsTables&type=code)   $\quad$   [View Source](../../glua/tree/main/glua/glua/http.lua#L279)  

-----

## Description
Stores HTTP Headers as string:table pairs instead of string:string pairs.  
This allows sending and receiving multiple headers with the same name.  
   
This setting applies for both http requests and http servers


## Arguments

1. **[boolean](https://wiki.facepunch.com/gmod/boolean) enable**  
  If true handle http headers as tables
  
## Example
With http.HeadersAsTables enabled

```lua
http.HeadersAsTables(true)
http.FetchSync("https://www.google.com/", function(body, size, headers)
    PrintTable(headers)
end)
```

Output:
```
....
["server"]:
                [1]     =       gws
["set-cookie"]:
                [1]     =       SOCS=CAAaBgiAm8-9Bg ....; SameSite=lax
                [2]     =       AEC=AVcja2fAFZd35q2CJI4x5n .....; SameSite=lax
                [3]     =       __Secure-ENID=25.SE=ULnGXG .....; SameSite=lax
["vary"]:
                [1]     =       Accept-Encoding
```

Without http.HeadersAsTables

```lua
http.FetchSync("https://www.google.com/", function(body, size, headers)
    PrintTable(headers)
end)
```

Output:
```
....
["server"]      =       gws
["set-cookie"]  =       __Secure-ENID=25.SE=ULnGXG .....; SameSite=lax
["vary"]        =       Accept-Encoding
```

____

[![Linux only](https://raw.githubusercontent.com/1WHISKY/glua/refs/heads/main/wiki/client.png)](Compatability) $\quad$  **[table](https://wiki.facepunch.com/gmod/table)  $\quad$ [http](http).Session()**  
[Search Github](https://github.com/search?q=repo%3A1WHISKY%2Fglua%20http.Session&type=code)   $\quad$   [View Source](../../glua/tree/main/glua/glua/http.lua#L343)  

-----

## Description

Returns a new http session for persistent cookie storage across multiple http requests

## Returns
1. **[table](https://wiki.facepunch.com/gmod/table)**  
    A http session object with a empty cookie jar `jar` and Fetch*/Post* helper functions  
    
## Example
Two requests, with the second request sending cookies received from the first one  

```lua
local session = http.Session()
session.PostSync("https://google.com/authorize", {token = "123456"})

PrintTable(session.jar)

session.FetchSync("https://google.com/some-authorized-endpoint")  -- cookies from the first request are sent here
```

Output:
```
["domains"]:
                ["google.com"]:
                                ["/"]:
                                                ["AEC"]:
                                                                ["creation_time"]       =       1740266135
                                                                ["domain"]      =       google.com
                                                                ["expiry_time"] =       inf
                                                                ["host_only"]   =       false
                                                                ["http_only"]   =       true
                                                                ["last_access_time"]    =       1740266135
                                                                ["name"]        =       AEC
                                                                ["path"]        =       /
                                                                ["persistent"]  =       false
                                                                ["same_site"]   =       lax
                                                                ["secure_only"] =       true
                                                                ["value"]       =       AVcja2evj6nhMjcvLkiN8KJ5QVJrSC4Jk47TKttO0U8sze2RvheBdUBMzQ
                                                ["SOCS"]:
                                                                ["creation_time"]       =       1740266135
                                                                ["domain"]      =       google.com
                                                                ["expiry_time"] =       inf
                                                                ["host_only"]   =       false
                                                                ["http_only"]   =       false
                                                                ["last_access_time"]    =       1740266135
                                                                ["name"]        =       SOCS
                                                                ["path"]        =       /
                                                                ["persistent"]  =       false
                                                                ["same_site"]   =       lax
                                                                ["secure_only"] =       true
                                                                ["value"]       =       CAAaBgiAp-S9Bg
                                                ["__Secure-ENID"]:
                                                                ["creation_time"]       =       1740266135
                                                                ["domain"]      =       google.com
                                                                ["expiry_time"] =       inf
                                                                ["host_only"]   =       false
                                                                ["http_only"]   =       true
                                                                ["last_access_time"]    =       1740266135
                                                                ["name"]        =       __Secure-ENID
                                                                ["path"]        =       /
                                                                ["persistent"]  =       false
                                                                ["same_site"]   =       lax
                                                                ["secure_only"] =       true
                                                                ["value"]       =       25.SE=QsT1bPSf....
["expiry_heap"]:
...
["n_cookies"]   =       3
["n_cookies_per_domain"]:
                ["google.com"]  =       1
```
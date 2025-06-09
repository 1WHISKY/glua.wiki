____

[![Linux only](https://raw.githubusercontent.com/1WHISKY/glua/refs/heads/main/wiki/client.png)](Compatability) $\quad$  **[string](https://wiki.facepunch.com/gmod/string), [number](https://wiki.facepunch.com/gmod/number), [table](https://wiki.facepunch.com/gmod/table)   $\quad$   [http](https://wiki.facepunch.com/gmod/http).FetchSync( [string](https://wiki.facepunch.com/gmod/string) url, [function](https://wiki.facepunch.com/gmod/function) onSuccess = nil, [function](https://wiki.facepunch.com/gmod/function) onFailure = nil, [table](https://wiki.facepunch.com/gmod/table) headers = {} )**  
[Search Github](https://github.com/search?q=repo%3A1WHISKY%2Fglua%20http.FetchSync&type=code)   $\quad$   [View Source](../../glua/tree/main/glua/glua/http.lua#L271)  

-----

## Description
Same as [http.Fetch](https://wiki.facepunch.com/gmod/http.Fetch), but blocking.

## Changes
### Returns
1. **[string](https://wiki.facepunch.com/gmod/string)**  
    The response body or `nil` on failure
2. **[number](https://wiki.facepunch.com/gmod/number)**  
    The response code or `nil` on failure
3. **[table](https://wiki.facepunch.com/gmod/table)**  
    The response headers or `nil` on failure

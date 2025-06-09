____

[![Linux only](https://raw.githubusercontent.com/1WHISKY/glua/refs/heads/main/wiki/client.png)](Compatability) $\quad$  **[string](https://wiki.facepunch.com/gmod/string), [number](https://wiki.facepunch.com/gmod/number), [table](https://wiki.facepunch.com/gmod/table)   $\quad$   [http](https://wiki.facepunch.com/gmod/http).PostSync( [string](https://wiki.facepunch.com/gmod/string) url, [function](https://wiki.facepunch.com/gmod/function) onSuccess = nil, [function](https://wiki.facepunch.com/gmod/function) onFailure = nil, [table](https://wiki.facepunch.com/gmod/table) headers = {} )**  
[Search Github](https://github.com/search?q=repo%3A1WHISKY%2Fglua%20http.PostSync&type=code)   $\quad$   [View Source](../../glua/tree/main/glua/glua/http.lua#L275)

-----

## Description
Same as [http.Post](https://wiki.facepunch.com/gmod/http.Post), but blocking.

## Changes
### Returns
1. **[string](https://wiki.facepunch.com/gmod/string)**  
    The response body or `nil` on failure
2. **[number](https://wiki.facepunch.com/gmod/number)**  
    The response code or `nil` on failure
3. **[table](https://wiki.facepunch.com/gmod/table)**  
    The response headers or `nil` on failure

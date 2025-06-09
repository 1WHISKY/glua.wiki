____

![Linux only](https://raw.githubusercontent.com/1WHISKY/glua/refs/heads/main/wiki/client.png) $\quad$  **[boolean](https://wiki.facepunch.com/gmod/boolean)     $\quad$    HTTP( [table](https://wiki.facepunch.com/gmod/table) parameters )**  
[Search Github](https://github.com/search?q=repo%3A1WHISKY%2Fglua%20HTTP&type=code)   $\quad$  [View Source](../../glua/tree/main/glua/glua/http.lua#L67)

-----

See [HTTP](https://wiki.facepunch.com/gmod/Global.HTTP) and [HTTPRequest](https://wiki.facepunch.com/gmod/Structures/HTTPRequest)  

## Changes  
Generally most restrictions won't apply (e.g. accessing local resources)  

<br/>  

Additional parameters for [HTTPRequest](https://wiki.facepunch.com/gmod/Structures/HTTPRequest):   
**[boolean](https://wiki.facepunch.com/gmod/boolean) sync**  
$\quad$ Make the request blocking  
$\quad$ **Default:** `false`  
  
**[boolean](https://wiki.facepunch.com/gmod/boolean) decompress**  
$\quad$ Try to automatically decompress the response  
$\quad$ **Default:** `true`  
  
**[boolean](https://wiki.facepunch.com/gmod/boolean) dont_follow**  
$\quad$ Don't follow redirects automatically  
$\quad$ **Default:** `false`  

**[table](https://wiki.facepunch.com/gmod/table) jar**  
$\quad$ Cookie jar to read/write cookies from/to    
$\quad$ See [http.CookieJar](http.CookieJar)  
$\quad$ **Default:** `nil`  
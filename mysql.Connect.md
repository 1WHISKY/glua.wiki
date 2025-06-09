____

[![Linux and Windows](https://raw.githubusercontent.com/1WHISKY/glua/refs/heads/main/wiki/server_client.png)](Compatability) $\quad$  **[boolean](https://wiki.facepunch.com/gmod/boolean), [string](https://wiki.facepunch.com/gmod/string)   $\quad$   [mysql](mysql).Connect( [string](https://wiki.facepunch.com/gmod/string) database = "",  [string](https://wiki.facepunch.com/gmod/string) user = "root",  [string](https://wiki.facepunch.com/gmod/string) password = "", [string](https://wiki.facepunch.com/gmod/string) host = nil, [number](https://wiki.facepunch.com/gmod/number) port = 3306, [string](https://wiki.facepunch.com/gmod/string) socket = "/run/mysqld/mysqld.sock", [number](https://wiki.facepunch.com/gmod/number) client_flags = nil )**  
[Search Github](https://github.com/search?q=repo%3A1WHISKY%2Fglua%20mysql.Connect&type=code)   $\quad$   [View Source](../../glua/tree/main/glua/glua/mysql.lua#L24)  

-----

## Description
Connect to a mysql database.  
Call without arguments to connect to the socket `/run/mysqld/mysqld.sock` as root without password.

## Arguments
1. **[string](https://wiki.facepunch.com/gmod/string) database** = ""  
  Database to connect to
2. **[string](https://wiki.facepunch.com/gmod/string) user** = "root"  
  Username
3. **[string](https://wiki.facepunch.com/gmod/string) password** = ""  
  Password, no password sent by default (using password:NO)
4. **[string](https://wiki.facepunch.com/gmod/string) host** = nil  
  Host to connect to. Use socket if not provided
5. **[number](https://wiki.facepunch.com/gmod/number) port** = 3306  
  Port to connect to if not using socket
6. **[string](https://wiki.facepunch.com/gmod/string) socket** = "/run/mysqld/mysqld.sock"   
  Socket to connect to
7. **[number](https://wiki.facepunch.com/gmod/number) client_flags** = nil  
  Set flags for client capabilities

## Returns
1. **[boolean](https://wiki.facepunch.com/gmod/boolean)**  
    true if successfully connected, false otherwise
2. **[string](https://wiki.facepunch.com/gmod/string)**  
    error message on failure or nil on success
    
## Example

```lua
print(mysql.Connect("db", "root","pw", "127.0.0.1"))
PrintTable(mysql.Query("SELECT 1,2,3;"))
```

Output:
```
true
[1]:
                ["1"]   =       1
                ["2"]   =       2
                ["3"]   =       3

```
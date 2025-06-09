____

[![Linux and Windows](https://raw.githubusercontent.com/1WHISKY/glua/refs/heads/main/wiki/server_client.png)](Compatability) $\quad$  **[table](https://wiki.facepunch.com/gmod/table)  $\quad$   [mysql](mysql).Query( [string](https://wiki.facepunch.com/gmod/string) query )**  
[Search Github](https://github.com/search?q=repo%3A1WHISKY%2Fglua%20mysql.Query&type=code)   $\quad$   [View Source](../../glua/tree/main/glua/glua/mysql.lua#L34)  

-----

## Description
Execute a mysql query, same as [sql.Query](https://wiki.facepunch.com/gmod/sql.Query) but for mysql.  
Make sure you are connected to the database by using [mysql.Connect](mysql.Connect)

## Arguments
1. **[string](https://wiki.facepunch.com/gmod/string) query**  
   The query to execute


## Returns
1. **[table](https://wiki.facepunch.com/gmod/table)**  
    nil if result is empty, false on error
    
## Example

```lua
mysql.Connect("db", "root","pw", "127.0.0.1")
PrintTable(mysql.Query("SELECT * FROM INFORMATION_SCHEMA.TABLES LIMIT 1;"))
```

Output:
```
[1]:
                ["AVG_ROW_LENGTH"]      =       0
                ["CREATE_OPTIONS"]      =       max_rows=10340103180330466 transactional=0
                ["CREATE_TIME"] =       2025-04-07 20:14:26
                ["DATA_FREE"]   =       0
                ["DATA_LENGTH"] =       8192
                ["ENGINE"]      =       Aria
                ["INDEX_LENGTH"]        =       8192
                ["MAX_DATA_LENGTH"]     =       4503599627288576
                ["MAX_INDEX_LENGTH"]    =       137438945280
                ["ROW_FORMAT"]  =       Page
                ["TABLE_CATALOG"]       =       def
                ["TABLE_COLLATION"]     =       utf8mb3_general_ci
                ["TABLE_COMMENT"]       =
                ["TABLE_NAME"]  =       ALL_PLUGINS
                ["TABLE_SCHEMA"]        =       information_schema
                ["TABLE_TYPE"]  =       SYSTEM VIEW
                ["TEMPORARY"]   =       Y
                ["UPDATE_TIME"] =       2025-04-07 20:14:26
                ["VERSION"]     =       11
```
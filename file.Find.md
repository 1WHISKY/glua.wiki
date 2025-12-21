____

[![Linux or Windows](https://raw.githubusercontent.com/1WHISKY/glua/refs/heads/main/wiki/server_client.png)](Compatability) $\quad$  **[table](https://wiki.facepunch.com/gmod/table), [table](https://wiki.facepunch.com/gmod/table), [table](https://wiki.facepunch.com/gmod/table),   $\quad$   [file](https://wiki.facepunch.com/gmod/file).Find( [string](https://wiki.facepunch.com/gmod/string) pattern, [string](https://wiki.facepunch.com/gmod/string) gamepath = "DATA", [string](https://wiki.facepunch.com/gmod/string) sorting = "nameasc" )**  
[Search Github](https://github.com/search?q=repo%3A1WHISKY%2Fglua%20file.Find&type=code)   $\quad$   [View Source](../../glua/tree/main/glua/glua/file.lua#L602)  

-----
See [file.Find](https://wiki.facepunch.com/gmod/file.Find)

## Changes
Added a third return value "extra" that contains files that are not normal files or directories (e.g. device files)  
file.Find follows symlinks, meaning that if a symlink points to a directory it is added to the "directories" table and not to "extra"  

## Example
```lua
local files, dirs, extra = file.Find("/tmp/*", "ROOT")
PrintTable(files)
print("-----")
PrintTable(dirs)
print("-----")
PrintTable(extra)
```

Output:

```
[1]     =       .X1-lock
-----
[1]     =       .font-unix
[2]     =       .ICE-unix
[3]     =       .X11-unix
[4]     =       .XIM-unix
[5]     =       gimp
[6]     =       systemd-private-af3460750cd9f4b22bb3a870e3ecd9d11-bluetooth.service-ZGJ5m0
[7]     =       systemd-private-af3460750cd9f4b22bb3a870e3ecd9d11-dbus-broker.service-kFRawo
[8]    =       systemd-private-af3460750cd9f4b22bb3a870e3ecd9d11-ModemManager.service-gOXW9e
[9]    =       systemd-private-af3460750cd9f4b22bb3a870e3ecd9d11-polkit.service-ccpNlh
[10]    =       systemd-private-af3460750cd9f4b22bb3a870e3ecd9d11-power-profiles-daemon.service-U3JI6c
[11]    =       systemd-private-af3460750cd9f4b22bb3a870e3ecd9d11-systemd-logind.service-nvQWkw
[12]    =       systemd-private-af3460750cd9f4b22bb3a870e3ecd9d11-upower.service-oXhiPX
-----
[1]     =       sddm-auth-3cda8724-7ca9-3b73-9bef-61103080fc7f
```

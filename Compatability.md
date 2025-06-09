For now glua is only supported using the Docker image built with the `Dockerfile` or `Dockerfile.full` running luajit.  
Running glua outside of Docker or with Lua 5.4 is not supported but should work.


Windows is currently not supported, mainly due to [cqueues](https://github.com/wahern/cqueues) being linux only, however windows support is being worked on.  
While reading the wiki you may come across the following icons:

[![Linux only](https://raw.githubusercontent.com/1WHISKY/glua/refs/heads/main/wiki/client.png)](Compatability) Linux only  
[![Windows only](https://raw.githubusercontent.com/1WHISKY/glua/refs/heads/main/wiki/server.png)](Compatability) Windows only  
[![Linux and Windows](https://raw.githubusercontent.com/1WHISKY/glua/refs/heads/main/wiki/server_client.png)](Compatability)   Linux and windows  


Which means that these functions should work on windows in theory, but are untested.
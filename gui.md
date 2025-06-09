## Description
[View Source](../../glua/tree/main/glua/glua/gui.lua)  

The GUI system allows using draw calls like [surface.DrawLine](https://wiki.facepunch.com/gmod/surface.DrawLine) and display them on a window.   
The system also handles inputs and keybinds.  
  
It uses [SDL2](https://www.libsdl.org/) with [luasdl2](https://github.com/Tangent128/luasdl2) under the hood.  

## Setup

If you use the docker image it should just work out of the box. Make sure you use the `glua:full` image.  
You need to pass a few arguments to your docker run command in order to be able to display the window on your hosts desktop.  
  
The following arguments should work for X11 and Wayland:
```
-v /tmp/.X11-unix:/tmp/.X11-unix:ro -v $XAUTHORITY:/root/.Xauthority:ro -e DISPLAY=$DISPLAY
```

For sound support these arguments should work for PipeWire:
```
-v $XDG_RUNTIME_DIR/pulse/native:/tmp/pulse:ro -e PULSE_SERVER=unix:/tmp/pulse
```

### Without Docker
The GUI system should also work outside of a container, but is untested.  
In theory the system should be able to take advantage of hardware acceleration, which the docker image is currently not set up for.  
Make sure you have the required libraries installed.

## Usage
Once everything is set up a window should appear as soon as you call a draw function like [surface.DrawLine](https://wiki.facepunch.com/gmod/surface.DrawLine).  
Most functions additionally return success + errormessage values now.  

Input can either be checked using one of the [input](https://wiki.facepunch.com/gmod/input) functions or you can execute a command by binding a command to a key.
## Example
Draws a Circle that changes size and color
```lua
hook.Add( "HUDPaint", "DrawCircleExample", function()
    local col = HSVToColor( ( ( CurTime() * 200 ) ) % 360, 1, 1 )
	surface.DrawCircle( ScrW() / 2, ScrH() / 2, 100 + math.sin( CurTime() ) * 50, col )
end )

async.Loop()
```

Output  
![image](https://raw.githubusercontent.com/1WHISKY/glua/refs/heads/main/wiki/gui.png)  

Binding something to a button

```lua
game.ConsoleCommand("bind a \"echo a pressed\" \n")
-- You can also just run 'bind a "echo a pressed" ' in the console if the console is available.
```
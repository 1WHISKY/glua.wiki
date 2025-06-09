The hooking system works as described in [hook](https://wiki.facepunch.com/gmod/hook). 

## Supported hooks

- 🆕 Terminate - Called when receiving SIGINT (Ctrl+C), return anything to cancel. requires [cqueues](https://github.com/wahern/cqueues)
- ShutDown - Whenever async.Loop is done or interrupted (Ctrl+C)
- 🆕 TerminalResized - called when the terminal window has been resized, requires [cqueues](https://github.com/wahern/cqueues)  
- PreDrawHUD - used for [gui](gui)
- HUDPaintBackground - used for [gui](gui)
- HUDPaint - used for [gui](gui)
- DrawOverlay - used for [gui](gui)
- PostDrawHUD - used for [gui](gui)
- PlayerButtonDown - used for [gui](gui)
- PlayerButtonUp - used for [gui](gui)
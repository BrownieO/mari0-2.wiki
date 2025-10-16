The `environment.lua` file enables the bulk of debug features. You should have your personal file by duplicating and renaming the `environment.template.lua` from root.

The lovebird debugger and the JProf profiler are supported, and are be enabled in the `environment.lua` file.

There are also 3 debug keybinds:
- `Pause`: Toggle pause/play state
- `#`: Advance frame (you can rebind this one on `controls.lua`)
- `P`: Enable Invincibility Star state

Finally, the level editor contains a debug window. For now, it only features an instant power-up giver.
The `environment.lua` file enables the bulk of debug features. It also allows you to override the variables of variables.lua! You should have your personal file for testing by duplicating and renaming the `environment.template.lua` from root.

The `cheats.lua` file enables two more features: "tumble" and infinite P-Meter.

The lovebird debugger and the JProf profiler are supported, and are enabled in the `environment.lua` file.

Holding the plus or minus key speeds up or slows down time, respectively.

`controls.lua` also includes 3 debug keybinds:
- `Pause`: Freeze frame
- `#`: Advance frame (you can rebind it)
- `P`: Enable Invincibility Star state (`smb3.star`)

Finally, the level editor contains a debug window. For now, it only features an instant power-up giver.
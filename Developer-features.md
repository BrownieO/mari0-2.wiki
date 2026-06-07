# Game options
The `environment.lua` file enables the bulk of debug features. It also allows you to override the variables of variables.lua! You should have your personal file for testing by duplicating and renaming the `environment.template.lua` from root.

The `cheats.lua` file enables two more features: "tumble" and infinite P-Meter.

Holding the plus or minus key speeds up or slows down time, respectively.

`controls.lua` also includes 3 debug keybinds:
- `Pause`: Freeze frame
- `#`: Advance frame (you can rebind it)
- `P`: Enable Invincibility Star state (`smb3.star`)

Finally, the level editor contains a debug window. For now, it only features an instant power-up giver.

# Tool support
The lovebird debugger and the JProf profiler are supported, and are enabled in the `environment.lua` file.

## How to analyze performance with JProf

### Generating files
1. In your environment.lua, set jprof to true
2. Open the game
3. Do the stuff you want to analyze
4. Hit close
5. Wait for the window to close
6. A file named "lastrun.prof" will be generated in the mari0_2 folder of your LÖVE user directory (%appdata%, Application Support, etc.)

### Analyzing files
You don't need to download the JProf viewer; it is included in the game's lib folder.
1. Open a terminal
2. Execute JProf with LÖVE:
`love <pathToJprofFolder> mari0_2 <pathToJprofFile>`
3. The JProf viewer will appear. Below is a time vs. lag graph and above is a time vs. process graph.
4. Click and drag below to view the processes on each instant. Shift + click to view a period average.




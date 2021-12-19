# getStatus()
The `getStatus()` function pulls the latest version of the framework from GitHub, which is what the module script version is, and print it to the terminal.
Optionally, you can use `local ver = (getStatus()` which will store the plain version in the variable ver, in the style of x.x.x, and print the readable version to the output.

**Example**
````
local moon = require(8288681721)
local version = moon.getStatus()

game.StarterGui.ScreenGui.TextLabel.Text = ("v"..version)
````
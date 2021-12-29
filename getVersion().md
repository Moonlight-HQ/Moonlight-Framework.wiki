# getVersion()
The `getVersion()` function pulls the latest version of the framework from GitHub, which is what the module script version is, and print it to the terminal.
Optionally, you can use `local ver = (getVersion())` which will store the plain version in the variable ver, in the style of x.x.x, and print the readable version to the output.

**Parameters**
| Name        | Type        | Description |
| ----------- | ----------- | ----------- |
| None        | None        | None        |

**Returns**
| Return Type | Description                        |
| ----------- | ---------------------------------- |
| String      | Version number, formatted as x.x.x |

# Example
````
local moon = require(8288681721)
local version = moon.getVersion()

game.StarterGui.ScreenGui.TextLabel.Text = ("v"..version)
````
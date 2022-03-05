# checkPlayerInGroup()
The `checkPlayerInGroup()` function checks to see if a player is in a group, specified by Group ID. It will return `true` if they are in the group, or `false` if not..

# Parameters
| Name        | Type        | Description |
| ----------- | ----------- | ----------- |
| player | Path | This parameter needs a game path, for example `game.Players.ROBLOX`, and does not accept IDs, usernames or anything else |
| groupId | Integer | The group ID, found in the address bar while viewing a group's homepage.

# Returns
| Return Type | Description                        |
| ----------- | ---------------------------------- |
| Boolean | `true` or `false`. True if they are in the group, false if not. |

# Example
````
local moon = require(8288681721)

if moon.checkPlayerInGroup(game.Players:WaitForChild("callmehSpear"), 11680949) == true then
	print("In the group.")
else
	print("Not in the group.")
end
````
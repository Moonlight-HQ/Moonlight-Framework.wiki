The Point System is a basic set of 3 functions which all you to create a point system. This uses **numbers only**, so why yes you could use this point system in different ways, storing arrays, strings etc will not work. Only integers. All the player parameters convert the player path to User IDs, so don't worry, it is all ID based.

# postPoints()
The `postPoints()` function can either add or take away data. With the Point system, using this can add or remove points. This will not return anything, and will only print a success or error message. 

**Parameters**
| Name        | Type        | Description |
| ----------- | ----------- | ----------- |
| player      | path        | This parameter needs a game path, for example `game.Players.ROBLOX`, and does not accept IDs, usernames or anything else |
| amountOfPoints | number | This number can be positive or negative. Positive will add the amount of points, negative will remove. E.g. `15` or `-15` |
| datastoreName | string | This is the name of the datastore. All your functions must use the same name, unless you want to change datastores. E.g. `points`

**Returns**
| Return Type | Description                        |
| ----------- | ---------------------------------- |
| None | None |

Examples:
```
local moon = require(8288681721)

moon.postPoints(game.Players.callmehSpear, 15, "points")
```
This will add 15 points from callmehSpear. 
```
local moon = require(8288681721)

moon.postPoints(game.Players.callmehSpear, -15, "points")
```
This will remove 15 points from callmehSpear. 
# getPoints()


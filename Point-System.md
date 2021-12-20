The Point System is a basic set of 3 functions which all you to create a point system. This uses **numbers only**, so why yes you could use this point system in different ways, storing arrays, strings etc will not work. Only integers. All the player parameters convert the player path to User IDs, so don't worry, it is all ID based. Remember, these functions must be ran in a Server Script, not a local! Use Remote Functions to get player click data etc.

# postPoints()
The `postPoints()` function can either add or take away data. With the Point system, using this can add or remove points. This will not return anything, and will only print a success or error message. 

**Parameters**
| Name        | Type        | Description |
| ----------- | ----------- | ----------- |
| player      | Path | This parameter needs a game path, for example `game.Players.ROBLOX`, and does not accept IDs, usernames or anything else |
| amountOfPoints | Number | This number can be positive or negative. Positive will add the amount of points, negative will remove. E.g. `15` or `-15` |
| datastoreName | String | This is the name of the datastore. All your functions must use the same name, unless you want to change datastores. E.g. `points`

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
The `getPoints()` function can get data. With the Point system, using this return points from a certain user. This will not return the number of points a player has.

**Parameters**
| Name        | Type        | Description |
| ----------- | ----------- | ----------- |
| player      | Path | This parameter needs a game path, for example `game.Players.ROBLOX`, and does not accept IDs, usernames or anything else |
| datastoreName | String | This is the name of the datastore. All your functions must use the same name, unless you want to change datastores. E.g. `points`

**Returns**
| Return Type | Description                        |
| ----------- | ---------------------------------- |
| Number | Returns a negative or positive number |

Examples:
```
local moon = require(8288681721)

print(moon.getPoints(game.Players.callmehSpear, "points"))
```
**Output:** `0` <br>
This will print the amount of points callmehSpear has, which in this case is 0.
```
local moon = require(8288681721)

local currentPoints = moon.getPoints(game.Players.callmehSpear, "points")
```
This will store the amount of points has in the variable `currentPoints`

# resetPoints()
The `resetPoints()` function can reset data to 0. With the Point system, using this set points to 0. This will not return anything, and will only print a success or error message. Note that once you reset a player's data, it **cannot** be got back. Be careful.

**Parameters**
| Name        | Type        | Description |
| ----------- | ----------- | ----------- |
| player      | Path | This parameter needs a game path, for example `game.Players.ROBLOX`, and does not accept IDs, usernames or anything else |
| datastoreName | String | This is the name of the datastore. All your functions must use the same name, unless you want to change datastores. E.g. `points`

**Returns**
| Return Type | Description                        |
| ----------- | ---------------------------------- |
| None | None |

Examples:
```
local moon = require(8288681721)

moon.resetPoints(game.Players.callmehSpear, "points")
```
This will reset callmehSpear's points to `0`.
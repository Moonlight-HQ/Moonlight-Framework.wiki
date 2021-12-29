# Moderation System
The moderation system is a basic set of 3 functions which all create the moderation system. The system can take custom datastore names for security. The kick and ban function uses the player ingame, while unban uses ID. We do **not** use usernames as if they change names they could rejoin.

# kickPlayer()
The `kickPlayer()` function kicks a player from the game. It is a simple function which could be used for many things.
**Parameters**
| Name        | Type        | Description |
| ----------- | ----------- | ----------- |
| player      | Path | This parameter needs a game path, for example `game.Players.ROBLOX`, and does not accept IDs, usernames or anything else |
| reason | string | This is the reason which will show to the player when kicked |

**Returns**
| Return Type | Description                        |
| ----------- | ---------------------------------- |
| None | None |

**Example**
```
local moon = require(8288681721)

moon.kickPlayer(game.Players.callmehSpear, "Being a bad boy")
```
This will kick callmehSpear for being a bad boy.

# banPlayer()
The `banPlayer()` function is similar to the `kickPlayer()` function, where it does still kick the player, but saves to a database. You are needed to write a ban handle script, which we have provided, to keep the ban working. Once again, this function without a handler will just kick.

**Parameters**
| Name        | Type        | Description |
| ----------- | ----------- | ----------- |
| player      | Path | This parameter needs a game path, for example `game.Players.ROBLOX`, and does not accept IDs, usernames or anything else |
| reason | String | This number can be positive or negative. Positive will add the amount of points, negative will remove. E.g. `15` or `-15` |
| datastoreName | String | This is the name of the datastore. All your functions must use the same name, unless you want to change datastores. E.g. `banDatastore`

**Returns**
| Return Type | Description                        |
| ----------- | ---------------------------------- |
| None | None |

**Example**
```
local moon = require(8288681721)

moon.banPlayer(game.Players.callmehSpear, "Being a bad boy", "banDatabase")
```
This sets callmehSpear's User ID is banned to true and kick callmehSpear.

# unbanPlayer()
The `unbanPlayer()` function works in conjunction with `banPlayer()`. To unban a player from `banPlayer()`, using this function will remove the ban. This is the only function which requires UserID and not the path.

**Parameters**
| Name        | Type        | Description |
| ----------- | ----------- | ----------- |
| player      | Integer | The User ID of who you want to be unbanned. Giving a non banned ID will cause an error. |
| datastoreName | String | This is the name of the datastore. All your functions must use the same name, unless you want to change datastores. E.g. `banDatastore`

**Returns**
| Return Type | Description                        |
| ----------- | ---------------------------------- |
| None | None |

**Example**
```
local moon = require(8288681721)

moon.unbanPlayer(game.Players.callmehSpear, "banDatabase")
```
This sets callmehSpear's User ID is banned to false.

# Ban Handle Script
```
game.Players.PlayerAdded:Connect(function(player)
	local datasToreName = "banDatastore"
	local DataStoreService = game:GetService("DataStoreService")
	local banDatastore = DataStoreService:GetDataStore(datasToreName)
	
	local success, currentlyBanned = pcall(function()
		return banDatastore:GetAsync(player.UserId.." is banned?")
	end)
	if success then
		local success, reason = pcall(function()
			banDatastore:GetAsync(player.UserId.." ban reason?")
		end)
		if success then
			if currentlyBanned == true then
				local moon = require(8288681721)
				moon.kickPlayer(player, "You have been banned forever for "..reason)
			end
		end
	end
end)
```
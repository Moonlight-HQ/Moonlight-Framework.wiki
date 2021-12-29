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
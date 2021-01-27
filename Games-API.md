As of right now, this class does not do much. But there is one function right now, and it may or may not work. If it doesn't, you need to attach your Roblox Security Cookie to the request the API makes.


## Functions:

#### getGameInfo(placeId):
Retrieves info about a game with the specified place ID.
Example:
```python
Games.getGameInfo(4952376198)
```
Output:
```json
[{'placeId': 4952376198, 'name': 'Kalahari Resorts - Wis Dells', 'description': 'Welcome to Kalahari Resorts! Please enjoy our many fun activities and commodities, such as:\r\n- A large arcade, complete with a prize area, plenty of games, carnival rides and a bowling alley.\r\n- Our outdoor waterpark\r\n- The hotel with lots of rooms\r\n-  And the Food Court! Complete with different food options and plenty of seating.\r\nGame updates will no be longer be discussed in this description box. Please join the server on the game page to see patch notes and update logs.', 'url': 'https://www.roblox.com/games/4952376198/Kalahari-Resorts-Wis-Dells', 'builder': 'Yellowboy111', 'builderId': 52839454, 'isPlayable': True, 'reasonProhibited': 'None', 'universeId': 1700523381, 'universeRootPlaceId': 4952376198, 'price': 0, 'imageToken': 'T_4952376198_3554'}]
```

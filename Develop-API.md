## Functions

#### getPluginInfo(pluginId)
Gets information for the specified plugin ID, and returns it as a list.
Example:
```python
Develop.getPluginInfo(144938633)
```
Output:
```json
[{"id": 144938633,"name": "Archimedes Two (v2.4)","description": "Make sure that Scriptos is the owner of the plugin, otherwise it's probably a malicious copy.\n\nCredit to Serinos for the drafting compass icon.\n\nThis plugin allows you to make smooth arcs / circles. Simply activate the plugin, select a part, select the axis you want on the UI, modify your angle, and then hit render.\n\nIf you need help, want to keep up with planned updates, patch notes, or anything else, consider joining the Archimedes group and using the social links.\n\nhttps://www.roblox.com/groups/5235099/Archimedes\n\nIf an update were to ever cause this plugin to randomly break, please send me a PM or post on the group wall so that I can fix it as soon as possible. Thanks!","commentsEnabled": true,"versionId": 7294483740,"created": "2014-02-04T02:27:18.05Z","updated": "2020-12-03T23:05:20.017Z"}]
```
***
#### getUniverses(limit)
Gets universes that the logged in user has created.

If limit is not specified, the default is 50. Other acceptable options are 10 or 25.
***
#### getRobloxBadges(userId)
Get ROBLOX-created badges that the specified User ID has earned.

These are Roblox Badges:

![Roblox Badges](https://i.ibb.co/dBxw0kZ/image.png)
***

#### universePayoutHistory(universeId, startDate, endDate)
Gets payout history of the specified universe ID between two set dates. You must have ownership of the universe you specify, or the function won't work.
The dates must be in "YYYY-mm-dd" format when put into this function, with dashes in between them.
Example:
```python
Develop.universePayoutHistory(170085321, "2020-04-20", "2021-01-28")
```

I am not going to add the output here, as it is confidential information.



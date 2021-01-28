## Functions

#### getRobux()
Returns the Robux balance for the currently authenticated user.

***

#### userOwnsAsset(userId, assetId)
Checks whether or not the specified User ID owns the specified Asset ID, and returns True or False.

Example:
```python
Legacy.userOwnsAsset(52839454, 4952376198)
```
Output: 
```python 
True
```
***
#### getAssetInfo(assetId)
Gets asset version info for specified ID. You must have permissions to manage the asset or function won't work.
***
#### getGroups(userId)
Gets a user ID's joined groups, and their information.
***
#### getDeviceInfo()
Gets the current device information, and returns it. Why? Because why not.
***


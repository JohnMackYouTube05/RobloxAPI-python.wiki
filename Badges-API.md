## Functions:


#### getBadgeInfo(badgeId)

Gets badge information for the specified badge ID.

*** 
#### updateBadgeInfo(badgeId, name, description, badgeEnabled)

##### Parameters:

You must own the badge you are specifying to modify it.
 
* badgeId - Specified badge ID to update information on. (long/int)

* name - New name of the badge (string)

* description - The description you want to change the badge's description to. (string)

* badgeEnabled - Whether you want the badge to be awardable or not. (bool)
***
#### getBadgesByGame(universeId, limit)
Gets available badges of a specified universe ID.
##### Parameters:

* universeId - The ID of the universe you want to get badge information for. This is NOT the same as a PLACE ID. (int/long)

* limit - The limit of how many results you would like returned. Default is 100 if this parameter is not filled. other valid options are 10, 25, and 50.

***
#### getBadgesFromUser(userId, limit)

Gets a set amount of owned badges of the set user ID.

##### Parameters:

* userId - The ID of the user you want to get

* limit - The limit of how many badges you would like returned. Default is 100 if this parameter is not filled. other valid options are 10, 25, and 50.

***
#### getBadgeAwardedTime(userId, badgeId)

Returns the time that the specified badge ID was awarded to the specified user ID.
##### Parameters:

userId: The specified user ID to get the badge time for.

badgeId - The specified badge ID to get awarded time of.

If the user ID specified does not have the badge, obviously data returned will be empty.


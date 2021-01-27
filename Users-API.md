# Users API
In order to import the Users section of this API, you need the RobloxAPI.py file to be in the same directory as your python project, and then write:
``````python
from RobloxAPI import Users
``````
or you can import everything by doing
``````python
from RobloxAPI import *
``````
  which will give you access to a few different classes: `Users`, `Games`, and `Catalog`. (more may be coming soon!)
***
#### getUserStatus(userId)
This function allows you to get the status of any user that has one.
Example:
``````python
from RobloxAPI import Users
Users.getUserStatus(52839454)
``````
Output: 'Just follow me, I have no more room for friend requests!' 
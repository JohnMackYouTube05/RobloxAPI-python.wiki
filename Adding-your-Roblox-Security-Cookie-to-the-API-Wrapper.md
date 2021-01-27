Specific functions, like ```Games.getGameInfo()``` need a cookie to authenticate with Roblox's servers. Otherwise they will just get back
```json
{'errors': [{'code': 0, 'message': 'Authorization has been denied for this request.'}]}
```
and the functions will fail to return a variable, since they look for a variable named `data` in the JSON returned to them.

So in order to fix this, you need to add your account's cookie to the top of your copy of the python file.
***
### DISCLAIMER: 

I** do not have access ***in any way*** to any cookies you add to this Python file. **Do NOT share your copy of this Python file with anyone else without taking your cookie out of it beforehand.** I am not responsible for anyone taking your cookie and hacking your ROBLOX account because you shared the Python file with someone else without taking your cookie out of it first.

***
Moving on, here is how to find the cookie. Go to [Roblox's website](https://roblox.com), and make sure you're logged in. If you aren't, then log in. If you ARE, then press F12, or Ctrl+Shift+I on your keyboard to bring up the inspect element window.

![Inspect Element tabs](https://i.ibb.co/mTNnP3J/Screenshot-2021-01-27-125146.png)

Then click on the Application tab.

![Storage tab](https://i.ibb.co/0cJymb7/image.png)

Under the storage section of this page, press the arrow to the left of the cookies dropdown to bring up the roblox.com option. Click on the roblox.com button under Cookies, to find a bunch of cookies.

The one you want to grab is called `.ROBLOSECURITY`.
![Roblox Cookies](https://i.ibb.co/3vbVrt4/image.png)

Click in the space where it says `.ROBLOSECURITY`.

This will bring up the text in the cookie in a box at the bottom of your screen. 

![Cookie](https://i.ibb.co/WncpPLf/image.png)

Highlight the cookie, and press Ctrl+C.

***

Now, open up the RobloxAPI.py file you downloaded from GitHub in an editor.

At the top of the file, there should be a variable called `cookie`.

The line of code should look something like this: 
```python
cookie = {'.ROBLOSECURITY': "your cookie here"}
```
Replace `"your cookie here"` with the cookie you copied to your clipboard earlier by highlighting `your cookie here`, as shown in this picture: ![Highlight "your cookie here"](https://i.ibb.co/yQSMWLL/image.png) and then pressing Ctrl+V to paste in the cookie text.

After doing this, save the Python file, and it should work properly.

If not, please report an issue on the issues page.
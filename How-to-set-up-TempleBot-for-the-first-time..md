Greetings!

This page is to guide you with setting up TempleBot.

Step 1:
Install Python3.

Specifically, install Python 3.6, which can be found here: https://www.python.org/downloads/release/python-360/

Step 2:
Install BeautifulSoup

BeautifulSoup is a python package used in this code to quickly extract the pawn string from the sim results. It is found here: https://www.crummy.com/software/BeautifulSoup/#Download

Step 3:
Download discord.py

TempleBot uses the discord.py wrapper to communicate with discord. It is avaiable here: https://github.com/Rapptz/discord.py
Install instructions are available on the readme on that git repo.

Step 4:
Get a name for your bot.
This is where it gets easy.

Go here: https://discordapp.com/developers/applications

And click on new app

![App button](http://i.imgur.com/FwvIMFo.png)

Name it, add an image if wanted.

![Name it](http://i.imgur.com/2Vn08eW.jpg)

Convert it to a bot user

![convert](http://i.imgur.com/XdDdA4W.png)

Grab the app bot user token (seen in green here), save this in a notepad for later.

![bottoken](http://i.imgur.com/39l1Trq.png)

Add the bot to your server (you will need admin to any server you are trying to add a bot to). Make sure to copy the yellow block from the above screenshot to the below URL where YELLOWBLOCKFROMABOVEGOESHER is.
https://discordapp.com/oauth2/authorize?client_id=YELLOWBLOCKFROMABOVEGOESHERE&scope=bot&permissions=0 

The following screen will show up. Select the server you wish to add the bot to, and click authorize.
![server selection](http://i.imgur.com/BYpDx8H.png)
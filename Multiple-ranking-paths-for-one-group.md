As of Autorank **v3.6**, you can set up multiple ranking paths for one permission group. It's not very complicated, but it takes some learning to master. 


***



## Set up your config

Let's say we currently have this situation:

![Start from here.](https://cdn.pbrd.co/images/2z8OgDi0.png)

There are 3 groups: Guest, Member and Trusted. Everyone starts out as Guest. When a new player (in the Guest group) gets the specific item required, he/she will rank up to Member. The same counts for Member; the player needs a specific item and at least 5 hours played. He will then be ranked up to Trusted. Once you're a trusted player, you have two more requirements, but they don't grant you anything. When you've completed them both, Autorank will tell you '_You've hit the top tier!_'

Now let's say you want to make a new group, and because all the players on your server are on a strict food diet, if someone dares to eat a cake, he will be moved to special 'bad' group. This group will be called 'Baddies'.

It would be set up like this:

![New setup.](https://cdn.pbrd.co/images/2z9F7k2W.png)

It might look a bit weird at first, but it works like we imagined just before.
To make an extra path for a group, you'll need to add a new group, like you always do, but the name should be the original name + '-copy-' + something behind it to make it unique. 

In this case I wanted to make a second path for the Member group, so I added the new group with the name 'Member', then '-copy-' and then a unique identifier, just a number. It can be any number. 

This is how you set up an extra path for a rank in the config. It works the same way in the SimpleConfig:

![SimpleConfig example](https://cdn.pbrd.co/images/2za97z50.png)

The only catch for the SimpleConfig, is that you can only use time requirements, as that's only what the SimpleConfig allows.


***



## Check in-game

We've set everything up in the config, now let's take a look in-game:

![In-game screenshot of /ar check](https://cdn.pbrd.co/images/2zaV9WLx.png)

When we do **_/ar view list_**, you'll see a list of available paths: 

![In-game screenshot of /ar view list.](https://cdn.pbrd.co/images/2zb0ckvf.png)

You can see that there are 2 options, just as we configured. You can either choose for the 'normal' Member requirements (play 5 hours, get specific item), OR you could choose the other path, called 'Member-copy-1'. You can do this with **_/ar choose 'path name'_**. If the player is not sure what the requirements for a specific path are, he can always look them up with **_/ar view 'path name'_**. If I do **_/ar view Member_**, I'll get this:

![Preview of Member path.](https://cdn.pbrd.co/images/2zbmyKMh.png)

If I would like to view the other path, I would need to do **_/ar view Member-copy-1_**. This doesn't look very pleasing, however. Luckily, you can change the name that will be displayed when you do **_/ar view list_**, in the config. 


***



## Changing the display name

To change the display name of the ranking path, you'll need to go back to the AdvancedConfig and edit it.
Example here:

![Edited AdvancedConfig to use display name of ranking path](https://cdn.pbrd.co/images/2zbJKbeI.png)

Now, when we restart the server and go in-game, this will be shown:

![In-game screenshot of edited display name](https://cdn.pbrd.co/images/2zbRtWj2.png)

That's it! You can now use **_/ar view bad guy_** and **_/ar choose bad guy_**.

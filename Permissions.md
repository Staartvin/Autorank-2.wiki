## Permissions
Permissions are a way of giving players the ability to do certain things. You don't want everyone to be able to shutdown your server. That is where a permissions plugin comes in. It allows you to set up an advanced way of telling players what they are able to do and what they can't do. There are a lot of permission plugins. A few in no particular order: **PermissionsEx**, **GroupManager**, **bPermissions**, **zPermissions**, **PermissionsBukkit**, etc.

You can find a list of permissions plugins on Spigot or Bukkit. 

Twelve permission are not needed in 4.2.6+, due to default is for all players or command has been removed. 

|permission|Explanation|
|---|---|
|autorank.check|_This allows a player to do **/ar check**. It will show a list of requirements a player has to meet before he will be promoted to a new group. **Permission not required in 4.2.6+**_|
|autorank.checkothers|_A player with this permission will be able to do **/ar check <playername>**. This will show the requirements for a specific player._|
|autorank.leaderboard|_When you have this permission, you'll be able to do **/ar leaderboard**. It shows you the top 10 players based on time. _**Permission not required in 4.2.6+**__|
|autorank.exclude|_When a player has this permission, he can't do **/ar check** to be promoted and won't be promoted automatically. This is different from ```autorank.timeexclude```._|
|autorank.timeexclude|_This is different from ```autorank.exclude```. When a player has this permission, he won't get time added to his total playtime. Autorank checks every 5 minutes to update the playtime of all online players. When a player is online but has ```autorank.timeexclude``` he won't get time added._|
|autorank.set|_This allows a player to do **/ar set <playername> <value>**. Players with this permission can alter anyone's playtime. You should only give this to admins or moderators._|
|autorank.add|_This allows a player to do **/ar add <playername> <value>**. It will add time to a specific player. You could give this to your admins or moderators._|
|autorank.remove|_Allows a player to remove time from a player. This is the opposite of adding time to a player.You can remove time by doing **/ar rem <playername> <value>**._|
|autorank.debug|_Allows a player to do **/ar debug**. This will show debug information when performed. It outputs your groups and results of those groups._|
|autorank.reload|_Allows a player to do **/ar reload**. This will reload Autorank and renew its licenses on the config files. This is useful when you are editing the configuration files but don't want to reload the server to take the changes into effect._|
|autorank.import|_Allows you to do **/ar import**. When you have old data, you can override the data.yml and then do **/ar import** to let Autorank know that you changed its data.yml. If you don't do this when you are overriding the data, Autorank will revert back to its latest known state._|
|autorank.archive|_This allows you to do **/ar archive <threshold>**. Archiving old data will remove all the data below a certain threshold. When you do **/ar archive 10**, it will remove all players that have played for less than or equal to 10 minutes. This command can be used when you have a lot of data that you don't need anymore and want to get rid of quickly. _**Permission not required in 4.2.6+**__|
|autorank.noticeonupdate|_When a new version of Autorank is available for download, it'll warn all players that have this permission.Give this to your admins so they know when to update Autorank to a newer version._|
|autorank.sync|_This allows you to do **/ar sync**. This action will synchronise the local data with the MySQL database. Use this only once per server!_|
|autorank.complete|_A player with this permission will be able to do **/ar complete #** (if you have partial completion set to true)._|
|autorank.syncstats|_A player with this permission will be able to do **/ar syncstats**._|
|autorank.forcecheck|_A player with this permission will be able to do **/ar forcecheck <player>**._|
|autorank.noticeonwarning|_A player with this permission will see warnings when they log in when Autorank found any._|
|autorank.convert.playerdata|_A player with this permission will be able to convert the player data file to UUID format. _**Permission not required in 4.2.6+**__|
|autorank.convert.data|_A player with this permission will be able to convert the data file to UUID format. _**Permission not required in 4.2.6+**__|
|autorank.help|_A player with this permission will be able to view the help pages. **Permission not required in 4.2.6+**_|
|autorank.leaderboard.exclude|_A player with this permission will be exempted from the leaderboard._|
|autorank.leaderboard.force|_A player with this permission will be able to force-update the leaderboard with /ar leaderboard force._|
|autorank.leaderboard.broadcast|_A player with this permission will be able to broadcast the leaderboard with /ar leaderboard broadcast._|
|autorank.track|_A player with this permission will be able to view their progress with /ar track. _**Permission not required in 4.2.6+**__|
|autorank.gset.self|_Allows a player to use **/ar gset**._|
|autorank.hooks|_Allows a player to use **/ar hooks** to see all hooks that Autorank is connected to._|
|autorank.gcheck|_Allows a player to use **/ar gcheck** on itself or others._|
|autorank.gadd|_Allows a player to use **/ar gadd** on itself or others._|
|autorank.view|_Allows a player to use **/ar view** to preview rank up paths that they can choose. _**Permission not required in 4.2.6+**__|
|autorank.choose|_Allows a player to use **/ar choose** to choose a rank up path. **Permission not required in 4.2.6+**_|
|autorank.times.self|_Allows a player to use **/ar times** to see their time statistics. _**Permission not required in 4.2.6+**__|
|autorank.times.others|_Allows a player to use **/ar times <player>** to see time statistics of others._|
|autorank.reset|_Allows a player to reset another players data: basically using the **/ar reset** command._|
|autorank.activity.view.self|_Allows a player to view their own activity using the **/ar activity** command. _**Permission not required in 4.2.6+**__|
|autorank.activity.view.others|_Allows a player to view other players' activity using the **/ar activity** command. _**Permission not required in 4.2.6+**__|
|autorank.backup.data|_Allows a player to create backups of data files using the **/ar backup** command._|
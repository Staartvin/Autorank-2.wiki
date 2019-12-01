## Commands

|Command|Explanation|
|---|---|
|/ar check|_Check your own status_|
|/ar check [player]|_Check [player]'s status_|
|/ar leaderboard [type]|_Show the leaderboard of a specific type._|
|/ar set [player] [value]|_Set [player]'s time to [value]._|
|/ar add [player] [value]|_Add [value] to [player]'s time._|
|/ar remove [player] [value]|_Remove [value] from [player]'s time._|
|/ar gcheck [player]|_Check [player]'s global playtime._|
|/ar help [page]|_Show the help pages._|
|/ar reload|_Reload Autorank's files._|
|/ar import|_Import old data from another database._|
|/ar archive [minimum]|_Delete all data that is under the given minimum time (in minutes) (to clear data from inactive players)_|
|/ar debug|_Shows debug information of Autorank: will create a debug file._|
|/ar complete #|_Complete a requirement_|
|/ar sync|_Sync MySQL database with the server (Use only one time per server). Autorank will get the times of the data.yml and will add it to the time in the MySQL database._|
|/ar sync reverse|_Sync the local database with MySQL database. All the times from the MySQL server are requested and will override the local database._|
|/ar syncstats|_Sync Autorank's time with the time recorded by another plugin._|
|/ar forcecheck [player]|_This will let Autorank do a manual check on a player. This won't show any text so it is a silent check._|
|/ar convert [file]|_Convert a file to UUID format. The file must either be playerdata or data._|
|/ar track #|_Autorank will show you the progress of a requirement of yours._|
|/ar gset [player] [value]|_Set the global time of a player._|
|/ar hooks|_Autorank will show you a list of hooks that it is connected to._|
|/ar gadd [player] [value]|_Add global time to a player._|
|/ar view [path name]|_Autorank will show you what a particular path looks like._|
|/ar choose [path name]|_Choose a specific path with this command._|
|/ar times [player]|_Autorank will show time statistics about a particular player (total time, time played today, weekly and monthly)._|
|/ar reset [player] [action]|_Reset the data of a given player (either their progress, chosen path or completed paths)._|
|/ar activity [player] [time]|_View the activity of the last x time of a player._|
|/ar backup [data file]|_Create a backup of data files. You can either specify a data file or leave it blank to backup all data files._|


***
# /ar check 
Check the progress of yourself or another player on a path.

### Variantions
* /ar check
* /ar check <path name>
* /ar check <player name>
* /ar check <player> <path name>

***

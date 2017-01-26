The Settings.yml file is used to control functionalities of Autorank. You might want to change the leaderboard, or the layout of the /ar check command. Well that's done here!

# Options

### afk integration
Values: [true/false]

By default, Autorank will detect if a user is AFK. If a user is detected to be AFK, Autorank will not count the time they are online (while being AFK) as play time. When this option is set to false, Autorank will ignore AFK time and always count online time as play time.

### use partial completion
Values: [true/false]

Normally when a player chooses a path, he can complete requirements one by one. Let's say you have 4 requirements, a player can complete the first requirement, log off, come back after a while and complete the second requirement, etc. Most of the time, this is the behavior you want. However, if you don't want that and only allow players to complete a path when they meet all requirements at the same time, set this to false.

### interval check
Values: any positive integer

Autorank will check every x minutes whether a player meets his requirements. This option allows you to change the interval between which Autorank will check. 

### use time of
Values: [Autorank/Stats/OnTime/Statz]

By default, Autorank will use its own players' time. However, if you want Autorank to use a third party plugin for timekeeping, that's fine too.

### leaderboard layout
Values: any string

Here you can change the layout of the leaderboard.
Parameters you can use:
- &r : Ranking in the leaderboard
- &p : Player name
- &m : Minutes (with full days and full hours not counted)
- &h : Hours (with full days not counted)
- &d : Days
- &tm : Total amount of minutes
- &th : Total amount of hours

### leaderboard length
Values: any positive integer

This option is used to control the number of players the leaderboard will show.

### check command layout
Values: any string

You can change the layout of the /ar check command.
Parameters you can use:
- &p: name of the player
- &time: time played by the player
- &path: path the player chose
- &reqs: requirements the player has to complete

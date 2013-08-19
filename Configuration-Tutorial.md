Do you want to know how to configure the configuration files? It's not that hard!

***

# Index
* Setup
* SimpleConfig
* AdvancedConfig
    * Super-advanced AdvancedConfig

### Setup
If you have everything setup correctly, you should have 5 files: 

1. An advancedconfig.yml
2. A data.yml
3. A simpleconfig.yml 
4. A lang.yml
5. A playerdata.yml

You do not have to touch the data.yml and playerdata.yml because it will automatically be changed everytime a player ranks up or makes progress. 
Detailed information about the other three '.yml's are below. 

## **WARNING: PERMISSION NAMES ARE CASE-SENSITIVE!**

### SimpleConfig.yml
Most servers only need this specific file. 
It allows for simple ranking when a player has played for a certain amount of time. 

[Example here](https://github.com/Armarr/Autorank-2/blob/master/SimpleConfig.yml)

When a player first joins your server, you can set a default group with your permissions plugin. I use PEX as my Permissions plugin and I've set the group 'guest' as the default group. (Do note that Autorank won't default a player to a rank) 
When a player would join your server and would be put in the guest group, after 1 hour they would be ranked up to member. 
After 5 days of playtime, they would be VIP if they are still in the member group. If a moderator would player for 5 days, it will not put your moderator as a VIP. You get the point. 



AdvancedConfig.yml
This file is to be used only for servers that require more configuration option, such as: command performing, sending message, rewarding money, etc. 


This is how the config looks like since Beta 2.0: 


#############################################################################
#                                                                           #
#                   Autorank 2 Advanced Config                              #
#                                                                           #
#   Please use the SimpleConfig unless you know what you are doing and      #
#   need functionality that the SimpleConfig doesn't provide.               #
#                                                                           #
#############################################################################

use advanced config: false

afk integration: true

leaderboard layout: '&6&r | &b&p - &7&d day(s), &h hour(s) and &m minute(s).'
leaderboard length: 5

language: english

ranks:
    guest:
        requirements:
            time: 40m
        results:
            rank change: guest;citizen
            message: 'Congratulations, you are now a citizen.'
    citizen:
        requirements:
            time: 3h
        results:
            rank change: citizen;veteran
            message: 'Congratulations, you are now a veteran!'
            command: 'say &p has just been promoted to veteran!;give &p 1 100;tell &p You have just earned 100 stone!'

sql:
    enabled: false
    hostname: localhost:3306
    username: root
    password: ''
    database: minecraft
    table: autorank
Please don't mind the correctness of this file.


In this case, whenever a player is in the guests group and has played 40 minutes or over, he or she will be promoted to the citizen's group and will get a message containing "Congratulations, you're a citizen now!".
Once a player has become citizen and played 3 hours or more, it will be ranked up to veteran, will get a message and perform /say, /give and /tell command. /say would then tell all players online: "<player that ranked up> has been promoted to veteran!", /give would give the player 100 stone and /tell will tell the player "You've just earned 100 stone".
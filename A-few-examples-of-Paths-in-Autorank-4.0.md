Some of you have expressed concern about the fact that Autorank 4 seems too complicated. I tried to do my best to document and explain most aspects of Autorank, but it does not seem to help very much. A few helpful humans provided me with some feedback and they would love to see more examples on how to exactly use Autorank's path system. Hence, this page is dedicated to different examples to help you understand how the path system can be configured. 

Here's an (unordered) list of examples:
* [A linear ranking system](https://github.com/Staartvin/Autorank-2/wiki/A-few-examples-of-Paths-in-Autorank-4.0#a-linear-ranking-system-example)

## A linear ranking system example
As I've gathered from others, many admins use Autorank as simple, linear regression system and that's fine! By this I mean a from Rank A to Rank B, Rank B to Rank C, etc. Here's an example file:

```YAML
Recruited to Member:
    prerequisites:
        in group: 
            value: Recruited
    upon choosing:
        message: 
            value: "You are now on your way to becoming a Member!"
    requirements:
        blocks moved: 
            value: 5000;0
        exp:
            value: 5
        time:
            value: 25h
    results:
        money: 
            value: 100
        command:
            value: 'pex user &p group set Member'
        message:
            value: 'You have been promoted to Member, &p'
    options:
        display name: "Becoming a Member"
        auto choose: true
Member to Veteran:
    prerequisites:
        in group: 
            value: Member
    upon choosing:
        message: 
            value: "You are now on your way to becoming a Veteran!"
    requirements:
        blocks moved: 
            value: 45000;0
        exp:
            value: 25
        time:
            value: 100h
    results:
        money: 
            value: 1000
        command:
            value: 'pex user &p group set Veteran'
        message:
            value: 'Welcome to the crew of Veterans.'
        message2:
            value: 'Veterans are greatly appreciated here, &p.'
    options:
        display name: "Becoming a Veteran"
        auto choose: true
```

This configuration will rank up players from Recruited to Member after they have played for at least 25 hours, moved 5000 blocks and have an xp level of 5. Then, players can rank from Member to Veteran when they play at least 100 hours, moved 45000 blocks and have an xp level of 25. Seems straightforward, right?

## Another linear ranking system
(Thanks to Dutchy1001 for this example)

```YAML
# Paths file - This file will contain all paths that a player is allowed to take. Previously known as 'AdvancedConfig.yml'.
# This file contains (by default) a Test group that shows the basic syntax of this file.
# For more information, go to https://github.com/Armarr/Autorank-2/wiki/How-to-configure-the-Paths.yml-file%3F.
  
Rank1 to Rank2:
  prerequisites:
# This is the group you join when joining the server for the first time 
    in group:
      value: Rank1
  requirements:
# This is the first requierment of 1 hour playime you need to rank up
    time:
      value: 1h
  results:
# This is the command from your permission plugin to rank up
  command: pex user &p group set Rank2
# A message to broadcast you ranking
  message: Congratulations, you just got promoted to Rank2!
  options:
# This will show the path's name when doing /ar list
    display name: Default
# This will automatic put you in the path
    auto choose: true
```



_More examples will be added when deemed necessary! You can also suggest new/better examples by sending a private message to me (Staartvin on Spigot or Bukkit)!_
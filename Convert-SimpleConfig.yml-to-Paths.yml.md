If you want to upgrade from Autorank 3.8 (or lower) to Autorank 4.0 (or higher) most files will automatically be migrated. However, the SimpleConfig and AdvancedConfig files will not! When you're using the AdvancedConfig, you are probably somewhat experienced with Autorank and I don't have to tell how to migrate to the Paths file. However, if you like to keep things simple and use the SimpleConfig, the new Paths file might look very scary at first. I'll explain how to go about this!

**Since Autorank 4.0.4, you can also let Autorank convert your SimpleConfig or AdvancedConfig to a Paths.yml file!**
**Try the _/ar convert advancedconfig/simpleconfig_ command!**

# The basics
Before you can migrate, you'll need to read up on the Paths file and its functionalities. Read these first (in sequential order) to make sure you understand the basics:
- [What changed in Autorank 4?](https://github.com/Staartvin/Autorank-2/wiki/What-changed-in-Autorank-4%3F)
- [How does Autorank 4 work?](https://github.com/Staartvin/Autorank-2/wiki/How-does-Autorank-work%3F)

# Let's get rolling!
Now that you understand the basics, we can start converting!
Let's say you have the following setup:

```YAML
guest: member after 5h
```

To convert this to a valid path is dead simple! I'll just jump right and give you a full-fledged example:

```YAML
Guest to Member:
    prerequisites:
        in group:
            value: "Guest"
    requirements:
        time:
            value: "5h"
    results:
        command: "pex user &p group set Member" 
```

Note that I used a PermissionsEx command rank up command, but if you do not have PermissionsEx, you should replace this with your own command. I also strongly recommend you to [read this](https://github.com/Staartvin/Autorank-2/wiki/How-to-configure-the-Paths.yml-file%3F) to get familiar with the full power of Autorank.

# Some extra fairy dust
In earlier version of Autorank, it would automatically assign a path to a player. If you were using the SimpleConfig and defined the following rule

```YAML
guest: member after 5h
```

it would automatically check if you were in the Guest group and rank you to Member after 5 hours of playtime. Since Autorank 4.0, this has become slightly more complicated. To make sure Autorank automatically assigns a path to a player, please read [this](https://github.com/Staartvin/Autorank-2/wiki/How-to-configure-the-Paths.yml-file%3F#automatically-assign-a-path-to-a-player). 
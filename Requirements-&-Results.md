Autorank has got quite a lot of requirements and results that can be used. Most are pretty self-explainable, some are a lot harder though. Here's a list of all requirements and results with their proper formatting, examples and side info.

## REQUIREMENTS

|Name of requirement|Explanation|Format|Example|Explanation of example|Extra info|
|---|---|---|---|---|---|
|time|Player needs x amount of time|%d %h %m|1d 1h 1m|Needs 1 day + 1 hour + 1m of play time|
|exp|Player needs experience level x|%level%|20|Needs level 20|
|money|Player needs x money|%money%|2000|Needs 2000 money|**Vault required**|
|world|Player needs to be in world x|%world_name%|world_nether|Needs to be in world 'world_nether'|
|gamemode|Player needs to be in a specific gamemode|%gamemode%|1|Needs to be in creative. 0 = survival, 1 = creative, 2 = adventure mode|
|has item|Player needs to have at least x amount of that item|id;amount;data;name;false/true|373;1;16461;Splash Potion of Waterbreathing|Needs to have a Splash Potion of Waterbreathing. Autorank will also show the name as specified (instead of the regular 'potion' name).|_Id_ is number of the item, see [this](http://hydra-media.cursecdn.com/minecraft.gamepedia.com/8/8c/DataValuesBeta.png). _amount_ is the amount of that item. _data_ (optional) is the extra data value. E.g. for coloured wool, you need to have different 'data' for the different colours. _name_ (optional) is the name that will be displayed in /ar check. Last parameter is optional as well. If true, the _name_ of the item must match for the requirement to be confirmed. When false, Autorank will only check if the item of the player matches the id, data and amount.|
|blocks broken|Player needs to break at least x block (of x type).|id;amount;data;name|20;100|Needs to break 100 glass|_id_ is the id of the block to break. _amount_ is the amount of that block. _data_ is extra data for the block (i.e. coloured wool). _name_ is the name to show in /ar check. You can also only give an amount, and Autorank will check all total blocks. **Stats required**|
|blocks placed|Player needs to place at least x block (of x type).|id;amount;data;name|20;100|Needs to place 100 glass blocks|**Stats required**
|votes|Player needs to vote at least x times|%votes%|200|Needs to vote 200 times|**Stats required**, **Votifier required**
|damage taken|Player needs to take at least x damage|%damage%|200|Needs to take at least 200 ticks of damage|**Stats required**
|mobs killed|Player needs to kill at least x mobs (of x type)|amount;mob type|500;spider|Needs to kill at least 500 spiders.|If no _mob type_ is specified, any mob will count. [Here](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/entity/EntityType.html) is a list of mob types. You can also use _WITHER_SKELETON_, _CHARGED_CREEPER_, _SPIDER_JOCKEY_, _CHICKEN_JOCKEY_, _KILLER_RABBIT_ and _ELDER_GUARDIAN_. **Stats required**.
|location|Player needs to be at a specific location|x;y;z;world;radius|10;65;10;world_nether;5|Needs to be within 5 blocks of x=10,y=65 and z=10 in world 'world_nether'.|
|faction power|Player's faction needs to have at least x faction power|%faction power%|10|Needs to have 10 faction power.|**Factions required**
|players killed|Player needs to kill at least x players.|%players killed%|100|Needs to kill 100 players (can be any)|**Stats required**
|global time|Player has to be online for x amount of time on your global Minecraft server network|%d %h %m|60m|Needs to be online for a total of 60 minutes
|total time|Player needs to be with the server for at least x amount of time|%d %h %m|50d 10h|Must have joined (for the first time) at least 50 days + 10 hours ago|
|blocks moved|Player has to move for at least x blocks|amount;move type|1000;5|Needs to move for at least a 1000 blocks by horse. 0=walk, 1=boat, 2=train, 3=pig, 4=pig in train, 5=horse|**Stats required**

**MORE TO COME**
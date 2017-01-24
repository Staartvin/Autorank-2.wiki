Autorank has got quite a lot of requirements and results that can be used. Most are pretty self-explainable, some are a lot harder though. Here's a list of all requirements and results with their proper formatting, examples and side info.

**Note: you can use the arrow keys to scroll to the right!**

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
|blocks moved|Player has to move for at least x blocks|amount;move type|1000;5|Needs to move for at least a 1000 blocks by horse. 0=walk, 1=boat, 2=minecart, 3=pig, 4=pig in minecart, 5=horse|**Stats required**
|worldguard region|Player must be in a specific WorldGuard region|%name of region%|TestRegion|Needs to be in region 'TestRegion'|**WorldGuard required**|
|mcmmo skill level|Player needs to have at least x level in a certain skill|level;skill|100;mining|Needs to have level 100 in mining|**mcMMO required**|
|mcmmo power level|Players needs to have power level x (power level = accumulated skill level)|%power level%|100|Needs to have power level 100|**mcMMO required**
|permission|Player needs to have a specific permission|%permission%|some.random.permission|Needs to have permission 'some.random.permission'|
|fish caught|Player needs to catch at least x fish|%amount%|10|Needs to catch 10 fish|**Stats required**|
|items crafted|Player needs to craft at least x items|%amount%|1000|Needs to craft 1000 items|**Stats required**|
|times sheared|Player needs to shear x sheep|%amount%|2000|Needs to shear 2000 sheep|**Stats required**|
|essentials geoip location|Player needs to be in a specific (real world) location|%country%|Netherlands|Needs to be in the Netherlands|**Essentials GeoIP required**|
|in biome|Player needs to be in a specific biome|%name of biome%|RIVER|Needs to be in RIVER biome.| [Here](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/block/Biome.html)'s list of biomes.|
|food eaten|Player needs to eat specific kinds of food|amount;food type|10;BAKED_POTATO|Needs to eat 10 baked potatoes|Food type can be omitted. List of food types [here](https://github.com/Armarr/Autorank-2/wiki/Food-types).  **Stats required**|


## RESULTS


\\


**MORE TO COME**
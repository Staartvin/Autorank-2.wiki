You might have problems with Autorank. Fear not, though, we have a FAQ set up for you. 
This page has a list of frequently asked questions. Always search here before you post anything on the main page. 

Index:
* [https://github.com/Armarr/Autorank-2/wiki/Frequently-Asked-Questions#whenever-a-player-should-be-promoted-it-doesnt-but-it-does-perform-other-commands](Wrong commands performed)


***

### My config files are not loading!

This problem can sometime occur when you are using Linux OS. 
You'll have to manually add them. Here are the latest files:

* [AdvancedConfig.yml](https://github.com/Armarr/Autorank-2/blob/master/AdvancedConfig.yml)
* [SimpleConfig.yml](https://github.com/Armarr/Autorank-2/blob/master/SimpleConfig.yml)


### I get an error telling me that there is a invalid character somewhere!

See the 'My config files are not loading!' section. 



### Autorank is not automatically ranking up players!

Autorank has been tested and does work. If Autorank is not automatically ranking up players, you should take a look at your config. 
Most problems occur when a your config isn't set up correctly. Make sure everything is correctly capitalised. To be real sure: 
A link to the tutorial page is [here](https://github.com/Armarr/Autorank-2/wiki/Configuration-Tutorial). 



### I do not change rank after the conditions are met!

If you are not ranked up even though Autorank says so, there is probably a problem with your config files. They require precise setup and the group names are case-sensitive. Make sure everything is correctly set up.
If you are not sure whether you set it up correctly, you can check your console. Autorank will spew out messages when your config files are incorrect. 



### Autorank isn't creating my folder

See the 'My config files are not loading!' section. 



### Every command shows /ar [action] [playername]

**Autorank disables itself when there are problems found. You want to check your server.log if Autorank has found problems.**

You probably have an old version of Autorank. You can check it with /version Autorank. Download the latest version to resolve this issue.

You might also haven't setup linux file permissions correctly. Use chmod 777 to solve this.




### None of the commands are working!

**Autorank disables itself when there are problems found. You want to check your server.log if Autorank has found problems.**

You might also haven't setup linux file permissions correctly. Use chmod 777 to solve this.

 


### Whenever a player should be promoted, it doesn't but it DOES perform other commands

You have to config your files better. There is something wrong regarding the group names in the Autorank config and the permissions config. They are not that same. Example: When Autorank tries to put a player in the 'member' group but there is only a 'Member' group. This will cause errors as Autorank is case-sensitive.
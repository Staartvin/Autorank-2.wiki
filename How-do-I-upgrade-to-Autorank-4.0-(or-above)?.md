Since this wiki has just been updated and Autorank 4.0 has just been released, you probably want to know how to convert from your old version of Autorank 3.* to Autorank 4.0 (or above). It's important to note that **you can only update from Autorank 3.7 (and up) to Autorank 4.0 (and up). **

## How do I upgrade?
It's relatively simple. When you Autorank 4 for the first time, it will try to migrate data from your previous format to the new format. It will do this automatically and Autorank will tell you specifically what failed and what went successfully. Here's an example of what the console would look like if everything went according to plan.

![Everything went okay!](https://cdn.pbrd.co/images/rc0njBsTy.png)

## What do I do when something went wrong?
So something went wrong? No sweat! You can manually do the transfer as well. Here's how to do it:
- Shut down your server
- Move the **Data.yml** inside the /data folder and rename it to _Total_time.yml_
- Rename the **daily_time.yml**, **weekly_time.yml** and **monthly_time.yml** to _Daily_time.yml_, _Weekly_time.yml_ and _Monthly_time.yml_ respectively.
- Rename the **playerdata.yml** to _PlayerData.yml_.
- Delete the **Settings.yml**
- Restart your server

That's it! Now you're set for using Autorank 4.

## A last note
As of Autorank 4.0, it uses a **Paths.yml** file instead of an AdvancedConfig.yml and SimpleConfig.yml. You can remove these files if you'd like. 

## It is still not working!
When you're still stuck, you can contact me on Spigot or create a ticket on Github (better option) to get customized support.
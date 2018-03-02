## How to install Autorank?

* Download the [Autorank](https://www.spigotmc.org/resources/autorank.3239/updates) file and [PluginLibrary](https://www.spigotmc.org/resources/plugin-library.17645/updates) file.
* Put the _Autorank.jar_ and _PluginLibrary.jar_ into your _plugins_ directory for the server
* Run the server once to generate the necessary files
* Stop the server to alter configuration files
* Start the server once you're done with editing the files!
* Enjoy Autorank!

## Database Configuration

### Database: data.yml
If you do not have a MySQL database, storage should automatically be set for data.yml and you may skip this step.

### Database: MySQL
**Please remember that you can use MySQL or data.yml, but not both at the same time.**
- Navigate to "settings.yml"
- Configure the settings for your MySQL database
- See also [MySQL setup](https://github.com/dutchy1001/Autorank-2/wiki/MySQL-setup)

### Debug mode
Sometimes, you need to enable debug mode so that a developer of Autorank can understand what's going on.
How do you turn it on, though?

Open the settings.yml and add a new line called '**use debug: true**' (without the quotation marks).
That's basically it. Simple Susan!
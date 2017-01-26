## The Basics
Autorank normally stores data of a player on a local file. Therefore, if you have multiple servers all running Autorank, each server will have local data files. Now let's say you have multiple servers where it doesn't matter what server the player plays on, he will always accumulate time. That's actually possible with Autorank!

## How do I set that up?

For that, you'll need to connect each Autorank instance to the same MySQL database. 
MySQL is a highly efficient and popular database across the world. It is used for many plugins on many servers. That's why Autorank chose to support MySQL as well. 

I made sure that the setup for MySQL is extremely easy. 
To enable MySQL, you have to look into your **Settings.yml**. There is a section called 'sql'.

It hopefully looks like this:

```YAML
sql:
    enabled: false
    hostname: localhost:3306
    username: root
    password: ''
    database: minecraft
    table: autorank
```

To enable MySQL, you'll have to put **enabled** to **true**.

Your hostname is the hostname (with port) of your MySQL database provider.
Fill in your username and password so Autorank can connect to your MySQL database. ( _Your password or username are never stored. You don't have to be afraid of account theft._ )
Make sure you have a database and enter it into the **database** field.
Lastly, enter a table name. This table doesn't have to exist. It will be created by Autorank automatically.

That's all there is to it. You configured MySQL! You will have to do that for each server you run Autorank on. 

## A final note
On the last note, you will want to run **/ar sync** on every server you run Autorank on. As you've probably run Autorank for a bit, it will have accumulated some local data. That command is used to put the local data to your MySQL database. You will need to run this command on every server you run Autorank on.

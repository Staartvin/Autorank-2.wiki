The Paths.yml file is the most important file of Autorank. This file is used to define what paths (duh) you want to provide to your players. Since it is a YML, you should familiarize yourself with the [YAML format](http://docs.ansible.com/ansible/YAMLSyntax.html). Many errors arise if you do not stick to this format. 

Without further ado, let's get started!

# The Basics

As you probably know, Autorank works with paths. Each path has prerequisites, requirements, and results. Players can choose paths they like. However, a player can only 'choose' a path if he meets the prerequisites. When that's the case, the player choice will be 'locked in' and he will be able to complete the next stage of the path. It is important to know that Autorank only allows **players to have one active path** at all times. Once a player has chosen an active path, he will need to meet the requirements to get the results. 

Think of the marathon server example; we could make a path that rewards players based on the number of kilometers they have walked. However, we only want to reward players if they are in a group called 'Participants' (think of this like registering for a marathon). This path can easily be modelled by Autorank. You create a path, let's say 'Run a marathon' that has one prerequisite, namely that a player is in the _Participants_ rank. Next, we add a requirement: a player has to walk for a total of 42 kilometers (about the length of a marathon). Lastly, we add a result: they will be rewarded with some money!

Now, just to refreshen your mind, here's a general overview of the Autorank path system:
![How does Autorank work?](https://cdn.pbrd.co/images/oOVoNvZII.png)

# The Implementation
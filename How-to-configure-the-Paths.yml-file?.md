The Paths.yml file is the most important file of Autorank. This file is used to define what paths (duh) you want to provide to your players. Since it is a YML, you should familiarize yourself with the [YAML format](http://docs.ansible.com/ansible/YAMLSyntax.html). Many errors arise if you do not stick to this format. 

Without further ado, let's get started!

# The Basics

As you probably know, Autorank works with paths. Each path has prerequisites, requirements, and results. Players can choose paths they like. However, a player can only 'choose' a path if he meets the prerequisites. When that's the case, the player choice will be 'locked in' and he will be able to complete the next stage of the path. It is important to know that Autorank only allows **players to have one active path** at all times. Once a player has chosen an active path, he will need to meet the requirements to get the results. 

Think of the marathon server example; we could make a path that rewards players based on the number of kilometers they have walked. However, we only want to reward players if they are in a group called 'Participants' (think of this like registering for a marathon). This path can easily be modelled by Autorank. You create a path, let's say 'Run a marathon' that has one prerequisite, namely that a player is in the _Participants_ rank. Next, we add a requirement: a player has to walk for a total of 42 kilometers (about the length of a marathon). Lastly, we add a result: they will be rewarded with some money!

If you still can't follow, maybe [this explanation](https://github.com/Armarr/Autorank-2/wiki/How-does-Autorank-work%3F) will help!

Now, just to refreshen your mind, here's a general overview of the Autorank path system:
![How does Autorank work?](https://cdn.pbrd.co/images/oOVoNvZII.png)

# The Implementation
Okay, so now that we've got the basics down, let's dive right into the action; how do we put this great idea (of a marathon) into an actual implementation? That's where the Paths.yml file comes into action. Instead of dragging you through a process of slowly learning the syntax, I'll provide an example of how we can put the marathon idea (see example above) into text:

```YAML
Running a marathon:
    prerequisites:
        in group: Participants
    requirements:
        blocks moved: 1000;0
    results:
        money: 10000
```

Read through the example and see if you can understand it. Does it make sense? I feel as if it almost reads a bit like English! You can see that we defined a new path called 'Running a marathon'. It has one prerequisite, namely 'in group'. Pretty self-explanatory. Next up we have the 'blocks moved' requirement. It looks okay, but what does the ';0' behind the '1000' mean? 

Autorank is pretty smart! It tracks many different types of movement, not only walking. In this case, the zero represents a type of movement; namely walking. You can use 1 (for moving with a boat), 2 (riding in a minecart), 3 (moving with a pig), etc. For _**a list of requirements and a detailed explanation**_, look at [this page](https://github.com/Armarr/Autorank-2/wiki/Requirements-&-Results).
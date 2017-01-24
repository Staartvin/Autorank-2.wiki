The Paths.yml file is the most important file of Autorank. This file is used to define what paths (duh) you want to provide to your players. Since it is a YML, you should familiarize yourself with the [YAML format](http://docs.ansible.com/ansible/YAMLSyntax.html). Many errors arise if you do not stick to this format. 


If you want to skip ahead to any of the chapters, here's a neat list:
- [The Basics](https://github.com/Armarr/Autorank-2/wiki/How-to-configure-the-Paths.yml-file%3F#the-basics)
- [Implementation](https://github.com/Armarr/Autorank-2/wiki/How-to-configure-the-Paths.yml-file%3F#implementation)
    - [List of requirements and results](https://github.com/Armarr/Autorank-2/wiki/Requirements-&-Results)
- [Improvements](https://github.com/Armarr/Autorank-2/wiki/How-to-configure-the-Paths.yml-file%3F#improvements)
    - [Multiple requirements / prerequisites / results](https://github.com/Armarr/Autorank-2/wiki/How-to-configure-the-Paths.yml-file%3F#multiple-prerequisitesrequirements)
    - [Running results when choosing a path](https://github.com/Armarr/Autorank-2/wiki/How-to-configure-the-Paths.yml-file%3F#running-results-when-choosing-a-path)
    - [Adding a display name to a path](https://github.com/Armarr/Autorank-2/wiki/How-to-configure-the-Paths.yml-file%3F#adding-a-display-name-to-a-path)

Without further ado, let's get started!

# The Basics

As you probably know, Autorank works with paths. Each path has prerequisites, requirements, and results. Players can choose paths they like. However, a player can only 'choose' a path if he meets the prerequisites. When that's the case, the player choice will be 'locked in' and he will be able to complete the next stage of the path. It is important to know that Autorank only allows **players to have one active path** at all times. Once a player has chosen an active path, he will need to meet the requirements to get the results. 

Think of the marathon server example; we could make a path that rewards players based on the number of kilometers they have walked. However, we only want to reward players if they are in a group called 'Participants' (think of this like registering for a marathon). This path can easily be modelled by Autorank. You create a path, let's say 'Run a marathon' that has one prerequisite, namely that a player is in the _Participants_ rank. Next, we add a requirement: a player has to walk for a total of 42 kilometers (about the length of a marathon). Lastly, we add a result: they will be rewarded with some money!

If you still can't follow, maybe [this explanation](https://github.com/Armarr/Autorank-2/wiki/How-does-Autorank-work%3F) will help!

Now, just to refreshen your mind, here's a general overview of the Autorank path system:
![How does Autorank work?](https://cdn.pbrd.co/images/oOVoNvZII.png)

# Implementation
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

# Improvements
#### Multiple prerequisites/requirements
It's nice to learn the basics and then implement a real-life model, but by now you only learned the very basics. Autorank is very powerful if you know how to use it properly! Let's extend our current model of a marathon path to include a sign-up fee. It would look more or less like this:

```YAML
Running a marathon:
    prerequisites:
        in group: Participants
        money: 100
    requirements:
        blocks moved: 1000;0
    results:
        money: 10000
```

As you can see, it's quite easy to add new prerequisites. This works in this same way for requirements and results! To choose the 'Running a marathon' path, players need to be in the _Participants_ rank and they should have at least 100 money (any valuta). However, currently, Autorank only **checks** if you have 100 money, but it does not subtract from the player's balance! Read on to fix this issue.

#### Running results when choosing a path
So let's remove some money from the player's balance and also give him a nice welcome message:

```YAML
Running a marathon:
    prerequisites:
        in group: Participants
        money: 100
    upon choosing:
        command: 'eco take &p 100'
        message: 'You are now participating in a marathon!'
    requirements:
        blocks moved: 1000;0
    results:
        money: 10000
```

I added a new section called 'upon choosing': think of this as the results that are performed when a player chooses for a path with **/ar choose <pathname>**. You can use the same results as in the 'results' section. Hence, I added a 'command' result that performs a command. The _&p_ parameter can be used to specify the player's name (the one that is choosing the path).

#### Adding a display name to a path

We've made some nice changes, but it's still fairly inconvenient to type **/ar choose Running a marathon** to choose the path. Luckily, Autorank has a nice trick up its sleeve; you can specify a display name for a path. When a display name is specified, Autorank will display that name instead of the 'internal name'. Here's an example where I added a display name:

```YAML
Running a marathon:
    prerequisites:
        in group: Participants
        money: 100
    upon choosing:
        command: 'eco take &p 100'
        message: 'You are now participating in a marathon!'
    requirements:
        blocks moved: 1000;0
    results:
        money: 10000
    options:
        display name: 'Marathon'
```

A player can now perform **/ar choose marathon** to choose this path!


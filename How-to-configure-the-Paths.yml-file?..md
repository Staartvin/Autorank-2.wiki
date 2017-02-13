Running a marathon:
    prerequisites:
        in group: 
            value: Participants
        money: 
            value: 100
        mcmmo skill level: 
            value: 20;acrobatics
            options:
                optional: true
                auto complete: false
        mcmmo skill level 2: 
            value: 10;alchemy
    upon choosing:
        command: 
            value: "eco take &p 100"
        message: 
            value: "You are now participating in a marathon!"
    requirements:
        blocks moved: 
            value: 1000;0
            options:
                auto complete: false
    results:
        money: 
            value: 10000
    options:
        display name: "Marathon"
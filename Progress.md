# Progress

This section covers general thoughts, ideas, and TODOs that are so heavily WIP that they don't deserve their own page, or they don't fit into an existing section. This is something of a catch all and is rapidly changed / deleted.


## General UI

- preferences for what messages show
- Possible CLI Tools
    - [Clink](http://mridgers.github.io/clink/)
    - [Picocli](https://github.com/remkop/picocli)
    - [JLine](https://jline.github.io/)


Bash completion
- https://iridakos.com/tutorials/2018/03/01/bash-programmable-completion-tutorial.html
- Dynamic complete?
- Could be seperate from main app

#### Misc

- Casting gauntlets that let you insert a gem/artifact for better casting.
- Staves give you more range to your attacks
- Leveling up gives more range?
- cast command - pass args from all groups other than targets (take args after targets if they are there)
- Create a data test for spell costs to narrow in on a good formula

On Burn listener
- Triggers on take burn damage
- % chance (based on burn strength?
- Add another burn condition for duration 3, 1 less strength than current effect
- Reciever is either current or neighbor body part
- Receiever must be flamable tage + has firehealth left
- Fire burns on single body parts, can spread etc? Tinder box does just 1 body part, 1 point of damage, but can spread
- Tinder box should not be stronger/burn longer than basic cast fire spell? 

### Other

add stat categories?




#### Command ideas
- Search - skill based, finds scope that's hidden
- Look (examine) object for its description
- Sheath / unsheath command?
- Hold Command?
- Emotive actions (dance, smile, frown) that contextually affect npc relationships
- deposit spell command

F flag forces without confirmation
S flag does silent

some commands can be discovered just by saying the name
unlocked commands are saved at the game level so multiple characters can use them

## Bugs

Args test for returning the two empty lists - make sure it ends up just being one empty list


## Misc / Unsorted

Don't do weather updates for body parts (location.changeWeatherIfEnoughTimeHasPassed)
- maybe default to no weather, otherwise use weather tags etc?

move place from give command to drop command, allow place on / drop at to set something at a specific location

sell command 
- sell x for y
- buy x for y

npc evaluates whether they will make the deal

targets have gravityParent. If that target is removed from scope, the evaluate a fall
- fall - lower z until collide with other
- collide - use size and location, iterate through other targets

AI doesn't seem to be working for enemy in battle: not making a choice / attacking player
validate that trigger events (quest, ai etc) are listening for real events

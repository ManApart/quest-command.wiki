# Commands

Below is the generated manual for all commands in the game. 
- Names in brackets are params. EX: 'Travel \<location>' should be typed as 'Travel Kanbara'" 
- Words that start with a * are optional
- Commands that end with X are not yet implemented

## Command List

### Character

Command | Aliases | Details <img width=1000/>
 --- | --- | ---  
 Quest | Quest<br/>Quests<br/>Journal<br/>Q | &nbsp;&nbsp;&nbsp;&nbsp;View your active and completed Quests. <br/> <br/>`Quest active` - View active Quests.<br/>`Quest all` - View all quests.<br/>`Quest <quest>` - View entries for a specific quest.
 Rest | Rest<br/>Sleep<br/>Camp<br/>rs | &nbsp;&nbsp;&nbsp;&nbsp;Rest and regain your stamina. <br/> <br/>`Rest` - Rest for an hour.<br/>`Rest <duration>` - Rest for a set amount of time.
 Status | Status<br/>Info<br/>stats<br/>stat | &nbsp;&nbsp;&nbsp;&nbsp;Get information about your or something else's status <br/> <br/>`Status` - Get your current status<br/>`Status <target>` - Get the status of a target.

### Combat

Command | Aliases | Details <img width=1000/>
 --- | --- | ---  
 Block | Block | &nbsp;&nbsp;&nbsp;&nbsp;Attempt to block a blow. <br/> <br/>`Block <direction> with <hand>` - Attempt to block a direction with the item in your left/right hand. (Only works in battle).<br/>	You stop blocking next time you choose an action.
 Cast | Cast<br/>word<br/>c | &nbsp;&nbsp;&nbsp;&nbsp;Speak a word of power. <br/> <br/>`word list` - list known words.<br/>`word <word>` - view the manual for that word.<br/>`cast <word> <word args> on *<target>` - cast a spell with specific arguments on a target<br/>    Simple Example:<br/>`Cast shard 5 on bandit` - This would cast an ice shard with 5 points of damage at a random body part of the bandit.<br/>    Complicated Example:<br/>`Cast shard 5 on left arm chest of bandit and head of rat` - This would cast an ice shard with five damage at the left arm of the bandit, another at the bandit's chest, and a third at the head of the rat."<br/>        
 Chop, Slash, Stab | Attack<br/>chop<br/>ch<br/>crush<br/>cr<br/>slash<br/>sl<br/>stab<br/>sb | &nbsp;&nbsp;&nbsp;&nbsp;Chop/Stab/Slash/Crush the target <br/> <br/>`<attack> <target>` - Chop, crush, slash, or stab the target with the item in your right hand<br/>`<attack> <target> with <hand>` - Attack the target with the item in your left/right hand<br/>`<attack> <part> of <target>` - Attack the target, aiming for a specific body part<br/>`<attack> <target> with <item>` - Attack the target with the item in your left/right hand<br/>	Attacking a target damages it based on the chop/stab/slash damage of the item you're holding in that hand, or the damage you do if empty handed
 Dodge | Dodge | &nbsp;&nbsp;&nbsp;&nbsp;Attempt to dodge a blow. <br/> <br/>`Dodge <direction> *<distance>` - Attempt to dodge a blow. Uses more stamina, but is faster than just moving.

### Crafting

Command | Aliases | Details <img width=1000/>
 --- | --- | ---  
 Cook | Cook<br/>Bake | &nbsp;&nbsp;&nbsp;&nbsp;Cook food <br/> <br/>`Cook <ingredient>, <ingredient2> on <range>` - Cook one or more ingredients on a range.
 Craft | Craft<br/>Make<br/>Build | &nbsp;&nbsp;&nbsp;&nbsp;Craft a recipe you know <br/> <br/>`Craft <Recipe>` - Craft a recipe.
 Recipe | Recipe<br/>Recipes | &nbsp;&nbsp;&nbsp;&nbsp;View your recipes <br/> <br/>`Recipe all` - View the Recipes that you know.<br/>`Recipe <Recipe>` - View the details of a recipe.

### Debugging

Command | Aliases | Details <img width=1000/>
 --- | --- | ---  
 History | History | History: <br/>&nbsp;&nbsp;&nbsp;&nbsp;View the chat history. <br/> <br/>`History` - View the recent chat history.<br/>`History <number>` - View \<number> lines of chat history X<br/>`History responses` - View both commands and responses X
 Time | Time<br/>tm | &nbsp;&nbsp;&nbsp;&nbsp;View the current time. <br/> <br/>`Time` - View the current time.
 debug | debug<br/>db | Debug: <br/>&nbsp;&nbsp;&nbsp;&nbsp;Change various settings for testing/cheating. <br/> <br/>`Debug` - Toggle various debug settings all on or off at once.<br/>`Debug list` - View the gamestate's properties.<br/>`Debug lvlreq <on/off>` - Toggle the requirement for skills/spells to have a specific level.<br/>`Debug statchanges <on/off>` - Toggle whether stats (stamina, focus, health, etc) can be depleted.<br/>`Debug random <on/off>` - Toggle random chances always succeeding.<br/>`Debug displayupdates <on/off>` - Toggle inline updating display messages (for things like progress bars).<br/>`Debug stat <stat name> <desired level> on *<target>` - Set a stat to the desired level.<br/>`Debug prop <prop name> <desired level> on *<target>` - Set a property to the desired level.<br/>`Debug tag *<remove> <tag name> on *<target>` - Add (or remove) a tag.<br/>`Debug weather <weather name>` - Set weather in current location to the given weather, if it exists.

### Explore

Command | Aliases | Details <img width=1000/>
 --- | --- | ---  
 Examine | Examine<br/>Exa<br/>cat | &nbsp;&nbsp;&nbsp;&nbsp;Examine your surroundings in detail. <br/> <br/>`Examine all` - Look more closely at your surroundings. Gives more detailed information than look, based on how perceptive you are.<br/>`Examine <target>` - Look closely at a specific target.
 Look | Look<br/>ls | &nbsp;&nbsp;&nbsp;&nbsp;Observe your surroundings. <br/> <br/>`Look all` - View the objects you can interact with.<br/>`Look <target>` - Look at a specific target.
 Map | Map<br/>m | &nbsp;&nbsp;&nbsp;&nbsp;Get information on your current and other locations. <br/> <br/>`Map *<location>` - List your current location (or given location) and the surrounding areas.<br/>`Map *depth` - List neighbors to \<depth> levels away from the location.

### Interact

Command | Aliases | Details <img width=1000/>
 --- | --- | ---  
 Eat | Eat | &nbsp;&nbsp;&nbsp;&nbsp;Eat an item <br/> <br/>`Eat <item>` - Eat an item
 Nothing | Nothing<br/>Wait<br/>nn | Nothing<br/>&nbsp;&nbsp;&nbsp;&nbsp;Like resting, but less useful.<br/>&nbsp;&nbsp;&nbsp;&nbsp;Nothing \<duration> - Do nothing for a set amount of time. <br/> <br/>`Nothing` - Do Nothing.
 Speak | Speak<br/>spk<br/>talk | &nbsp;&nbsp;&nbsp;&nbsp;Start a conversation with someone. <br/> <br/>`Speak with <target>` - Start a conversation with someone.<br/>	To stop talking, type 'goodbye' or 'exit'.<br/>	To ask a question, end your statement with '?'.<br/>	Ex: 'Where you are?'.<br/>	Available question types: [Statement, How, What, When, Where, Why, Will]<br/>	Available verbs: [Be]
 Use | Use<br/>u<br/>Read | &nbsp;&nbsp;&nbsp;&nbsp;Use an item or your surroundings <br/> <br/>`Use <item>` - Interact with an item or target<br/>`Use <item> on <target>` - Use an item on a target.

### Inventory

Command | Aliases | Details <img width=1000/>
 --- | --- | ---  
 Bag | Bag<br/>b<br/>backpack | &nbsp;&nbsp;&nbsp;&nbsp;View and manage your inventory. <br/> <br/>`Bag` - list items in your inventory.<br/>`Bag <target>` - list items in the target's inventory, if possible.
 Drop | Drop<br/>Place | &nbsp;&nbsp;&nbsp;&nbsp;Drop an item from your inventory onto the ground. <br/> <br/>`Drop <item>` - Drop an item an item from your inventory.<br/>`Place <item> at <vector>` - Place the item at a specific place.
 Equip | Equip | &nbsp;&nbsp;&nbsp;&nbsp;Equip an item from your inventory <br/> <br/>`Equip <item>` - Equip an item<br/>`Equip <item> to <body part>` - Equip an item to a specific body part (ex: left hand). X<br/>`Equip <item> to <body part> f` - Equip an item even if that means unequipping what's already equipped there. X
 Equipped | Equipped | &nbsp;&nbsp;&nbsp;&nbsp;View what you currently have equipped <br/> <br/>`Equipped` - View what you currently have equipped
 Put | Put<br/>Give | &nbsp;&nbsp;&nbsp;&nbsp;Put an item from your inventory into another container. <br/> <br/>`Put <item> in <target>` - Place an item from your inventory into another container.
 Take | Take<br/>pickup<br/>p<br/>get<br/>add<br/>grab | &nbsp;&nbsp;&nbsp;&nbsp;Add an item to your inventory. <br/> <br/>`Take <item>` - take an item.<br/>`Take <item> from <target>` - take item from target's inventory, if possible.
 UnEquip | UnEquip | &nbsp;&nbsp;&nbsp;&nbsp;UnEquip an item you're wearing <br/> <br/>`UnEquip <item>` - UnEquip an item<br/>`UnEquip <body part>` - UnEquip any items worn on a specific body part (ex: left hand) X

### System

Command | Aliases | Details <img width=1000/>
 --- | --- | ---  
 Alias | Alias<br/>al | &nbsp;&nbsp;&nbsp;&nbsp;Manage shortcuts for commands. <br/> <br/>`Alias` - list existing aliases.<br/>`Alias create <word> <meaning>` - from now on typing \<word> will be the same as typing \<meaning>.<br/>`Alias delete <word>` - remove that alias.<br/>	Hint: When creating a command you can use a single & to pipe multiple commands together. The single & will be replaced by && when the command is used.
 Be | Be<br/>Play | &nbsp;&nbsp;&nbsp;&nbsp;Be a different character that you have unlocked. <br/> <br/>`Be ls` - List characters in the current game<br/>`Be <name>` - Play as a specific character.
 Commands | Commands | Commands: <br/>&nbsp;&nbsp;&nbsp;&nbsp;Commands \<Group> \<Command> - Execute a command. <br/> Commands: <br/>`Commands <Group> <Command>` - Execute a command.
 Exit | Exit<br/>Quit<br/>qqq | &nbsp;&nbsp;&nbsp;&nbsp;Exit the program. <br/> <br/>`Exit` - Exit the program.
 Help | Help<br/>h | &nbsp;&nbsp;&nbsp;&nbsp;Names in brackets are params. EX: 'Travel \<location>' should be typed as 'Travel Kanbara'<br/>&nbsp;&nbsp;&nbsp;&nbsp;Words that start with a * are optional<br/>&nbsp;&nbsp;&nbsp;&nbsp;Commands that end with X are not yet implemented <br/> Help: <br/>`Help All` - Return general help<br/>`Help Commands` - Return a list of other types of commands that can be called.<br/>`Help Commands extended` - Return a list of commands and all their aliases.<br/>`Help <Command Group>` - Return the list of commands within a group of commands<br/>`Help <Command>` - Return the manual for that command<br/>Notes:<br/>	Names in brackets are params. EX: 'Travel <location>' should be typed as 'Travel Kanbara'<br/>	Words that start with a * are optional<br/>	Commands that end with X are not yet implemented
 Load | Load<br/>lo | &nbsp;&nbsp;&nbsp;&nbsp;Load your game. <br/> <br/>`Load` - Load your game.<br/>`Load ls` - List games (which contain a world and character saves)<br/>`Load <name>` - Load a game (which contains a world and character saves).
 New | New<br/>ng | &nbsp;&nbsp;&nbsp;&nbsp;Create a new game. <br/> <br/>`New <name>` - Create a new game with a specific name
 Redo | Redo<br/>Repeat<br/>r | &nbsp;&nbsp;&nbsp;&nbsp;Redo your last command. <br/> Redo:<br/>	Redo your last command.
 Save | Save<br/>sa | &nbsp;&nbsp;&nbsp;&nbsp;Save your game. <br/> <br/>`Save` - Save your game<br/>`Save <name>` - Save with a specific save name. X

### Traveling

Command | Aliases | Details <img width=1000/>
 --- | --- | ---  
 Approach | Approach<br/>forward<br/>advance<br/>app | &nbsp;&nbsp;&nbsp;&nbsp;Move closer to the target. <br/> <br/>`Approach <target>` - Move to the target.<br/>`Approach <target> by <amount>` - Move closer to the target by a certain amount.
 Climb | Climb<br/>cl<br/>scale<br/>descend | &nbsp;&nbsp;&nbsp;&nbsp;Climb over obstacles <br/> <br/>`Climb <part> of <target>` - Climb (onto) the target<br/>`Climb <direction>` - Continue climbing in \<direction><br/>`Climb to <part>` - Climb to \<part><br/>`Climb s` - The s flag silences travel, meaning a minimum amount of output
 Direction | Direction<br/>NORTH<br/>n<br/>SOUTH<br/>s<br/>WEST<br/>w<br/>EAST<br/>e<br/>NORTH_WEST<br/>nw<br/>NORTH_EAST<br/>ne<br/>SOUTH_WEST<br/>sw<br/>SOUTH_EAST<br/>se<br/>ABOVE<br/>a<br/>BELOW<br/>d<br/>NONE<br/>none | &nbsp;&nbsp;&nbsp;&nbsp;Move to the nearest location in the specified direction. <br/> <br/>`<direction>` - Start moving to the nearest location in that direction, if it exists.<br/>`<direction> s` - The s flag silences travel, meaning a minimum amount of output
 Dismount | Dismount<br/>dis | &nbsp;&nbsp;&nbsp;&nbsp;Stop climbing (only at top or bottom of obstacle) <br/> <br/>`Dismount` - Stop climbing (only at top or bottom of obstacle)
 Jump | Jump<br/>j | &nbsp;&nbsp;&nbsp;&nbsp;Jump over obstacles or down to a lower area. <br/> <br/>`Jump <obstacle>` - Jump over an obstacle. X<br/>`Jump` - Jump down to the location below, possibly taking damage.
 Move | Move<br/>mv<br/>walk<br/>run | &nbsp;&nbsp;&nbsp;&nbsp;Move within locations. <br/> <br/>`Move to 0,1,0` - Move to a specific place within a location.<br/>`Move to <target>` - Move to a target within a location.<br/>`Move <distance> towards <direction>` - Move a set distance in a direction.
 Retreat | Retreat<br/>backward<br/>back | &nbsp;&nbsp;&nbsp;&nbsp;Move further from the target. <br/> <br/>`Retreat from <target>` - Move away from the target.<br/>`Retreat from <target> by <amount>` - Move away from the target by the amount.
 Route | Route<br/>rr | &nbsp;&nbsp;&nbsp;&nbsp;View your current Route. <br/> <br/>`Route` - View your current route.<br/>`Route *<location>` - Find a route to \<location>.<br/>	Routes are used with the Move command.
 Travel | Travel<br/>t<br/>go<br/>cd | &nbsp;&nbsp;&nbsp;&nbsp;Travel to different locations. <br/> <br/>`Travel to <location>` - Start traveling to a location, if a route can be found.<br/>`Travel` - Continue traveling to a goal location.<br/>`Travel s` - The s flag silences travel, meaning a minimum amount of output<br/>	To view a route, see the Route command

# Commands

Below is the generated manual for all commands in the game. 
- Names in brackets are params. EX: 'Travel \<location>' should be typed as 'Travel Kanbara'" 
- Words that start with a * are optional
- Commands that end with X are not yet implemented

## Command List

### Character

Command | Aliases | Details <img width=1000/>
 --- | --- | ---  
 Quest | Quest<br/>Quests<br/>Journal<br/>Q | View your active and completed Quests. <br/> <br/>`Quest active` - View active Quests.<br/>`Quest all` - View all quests.<br/>`Quest <quest>` - View entries for a specific quest.
 Rest | Rest<br/>Sleep<br/>Camp<br/>rs | Rest and regain your stamina. <br/> <br/>`Rest` - Rest for an hour.<br/>`Rest <duration>` - Rest for a set amount of time.
 Status | Status<br/>Info<br/>stats<br/>stat | Get information about your or something else's status <br/> <br/>`Status` - Get your current status<br/>`Status <thing>` - Get the status of a thing.

### Combat

Command | Aliases | Details <img width=1000/>
 --- | --- | ---  
 Block | Block | Attempt to block a blow. <br/> <br/>`Block <part> with <hand>` - Attempt to block a direction with the item in your left/right hand. (Only works in battle).<br/>`Block <part1>,<part2>` - Block multiple parts. The more parts blocked the lower chance you have of blocking<br/>	You stop blocking next time you choose an action.
 Cast | Cast<br/>word<br/>c | Speak a word of power. <br/> <br/>`cast <word> <word args> on *<thing>` - cast a spell with specific arguments on a thing<br/>    Simple Example:<br/>`Cast shard 5 on bandit` - This would cast an ice shard with 5 points of damage at a random body part of the bandit.<br/>    Complicated Example:<br/>`Cast shard 5 on left arm chest of bandit and head of rat` - This would cast an ice shard with five damage at the left arm of the bandit, another at the bandit's chest, and a third at the head of the rat.
 Chop, Slash, Stab | Attack<br/>chop<br/>ch<br/>crush<br/>cr<br/>slash<br/>sl<br/>stab<br/>sb | Chop/Stab/Slash/Crush the thing <br/> <br/>`<attack> <thing>` - Chop, crush, slash, or stab the thing with the item in your right hand<br/>`<attack> <thing> with <hand>` - Attack the thing with the item in your left/right hand<br/>`<attack> <part> of <thing>` - Attack the thing, aiming for a specific body part<br/>`<attack> <thing> with <item>` - Attack the thing with the item in your left/right hand<br/>	Attacking a thing damages it based on the chop/stab/slash damage of the item you're holding in that hand, or the damage you do if empty handed
 Dodge | Dodge | Attempt to dodge a blow. <br/> <br/>`Dodge <direction> *<distance>` - Attempt to dodge a blow. Uses more stamina, but is faster than just moving.
 Word | Word | Consider words of power. <br/> <br/>`word list` - list known words.<br/>`word <word>` - view the manual for that word.<br/>

### Crafting

Command | Aliases | Details <img width=1000/>
 --- | --- | ---  
 Cook | Cook<br/>Bake | Cook food <br/> <br/>`Cook <ingredient>, <ingredient2> on <range>` - Cook one or more ingredients on a range.
 Craft | Craft<br/>Make<br/>Build | Craft a recipe you know <br/> <br/>`Craft <Recipe>` - Craft a recipe.
 Recipe | Recipe<br/>Recipes | View your recipes <br/> <br/>`Recipe all` - View the Recipes that you know.<br/>`Recipe <Recipe>` - View the details of a recipe.

### Debugging

Command | Aliases | Details <img width=1000/>
 --- | --- | ---  
 Debug | Debug<br/>db | Change various settings for testing/cheating. <br/> <br/>`Debug` - Toggle various debug settings all on or off at once.<br/>`Debug list` - View the gamestate's properties.<br/>`Debug options` - View the options you can toggle directly<br/>`Debug lvlreq <on/off>` - Toggle the requirement for skills/spells to have a specific level.<br/>`Debug statchanges <on/off>` - Toggle whether stats (stamina, focus, health, etc) can be depleted.<br/>`Debug random <on/off>` - Toggle random chances always succeeding.<br/>`Debug map <on/off>` - Toggle showing all or just discovered map locations.<br/>`Debug clarity <on/off>` - Toggle total clarity on or off. Total clarity skips perception checks<br/>`Debug displayupdates <on/off>` - Toggle inline updating display messages (for things like progress bars).<br/>`Debug stat <stat name> <desired level> on *<thing>` - Set a stat to the desired level.<br/>`Debug prop <prop name> <desired level> on *<thing>` - Set a property to the desired level.<br/>`Debug tag *<remove> <tag name> on *<thing>` - Add (or remove) a tag.<br/>`Debug weather <weather name>` - Set weather in current location to the given weather, if it exists.<br/>`Debug verbose <on/off>` - Toggle all the verbose settings on or off<br/>
 History | History | View the chat history. <br/> <br/>`History` - View the recent chat history.<br/>`History <number>` - View \<number> lines of chat history<br/>`History responses` - View both commands and responses
 Time | Time<br/>tm | View the current time. <br/> <br/>`Time` - View the current time.

### Explore

Command | Aliases | Details <img width=1000/>
 --- | --- | ---  
 Compass | Compass<br/>co | View the general direction toward your goal. <br/> <br/>`Compass` - View the general direction toward your goal.<br/>`Compass <location> *depth` - Set your compass goal, optionally passing a search depth.
 Examine | Examine<br/>Exa<br/>cat<br/>describe | Examine your surroundings in detail. <br/> <br/>`Examine all` - Look more closely at your surroundings. Gives more detailed information than look, based on how perceptive you are.<br/>`Examine <thingAim>` - Look closely at a specific thing.<br/>`Examine body of <thing>` - Look closely at the body of a thing.<br/>`Examine mind of <thing>` - Ponder the thought of a creature. This requires the utmost perception and wisdom.<br/>`Examine hand of player` - Look closely at the player's right hand.<br/>
 Listen | Listen<br/>lst | Listen to your surroundings. <br/> <br/>`Listen` - Listen to the sound around you.<br/>
 Look | Look<br/>ls | Observe your surroundings. <br/> <br/>`Look all` - View the objects you can interact with.<br/>`Look <thingAim>` - Look at a specific thing.<br/>`Look body of <thing>` - Look at the body of a thing.<br/>`Look hand of player` - Look at the player's right hand.
 Map | Map<br/>m | Get information on your current and other locations. <br/> <br/>`Map *<location>` - List your current location (or given location) and the surrounding areas.<br/>`Map *depth` - List neighbors to \<depth> levels away from the location.

### Interact

Command | Aliases | Details <img width=1000/>
 --- | --- | ---  
 Eat | Eat | Eat an item <br/> <br/>`Eat <item>` - Eat an item
 Nothing | Nothing<br/>Wait<br/>nn | Nothing - Do Nothing. <br/> <br/>    Like resting, but less useful.<br/>`Nothing <duration>` - Do nothing for a set amount of time.
 Speak | Speak<br/>spk<br/>talk | Start a conversation with someone. <br/> <br/>`Speak with <thing>` - Start a conversation with someone.<br/>	To stop talking, type 'goodbye' or 'exit'.<br/>	To ask a question, end your statement with '?'.<br/>	Ex: 'Where you are?'.<br/>	Available question types:  [Statement, How, What, When, Where, Why, Will]<br/>	Available verbs:  [Be]
 Use | Use<br/>u<br/>Read | Use an item or your surroundings <br/> <br/>`Use <item>` - Interact with an item or thing<br/>`Use <item> on <thing>` - Use an item on a thing.

### Inventory

Command | Aliases | Details <img width=1000/>
 --- | --- | ---  
 Bag | Bag<br/>b<br/>backpack<br/>fit | View and manage your inventory. <br/> <br/>`Bag` - list items in your inventory.<br/>`Bag <thing>` - list items in the thing's inventory, if possible.<br/>`Fit <item>` - Will this item fit in your inventory?<br/>`Fit <item> in <taker>` - Will this item fit in taker's inventory?
 Drop | Drop<br/>Place | Drop an item from your inventory onto the ground. <br/> <br/>`Drop <item>` - Drop an item an item from your inventory.<br/>`Place <item> at <vector>` - Place the item at a specific place.
 Equip | Equip<br/>eq | Equip an item from your inventory. <br/> <br/>`Equip <item>` - Equip an item<br/>`Equip <item> on <body part>` - Equip an item to a specific body part (ex: left hand).<br/>`Equip <item> to <layer> on <body part>` - Equip an item to a specific layer on a body part (ex: to clothing on chest). Used in the case that you could equip something in either a clothing or armor slot<br/>`Equip <item> on <body part> f` - Equip an item even if that means unequipping what's already equipped there.
 Equipped | Equipped<br/>eqd | View what you currently have equipped <br/> <br/>`Equipped` - View what you currently have equipped<br/>`Equipped <target>` - View what \<target> currently has equipped<br/>
 Hold | Hold<br/>Grab | Hold an item. <br/> <br/>`Hold <item>` - Hold an item in an open hand.<br/>`Hold <item> in <hand>` - Hold an item in a specific hand.<br/>    To hold an item it must be small enough and your hand must be free.<br/>
 Put | Put<br/>Give<br/>place<br/>store | Put an item from your inventory into another container. <br/> <br/>`Put <item> in <thing>` - Place an item from your inventory into another container.
 Take | Take<br/>pickup<br/>p<br/>get<br/>add | Add an item to your inventory. <br/> <br/>`Take <item>` - Take an item.<br/>`Take <item> from <thing>` - Take item from thing's inventory, if possible.<br/>`Take all from <thing>` - Take everything you can from thing's inventory, if possible.<br/>`Take <item> into <bag>` - Place an item into a specific pouch/bag in your inventory<br/>
 uq | uq | UnEquip an item you're wearing <br/> <br/>`UnEquip <item>` - UnEquip an item<br/>`UnEquip <body part>` - UnEquip any items worn on a specific body part (ex: left hand) X

### System

Command | Aliases | Details <img width=1000/>
 --- | --- | ---  
 Alias | Alias<br/>al | Manage shortcuts for commands. <br/> <br/>`Alias` - list existing aliases.<br/>`Alias create <word> <meaning>` - from now on typing \<word> will be the same as typing \<meaning>.<br/>`Alias delete <word>` - remove that alias.<br/>    Hint: When creating a command you can use a single & to pipe multiple commands together. The single & will be replaced by && when the command is used.<br/>
 Be | Be<br/>Play<br/>Who | Be a different character that you have unlocked. <br/> <br/>`Be ls` - List characters in the current game<br/>`Be <name>` - Play as a specific character.<br/>        Note that this doesn't work on servers. To change your server character disconnect and reconnect as that player<br/>
 Commands | Commands | Commands: <br/>Commands \<Group> \<Command> - Execute a command. <br/> Commands: <br/>`Commands <Group> <Command>` - Execute a command.
 Connect | Connect<br/>Connection | Connect to a remote server. <br/> <br/>`Connect` - View your current connection information.<br/>`Connect <playerName> <host> *<port>` - Connect to a given host and port. Defaults to localhost and 8080<br/>    If the playerName matches no players on the server, a new one will be created<br/>
 Create | Create | Create a new character <br/> <br/>`Create <name>` - Create a new character.
 Disconnect | Disconnect | Disconnect from a remote server. <br/> `Disconnect` - Disconnect from a remote server.
 Exit | Exit<br/>Quit<br/>qqq | Exit the program. <br/> <br/>`Exit` - Exit the program.
 Help | Help<br/>h | Help: <br/>Help All - Return general help<br/>Help Commands - Return a list of other types of commands that can be called.<br/>Help Commands extended - Return a list of commands and all their aliases.<br/>Help \<Command Group> - Return the list of commands within a group of commands<br/>Help \<Command> - Return the manual for that command<br/>Help version - View the current commit<br/>Notes:<br/>Names in brackets are params. EX: 'Travel \<location>' should be typed as 'Travel Kanbara'<br/>Words that start with a * are optional<br/>Commands that end with X are not yet implemented <br/> Help: <br/>`Help All` - Return general help<br/>`Help Commands` - Return a list of other types of commands that can be called.<br/>`Help Commands extended` - Return a list of commands and all their aliases.<br/>`Help <Command Group>` - Return the list of commands within a group of commands<br/>`Help <Command>` - Return the manual for that command<br/>`Help version` - View the current commit<br/>Notes:<br/>	Names in brackets are params. EX: 'Travel <location>' should be typed as 'Travel Kanbara'<br/>	Words that start with a * are optional<br/>	Commands that end with X are not yet implemented
 Load | Load<br/>lo | Load your game. <br/> <br/>`Load` - Load your game.<br/>`Load ls` - List games (which contain a world and character saves)<br/>`Load <name>` - Load a game (which contains a world and character saves).
 New | New<br/>ng | Create a new game. <br/> <br/>`New <name>` - Create a new game with a specific name
 Redo | Redo<br/>Repeat<br/>r | Redo your last command. <br/> Redo:<br/>	Redo your last command.
 Save | Save<br/>sa | Save your game. <br/> <br/>`Save` - Save your game<br/>`Save <name>` - Save with a specific save name. X

### Traveling

Command | Aliases | Details <img width=1000/>
 --- | --- | ---  
 Approach | Approach<br/>forward<br/>advance<br/>app | Move closer to the thing. <br/> <br/>`Approach <thing>` - Move to the thing.<br/>`Approach <thing> by <amount>` - Move closer to the thing by a certain amount.
 Climb | Climb<br/>cl<br/>scale<br/>descend | Climb over obstacles <br/> <br/>`Climb <thing>` - Climb (onto) the thing<br/>`Climb <Above/Below>` - Climb in \<direction><br/>`Climb to <location>` - Climb to a location<br/>`Climb s` - The s flag silences travel, meaning a minimum amount of output
 Direction | Direction<br/>NORTH<br/>n<br/>SOUTH<br/>s<br/>WEST<br/>w<br/>EAST<br/>e<br/>NORTH_WEST<br/>nw<br/>NORTH_EAST<br/>ne<br/>SOUTH_WEST<br/>sw<br/>SOUTH_EAST<br/>se<br/>ABOVE<br/>a<br/>BELOW<br/>d<br/>NONE<br/>none | Move to the nearest location in the specified direction. <br/> <br/>`<direction>` - Start moving to the nearest location in that direction, if it exists.<br/>`<direction> s` - The s flag silences travel, meaning a minimum amount of output
 Jump | Jump<br/>j | Jump over obstacles or down to a lower area. <br/> <br/>`Jump` - Jump down to the location below, possibly taking damage.<br/>`Jump to <location>` - Jump to a specific location below.
 Move | Move<br/>mv<br/>walk<br/>run | Move within locations. <br/> <br/>`Move to 0,1` - Move to a specific place within a location.<br/>`Move to 0,1,0` - Move to a specific place within a location, including a height.<br/>`Move to <thing>` - Move to a thing within a location.<br/>`Move <distance> towards <direction>` - Move a set distance in a direction.
 Retreat | Retreat<br/>backward<br/>back | Move further from the thing. <br/> <br/>`Retreat from <thing>` - Move away from the thing.<br/>`Retreat from <thing> by <amount>` - Move away from the thing by the amount.
 Route | Route<br/>rr | View your current Route. <br/> <br/>`Route` - View your current route.<br/>`Route *<location>` - Find a route to \<location>.<br/>	Routes are used with the Move command.
 Travel | Travel<br/>t<br/>go<br/>cd | Travel to different locations. <br/> <br/>`Travel to <location>` - Start traveling to a location, if a route can be found.<br/>`Travel` - Continue traveling to a goal location.<br/>`Travel s` - The s flag silences travel, meaning a minimum amount of output<br/>	To view a route, see the Route command

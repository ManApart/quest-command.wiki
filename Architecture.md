# App Architecture

Ideas and thoughts around the architecture of the app itself.


### General Thoughts

- Set target copy's location to spawned location
- Reset vs Reload. Reset resets game state, reload reloads json?
- Flow of param overrides (left overrides right)
  - Item Params > inheritable params > Behavior Params/Properties > Conditions/events
- make evaluate and execute return true/ a number so caller can be aware if behavior etc found
- Managers etc should return copies of items so that the parsed ones are immutable
- Create a git wiki and move readme information to more sorted format?
- Validate valid recipe ingredients and results
- Break triggered event class out into multiple classes
- delete existing generated files on buildData so renamed files don't leave artifacts
- double check body parts are properly instanced through scope manager
- For now hardcoding commands and triggers to use the player's location parent for network. Eventually that should only be a default

Json
- Inherit object that's common to item and activator (burnable)?

Paramitization
- paramatize targets on spawn events
- delete behavior recipe / rework for global params
- replace non-parameratized $keys?
- paramatize numbers/boolean like weight?
- follow param pattern with creatures
- Eventually param locations and location nodes. Ex: Location Node windmill can pass grain bin node location down to chute.

Command parsing
- Sub command parser / command parser can operate on sub-commands (like spell commands)? Probably not worth it unless we have more sub-commands than casting spells.

Player.isKnown(command)
- Checks against list of known commands
- First populated by reading through all commands and finding ones that have initiallyKnown set to true (default is false)

Codebase stats
- Lines of code
- Number of commands, events, listeners

Rename dynamicDialogue to dynamic string

Turn bodypart into just location
- Equipped items are just the items in that location
- Slots could be location poperties
- properties can give aggregates / take a list of properties and recursively sum those below it

Multi-event listeners?
trigger conditions have a priority. Of all conditions that meet their condition, the one with the highest priority is executed

fold body parts into locations soon!?
how do we configure auto load?

Property aggregator that gets stat + all child stats?
- sum properties takes a list of properties and sums them
- Has hook for child prop update
- Used for composed items?

Make named condition sets > point at one name / reuse a list of conditions that must be true

- Readable behavior / item

### Debug Mode
When on
- All locations revealed on map
- All commands unlocked

Debug command is hidden by default, but can be called to be turned on
Command line arg can also turn debug on at start

Commands can be hidden, locked, or unlocked
State is stored per command or in game properties?
Hidden commands can still be called, but don’t show up in help
Locked commands give error if called (you don’t know how to do that)

GameState has Values file for game level properties, like if debug is on or off

Debug ignore encumbrance
debug mode can reset managers

### Validation tools

- Separate from test suite
- Check for duplicate names (across items, recipes, and activators)
- Check all targets reference valid events etc (triggers and trigger events)
- Check all activator targets reference actual items / locations etc
- Check all behavior receipies have params that match their assigned behaviors
- Requiring default params breaks everything since params don't override other params, have to remove param satisfied test > is there another way to check variables at compile time?
- Check for duplicate names (across items and activators)
- Check all targets reference valid events etc (triggers and trigger events)

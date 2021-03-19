# Persistence

This deals with how the game is saved / loaded.

## Thoughts
- Tree continues burning even after leaving it and coming back (Persistence within session)
  - When the location is saved it should store the 'last tic timer' and then compare to the current timer to know number of tics passed
- Scope Manager needs to do 'garbage collection' and have a 'max loaded locations' in memory etc

- Use time of day to do dynamic descriptions of locations
- Location Targets can take item names to spawn with (for containers etc)

Still need to persist
- battle

session stats save time

Optimizations
- Diff against base objects?
- Don't write 0s, nulls, falses, default values?

scopes have an age and an age reset
debug command to check /toggle if a cell should reset

In order  to get more ‘save slots’ / characters, either unlock characters or have a kid

Am I properly saving / reloading location recipes? (Don’t save since immutable, but am I using them to new up?)

Persist test, after load move back to wheat bundles and make sure 2 are still on the ground

Write more item transfer tests; test that count and remove from location both work

Activator Manager needs to tag as activator on init as well as reset. Check other managers do the same

Save structure -> every network is a folder. Any sublocations on target 

Equipped items only save first time. (Look at item, if this is the first attach slot, save)

Replace location with proto-location, replace scope with location
Location node has nullable location. Get creates location from proto-location on get if null. Still can clean up / save scopes by nulling the locations
What's the difference between hand (location), hand (target body part in location) and hatchet (equipped to hand)?

Don’t persist null/empty keys?
@JsonInclude(Include.NON_NULL)

Need to persist inventory as well as locations?
Possibly better folder structure?



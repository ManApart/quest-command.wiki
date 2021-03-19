# Inventory

Players can see their own inventory and the inventory of any target that has the `Container` tag.

They can take objects from any container that has the `Container` and `Open` keywords.

They can place items in a container if it has the `Container` and `Open` tags and if the container has remaining capacity. Remaining capacity is determined by a creature's current strength level, or the container's `Capacity` value.

Containers may have a `CanHold` value: `"CanHold": "Dagger,Bow"`. If a container does not have a `CanHold` property then any type of item can be placed in it. If it does have the property, then only items that have at least one matching tag can be placed in the container. For example, pouches and sacks can hold any type of item, while holsters may only hold swords or maces.

The inventory system is used when a creature picks up or places an item.
In order for an item to be put somewhere, a number of criteria must be true.

*Capacity*
The size of the location must be large enough for all the current items + the new item to fit in it.
Currently this compares a locations `Size` and all of the items combined `weight`. Eventually items should have `size` as well as weight.

*Open Container*
If the destination is a target, it must have the `Open` and `Container` tags in order to add and remove items from.
If it is a Container, items can be listed / the inventory can be viewed, even if it's not open.

*Can Hold Types*

If the location has the `CanHold` property value, only items with at least one tag matching the can hold list can be stored in that location.
_How can we view what types are allowed_ ? Maybe examine?


## Ideas


- Item could fit in bag weight but then bag be too heavy for character to move
- Looking at a creature will say what the creature has equipped (is wearing)
- Pickup/Place commands have optional count for item stacks
- Carrying space?
- Remove hatchet and apple from starting inventory and place them in world etc

Item Ideas

- Powerful sword that boosts all stats but drains morality. Boost equivalent to how good you are. Turns into drains if morality becomes negative.
- Ice skates: overtime you get new tools that allow you to explore new areas
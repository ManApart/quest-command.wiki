
# Climbing

- You can jump down if a location is below you, you'll take damage based on your agility + the distance to fall (jump down locations added in link)
- Burning the apple tree branches should make the user fall

Every body part has either a material or a roughness and an angle. Used for determining climb difficulty
Every body part has own health?
A material has a hardness
Fall damage based on defense + hardness of body part landed on
Fall picks random body part, higher agility + perks make you land on feet
Landing on feet takes less damage
Cushoned armor takes less damage than hard (steel) armor?
Weight of armor gives more damage

armor can have a grip stat that helps with climbing

- Materials are defined in their own file and have properties
- A bodypart node can have an exit location node. <- these are passed in by the parent location node. The lowest exit node is used for falling.
- Rework climbing so that you look at a target’s body nodes and then climbing direction is based on the node connections and difficulty is based on the material properties (slippery, rough, smooth, etc). Distance from lowest node = height for fall damage etc.

Materials have a name and properties
Material has properties (hardness, cushion, tags etc)
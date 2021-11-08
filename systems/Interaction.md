# General Interaction

- Should check if source can interact, not be hardcoded to player
  - Interact
  - eat Food
  - no use found
  - ChopWood
  
  
## Look/Examine

Skill check based on
- Perception: the current level of the skill
- Atmosphere can decrease perception (night, water, caves, etc)
  - light level, obscurity level
- Clarity is perception x 10 - atmosphere effects
- Stealth level of the object being examined
    - Stealth is increased by
    - Sneak level
    - Size of object
    - Items equipped
    - Effects 
    - moved recently
- Conditional stealth effects: black adds stealth at night, but not day. Royal gown adds stealth at a nobility party but not out in the woods
- The difficulty of the examine task

Examine is successful if Clarity >= task difficulty * stealth level
- When using perception on self, stealth level is always 1

Stealth actions / some actions have stealth rating / may be executed (even if hostile) and go unnoticed if stealth is high enough

| Task                   | Base difficulty |
| ---------------------- | --------------- |
| View targets           | 1               |
| View anatomy           | 5               |
| View equipped items    | 3               |
| View effects           | 7               |
| View hidden properties | 10              |

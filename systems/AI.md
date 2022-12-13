# AI

## General Thoughts

Rat AI
  - only attack with low aim
  - Approach dagger range if not already in dagger range
  
Combat training dummy
- Player controlled ai
- Used to test fights

Player Controlled AI
- All commands have an execute(source, keyword, args). Default delegates to execute(keyword, args). Supported commands create their event using source instead of player.
- Command parser is passed the Target that is issuing the command. 99% of the time it’s the player, but could be a player controlled AI.

Ai has two properties, Ai state and ai state time

Make AI run not only during battle, but give it an on-tick listener where it can integrate game state and decide to do something. (And start with it allowing player controlled ai to make a choice)
Only evaluate AI for current location

Maybe all command parsing come from AI and if not in battle / command is not an on-tick command, just cycle next ai etc.


AI DSL:
```
class CommonAI : AIResource {
    override val values = aiBuilder {
        ai("name") {
            inherits = listOf("parent")
            additional = listOf("action")
            exclude = listOf("action")
        }
    }
}
```

## Approaches

### Goals for AI

Easy to expand. Modular and orthogonal

Dynamic to world changes

Can be influenced by player actions and charisma

Feeds into and affected by conversation where possible


### Knowledge Finder DSL

Overly complicated DSL

Knowledge is ambiguous


### Goal Based

Goal has steps or sub goals.

Goals can be re-evaluated based on events (combat, theft, etc)

Goals have triggers + conditionals to fire

Goals have priority

Would need separate conversation handle


### Next Steps

Make conversations not nested but just tags for the result line

Cleanup mind / knows, see if can simplify

Work on AI DSL

Create DSL for goals and for AI actions


Facts: add properties
- Use for things like hometown / owned by?


Mind has no goal ->
determine goal

Mind has a goal
-> check for higher priority goal

Goals have plans
Plans are made up of sub goals and actions
plans are followed sequentially until goal complete
on goal complete, remove goal

ai action should not have priority, only goals


Desire decision tree decides which desire takes precedence
Can desire tree depend on the agenda tree being built first?
- if yes, make compile time dependency
- if no, make reference by string and build test

Agenda is built seperatly and is a composable set of instructions to accomplish a desire

When the AI picks a new goal, desire and agenda are combined to create a working plan



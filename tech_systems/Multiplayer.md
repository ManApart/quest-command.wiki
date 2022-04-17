# Multiplayer

The game is designed for a single player, but progress is being made towards allowing multiplayer. There is no security, auth, or checks that one bad actor can't ruin the experience for others. At this time the goal is only for local coop.


## Technical Design

Each human is given a connection id (int). This int matches with a Player object which has a Thing (your character) and metadata like known locations and recipes. A player object is also how the game knows how to send text back to a human. The Gamestate keeps a map of ids to players, considering the player with id 0 to be the main player.
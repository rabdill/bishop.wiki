Your world, as you describe it in gamedata.js, is divided up into "rooms": Each room is a particular scene in which your character has to make decisions. They could be literal rooms – in, say, a castle – but they could also be simply points along the way: For example, if you are walking through a forest, the path would be made up of many small rooms, not one giant one.

## Evaluating commands
When interacting with "room" elements, the player uses commands to tell the game engine everything they want to do inside of their environment.

### Removing articles
Needless words are automatically stripped out of commands, to allow players to enter more conversational commands without overcomplicating the command interpretation system. **The following words are dropped by the interpreter immediately:** `the, a, an, to, at, on`
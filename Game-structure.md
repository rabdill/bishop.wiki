Your world, as you describe it in gamedata.js, is divided up into "rooms": Each room is a particular scene in which your character has to make decisions. They could be literal rooms – in, say, a castle – but they could also be simply points along the way: For example, if you are walking through a forest, the path would be made up of many small rooms, not one giant one.

## Evaluating commands
When interacting with "room" elements, the player uses commands to tell the game engine everything they want to do inside of their environment.

### Removing articles
Needless words are automatically stripped out of commands, to allow players to enter more conversational commands without overcomplicating the command interpretation system. **The following words are dropped by the interpreter immediately:** `the, a, an, to, at, on`



## Game flow ##
### From start to moving between locations
1. index.html loads three Javascript files: gamedata.js, which sets the variables that store all of the game state; bishops_map.js, which contains all the game logic; and testing.js, which contains any parameters needed for simulating a player entering particular commands.
1. currentLocation, a variable set in gamedata.js, is used as the first location and printed on the screen.
1. When the player enters a command in the text box and submits it, the submission triggers the processCommand function. This evaluates the player's input based on what type of location they are in (room, menu, store, etc.):
  * Unless the result of the command is something that keeps the player in the current room ("view inventory," for example), the function determines the name of the new location the user should be in and passes it to the nextMove function.
1. The nextMove function looks for the name of the parameter passed to it in the different game variables storing the locations.
  * If nextMove finds the name in the "rooms" object, it passes the name on to the printRoom function. If it's recognized as a menu, it's passed to printMenu, and so forth.
1. The printRoom (or printMenu, etc.) function loads the new location as the current one, and prints all the relevant information (neighboring rooms, items) on the screen, replacing the old room's data. Then we go right back to waiting for a new command!

### Order of evaluation ###
When a command is entered in a room, the interpreter tries to find a match in the following order, exiting after the first match:

1. Is the command's verb mentioned in the room's "actions" section? If so, is the command's direct object one of the things to which the action can be done?
  * If so, all the prescribed consequences are evaluated *before* any moves take place. If the results of the action are that the player gets 10 points, a door unlocks, and they're teleported to the moon, for example. The move to the moon would be the last thing evaluated. Other changes should be executed in the order they are specified.
1. Is the direct object of the command an item that's in the room? If so, can the verb be done to that item?
1. Is the verb "go"? If so, is it in a direction that's allowed?
1. Is the command "view inventory"?
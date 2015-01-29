# Bishop's Map #

[[Game structure]]

[[Storing game metadata]]

[[Creating rooms]]

[[Adding actions to rooms]]

[[Adding items to rooms]]

## The rest of the unsorted docs:


## Menus ##
Menus give players a multiple-choice set of possible actions, rather than the open-ended options of a room.

**type** [string] *required*<br>
Telling the parser that it's in a menu.

*Example:*<br>
```json
"armorer" : {
	"type" : "menu"
	...
}

```

--

**description** [string] *required*<br>
The text explaining to the player the decision that is to be made. The "question," essentially.

*Example:*<br>
```json
"armorer" : {
	"type" : "menu",
	"Description" : "\"Hi, pal,\" the armorer says, \"what can I do for you?\""
	...
}

```

--

**prompt** [string]<br>
If you want to change the way in which the player is asked for a response, next to the command box.

*Example:*<br>
```json
"armorer" : {
	"type" : "menu",
	"Description" : "\"Hi, pal,\" the armorer says, \"what can I do for you?\"",
	"prompt" : "How do you respond?"
	...
}

```

--

**choices** [array of objects] *required*<br>
A list of options for the player to choose, along with their corresponding results. Choices appear to the player in the order they are specified in this array.

*Example:*<br>
```json
"armorer" : {
	"type" : "menu",
	"Description" : "\"Hi, pal,\" the armorer says, \"what can I do for you?\"",
	"prompt" : "How do you respond?",
	"choices" : [
		{...},
		{...}
	]
}

```

**choice** [string] *required*<br>
The text of one of the options given to the player.

*Example:*<br>
```json
"armorer" : {
	"type" : "menu",
	"Description" : "\"Hi, pal,\" the armorer says, \"what can I do for you?\"",
	"prompt" : "How do you respond?",
	"choices" : [
		{
			"choice" : "\"Can you tell me a little about this place?\"",
			...
		},
		{...}
	]
}
```


**response type** [string] *required*<br>
This parameter tells the parser what it's supposed to do if that choice is picked.

### Response types ###
Response type: **move**<br>
 This transports the player to another location. This can be either a room or a menu.

**destination** [string] *required*<br>
The name of the room or menu to which you're shipping the player.

*Example:*<br>
```json
"armorer" : {
	"type" : "menu",
	"Description" : "\"Hi, pal,\" the armorer says, \"what can I do for you?\"",
	"prompt" : "How do you respond?",
	"choices" : [
		{
			"choice" : "\"Nevermind, I'm all set.\"",
			"response type" : "move",
			"destination" : "lobby"
			...
		},
		{...}
	]
}
```

**premessage** [string]<br>
An option message you can add to the beginning of the description of the place you're sending the user to; this text will appear inside the room (or menu) description in a paragraph of its own.

*(Note: Using a premessage will result in the title of the room not being printed for that visit.)*

*Example:*<br>
```json
"armorer" : {
	"type" : "menu",
	"Description" : "\"Hi, pal,\" the armorer says, \"what can I do for you?\"",
	"prompt" : "How do you respond?",
	"choices" : [
		{
			"choice" : "\"Nevermind, I'm all set.\"",
			"response type" : "move",
			"destination" : "lobby"
			"premessage" : "You walk away."
		},
		{...}
	]
}
```

**description** [string]<br>
If you don't include a "description" parameter in choices that have a "move" response type, the menu will be reprinted directly below the premessage, unaltered. Adding this parameter *permenantly* changes the text of the menu to whatever you include here.

*Example:*<br>
```json
"armorer" : {
	"type" : "menu",
	"Description" : "\"Hi, pal,\" the armorer says, \"what can I do for you?\"",
	"prompt" : "How do you respond?",
	"choices" : [
		{
			"choice" : "\"Nevermind, I'm all set.\"",
			"response type" : "move",
			"destination" : "lobby"
			"premessage" : "You walk away.",
			"description" : "You're back in the lobby."
		},
		{...}
	]
}
```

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

1. Is the direct object of the command an item that's in the room? If so, can the verb be done to that item?
1. Is the verb "go"? If so, is it in a direction that's allowed?
1. Is the command "view inventory"?
1. Is the command's verb mentioned in the room's "actions" section? If so, is the command's direct object one of the things to which the action can be done?
  * If so, all the prescribed consequences are evaluated *before* any moves take place. If the results of the action are that the player gets 10 points, a door unlocks, and they're teleported to the moon, for example. The move to the moon would be the last thing evaluated. Other changes should be executed in the order they are specified.
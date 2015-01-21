# Bishop's Map #

## How it works ##
Your world, as you describe it in gamedata.js, is divided up into "rooms": Each room is a particular scene in which your character has to make decisions. They could be literal rooms – in, say, a castle – but they could also be simply points along the way: For example, if you are walking through a forest, the path would be made up of many small rooms, not one giant one.

## Setting game information ##
You can specify a few details about your game, to be displayed to players over the course of their play, by modifying the object in gamedata.js called "game."

**title** [string] *required*<br>
The name of your game. displayed at the top of the screen during gameplay.

*Example: `"title" : "The Dark Hedgehog"`*

## Making a room ##
To add a room, modify the section of gamedata.js that declares the object called "rooms." In it, there are smaller objects, each one a separate room (i.e. "lobby," or "foyer."). Each room is defined by its parameters:

**type** ["room"] *required*<br>
Helps to delineate rooms from other types of menues, such as stores or menus.

*Example: `"type" : "room"`*

--

**name** [string] *required*<br>
The text that is displayed when the room is referenced from elsewhere – for example, "To the west is [name]."

*Example: `"name" : "another stretch of the trail"`*

--

**title** [string]<br>
If you want a boldface headline to appear at the top of the room's description, add this to the "room" object.

*Example: `"title" : "The Fire Room"

--

**entrance text** [string] *required*<br>
The text displayed when a player enters the room.

*Example: `"entrance text" : "You are in a dark, moist dungeon. Oddly enough, it smells like cotton candy."`*

--

**exits** [object] *required*<br>
A simple object that associates directions with rooms – it tells the system which room to move into when the player types "go [direction]."

*Example:*<br>
```json
"exits" : {
	"west" : "foyer",
	"north" : "laundry room"
}
```

--

**items** [object]<br>
A structure describing anything with which the player can interact. See "Adding items to rooms," below.

--

**prompt** [string]<br>
Adding this trait to the room modifies the prompt for a command that the player is shown when they are inside.

*Example: `"prompt" : "\"Well,\" the ogre asks, \"what do we do?\""`*

--

**actions** [object]<br>
A list of verbs the player can execute, independently of those that can be used on an object. Lots of other possibilities with actions – see "Describing possible actions" below.


## Adding items to rooms ##
Items are objects that can be acted upon inside a given room. They exist in different "states," which determine how they are described and how the player can interact with them. The "items" object can be added to any room.


**(item name)** [string] *required*<br>
The "items" object is made up of key-value pairs, with the "value" elements also being objects, in which the item is described. At this top-level object, however, the  *key* contains the important information: It's the name of the thing, and the primary way the player would refer to the object. If there is a big pumpkin on a porch somewhere, for example, you would call it "pumpkin," because that's what the player would use when they said "smash the pumpkin."

*Example:*<br>
```json
"patio" : {
	...
	"items" : {
		"pumpkin" : {
			...
		}
}

```

--

**name** [string] *required*<br>
This is the first key-value pair inside the object for the individual item. It is used when describing the item when there isn't a larger context. For example, if it is a huge battle axe, the item will probably be referred to by the player as "axe" (as in, "take axe"), but when it appears in the player's inventory, you'll likely want it to be something a little more descriptive -- "battle axe," perhaps?

*Example:*<br>
```json
"pumpkin" : {
	"name" : "big pumpkin"
	...
}
```

--

**status** [string] *required*<br>
Initially, this is just the name of the state the item is in when it's just lying around, waiting to be acted upon. "Default" is probably a safe one to go with here, but in some cases, such as a torch, you might use something like "unlit" to be more descriptive, and also because it's a state to which the object might actually return.

*Example:*<br>
```json
"pumpkin" : {
	"name" : "big pumpkin",
	"status" : "default"
	...
}
```

--

**states** [object] *required*<br>
This is another object inside the item, in which we store all the different states the object can exist in, and what we're told moving between them.

The states, for all effective purposes, double as a list of verbs that can be done to the object. "Take," for example, is a common state: It's the state an object is in after it was lying around and the player took it. If you don't have any states other than the one in which the item starts, then the player will never be able to interact with it.

*Example:*<br>
```json
"pumpkin" : {
	"name" : "big pumpkin",
	"status" : "default",
	"states" : {
		"default" : {...},
		"take" : {...},
		"smash" : {...}
	}
	...
}
```

--

**descriptor** [string] *required*<br>
What is displayed to the player when they are in the same room as the item. Each state the item could be in needs to have a separate descriptor – even if it's blank.

*Example:*<br>
```json
"pumpkin" : {
	"name" : "big pumpkin",
	"status" : "default",
	"states" : {
		"default" : {
			"descriptor" : "A really big pumpkin sits on the ground here."
			...
		},
		"take" : {
			"descriptor" : ""
			...
		},
		"smash" : {
			"descriptor" : "The gloppy old remains of a pumpkin sit in a gross little pile here."
			...
		}
	}
}
```

--

**from** [object] *required*<br>
This is another entry inside each of the item's possible states – you can *technically* exclude it from a state's description, but that will essentially make it impossible for the player to ever directly move the item into that state.

It's the transitory message the player sees when they move an item between states, and it also serves as a list of allowed transitions. If you `smash the pumpkin`, for example, you can no longer `take the pumpkin`.

*Example:*<br>
```json
"pumpkin" : {
	"name" : "big pumpkin",
	"status" : "default",
	"states" : {
		"default" : {
			"descriptor" : "A really big pumpkin sits on the ground here."
		},
		"take" : {
			"descriptor" : "",
			"from" : {
				"default" : "You pick up the pumpkin and, somehow, get it wedged into your backpack."
			}
		},
		"smash" : {
			"descriptor" : "The gloppy old remains of a pumpkin sit in a gross little pile here.",
			"from" : {
				"default" : "You raise the pumpkin high above your head and throw it at the ground with all your strength. It splatters with a satisfying crack-splunk."
			}
		}
	}
}
```

## Describing possible actions ##
"Actions" work similarly to items, in that they function by associating a verb, a direct object, and a set of consequences. Actions are used when the direct object isn't of particular concern – "read the plaque," for example, should probably show the player some information, but the state of the plaque will probably not change. If you needed to keep track of whether the player had *read the plaque before*, that would be a good use for an item instead.

**(action)** [object] *required*<br>
This is the verb input by the player that you want to react to.

*Example:*<br>
```json
"armory" : {
	...
	"actions" : {
		"talk" : {
			...
		}
	}
}

```

**(direct object)** [object] *required*<br>
The noun that the object is being done *to*. All actions need a target.

*Example:*<br>
```json
"armory" : {
	...
	"actions" : {
		"talk" : {
			"armorer" : {
				...
			}
		}
	}
}

```

**move** [string]<br>
If one of the results of the action is that the player's location should change, the value of the "move" key should be the name of the room, menu or store to which the player is being moved.

*Example:*<br>
```json
"armory" : {
	...
	"actions" : {
		"talk" : {
			"armorer" : {
				"move" : "armorer"
			}
		}
	}
}

**print** [string]<br>
If the action should simply cause a message to appear, but not actually change anything such as the player's location or the state of any items/rooms, use the "print" command.

*Example:*<br>
```json
"armory" : {
	...
	"actions" : {
		"inspect" : {
			"mail" : {
				"print" : "Looks like it's all bills."
			}
		}
	}
}


### Consequences of actions ###
When describing what happens at the intersection of a particular verb with a particular direct object, there are several things that can occur:

**move** [string]<br>
Send the player to another room or menu.

*Example:*<br>
```json
"armory" : {
	...
	"actions" : {
		"talk" : {
			"armorer" : {
				"move" : "armorer"
			}
		}
	}
}

**print** [string]<br>
Keep the player in the current location, but print an informational message.

*Example:*<br>
```json
"armory" : {
	...
	"actions" : {
		"talk" : {
			"armorer" : {
				"print" : "He doesn't want to talk to you."
			}
		}
	}
}

```


## Special commands ##
Some commands are built into the engine and don't have to be specified by the user:

**go _[direction]_**<br>
When a player is in a room, `go` looks into the room's "directions" object, finds the room associated with the direction the player entered, and moves into that room.

**view inventory**<br>
Displays the items in the player's inventory.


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
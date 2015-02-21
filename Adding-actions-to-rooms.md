## When to implement

"Actions" work similarly to items, in that they function by associating a verb, a direct object, and a set of consequences. Actions are used when the direct object isn't of particular concern – "read the plaque," for example, should probably show the player some information, but the state of the plaque will probably not change. If you needed to keep track of whether the player had *read the plaque before*, that would be a good use for [[an item|Adding items to rooms]] instead of an action.

Another example: Giving players the ability to `smash the pumpkin` would entail adding an object called "pumpkin" and giving it a potential status called "smash," so that the engine can track whether or not the player has already smashed it. For a command like `inspect trophy`, however, inspecting the trophy *wouldn't change anything about the item itself*, so you could list "inspect" as an available action and "trophy" as an available direct object of "inspect."

(A brief caveat: Keep in mind that, when the engine evaluates a command, it looks for actions to be executed *before* it looks for items to be acted upon. This is unlikely to matter in most of your writing, but keep in mind that if you have an action like "inspect trophy," for example, the parser will find that command and allow the player to execute it without it ever getting to the "item" section entry for "trophy." So "inspect trophy" will always work, even if the trophy is removed from the room as an item - you'd have to remove the action separately.)

## actions

### Location
Inside a "room" object in the gamedata.js file.

### Parameters

#### (action)
[object] *required*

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

#### (direct object)
[object] *required*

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


### Consequences of actions ###
When describing what happens at the intersection of a particular verb with a particular direct object, there are several things that can occur:

#### move**
[string]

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
```
#### print
[string]

Keep the player in the current location, but print an informational message. (This message will be printed in the "messages" box, not the "descriptions" box in which the room's description appears. The description will be reloaded, however, so any changes you make to the room will be portrayed.)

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

#### changes
See [[the article on change processing|Modifying game state from within the game]] for how to changes values elsewhere in the game when the player executes an action on a particular target.

### Special commands ##
Some commands are built into the engine and don't have to be specified by the user:

#### go _[direction]_
When a player is in a room, `go` looks into the room's "directions" object, finds the room associated with the direction the player entered, and moves into that room.

#### view inventory
Displays the items in the player's inventory.

## Synonyms

### For actions
You can have multiple commands point at one result: `talk to armorer`, for example, should probably have the same result as typing `speak to armorer`. To do this, simply add a "synonyms" property to the room you're editing. Inside of it, create an "actions" property, in which you associate the actions with a list of any synonyms you might want them to have.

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
	},
	"synonyms" : {
		"actions" : {
			"talk" : ["greet", "speak"]
		}
	}
}
```
*Note: The lists of synonyms given MUST be structured as a list, like this: `"talk" : ["greet", "speak"]`, even if there is only one item in the list, like this: `"talk" : ["greet"]`. Leaving out the brackets like this: `"talk" : "greet"` will not work.*

### For objects
The direct object referenced by your command can also have synonyms set -- in the "armorer" situation shown above, for example, we would set synonyms for `talk to armorer` by saying `speak` and `greet` was the same as `talk`. Direct object synonyms would let us, with the code below, substitute `man` for `armorer`. This way, the user could type what you originally intended -- `talk to armorer` -- or any of several combinations of verbs and direct objects that should do the same thing: `speak to the man`, maybe, or `greet clerk`.\*

The direct objects aren't listed with the actions in the "synonyms" property, however: They are included in the "items" section of the synonyms, like this:

```json
"armory" : {
	...
	"actions" : {
		"talk" : {
			"armorer" : {
				"print" : "He doesn't want to talk to you."
			}
		}
	},
	"synonyms" : {
		"actions" : {
			"talk" : ["greet", "speak"]
		},
		"items" : {
			"armorer" : ["man", "clerk"]
		}
	}
}
```
They are included there to avoid having to add another section to the "synonyms" property when there should never be overlap between items and direct objects in your room anyway -- and even if there were, you'd probably want them to have the same synonyms anyway.

\*Articles such as "to" and "the" are automatically stripped out of commands, and you shouldn't worry about them. `talk man` will work the same way as `talk to the man`, so you should just use verbs like "talk" and "speak" instead of "talk to" and "speak to."
**Change processing** is one of the more powerful aspects of Bishop's Map: Using it gives authors the ability to trigger changes to any value in the game based on actions taken by the player. When a player in the foyer takes an action called "smash door," for example, that will likely change several things: It will require the description of the room to change, to account for the smashed door, and it will probably add another exit to the room.

Specifying changes is actually pretty simple: You just need to specify what value you want changed using values inside of a list, starting at the most basic category and working your way down to the most specific, and ending with the new value. If you wanted to implement the change above, for example, the change would look like this:
```json
"changes" : [
	["rooms", "foyer", "entrance text", "You're in the small, musty foyer. The splinters of a tall wooden door are scattered throughout the room."],
	["rooms", "foyer", "exits", "north", "secret library"]
]
```
And that's it! "Changes" is a list of changes, and each change is a list of parameters pointing the engine toward the value you need changed.

## Where to put the changes
The little list of changes is nice, but it won't do anything until you insert it into your game data. There are a few places from which you can trigger changes:

### The player performing an action
This is the way you would implement the secret library door example above. In the foyer's "actions" property, you would specify the "smash door" action [[like normal|Adding actions to rooms]], but you would also add your "changes" parameter:
```json
"foyer" : {
	"type" : "room",
	"entrance text" : "You are in the foyer.",
	"exits" : {
		"west" : "front yard",
		"east" : "kitchen"
	},
	"actions" : {
		"smash" : {
			"door" : {
				"print" : "You take a running start and plow head-first into the door. It splits down the center, and you take the pieces and smash those in half, repeating the steps until all that's left is crumbs.",
				"changes" : [
					["rooms", "foyer", "entrance text", "You're in the small, musty foyer. The splinters of a tall wooden door are scattered throughout the room."],
					["rooms", "foyer", "exits", "north", "secret library"]
				]
			}
		}
	}
}
```

### The player causing an item to change states
Placing the "changes" property inside an item's state will trigger those changes every time the item enters that state. (If an item could conceivably enter a state multiple times, but you only want the change to happen the first time it enters the state, just add another change to the list that removes all the changes from that item's state.)

*Example:*<br>e is that the new value you assign to a property doesn't always have to be a string -- it could be an a hash, like the first change in the basement, or an array, like the last basement change.
```json
"items" : {
	"lightbulb" : {
		"smash" : {
			"descriptor" : "The razor-sharp remains of a light bulb are on the floor here.",
			"from" : {
				"default" : "You gently unscrew the lightbulb, and throw it at the ground. It breaks."
			},
			"changes" : [
				["rooms", "foyer", "entrance text", "FOr some reason, it's much darker here than in the rest of the house."]
			]
		}
	}
}
```

### The player entering a room
You can allow the player to trigger changes just by entering a room - if a door locks behind them, for example, you might eliminate one of the room's exits. (Like the item changes, these will be triggered every time the player enters a room. If you only want the change to happen the first time, just add another change to the list that removes all the chae is that the new value you assign to a property doesn't always have to be a string -- it could be an a hash, like the first change in the basement, or an array, like the last basement change.nges from that room.)

*Example:*<br>
```json
"creepy basement" : {
	"type" : "room",
	"entrance text" : "You step into the dark basement. Behind you, somehow, the stairwell door slams shut.",
	"exits" : {
		"west" : "staircase",
		"east" : "tunnel"
	},
	"changes" : [
		["rooms", "creepy basement", "exits", {"east" : "tunnel"}],
		["rooms", "creepy basement", "entrance text", "You're in the basement. It's super creepy, and the door to the staircase is still stuck shut."],
		["rooms", "creepy basement", "changes", []]
	]
}
```

*Note: One thing you'll notice in the example above is that the new value you assign to a property doesn't always have to be a string -- it could be an a hash, like the first change in the basement, or an array, like the last basement change.*

## Referencing other game values
Sometimes, you may not want to change a game variable to a particular string or number: You may want to set it to whatever the value is of something else, which is totally possible with little effort. If you want to make the result of a change reference some other value in the game, simply wrap the last value in the change array in an object with a "reference" property, and refer to the result the same way you'd refer to the rest of the change. For example, if you wanted to have a change that set the living room's description to match whatever the description is of the lobby:
```json
"creepy basement" : {
...
	"changes" : [
		["rooms", "living room", "entrance text", {"reference" : ["rooms","lobby","entrance text"]}]
	]
}
```

## Adding items
A change can include adding items to a room. The most obvious method, however, has multiple pitfalls. Take this one, for example:
```
"changes" : [
	["rooms","master bedroom","items",
		{
			"key" : {
				"name" : "small key",
				"id" : "roomkey",
				"states" : {
					"default" : {
						"descriptor" : "There's a key on the ground.",
						"messages" : {
							"examine" : "It's made of metal and seems, for reasons you can't quite put your finger on, to be quite old. It appears to be too small to fit a door or car."
						},
						"take" : {
							"default" : "You put the key in your pocket."
						}
					}
				}
			}
		}
	]
]
```
When the above set of changes is evaluated, the key will certainly be put into the room. But the change specified above replaces the hashmap of items in the room with the hashmap specified above -- which only includes the key. If the key is the only item in the room, then that isn't a problem. But if there are other items in the room, they'll be erased. The way to get around this is to change the way you specify the change. Above, we're modifying the "items" property of the room, when what we *should* be doing is modifying the "key" property of the "items," like this:
```
"changes" : [
	["rooms","master bedroom","items","key",
		{
			"name" : "small key",
			"id" : "roomkey",
			"states" : {
				"default" : {
					"descriptor" : "",
					"messages" : {
						"examine" : "It's made of metal and seems, for reasons you can't quite put your finger on, to be quite old. It appears to be too small to fit a door or car."
					},
					"take" : {
						"default" : "You put the key in your pocket."
					}
				}
			}
		}
	]
]
```
A small change, but one that will keep you from wasting a lot of time tracking down little bugs.

There's still something wrong with the code above, however: The status of the item isn't set. When a game starts, the `setDefaults()` function goes through and sets the status of any items without one set specifically -- that's how all the items start in the "default" state. But this function can't reach items that don't exist yet, which includes the key above, that isn't added until later. To remedy this, **any items not present at the start of the game need to be created with a "status" property.** Like this:
```
"changes" : [
	["rooms","master bedroom","items","key",
		{
			"name" : "small key",
			"id" : "roomkey",
			"status" : "default",
			"states" : {
				"default" : {
					"descriptor" : "",
					"messages" : {
						"examine" : "It's made of metal and seems, for reasons you can't quite put your finger on, to be quite old. It appears to be too small to fit a door or car."
					},
					"take" : {
						"default" : "You put the key in your pocket."
					}
				}
			}
		}
	]
]
```
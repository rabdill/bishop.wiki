All Bishops Map games are [[divided up into "rooms"|Game structure]], which are essentially scenes in which players stop to interact with their surroundings or simply continue through.

To add a room, modify the section of gamedata.js that declares the object called `rooms`. In it, there are smaller objects, each one a separate room (i.e. "lobby," or "foyer."). Each room is defined by its parameters:

## room

### Location
A top-level object in the gamedata.js file.

### Parameters

#### type
["room"] *required*

Helps to delineate rooms from other types of interactions the player would have with the game, such as [[menus|Creating menus]].


#### name
[string] *required*

The text that is displayed when the room is referenced from elsewhere – for example, "To the west is [name]."


#### title
[string]

If you want a boldface headline to appear at the top of the room's description, add this trait to the room. This could just be the name of the room ("Bedroom"), but it could also be useful to help players keep track of what area of the map they're navigating within: If part of your game happens in a dark forest, for example, and there are 15 different rooms inside the forest, you might make "The Dark Forest" the headline for all of those rooms.


#### entrance text
[string] *required*

The text displayed when a player enters the room.


#### exits
[associative array] *required*

A simple object that associates directions with the names of rooms – it tells the system which room to move into when the player types "go [direction]." Traditionally, the four cardinal directions (east, west, north, south) are the easiest for players to recognize right away, but you can use any here. "Up," for example, might be used for a room with a ladder, so that a command to `go up` would put the player in the upper room.

*Example:*
```json
"exits" : {
	"west" : "foyer",
	"north" : "laundry room"
}
```


#### items
[object]

A structure describing anything with which the player can interact. See the [[separate article on items|Adding items to rooms]] for more information.


#### prompt
[string]

Adding this trait to the room modifies the prompt for a command that the player is shown when they are inside. It changes nothing about the room itself or how commands are interpreted, only how they are solicited from the user.


#### actions
[object]

A list of verbs the player can execute that shouldn't directly affect a particular object in the room. See [[the article on actions|Adding actions to rooms]] for details.


### General example
In gamedata.js:
```json
"rooms" : {
	"lobby" : {
	    "type" : "room",
	    "name" : "the game lobby",
	    "exits": {
	        "south": "town square"
	    },
	    "entrance text" : "You are in the first room of the new, data-driven world we are creating in an attempt to be a halfway intelligent human."
	},

	"town square": {
	    "type" : "room",
	    "name" : "the town square",
	    "exits": {
	        "north" : "lobby",
	        "south" : "factory"
	    },
	    "entrance text" : "You are in the @hometown@ town square, which is bustling with activity. It's autumn, and the weekends are always like this: People traveling to the blacksmith or the cobbler's, or rushing over to the dairy to try to get the last of the week's butter. The sun is out, there are leaves on the ground, and all seems well."
	}
}
```
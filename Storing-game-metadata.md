The `game` object includes information about game itself and any global variables that aren't appropriate to put into a particular room or menu but apply more to the player's game at large.

## game

### Location
A top-level object in the gamedata.js file.

### Parameters

#### title
[string] *required*

The name of your game. displayed at the top of the screen during gameplay.

#### print directions
[boolean] *Default: true*

This setting determines whether Bishop's Map automatically prints the exits of whatever room the player is in. If set to true, it will print the direction and the name of the room ("To the west is the bakery."), if set to false the engine will print only the description of the room.


#### (variables)
[key-value pair]

The value of any [[string substitutions]] that can track general data about the game and can be automatically substituted into any game text. For example, a variable called "hometown" could be used to track the player's city of origin and be injected into any game text that should include the town name.

*Example:*
`"hometown" : "Delran"`


### General example
In gamedata.js:
```json
game={
	"title" : "The Magical Raccoon",
	"hometown" : "Delran",
	"name" : "First Player Jones"
}
```
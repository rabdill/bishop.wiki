## When to implement
Menus give players a multiple-choice set of possible actions, rather than the open-ended options of a room.

## menu
### Location
A top-level object in the gamedata.js file.

### Parameters
#### type
[string] *required*

Telling the parser that it's in a menu.

*Example:*<br>
```json
menus={
	"armorer" : {
		"type" : "menu"
		...
	}
```

#### description
[string] *required*

The text explaining to the player the decision that is to be made. The "question," essentially.

*Example:*<br>
```json
"armorer" : {
	"type" : "menu",
	"Description" : "\"Hi, pal,\" the armorer says, \"what can I do for you?\""
	...
}
```

#### prompt
[string]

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

#### choices
[array of objects] *required*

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


##### choice
[string] *required*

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

##### response type
[string] *required*

This parameter tells the parser what it's supposed to do if that choice is picked.

###### Response type: move
This response type transports the player to another location. This can be either a room or a menu.

**destination**<br>
[string] *required*<br>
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

#### premessage
[string]
An optional message you can add to the beginning of the description of the place you're sending the user to; this text will appear inside the room (or menu) description in a paragraph of its own, after the player has been moved.

In the example below, making the "Never mind, I'm all set." choice would move the player to the lobby, and insert "You walk away." before the regular entrance text of the lobby.

*Example:*<br>
```json
"armorer" : {
	"type" : "menu",
	"Description" : "\"Hi, pal,\" the armorer says, \"what can I do for you?\"",
	"prompt" : "How do you respond?",
	"choices" : [
		{
			"choice" : "\"Never mind, I'm all set.\"",
			"response type" : "move",
			"destination" : "lobby"
			"premessage" : "You walk away."
		},
		{...}
	]
}
```

*(Note: Using a premessage will result in the title of the room not being printed for that visit.)*

#### description
[string]

For choices that have a "move" response type, adding this parameter *permanently* changes the text of the destination.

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
## What it's for ##
"Debug mode" is primarily used to make sure long stretches of commands work as you intend them. As it is now, testing isn't very good at dumping you into the middle of a game; it can put you in any room you want, but changing other aspects of the game state isn't available yet.

For example: Say you want to test a series of menus that pop up once the user has explored a certain set of rooms. To get the menu to appear "in the wild," the user would have to input a long series of commands to get the game to the state that brings up the menus. Testing could get you there -- it's essentially an automated way to input commands to get you to a certain point in the game. You could use this to "fast-forward" to an area you want to test by hand, or to automate going through a tedious process you want to test out -- whether a player can move as predicted on a long path through the forest, for example.

## Parameters ##
There are only a few aspects of the testing.js file to modify.

### Turning it on ###
To implement the changes and commands outlined in the testing file, change the line that says `debutMode = false;` to `debugMode = true;`

### Starting in a certain room ###
If you want to begin your automated testing in a certain room -- or you just want to be able to jump there when you test manually -- uncomment the line setting `moveLocation` and set it equal to the name of the room in which you want to start.

(Comments are lines that start with "//" and you can "uncomment" them by removing the two slashes.)

### Running a bunch of commands ###
To execute commands, enter them inside quotation marks and separated by commas in the array marked `command =`.

*Example:*<br>
```javascript
moveLocation = "copy room";
commands = [
// Enter the test commands to be entered sequentially here:
	"go south",
	"inspect mail",
	"take mail",
	"go west",
	"eat cake"
];
```

### Monitoring what it's doing ###
Using the "JavaScript console" feature of your browser will show you the logs of the testing. It will log when the testing starts, the commands it's running, and then when it has finished.
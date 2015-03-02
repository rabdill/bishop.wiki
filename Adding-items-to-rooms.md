## When to implement
Items are objects that can be acted upon inside a given room. They exist in different "states," which determine how they are described and how the player can interact with them. The "items" object can be added to any room.

An item's state is determined directly by the last action taken upon it: A pumpkin, for example, might start in the state "default." If the player types `smash pumpkin`, and "smash" is one of the verbs that can be used against "pumpkin," then the pumpkin would be put into the state "smash."

##items

###(item name)
[string] *required*

The "items" object is made up of smaller objects in which the item is described. At this top-level object, however, the  *key* contains the important information: It's the name of the thing, and the primary way the player would refer to the object. If there is a big pumpkin on a porch somewhere, you would call it "pumpkin," because that's what the player would use when they said "smash the pumpkin."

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

### name
[string] *required*

This is the first key-value pair inside the object for the individual item. It is used when printing a description of the item when there isn't a larger context. For example, if it is a huge battle axe, the item will probably be referred to by the player as "axe" (as in, "take axe"), but when it appears in the player's inventory, you'll likely want it to be something a little more descriptive -- "battle axe," perhaps?

*Example:*<br>
```json
"pumpkin" : {
	"name" : "big pumpkin"
	...
}
```
### id
[string] *required*

This is just a string that assigns an item a *unique* identifier. The "name" field is used for display purposes and for grouping items in the player's inventory, but an "id" property can only be assigned to one item per game. It's used to identify unique items to be dropped, for example, and as part of the mechanism that removes an item from a room when you pick it up.

*Example:*<br>
```json
"pumpkin" : {
	"name" : "big pumpkin",
	"id" : "town square pumpkin",
	...
}
```

### messages
[object]

These are pre-defined messages that are shown to the user when they try to use a particular verb against an item. This is where you can define `examine pumpkin`, for example, so when the user types in that command, they see a description of the pumpkin without altering the state that it's in. This is also good for disallowing particular commands by making a rejection message, such as not letting the player `eat the pumpkin` and telling them why.

*Example:*<br>
```json
"pumpkin" : {
	"name" : "big pumpkin",
	"id" : "town square pumpkin",
	"messages" : {
		"examine" : "Seems like a pretty standard pumpkin. Maybe a little too mushy on top.",
		"eat" : "The pumpkin would taste disgusting as it is, and you don't have time to make a pie."
	},
	...
}
```

### take
[object]

If you want the player to be able to pick up (`take`) the item you're describing, you need to add a "take" parameter: Inside the "take" object, you need to include any states that the item is allowed to be in when the player takes it, plus the message displayed to the player when the item is taken.

For example: There is a pumpkin in a room, that you can either allow to sit there or `smash`. With this setup, you can't pick it up yet:
```json
"town square": {
    ...
    "items" : {
        "pumpkin" : {
            "name" : "pumpkin",
	    "id" : "town square pumpkin",
            "status" : "default",
            "states" : {
                "default" : {
                    "descriptor" : "A large pumpkin sits by the door."
                },
                "smash" : {
                    "descriptor" : "The gloppy remains of a smashed-up old pumpkin sit by the door.",
                    "from" : {
                        "default" : "You lift the pumpkin high over your head and slam it back down on the porch. It crumbles into little pumpkin chunklets."
                    }
                }
            }
        }
    }
}
```

If you add a "take" property, you can specify a message for when the player tries to `take the pumpkin` when the pumpkin is in the "default" status:
```json
"town square": {
    ...
    "items" : {
        "pumpkin" : {
            "name" : "pumpkin",
            "status" : "default",
            "take" : {
                "default" : "You take the pumpkin."
            },
            "states" : {
                "default" : {
                    "descriptor" : "A large pumpkin sits by the door."
                },
                "smash" : {
                    "descriptor" : "The gloppy remains of a smashed-up old pumpkin sit by the door.",
                    "from" : {
                        "default" : "You lift the pumpkin high over your head and slam it back down on the porch. It crumbles into little pumpkin chunklets."
                    }
                }
            }
        }
    }
}
```
So now, if the pumpkin's status is "default" and the player enters `take the pumpkin`, Bishop's Map will display "You take the pumpkin," and the player's inventory will have a pumpkin added to it.

But this example leaves out one case: What if you want to allow the player to `take` the pumpkin after they `smash the pumpkin`? All we have to do is add another entry into the "take" object:
```json
"town square": {
    ...
    "items" : {
        "pumpkin" : {
            "name" : "pumpkin",
            "status" : "default",
            "take" : {
                "default" : "You take the pumpkin.",
                "smash" : "You scrape up the pumpkin goop and drop what you can into your backpack. It's... gross."
            },
            "states" : ...
        }
    }
}
```
That's it! Now, when the player types `take the pumpkin`, the message they receive is based on the pumpkin's current status: If it's just sitting there, the player simply takes the pumpkin. But if the pumpkin has been smashed, the game engine tells them that they're scraping up the gloppy remains of the pumpkin. (If you wanted to prevent the player from taking the pumpkin after they `smash` it, all you have to do is leave that state out of the "take" object. "Take" commands are only processed when the item is in a state that is included in the "take" object.)

### status
[string] *required*

Initially, this is just the name of the state the item is in when it's just lying around, waiting to be acted upon. "Default" is probably a safe one to go with here, but in some cases, such as a torch, you might use something like "unlit" to be more descriptive, and also because it's a state to which the object might actually return.

### states
[object] *required*

This is another object inside the item, in which we store all the different states in which the object can exist, and what the player is told as they move between them.

The states, for all effective purposes, double as a list of verbs that can be done to the object. "Smash," for example, is the state an object is in after it was lying around and the player destroyed it by saying something like `smash lantern`.

*Example:*<br>
```json
"pumpkin" : {
	"name" : "big pumpkin",
	"messages" : {
		"examine" : "Seems like a pretty standard pumpkin. Maybe a little too mushy on top.",
		"eat" : "The pumpkin would taste disgusting as it is, and you don't have time to make a pie."
	},
	"status" : "default",
	"states" : {
		"default" : {...},
		"smash" : {...}
	}
	...
}
```

#### descriptor
[string] *required*

The text displayed to the player when they are in the same room as the item. Each state the item could be in needs to have a separate descriptor – even if it's blank. This text will appear in a room's description, after the "description" but before the listing of what rooms are in which direction.

*Example:*
```json
"pumpkin" : {
	"name" : "big pumpkin",
	"messages" : {
		"examine" : "Seems like a pretty standard pumpkin. Maybe a little too mushy on top.",
		"eat" : "The pumpkin would taste disgusting as it is, and you don't have time to make a pie."
	},
	"status" : "default",
	"states" : {
		"default" : {
			"descriptor" : "A really big pumpkin sits on the ground here."
			...
		},
		"smash" : {
			"descriptor" : "The gloppy old remains of a pumpkin sit in a gross little pile here."
			...
		},
		"carve" : {
			"descriptor" : "An amateurish but friendly looking jack-o-lantern sits on the ground here."
			...
		}
	}
}
```

#### requires
[string]

This is a property to add to a particular state to require that an item be used to move the item into that state. The property you're assigning (as of v0.2) is the term by which the player would have referred to the object initially -- the "(item name)" entry from the top of this page. For example:
```
```json
"pumpkin" : {
	"name" : "big pumpkin",
	"messages" : {
		"examine" : "Seems like a pretty standard pumpkin. Maybe a little too mushy on top.",
		"eat" : "The pumpkin would taste disgusting as it is, and you don't have time to make a pie."
	},
	"status" : "default",
	"states" : {
		"default" : {
			"descriptor" : "A really big pumpkin sits on the ground here."
			...
		},
		"smash" : {
			"descriptor" : "The gloppy old remains of a pumpkin sit in a gross little pile here."
			...
		},
		"carve" : {
			"requires" : "knife",
			"descriptor" : "An amateurish but friendly looking jack-o-lantern sits on the ground here."
			...
		}
	}
}
```
All we changed here was to say that the player can't simply enter `carve the pumpkin` -- instead, they need to `carve the pumpkin with the knife`, or else it will simply say the command isn't possible. *(Because of the way articles are removed from commands, `carve the pumpkin with the knife` could be shortened to `carve pumpkin knife` and it would still work.)*

One handy trick: You can put rejection messages for verbs that require tools in that item's "messages" section, like this:
```json
"pumpkin" : {
	"name" : "big pumpkin",
	"messages" : {
		"examine" : "Seems like a pretty standard pumpkin. Maybe a little too mushy on top.",
		"eat" : "The pumpkin would taste disgusting as it is, and you don't have time to make a pie.",
		"carve" : "You poke at the pumpkin with your finger, but it's not particularly effective. If only you had some kind of tool to carve with..."
	},
	"status" : "default",
	"states" : {
		"default" : {
			"descriptor" : "A really big pumpkin sits on the ground here."
			...
		},
		"smash" : {
			"descriptor" : "The gloppy old remains of a pumpkin sit in a gross little pile here."
			...
		},
		"carve" : {
			"requires" : "knife",
			"descriptor" : "An amateurish but friendly looking jack-o-lantern sits on the ground here."
			...
		}
	}
}
```
Because messages aren't evaluated until after it's been determined that the command doesn't have any other potential meanings, a "carve" message in "messages" will only get printed if the `carve pumpkin` command didn't actually work.

#### changes
See [[the article on change processing|Modifying game state from within the game]] for how to changes values elsewhere in the game when an object is moved into a particular state.

#### from
[object] *required*

This is another entry inside each of the item's possible states – you can *technically* exclude it from a state's description, but that will essentially make it impossible for the player to ever directly move the item into that state.

It's the transitory message the player sees when they move an item between states, and it also serves as a list of allowed transitions. If you `smash the pumpkin`, for example, you can no longer `carve the pumpkin`. See why below:

*Example:*<br>
```json
"pumpkin" : {
	"name" : "big pumpkin",
	"status" : "default",
	"states" : {
		"default" : {
			"descriptor" : "A really big pumpkin sits on the ground here."
		},
		"smash" : {
			"descriptor" : "The gloppy old remains of a pumpkin sit in a gross little pile here.",
			"from" : {
				"default" : "You raise the pumpkin high above your head and throw it at the ground with all your strength. It splatters with a satisfying crack-splunk.",
				"carve" : "You grab the jack-o-lantern you just finished carving and throw it as far as you can. When it lands, it splatters with a satisfying crack-splunk."
			}
		},
		"carve" : {
			"descriptor" : "An amateurish but friendly looking jack-o-lantern sits on the ground here.",
			"from" : {
				"default" : "You sit for a few minutes, poking at the front of the pumpkin with a sharp stick you've found nearby. When you're done, Something that looks sort of like a face is carved into the front of the pumpkin."
			}
		}
	}
}
```

If a player tries to move an item into a state, but the state it's currently in is not mentioned in the new state's "from" block, the command will be rejected. In the above example, you can smash the pumpkin after carving it (you smash a jack-o-lantern instead), but there is no entry for "carve" in the "from" property of the "carve" state.

Processing this pumpkin's states is pretty straightforward: It starts in "default." If the player types `smash pumpkin`, the engine will follow the following steps:

1. It will see that "pumpkin" is the direct object in this command.
1. It will look in the current room's "items" property to see if "pumpkin" is one of them.
1. Finding "pumpkin" in the list of items, it will look to see if "smash" is one of the possible states in which the pumpkin can be put.
1. Finding that "smash" is indeed a valid state for "pumpkin," it will look inside the "from" property of the pumpkin's "smash" state, to see if the current status of the pumpkin ("default," in this case) is a state from which the player is allowed to `smash` it.
1. It will find that the player is allowed to move the pumpkin from the "default" state to the "smash" state, and so will change the pumpkin's state to "smash." It will also display the message associated with moving the pumpkin from "default" to "smash" -- in the example above, that term would be "You raise the pumpkin high above your head and throw it at the ground with all your strength. It splatters with a satisfying crack-splunk." (This transitory message will be printed in the "messages" box, not the "descriptions" box in which the room's description appears. The description will be reloaded, however, so any changes made to the room will be portrayed -- including the new state of the item in question.)

## Synonyms
Like with [actions](https://github.com/rabdill/bishops_map/wiki/Adding-actions-to-rooms#synonyms), you can attach synonyms to items *and* to states in which the items can be put -- so `take lighter` can be the same as `grab lighter` can be the same as `pick up zippo`, if you want them to be. The two objects you can add to a room's "synonyms" property for modifying items are "items" and "item states," which will provide the parser alternative words for recognizing verbs and direct objects.

For items, you only need to create the "items" entry in the "synonyms" of the room, then associate the items with a list of their synonyms (i.e. `"lighter" : ["zippo"]`. Note that the synonyms are wrapped in a list here, despite there being only one. *Synonyms always need to be inside a list*. They won't work in other formats.

In a "synonyms" object in your room, synonyms for item states are stored alongside any synonyms for actions, all in a group called "actions. If you had a room with a frog in it, for example, and the action you were accounting for was `pet the frog`, it might look like this:
```
"synonyms" : {
	"actions" : {
		"pet" : ["tickle", "feel", "touch"]
	}
}
```
*(Note: Because the states in the "synonyms" section aren't associated with a particular item, these synonyms set here will apply to ANY items and actions in the room. So above, if you could `tickle` the frog, but had the option to `pet` a whale, `tickle the whale` would ALSO be interpreted as `pet whale`.)*

For the "lighter" example above, for instance, this is how you would structure that part of the room's description:

```json
"parking lot" : {
	"type" : "room",
	...
	"items" {
		"lighter" : {
			"name" : "silver Zippo lighter",
			"status" : "default",
			"states" : {
				"default" : {
					"descriptor" : "A shiny lighter is on the ground."
				},
				"take" : {
					"descriptor" : "",
					"from" : {
						"default" : "You bend down and snatch up the lighter. It's still warm."
					}
				},
		"		kick" : {
					"descriptor" : "",
					"from" : {
						"default" : "You take two steps and kick the lighter as hard as you can. It skitters across the pavement and lands somewhere in a little shrub across the way."
					}
				}
			}
		}
	}
	"synonyms" : {
		"actions" : {
			"lighter" : {
				"take" : ["grab", "pick"]
			}
		},
		"items" : {
			"lighter" : ["zippo"]
		}
	}
}
```
*Note: Even if there is only one synonym, as above for "lighter," >>you must wrap the synonyms in an array.<< Writing `"lighter" : "zippo"` won't work; `"lighter" : ["zippo"]` will.*

## Special commands
Some states have other consequences automatically attached to them when an item is moved into them.

### take
Inventory items are grouped by the "name" property of the items being taken, so consistency is important. If the player takes the big pumpkin off of the porch, for example, their inventory would read:
```
big pumpkin x 1
```
Later, if the player finds another pumpkin, say, in the forest, you would probably want them to be grouped in the inventory as well, so making the name ("big pumpkin") match would be important, so the inventory will look like this:
```
big pumpkin x 2
```
If you make the name something different -- "heavy pumpkin," for example, then they won't be grouped properly in the inventory, and it will look like this:
```
big pumpkin x 1
heavy pumpkin x 1
```

### drop
Works essentially in the opposite way of `take`: The player has one of that item deducted from inventory, and the item is placed into the room in which the player has decided to `drop` it.

*Note: When a dropped item is put into a room, it is placed there **in the state it was picked up**. So if you `smash the pumpkin`, then `take the pumpkin`, then `drop the pumpkin` in some other room, that other room will suddenly have a pile of smashed-up pumpkin goop on the floor.*
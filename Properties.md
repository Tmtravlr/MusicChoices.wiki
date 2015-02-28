[Music Choices](https://github.com/Tmtravlr/MusicChoices/wiki)
=============
###### By Tmtravlr

***

# Properties

###### [[Back](https://github.com/Tmtravlr/MusicChoices/wiki#list-of-all-types-to-add-in-soundsjson)]

### "Weight"

***

**Description:** The chance of this music track playing (higher means more likely). It's compared to the weights of other music tracks playing in the same situation.

**Type:** integer

**Possible Values:** Integer bigger than 0. Ex: 1, 2, 3, ect.

**Default:** 1

**Example:** `"Weight": 10`

***

###### [[Back](https://github.com/Tmtravlr/MusicChoices/wiki#list-of-all-types-to-add-in-soundsjson)]

***

### "Overlap"

***

**Description:** If this is true, when this music plays it will not stop any music currently playing. It's mostly useful for "event" music like the achievement music.

**Type:** boolean

**Possible Values:** true, false

**Default:** false

**Example:** `"Overlap": true`

***

###### [[Back](https://github.com/Tmtravlr/MusicChoices/wiki#list-of-all-types-to-add-in-soundsjson)]

***

### "Menu"

***

**Description:** If this is true, this music track will only play in the main menu.

**Type:** boolean

**Possible Values:** true, false

**Default:** false

**Example:** `"Menu": true` 

***

###### [[Back](https://github.com/Tmtravlr/MusicChoices/wiki#list-of-all-types-to-add-in-soundsjson)]

***

### "Credits"

***

**Description:** If this is true, this music track will only play when the credits run.

**Type:** boolean

**Possible Values:** true, false

**Default:** false

**Example:** `"Credits": true`

***

###### [[Back](https://github.com/Tmtravlr/MusicChoices/wiki#list-of-all-types-to-add-in-soundsjson)]

***

### "Boss"

***

**Description:** This music track will play when you fight a boss of the specified types and NBT if you include it. The track will play when you look at the boss and will continue until you move away from the boss or you kill it.

**Type:** list of tags

**Possible Values:**  
List of tags in the format  
```
[
	{
		"Entity": "Entity's Name",
		"Data": "Entity NBT (optional)"
	},
	...
]
```

**Default:** Empty

**Example:**  
```
"Boss": 
[ 
	{ 
		"Entity":"WitherBoss" 
	}, 
	{ 
		"Entity":"Zombie", 
		"Data": "{CustomName:"Bob the Destroyer"}"
	}
]
```

***

###### [[Back](https://github.com/Tmtravlr/MusicChoices/wiki#list-of-all-types-to-add-in-soundsjson)]

***

### "Victory"

***

**Description:** This music track will play when you kill a boss of the specified type and NBT if you include it. Plays when the tracked boss dies. Could be a "conclusion" victory jingle for the above boss music.

**Type:** list of tags

**Possible Values:**  
List of tags in the format  
```
[
	{
		"Entity": "Entity's Name",
		"Data": "Entity NBT (optional)"
	},
	...
]
```

**Default:** Empty

**Example:**  
```
"Victory": 
[ 
	{ 
		"Entity":"WitherBoss" 
	}, 
	{ 
		"Entity":"Zombie", 
		"Data": "{CustomName:"Bob the Destroyer"}"
	}
]
```  

***

###### [[Back](https://github.com/Tmtravlr/MusicChoices/wiki#list-of-all-types-to-add-in-soundsjson)]

***

### "Achievements"

***

**Description:** Plays a music track when you get the specified achievements.

**Type:** list of Strings

**Possible Values:** List containing unlocalized names of achievements. Alternately, you can just put "Achievement": "all" to make it play for all achievements.

**Default:** Empty

**Example:**  
```
"Achievements": 
[ 
	"achievement.buildWorkBench", 
	"achievement.diamonds"
]
```

***

###### [[Back](https://github.com/Tmtravlr/MusicChoices/wiki#list-of-all-types-to-add-in-soundsjson)]

***

### "Event"

***

**Description:** The music track will play when a certain event happens.

**Type:** String

**Possible Values:**  
"Death" (Plays when you die),  
"Respawn" (Plays when you respawn after death),  
"Login" (Plays when you log in)

**Default:** None

**Example:** `"Event": "Login"`

***

###### [[Back](https://github.com/Tmtravlr/MusicChoices/wiki#list-of-all-types-to-add-in-soundsjson)]

***

### "Gamemodes"

***

**Description:** Specify what gamemode(s) you need to be for this music to play.

**Type:** list of integers

**Possible Values:** 0, 1, 2 (0 is survival, 1 is creative, and 2 is adventure)

**Default:** all of them

**Example:**  
```
"Gamemode": 
[ 
	1,
	2
]
```

***

###### [[Back](https://github.com/Tmtravlr/MusicChoices/wiki#list-of-all-types-to-add-in-soundsjson)]

***

### "Biomes"

***

**Description:** The music tracks will only play if you are in the specified biomes.

**Type:** list of Strings

**Possible Values:** Any biome names

**Default:** All biomes

**Example:**  
```
"Biomes":
[
	"Ocean",
	"River"
]
```

***

###### [[Back](https://github.com/Tmtravlr/MusicChoices/wiki#list-of-all-types-to-add-in-soundsjson)]

***

### "Biome Types"

***

**Description:** The music tracks will only play if you are in the specified forge biome types.

**Type:** list of Strings

**Possible Values:** "HOT", "COLD", "SPARSE", "DENSE", "WET", "DRY", "SAVANNA", "CONIFEROUS", "JUNGLE", "SPOOKY", "DEAD", "LUSH", "NETHER", "END", "MUSHROOM", "MAGICAL", "OCEAN", "RIVER", "WATER", "MESA", "FOREST", "PLAINS", "MOUNTAIN", "HILLS", "SWAMP", "SANDY", "SNOWY", "WASTELAND", "BEACH"

**Default:** All biome types

**Example:**  
```
"Biome Types":
[
	"DENSE",
	"JUNGLE"
]
```

***

###### [[Back](https://github.com/Tmtravlr/MusicChoices/wiki#list-of-all-types-to-add-in-soundsjson)]

***

### "Dimensions"

***

**Description:** The music tracks will only play if you are in the specified dimension.

**Type:** list of integers

**Possible Values:** Any integers representing dimension ids.

**Default:** All dimensions 

**Example:**  
```
"Dimensions":
[
	-1,
	1
]
```

***

###### [[Back](https://github.com/Tmtravlr/MusicChoices/wiki#list-of-all-types-to-add-in-soundsjson)]

***

### "Dimension Blacklist"

***

**Description:** The music tracks will **not** play if you are in the specified dimensions. Useful for mods like Mystcraft that add dimensions dynamically (so you can add music tracks that play in those but not the overworld and such).

**Type:** list of integers

**Possible Values:** Any integers representing dimension ids.

**Default:** Empty

**Example:**  
```
"Dimension Blacklist":
[
	-1,
	0
]
```

***

###### [[Back](https://github.com/Tmtravlr/MusicChoices/wiki#list-of-all-types-to-add-in-soundsjson)]

***

### "Lighting"

***

**Description:** Specify what lighting you want this music to play in.

**Type:** list of Strings

**Possible Values:** "Sun", "Moon", "Dark", "Light" (torches, lava, glowstone, etc.)

**Default:** All of them

**Example:**  
```
"Lighting":
[
	"Sun",
	"Light"
]
```

***

###### [[Back](https://github.com/Tmtravlr/MusicChoices/wiki#list-of-all-types-to-add-in-soundsjson)]

***

### "Entities"

***

**Description:** The music tracks will only play if you are within 16 meters of the specified entities.

**Type:** list of Strings

**Possible Values:** All the entity ids

**Default:** Empty

**Example:**  
```
"Entities": 
[
	"Creeper",
	"Villager"
]
```

***

###### [[Back](https://github.com/Tmtravlr/MusicChoices/wiki#list-of-all-types-to-add-in-soundsjson)]

***

### "Blocks"

***

**Description:** The music tracks will only play if you are within 16 meters of the specified blocks.

**Type:** list of Strings

**Possible Values:** All the block ids

**Default:** Empty

**Example:**  
```
"Blocks": 
[
	"minecraft:emerald_ore",
	"minecraft:diamond_ore"
]
```

***

###### [[Back](https://github.com/Tmtravlr/MusicChoices/wiki#list-of-all-types-to-add-in-soundsjson)]

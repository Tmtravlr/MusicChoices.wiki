[Music Choices](https://github.com/Tmtravlr/MusicChoices/wiki)
=============
###### By Tmtravlr

***

# Properties

###### [[Back](https://github.com/Tmtravlr/MusicChoices/wiki#list-of-all-types-to-add-in-soundsjson)]

### "overlap"

***

**Description:** If this is true, when this music plays it will not stop any music currently playing. It's mostly useful for "event" music like the achievement music.

**Type:** boolean

**Possible Values:** true, false

**Default:** false

**Example:** `"overlap": true`

***

###### [[Back](https://github.com/Tmtravlr/MusicChoices/wiki#list-of-all-types-to-add-in-soundsjson)]

***

### "menu"

***

**Description:** If this is true, this music track will only play in the main menu.

**Type:** boolean

**Possible Values:** true, false

**Default:** false

**Example:** `"menu": true` 

***

###### [[Back](https://github.com/Tmtravlr/MusicChoices/wiki#list-of-all-types-to-add-in-soundsjson)]

***

### "credits"

***

**Description:** If this is true, this music track will only play when the credits run.

**Type:** boolean

**Possible Values:** true, false

**Default:** false

**Example:** `"credits": true`

***

###### [[Back](https://github.com/Tmtravlr/MusicChoices/wiki#list-of-all-types-to-add-in-soundsjson)]

***

### "boss"

***

**Description:** This music track will play when you fight a boss of the specified NBT if you include it. The track will play when you look at the boss and will continue until you move away from the boss or you kill it.

**Type:** string

**Possible Values:**  
String representing the entity's NBT values. Note that the mod will try to find a match for all the entity tags present. The entity type can (but doesn't have to!) be present as id:<Entity Type>.

**Default:** Empty

**Example:**  
```
"boss": "{id:WitherBoss}"
```

or also

```
"boss": "{id:Zombie, CustomName:\"Bob the Destroyer\", CanPickUpLoot:true}"
```

***

###### [[Back](https://github.com/Tmtravlr/MusicChoices/wiki#list-of-all-types-to-add-in-soundsjson)]

***

### "victory"

***

**Description:** This music track will play when you kill a boss of the specified type and NBT if you include it. Plays when the tracked boss dies. Could be a "conclusion" victory jingle for the above boss music.

**Type:** string

**Possible Values:**  
String representing the entity's NBT values. Note that the mod will try to find a match for all the entity tags present. The entity type can (but doesn't have to!) be present as id:<Entity Type>.

**Default:** Empty

**Example:**  
```
"victory": "{id:WitherBoss}"
```

or also

```
"victory": "{id:Zombie, CustomName:\"Bob the Destroyer\", CanPickUpLoot:true}"
```

***

###### [[Back](https://github.com/Tmtravlr/MusicChoices/wiki#list-of-all-types-to-add-in-soundsjson)]

***

### "achievements"

***

**Description:** Plays a music track when you get the specified achievements.

**Type:** list of Strings

**Possible Values:** List containing unlocalized names of achievements. Alternately, you can just put "Achievement": "all" to make it play for all achievements.

**Default:** Empty

**Example:**  
```
"achievements": 
[ 
	"achievement.buildWorkBench", 
	"achievement.diamonds"
]
```

***

###### [[Back](https://github.com/Tmtravlr/MusicChoices/wiki#list-of-all-types-to-add-in-soundsjson)]

***

### "event"

***

**Description:** The music track will play when a certain event happens. Note that it works with the biome/dimension/etc. conditions.

**Type:** String

**Possible Values:**  
"death" (Plays when you die),  
"respawn" (Plays when you respawn after death),  
"login" (Plays when you log in),  
"sunrise" (Plays when the sun rises),  
"sunset" (Plays when the sun sets)

**Default:** None

**Example:** `"event": "login"`

***

###### [[Back](https://github.com/Tmtravlr/MusicChoices/wiki#list-of-all-types-to-add-in-soundsjson)]

***

### "creative"

***

**Description:** Specify if you should be in creative mode for this music to play. True means only creative mode, false means only adventure/survival mode, and any means any gamemode.

**Type:** String (or boolean)

**Possible Values:** "true", "false", "any"

**Default:** "any"

**Example:** `"creative": "true"`

***

###### [[Back](https://github.com/Tmtravlr/MusicChoices/wiki#list-of-all-types-to-add-in-soundsjson)]

***

### "biomes"

***

**Description:** The music tracks will only play if you are in the specified biomes.

**Type:** list of Strings

**Possible Values:** Any biome names

**Default:** All biomes

**Example:**  
```
"biomes":
[
	"Ocean",
	"River"
]
```

***

###### [[Back](https://github.com/Tmtravlr/MusicChoices/wiki#list-of-all-types-to-add-in-soundsjson)]

***

### "biome types"

***

**Description:** The music tracks will only play if you are in the specified forge biome types.

**Type:** list of Strings

**Possible Values:** "HOT", "COLD", "SPARSE", "DENSE", "WET", "DRY", "SAVANNA", "CONIFEROUS", "JUNGLE", "SPOOKY", "DEAD", "LUSH", "NETHER", "END", "MUSHROOM", "MAGICAL", "OCEAN", "RIVER", "WATER", "MESA", "FOREST", "PLAINS", "MOUNTAIN", "HILLS", "SWAMP", "SANDY", "SNOWY", "WASTELAND", "BEACH"

**Default:** All biome types

**Example:**  
```
"biome types":
[
	"DENSE",
	"JUNGLE"
]
```

***

###### [[Back](https://github.com/Tmtravlr/MusicChoices/wiki#list-of-all-types-to-add-in-soundsjson)]

***

### "dimensions"

***

**Description:** The music tracks will only play if you are in the specified dimensions.

**Type:** list of integers

**Possible Values:** Any integers representing dimension ids.

**Default:** All dimensions 

**Example:**  
```
"dimensions":
[
	-1,
	1
]
```

***

###### [[Back](https://github.com/Tmtravlr/MusicChoices/wiki#list-of-all-types-to-add-in-soundsjson)]

***

### "dimension blacklist"

***

**Description:** The music tracks will **not** play if you are in the specified dimensions. Useful for mods like Mystcraft that add dimensions dynamically (so you can add music tracks that play in those but not the overworld and such).

**Type:** list of integers

**Possible Values:** Any integers representing dimension ids.

**Default:** Empty

**Example:**  
```
"dimension blacklist":
[
	-1,
	0
]
```

***

###### [[Back](https://github.com/Tmtravlr/MusicChoices/wiki#list-of-all-types-to-add-in-soundsjson)]

***

### "lighting"

***

**Description:** Specify what lighting you want this music to play in. Sun and Moon will specifically play in daylight and moonlight, and Light and Dark will play in light and dark areas when not in sunlight/moonlight (so indoors/underground).

**Type:** list of Strings

**Possible Values:** "sun", "moon", "dark", "light"

**Default:** All of them

**Example:**  
```
"lighting":
[
	"sun",
	"light"
]
```

***

###### [[Back](https://github.com/Tmtravlr/MusicChoices/wiki#list-of-all-types-to-add-in-soundsjson)]

***

### "weather"

***

**Description:** Specify what weather you want this music to play in. Note that it doesn't matter if you are in a snowy area or desert, it depends on the internal weather (what you get when you use /weather rain and such).

**Type:** list of Strings

**Possible Values:** "rain", "storm", "clear"

**Default:** All of them

**Example:**  
```
"lighting":
[
	"rain",
	"storm"
]
```

***

###### [[Back](https://github.com/Tmtravlr/MusicChoices/wiki#list-of-all-types-to-add-in-soundsjson)]

***

### "height minimum"

***

**Description:** Specify the minimum height you want this music to play in.

**Type:** Integer

**Possible Values:** smallest integer value to largest integer value

**Default:** smallest integer value

**Example:** `"height minimum": 32`

***

###### [[Back](https://github.com/Tmtravlr/MusicChoices/wiki#list-of-all-types-to-add-in-soundsjson)]

***

### "height max"

***

**Description:** Specify the maximum height you want this music to play in.

**Type:** Integer

**Possible Values:** smallest integer value to largest integer value

**Default:** largest integer value

**Example:** `"height maximum": 64`

***

###### [[Back](https://github.com/Tmtravlr/MusicChoices/wiki#list-of-all-types-to-add-in-soundsjson)]

***

### "entities"

***

**Description:** The music tracks will only play if you are within roughly 16 meters of the specified entities.

**Type:** list of Strings

**Possible Values:** All the entity ids

**Default:** Empty

**Example:**  
```
"entities": 
[
	"Creeper",
	"Villager"
]
```

***

###### [[Back](https://github.com/Tmtravlr/MusicChoices/wiki#list-of-all-types-to-add-in-soundsjson)]

***

### "blocks"

***

**Description:** The music tracks will only play if you are within roughly 16 meters of the specified blocks.

**Type:** list of Strings

**Possible Values:** All the block ids

**Default:** Empty

**Example:**  
```
"blocks": 
[
	"minecraft:emerald_ore",
	"minecraft:pumpkin"
]
```

***

###### [[Back](https://github.com/Tmtravlr/MusicChoices/wiki#list-of-all-types-to-add-in-soundsjson)]

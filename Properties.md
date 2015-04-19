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

### "priority"

***

**Description:** This is the priority of this song being chosen. If multiple songs can play in a certain scenario, a song with a higher priority will always be chosen.

**Type:** integer

**Possible Values:** any integer > 0

**Default:** 1

**Example:** `"priority": 2`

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

**Description:** This music track will play when you fight a boss of the specified NBT. The track will play when you look at the boss and will continue until you move away from the boss or you kill it.

**Type:** list of strings

**Possible Values:**  
List of strings representing the entities' NBT values. Note that the mod will try to find a match for all the entity tags present. The entity type can (but doesn't have to!) be present as `id:<Entity Type>`.

**Default:** Empty

**Example:**  
```
"boss": 
[
	"{id:WitherBoss}",
	"{id:Zombie, CustomName:\"Bob the Destroyer\", CanPickUpLoot:true}"
]
```

***

###### [[Back](https://github.com/Tmtravlr/MusicChoices/wiki#list-of-all-types-to-add-in-soundsjson)]

### "boss stop"

***

**Description:** This music track will play when the above boss music ends without a victory (when the entity despawns or moves into an unloaded area).

**Type:** list of strings

**Possible Values:**  
List of strings representing the entities' NBT values. Note that the mod will try to find a match for all the entity tags present. The entity type can (but doesn't have to!) be present as `id:<Entity Type>`.

**Default:** Empty

**Example:**  
```
"boss stop": 
[
	"{id:WitherBoss}",
	"{id:Zombie, CustomName:\"Bob the Destroyer\", CanPickUpLoot:true}"
]
```

***

###### [[Back](https://github.com/Tmtravlr/MusicChoices/wiki#list-of-all-types-to-add-in-soundsjson)]

***

### "victory"

***

**Description:** This music track will play when you kill a boss of the specified NBT. Plays when the tracked boss dies. Could be a "conclusion" victory jingle for the above boss music.

**Type:** list of strings

**Possible Values:**  
List of strings representing the entities' NBT values. Note that the mod will try to find a match for all the entity tags present. The entity type can (but doesn't have to!) be present as id:`<Entity Type>`.

**Default:** Empty

**Example:**  
```
"victory": 
[
	"{id:WitherBoss}",
	"{id:Zombie, CustomName:\"Bob the Destroyer\", CanPickUpLoot:true}"
]
```

***

###### [[Back](https://github.com/Tmtravlr/MusicChoices/wiki#list-of-all-types-to-add-in-soundsjson)]

### "battle"

***

**Description:** This music track will play when fighting a certain type of mob. The track will play when you hit the entity or the entity hits you, and will continue as long as there are entities of that type within a certain distance of you (by default 8 blocks).

**Type:** list of strings

**Possible Values:**  
List of entity IDs.

**Default:** Empty

**Example:**  
```
"battle": 
[
	"Zombie",
	"Silverfish"
]
```

***

###### [[Back](https://github.com/Tmtravlr/MusicChoices/wiki#list-of-all-types-to-add-in-soundsjson)]

### "battle blacklist"

***

**Description:** This battle track will play when fighting every entity (well, by default only monsters) _except_ the entities in this list.

**Type:** list of strings

**Possible Values:**  
List of entity IDs.

**Default:** Empty

**Example:**  
```
"battle blacklist": 
[
	"Zombie",
	"Silverfish"
]
```

***

###### [[Back](https://github.com/Tmtravlr/MusicChoices/wiki#list-of-all-types-to-add-in-soundsjson)]

### "battle stop"

***

**Description:** This music track will play when you finish fighting a certain type of mob and the battle music ends (regardless of why it ends).

**Type:** list of strings

**Possible Values:**  
List of entity IDs.

**Default:** Empty

**Example:**  
```
"battle stop": 
[
	"Zombie",
	"Silverfish"
]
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

### "biome blacklist"

***

**Description:** The music tracks will _not_ play if you are in the specified biomes.

**Type:** list of Strings

**Possible Values:** Any biome names

**Default:** Empty

**Example:**  
```
"biome blacklist":
[
	"Sky",
	"Flower Forest"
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

### "biome type blacklist"

***

**Description:** The music tracks will _not_ play if you are in the specified forge biome types.

**Type:** list of Strings

**Possible Values:** "HOT", "COLD", "SPARSE", "DENSE", "WET", "DRY", "SAVANNA", "CONIFEROUS", "JUNGLE", "SPOOKY", "DEAD", "LUSH", "NETHER", "END", "MUSHROOM", "MAGICAL", "OCEAN", "RIVER", "WATER", "MESA", "FOREST", "PLAINS", "MOUNTAIN", "HILLS", "SWAMP", "SANDY", "SNOWY", "WASTELAND", "BEACH"

**Default:** All biome types

**Example:**  
```
"biome type blacklist":
[
	"RIVER",
	"OCEAN",
	"WATER"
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

**Description:** Specify what lighting you want this music to play in. "sun" and "moon" will specifically play in daylight and moonlight, and "light" and "dark" will play in light and dark areas when not in sunlight/moonlight (so indoors/underground).

**Type:** list of Strings

**Possible Values:**  
"sun" (Plays when you are standing in sunlight),  
"moon" (Plays when you are standing in moonlight),  
"light" (Plays when you are standing in "artifical" torch/glowstone/ect. light),  
"dark" (Plays when you are standing in darkness)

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

### "time"

***

**Description:** Specify what time you want this music to play. Music marked "day" will play during the day and "night" will play during the night.

**Type:** list of Strings

**Possible Values:**  
"day",  
"night"

**Default:** Both

**Example:**  
```
"time":
[
	"day"
]
```

***

###### [[Back](https://github.com/Tmtravlr/MusicChoices/wiki#list-of-all-types-to-add-in-soundsjson)]

***

### "weather"

***

**Description:** Specify what weather you want this music to play in. Note that it doesn't matter if you are in a snowy area or desert, it depends on the global weather (what you get when you use /weather rain and such).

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

### "height maximum"

***

**Description:** Specify the maximum height you want this music to play in.

**Type:** Integer

**Possible Values:** smallest integer value to largest integer value

**Default:** largest integer value

**Example:** `"height maximum": 64`

***

###### [[Back](https://github.com/Tmtravlr/MusicChoices/wiki#list-of-all-types-to-add-in-soundsjson)]

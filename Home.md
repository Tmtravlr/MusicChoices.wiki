[Music Choices](https://github.com/Tmtravlr/MusicChoices/wiki)
=============
###### By Tmtravlr

***

Welcome to the Music Choices Wiki! Here I'll provide some instructions and directions about what this mod does and how to use it.

Table of Contents:  
* [Description](https://github.com/Tmtravlr/MusicChoices/wiki#description)
* [Installing and Setting Up](https://github.com/Tmtravlr/MusicChoices/wiki#installing-and-setting-up)
* [List of All Types to Add in sounds.json](https://github.com/Tmtravlr/MusicChoices/wiki#list-of-all-types-to-add-in-soundsjson)

***

### Description

This mod lets you add music files that can play in very specific situations. They can play based on things like biome, light level, and dimension. The can also play when a certain event happens, like when you die, or when you get an achievement.

***

### Installing and Setting Up

First of all, here are some quick tutorials for setting up the mod.

* Installing the mod  
* Setting up the resource pack  
* Adding new music to the resource pack

***

### List of All Types to Add in sounds.json

Here is a list of all of the json tags you can add in the sounds.json file to change where the music plays.

| Name | Description |
| -----| -----------:|
| ["Weight"](https://github.com/Tmtravlr/MusicChoices/wiki/Properties#weight) | The chance of the music track playing (higher means more likely). It's compared to the weights of other music tracks playing in the same situation.
| ["Overlap"](https://github.com/Tmtravlr/MusicChoices/wiki/Properties#overlap) | If this is true, when the music plays it will not stop any music currently playing. It's mostly useful for "event" music like the achievement music.
| ["Menu"](https://github.com/Tmtravlr/MusicChoices/wiki/Properties#menu) | If this is true, the music track will only play in the main menu.
| ["Credits"](https://github.com/Tmtravlr/MusicChoices/wiki/Properties#credits) | If this is true, the music track will only play when the credits run.
| ["Boss"](https://github.com/Tmtravlr/MusicChoices/wiki/Properties#boss) | The music track will play when you fight a boss of the specified types and NBT if you include it. The track will play when you look at the boss and will continue until you move away from the boss or you kill it.
| ["Victory"](https://github.com/Tmtravlr/MusicChoices/wiki/Properties#victory) | The music track will play when you kill a boss of the specified type and NBT if you include it. Plays when the tracked boss dies. Could be a "conclusion" victory jingle for the above boss music.
| ["Achievements"](https://github.com/Tmtravlr/MusicChoices/wiki/Properties#achievements) | Plays a music track when you get the specified achievements.
| ["Event"](https://github.com/Tmtravlr/MusicChoices/wiki/Properties#event) | The music track will play when a certain event happens.
| ["Gamemodes"](https://github.com/Tmtravlr/MusicChoices/wiki/Properties#gamemodes) | Specify what gamemode(s) you need to be for this music to play.
| ["Biomes"](https://github.com/Tmtravlr/MusicChoices/wiki/Properties#biomes) | The music tracks will only play if you are in the specified biomes.
| ["Biome Types"](https://github.com/Tmtravlr/MusicChoices/wiki/Properties#biome-types) | The music tracks will only play if you are in the specified forge biome types.
| ["Dimensions"](https://github.com/Tmtravlr/MusicChoices/wiki/Properties#dimensions) | The music tracks will only play if you are in the specified dimensions.
| ["Dimension Blacklist"](https://github.com/Tmtravlr/MusicChoices/wiki/Properties#dimension-blacklist) | The music tracks will **not** play if you are in the specified dimensions. Useful for mods like Mystcraft that add dimensions dynamically (so you can add music tracks that play in those but not the overworld and such).
| ["Lighting"](https://github.com/Tmtravlr/MusicChoices/wiki/Properties#lighting) | Specify what lighting you want this music to play in.
| ["Entities"](https://github.com/Tmtravlr/MusicChoices/wiki/Properties#entities) | The music tracks will only play if you are within 16 meters of the specified entities.
| ["Blocks"](https://github.com/Tmtravlr/MusicChoices/wiki/Properties#blocks) | The music tracks will only play if you are within 16 meters of the specified blocks.
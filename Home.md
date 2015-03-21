[Music Choices](https://github.com/Tmtravlr/MusicChoices/wiki)
=============
###### By Tmtravlr

***

Welcome to the Music Choices Wiki! Here I'll provide some instructions and directions about what this mod does and how to use it.

***

Table of Contents:  
* [Description](https://github.com/Tmtravlr/MusicChoices/wiki#description)
* [Installing and Setting Up](https://github.com/Tmtravlr/MusicChoices/wiki#installing-and-setting-up)
* [List of All Types to Add in sounds.json](https://github.com/Tmtravlr/MusicChoices/wiki#list-of-all-types-to-add-in-soundsjson)
* [List of Options to Add in sounds.json](https://github.com/Tmtravlr/MusicChoices/wiki#list-of-options-to-add-in-soundsjson)

***

### Description

This mod gives you more control over when and where music tracks play. It lets you add music files that play in very specific situations. They can play based on things like biome, light level, and dimension. The can also play when a certain event happens, like when you die, or when you get an achievement.

***

### Installing and Setting Up

First of all, here are some quick tutorials for setting up the mod.

* [Installing the mod](https://github.com/Tmtravlr/MusicChoices/wiki/Installing-the-Mod)  
* [Setting up the resource pack](https://github.com/Tmtravlr/MusicChoices/wiki/Setting-up-the-Resource-Pack)  
* [Adding new music to the resource pack](https://github.com/Tmtravlr/MusicChoices/wiki/Adding-New-Music-to-the-Resource-Pack)
* [Adding options to the resource pack](https://github.com/Tmtravlr/MusicChoices/wiki/Adding-Options-to-the-Resource-Pack)

***

### List of All Types to Add in sounds.json

Here is a list of all of the json tags you can add in the sounds.json file to change where the music plays.

| Name | Description |
| -----| -----------:|
| ["overlap"](https://github.com/Tmtravlr/MusicChoices/wiki/Properties#overlap) | If this is true, when this music plays it will not stop any music currently playing. It's mostly useful for "event" music like the achievement music.
| ["menu"](https://github.com/Tmtravlr/MusicChoices/wiki/Properties#menu) | If this is true, the music track will only play in the main menu.
| ["credits"](https://github.com/Tmtravlr/MusicChoices/wiki/Properties#credits) | If this is true, the music track will only play when the credits run.
| ["boss"](https://github.com/Tmtravlr/MusicChoices/wiki/Properties#boss) | This music track will play when you fight a boss of the specified NBT. The track will play when you look at the boss and will continue until you move away from the boss or you kill it.
| ["victory"](https://github.com/Tmtravlr/MusicChoices/wiki/Properties#victory) | This music track will play when you kill a boss of the specified NBT. Plays when the tracked boss dies. Could be a "conclusion" victory jingle for the above boss music.
| ["achievements"](https://github.com/Tmtravlr/MusicChoices/wiki/Properties#achievements) | Plays a music track when you get the specified achievements.
| ["event"](https://github.com/Tmtravlr/MusicChoices/wiki/Properties#event) | The music track will play when a certain event happens. Note that it works with the biome/dimension/etc. conditions.
| ["creative"](https://github.com/Tmtravlr/MusicChoices/wiki/Properties#creative) | Specify if you should be in creative mode for this music to play. True means only creative mode, false means only adventure/survival mode, and any means any gamemode.
| ["biomes"](https://github.com/Tmtravlr/MusicChoices/wiki/Properties#biomes) | The music tracks will only play if you are in the specified biomes.
| ["biome types"](https://github.com/Tmtravlr/MusicChoices/wiki/Properties#biome-types) | The music tracks will only play if you are in the specified forge biome types.
| ["dimensions"](https://github.com/Tmtravlr/MusicChoices/wiki/Properties#dimensions) | The music tracks will only play if you are in the specified dimensions.
| ["dimension blacklist"](https://github.com/Tmtravlr/MusicChoices/wiki/Properties#dimension-blacklist) | The music tracks will **not** play if you are in the specified dimensions. Useful for mods like Mystcraft that add dimensions dynamically (so you can add music tracks that play in those but not the overworld and such).
| ["lighting"](https://github.com/Tmtravlr/MusicChoices/wiki/Properties#lighting) | Specify what lighting you want this music to play in. Sun and Moon will specifically play in daylight and moonlight, and Light and Dark will play in light and dark areas when not in sunlight/moonlight (so indoors/underground).
| ["weather"](https://github.com/Tmtravlr/MusicChoices/wiki/Properties#weather) | Specify what weather you want this music to play in. Note that it doesn't matter if you are in a snowy area or desert, it depends on the internal weather (what you get when you use /weather rain and such).
| ["height minimum"](https://github.com/Tmtravlr/MusicChoices/wiki/Properties#height-minimum) | Specify the minimum height you want this music to play in.
| ["height maximum"](https://github.com/Tmtravlr/MusicChoices/wiki/Properties#height-maximum) | Specify the maximum height you want this music to play in.
| ["entities"](https://github.com/Tmtravlr/MusicChoices/wiki/Properties#entities) | The music tracks will only play if you are within roughly 16 meters of the specified entities.
| ["blocks"](https://github.com/Tmtravlr/MusicChoices/wiki/Properties#blocks) | The music tracks will only play if you are within roughly 16 meters of the specified blocks.

***

### List of Options to Add in sounds.json

Here is a list of all of the options you can add in the sounds.json file. Note that they mirror the options in the config file (this is a way of modifying the options per resource pack if you share it, so whoever downloads the resource pack doesn't have to mess with the config file).

| Name                               | Type           | Default | Description |
| -----------------------------------| -------------- | ------- | -----------:|
| maximum background tracks          | Integer, > 0   | 3       | The maximum number of background tracks that can play at once (only one will be at full volume at a time).
| maximum overtop tracks             | Integer, > 0   | 1       | The maximum number of tracks that can play over top of the background music at once.
| background fade                    | Float, > 0.0001 and <= 1.0| 0.4f    | How much the background music will fade to when something is playing over top of it. Note this is only when 'overtop' is true; otherwise it will fade to almost nothing.
| fade strength                      | Integer, > 0   | 5       | How fast the background music fades when it changes volume.
| menu music delay minimum           | Integer, >= 0  | 20      | Minimum menu music delay.
| menu music delay maximum           | Integer, >= 0  | 600     | Maximum menu music delay.
| ingame music delay minimum         | Integer, >= 0  | 1200    | Minimum ingame music delay.
| ingame music delay maximum         | Integer, >= 0  | 3600    | Maximum ingame music delay.
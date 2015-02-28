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
| ["Weight"](https://github.com/Tmtravlr/MusicChoices/wiki/Properties#weight) | The chance of this music track playing (higher means more likely). It's compared to the weights of other music tracks playing in the same situation.
| ["Overlap"](https://github.com/Tmtravlr/MusicChoices/wiki/Properties#overlap) | If this is true, when this music plays it will not stop any music currently playing. It's mostly useful for "event" music like the achievement music.
| ["Menu"](https://github.com/Tmtravlr/MusicChoices/wiki/Properties#menu) | If this is true, this music track will only play in the main menu.
| ["Credits"](https://github.com/Tmtravlr/MusicChoices/wiki/Properties#credits) | If this is true, this music track will only play when the credits run.
| ["Boss"](https://github.com/Tmtravlr/MusicChoices/wiki/Properties#boss) | This music track will play when you fight a boss of the specified types and NBT if you include it. The track will play when you look at the boss and will continue until you move away from the boss or you kill it.
| ["Victory"](https://github.com/Tmtravlr/MusicChoices/wiki/Properties#victory) | This music track will play when you kill a boss of the specified type and NBT if you include it. Plays when the tracked boss dies. Could be a "conclusion" victory jingle for the above boss music.
| ["Achievement"](https://github.com/Tmtravlr/MusicChoices/wiki/Properties#achievement) | Plays a music track when you get the specified achievements.
| ["Death"](https://github.com/Tmtravlr/MusicChoices/wiki/Properties#death) |
| ["Respawn"](https://github.com/Tmtravlr/MusicChoices/wiki/Properties#respawn) |
| ["Creative"](https://github.com/Tmtravlr/MusicChoices/wiki/Properties#creative) |
| ["Biome"](https://github.com/Tmtravlr/MusicChoices/wiki/Properties#biome) |
| ["Biome Type"](https://github.com/Tmtravlr/MusicChoices/wiki/Properties#biome_type) |
| ["Dimension"](https://github.com/Tmtravlr/MusicChoices/wiki/Properties#dimension) |
| ["Light"](https://github.com/Tmtravlr/MusicChoices/wiki/Properties#light) |
| ["Entity"](https://github.com/Tmtravlr/MusicChoices/wiki/Properties#entity) |
| ["Block"](https://github.com/Tmtravlr/MusicChoices/wiki/Properties#block) |
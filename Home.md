Music Choices
=============
###### By Tmtravlr

***

Welcome to the Music Choices Wiki! Here I'll provide some instructions and directions about what this mod does and how to use it.

Table of Contents:  
* Description
* Installing and Setting Up  
* List of All Types to Add in sounds.json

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

| Name | Type | Possible Values | Default | Example | Description |
| -----|:----:|:---------------:|:-------:|:-------:| -----------:|
| "Weight" | integer | Integer bigger than 0. Ex: 1, 2, 3, ect. | 1 | `"Weight": 10` | The chance of this music track playing (higher means more likely). It's compared to the weights of other music tracks playing in the same situation.
| "Overlap" | boolean | true, false | false | `"Overlap": true` | If this is true, when this music plays it will not stop any music currently playing. It's mostly useful for "event" music like the achievement music.
| "Menu" | boolean | true, false | false | `"Menu": true` | If this is true, this music track will only play in the main menu.
| "Credits" | boolean | true, false | false | `"Credits": true` | If this is true, this music track will only play when the credits run.
| "Boss" | list of tags | List of tags in the format [ { "Entity": "Entity's Name", "Data": "Entity NBT (optional)" },... ] | Empty | `"Boss": [ { "Entity":"WitherBoss" }, { "Entity":"Zombie", "Data": "{CustomName:"Bob the Destroyer"}" ]` | This music track will play when you fight a boss of the specified types and NBT if you include it. The track will play when you look at the boss and will continue until you move away from the boss or you kill it.
| "Victory" | list of tags | List of tags in the format [ { "Entity": "Entity's Name", "Data": "Entity NBT (optional)" },... ]| Empty | `"Victory": [ { "Entity":"WitherBoss" }, { "Entity":"Zombie", "Data": "{CustomName:"Bob the Destroyer"}" ]` | This music track will play when you kill a boss of the specified type and NBT if you include it. Plays when the tracked boss dies. Could be a "conclusion" victory jingle for the above boss music.
| "Achievement" | list of Strings | List containing names of achievements. Alternately, you can just put "Achievement": "all" to make it play for all achievements. | Empty | `"Achievement": [ "achievement.buildWorkBench", "achievement.diamonds" ]` or `"Achievement": "all"` | Plays a music track when you get the specified achievements.
| "Death" |
| "Respawn" |
| "Creative" |
| "Biome" |
| "Biome Type" |
| "Dimension" |
| "Light" |
| "Entity" |
| "Block" |

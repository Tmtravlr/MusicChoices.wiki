[Music Choices](https://github.com/Tmtravlr/MusicChoices/wiki)
=============
###### By Tmtravlr

***

### Adding new music to the resource pack

***

###### [[Next](https://github.com/Tmtravlr/MusicChoices/wiki/Adding-Options-to-the-Resource-Pack)] Adding options to the resource pack
###### [[Previous](https://github.com/Tmtravlr/MusicChoices/wiki/Setting-up-the-Resource-Pack)] Setting up the resource pack
###### [[Back](https://github.com/Tmtravlr/MusicChoices/wiki#installing-and-setting-up)]

***

To add new music to the resource pack, you will have to do two things. Firstly, you will have to add your .ogg music files to the sounds folder from the previous section. Then you will have to add an entry in the sounds.json file like so:

1.) In the sounds.json file, first put two curly braces at the beginning and end of the file, like so
```
{

}
```

2.) Then, inside those curly braces, add an entry like this (note that the "mch.achievement" could be anything except "options"):
```
{

  "mch.achievement": {
  }

}
```

3.) Inside this entry, you must add the following for it to work:
```
{

  "mch.achievement": {
	"category": "music",
	"musicchoices": true,
	"sounds": [
      {
		"name": "awesome_music_track",
		"stream": true
      }
	]
  }

}
```

4.) Assuming you have a music track named "awesome_music_track.ogg" in your sounds folder. Now you can add as many entries in that "sounds" section as you like. It will choose randomly between the music tracks. Besides "name" and "stream", these entries can also have "pitch" (float bigger than 0), "volume" (float bigger than 0), and "weight" (integer bigger than 0; makes that specific music entry more likely to play). For instance, you could add a second:
```
{

  "mch.achievement": {
	"category": "music",
	"musicchoices": true,
	"sounds": [
      {
		"name": "awesome_music_track",
		"stream": true
      },
	  
	  {
		"name": "another_awesome_music_track",
		"stream": true	  
	  }
	]
  }

}
```

5.) At this point, you have a working entry, and it will play as background music in-game everywhere. Now you may not want that, so you should add some options to it (see https://github.com/Tmtravlr/MusicChoices/wiki#list-of-all-types-to-add-in-soundsjson for more info about what you can add). For instance, if you wanted this music to play whenever you get any achievement, you could put:
```
{

  "mch.achievement": {
	"category": "music",
	"musicchoices": true,
	"achievements": "all",
	"sounds": [
      {
		"name": "awesome_music_track",
		"stream": true
      },
	  
	  {
		"name": "another_awesome_music_track",
		"stream": true	  
	  }
	]
  }

}
```

6.) Now this is technically a type of "event" music (it isn't background music), so it won't play as background music any more. However, it will temporarily stop the background music when it plays. If you don't want to do so, you could set "overlap" to true (good for a short jingle):
```
{

  "mch.achievement": {
	"category": "music",
	"musicchoices": true,
	"achievements": "all",
	"overlap": true,
	"sounds": [
      {
		"name": "awesome_music_track",
		"stream": true
      },
	  
	  {
		"name": "another_awesome_music_track",
		"stream": true	  
	  }
	]
  }

}
```

7.) So now one of these music tracks should play when you get an achievement, and not stop the background music when it plays. Now, if you want to add actual background music, go back to how it was before we put in "achievements" and add any of the entries below "event" in the list linked to above. For instance, if you only want this music track to play in the vanilla Desert, Desert Hills, or Desert M biomes, you could put: 
```
{

  "mch.desert": {
	"category": "music",
	"musicchoices": true,
	"biomes": [
		"Desert",
		"Desert Hills",
		"Desert M"
	],
	"sounds": [
      {
		"name": "awesome_music_track_that_should_only_play_in_deserts",
		"stream": true
      }
	]
  }

}
```

8.) As a tip, adding biomes like this can get a bit awkward, especially if you have lots of other mods installed. It might be more worthwhile to add forge biome types instead. For instance, if you want your music to play in any jungle-like biome, even ones from mods, you could put:
```
{

  "mch.jungle": {
	"category": "music",
	"musicchoices": true,
	"biome types": [
		"JUNGLE"
	],
	"sounds": [
      {
		"name": "awesome_jungly_adventure_music_track",
		"stream": true
      }
	]
  }

}
```

9.) Finally, you can change the options for the mod through the resource pack, which is covered it the next page... 

***

###### [[Next](https://github.com/Tmtravlr/MusicChoices/wiki/Adding-Options-to-the-Resource-Pack)] Adding options to the resource pack
###### [[Previous](https://github.com/Tmtravlr/MusicChoices/wiki/Setting-up-the-Resource-Pack)] Setting up the resource pack
###### [[Back](https://github.com/Tmtravlr/MusicChoices/wiki#installing-and-setting-up)]

***
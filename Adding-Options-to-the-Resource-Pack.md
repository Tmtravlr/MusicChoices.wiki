[Music Choices](https://github.com/Tmtravlr/MusicChoices/wiki)
=============
###### By Tmtravlr

***

### Adding options to the resource pack

***

###### [[Previous](https://github.com/Tmtravlr/MusicChoices/wiki/Adding-New-Music-to-the-Resource-Pack)] Adding new music to the resource pack
###### [[Back](https://github.com/Tmtravlr/MusicChoices/wiki#installing-and-setting-up)]

***

To change the mod options through the resource pack, you will have to add an entry called "options" in the sounds.json file and change the options in there.

1.) Assuming you already have the sounds.json file, set up, add a new entry called "options":
```
{

  "options": {
  }

}
```

3.) Inside this entry, you must add the following for it to work:
```
{

  "options": {
	"options": true
  }

}
```

4.) Then you can add the options you want to change. A full list of them is here https://github.com/Tmtravlr/MusicChoices/wiki#list-of-options-to-add-in-soundsjson, but here is an example:
```
{

  "options": {
	"options": true,
	"background fade": 0.2,
	"fade strength": 10,
	"ingame music delay minimum": 100,
	"ingame music delay maximum": 200
  }

}
```

***

###### [[Previous](https://github.com/Tmtravlr/MusicChoices/wiki/Adding-New-Music-to-the-Resource-Pack)] Adding new music to the resource pack
###### [[Back](https://github.com/Tmtravlr/MusicChoices/wiki#installing-and-setting-up)]

***
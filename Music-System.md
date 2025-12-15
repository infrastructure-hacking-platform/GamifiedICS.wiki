The game music is controlled by the game instance, which is the **set ip blueprint** located in the plc interactions folder. This unituitive name and location is due to github and unreal having conflicts when I attempted to rename the blueprint.

The music system uses **Sound Cue** objects to play music. To create a sound cue, simply import a music file such as an mp3, then right click and hit create sound cue. You can modify values like volume on these sound cues to your liking.

The set ip blueprint has several music cue array variables representing playlists "modes". For example, the menu playlist would play when opening the main menu, the danger playlist when being spotted, etc. To add additional or change additional music tracks, simply add each sound cue to the default values in these playlists, or add them as part of the code.

Note that to actually use these playlists, you need to get the game instance, then call the **switch modes** function and select the new mode. This will select a random song from said playlist.

The fade in and fade out time variables in many functions are simply how long it takes for the track to go from 0% to 100% volume and 100% to 0% respectively. 

Finally, all functions are implemented using the interface located in the /content/sound/music folder. If you to add any new functions, they should be first declared in said interface, then implemented in the set ip blueprint(or whatever it gets renamed to). 
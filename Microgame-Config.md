# Name/Location
Open the project in GMS2 and Duplicate the `example_metadata` script inside the "Microgames" folder. Rename it `yourname_gamename_metadata`. 
Create a new folder using your name as the folder name and place the duplicated metadata file inside of it.
Create your own group named as your name, and place the metadata file in it. 

You should have an individual metadata script for each microgame that you make.

Uncomment the function call 

Your file hierarchy should be `Microgames/yourname/yourname_gamename_metadata`.

# Content
Modify arguments passed to the `microgame_register` function according to the information below.
See other people's files for examples.

### `config_version` (Int)
Used in case config format is changed. Leave as default

### `game_name` (String)
Game name to be displayed above the Gameboy screen when changing to your cartridge.
Make sure it fits on the Gameboy screen.

### `creator_name` (String)
Name to be displayed above the Gameboy when changing to your cartridge.
Make sure it fits on the Gameboy screen.

### `prompt` (String)
This prompt will be displayed when your game starts. An exclamation mark (!) will be appended automatically to the end of this string.
Try to keep this as simple as possible. For example, a game about dunking a cookie would have a prompt of "DUNK".

### `init_room` (Room)
Room to start your microgame in.

### `view_width`/`view_height` (Int)
The initial view width/height for the game, you can change this at any time by calling `camera_set_view_size()` on `CAMERA`. 
-1 sets this to the room size.
This will be stretched to fit the Gameboy screen (480x320, 3:2).

If you are making a pixelart game then it is strongly advised you use one of these resolutions: **480x320, 240x160, 120x80, 96x64**.

**If you are not sure about this, set these values to 480x320**

### `time_seconds` (Int)
Length of timer in seconds. This will keep counting after the game is over, so try not to make it too long.

_The time after winning is a good time to show some kind of animation to take up the rest of the time. See Warioware for details_

**Try to aim for 4-6 seconds. The absolute maximum is 12 seconds**

### `music_track` (Sound)
An audio resource to use as the music for your microgame. 
This track will be played when your game starts, and will automatically fade out when the game ends.
Set this to noone or -1 if you would rather handle the playing of music yourself.

### `music_loops` (Bool)
Whether to loop `music_track`. Defaults to true

### `interpolation_on` (Bool)
Whether to interpolate colours between pixels.

### `cartridge_col_primary` (String | Array)
Primary colour for your cartridge.
If this is a string, it will try to be read as hex (BBGGRR). You may prefix your hex string with "$", "#", "0x", or no prefix.
If this is an array, it will try to be read as [R, G, B] on a scale of 0-255.

### `cartridge_col_secondary` (String | Array)
Secondary colour for your cartridge.
If this is a string, it will try to be read as hex (BBGGRR). You may prefix your hex string with "$", "#", "0x", or no prefix.
If this is an array, it will try to be read as [R, G, B] on a scale of 0-255.

### `cartridge_label` (Sprite)
Name of a sprite to be used as the cartridge label. The sprite should be 152x72.

### `default_is_fail` (Bool)
If this is true, your game will be counted as a fail if the timer runs out before `microgame_win()` is called.

If this is false, your game will be counted as a win on timeout, unless you call `microgame_lose()`.

_If this is false, do not call `microgame_win()`_

### `supports_difficulty_scaling` (Bool)
Whether your game supports different difficulty levels. DIFFICULTY is a global variable you can check to view the current Difficulty.
Difficulty is an Int between 1 and 5 that increases as the player plays microgames without losing.

_Supporting this is optional if it wouldn't make sense in your game_

### `credits` (Array<String>)
This array should contain the names of people you want to credit. You may use this to credit royalty-free services too.
These credits will be displayed on a separate credits screen (eventually).

### `date_added` (Struct)
Date the game was added, in the following format:
```js
{
  day : ... , // a number between 1 and 99
  month : ... , // a number between 1 and 12 OR a graphical month name, such as "december" or "feb"
  year : ... , // a number between 1 and 99 OR between 2000 and 2099
}
```

You may also use `YY/MM/DD` format, however the struct method is preferred.

### `is_enabled` (Bool)
Whether your game will show up when playing Loungeware in non-test mode. This might be turned off if your game has a breaking bug.

Test mode disregards this setting.


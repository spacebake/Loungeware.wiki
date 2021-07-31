# Name/Location
Outside of GMS2, create a folder in `Loungeware/datafiles/games` and name it as your username. Your config file will go in here.

Name your config file `username_gamename.json`. The filename (minus .json) will be the game key in `config.dev.json`.
Make sure this is unique.

# Content
Copy the contents of `example.json` (Loungeware/datafiles/games/example.json) into your config file. Modify fields according to the information below.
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

### `init_room` (String)
Room to start your microgame in.

### `view_width`/`view_height` (Int)
The initial view width/height for the game, you can change this at any time by calling `camera_set_view_size()` on `CAMERA`. 
-1 sets this to the room size.
This will be stretched to fit the Gameboy screen (480x320, 3:2).

**If you are not sure about this, set these values to 480x320**

### `time_seconds` (Int)
Length of timer in seconds. This will keep counting after the game is over, so try not to make it too long.

_The time after winning is a good time to show some kind of animation to take up the rest of the time. See Warioware for details_

**Try to aim for 4-6 seconds. The absolute maximum is 12 seconds**

### `music_track` (String?)
Accepts an audio name or false. Defaults to noone.

This track will be played when your game starts, and will automatically fade out when the game ends.

### `music_loops` (Bool?)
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

### `cartridge_label` (String)
Name of a sprite to be used as the cartridge label. The sprite should be 152x72.

### `default_is_fail` (Bool)
If this is true, your game will be counted as a fail if the timer runs out before `microgame_win()` is called.

If this is false, your game will be counted as a win on timeout, unless you call `microgame_lose()`.

_If this is false, do not call `microgame_win()`_

### `supports_difficulty_scaling` (Bool)
Whether your game supports different difficulty levels. DIFFICULTY is a global variable you can check to view the current Difficulty.
Difficulty is an Int between 1 and 5 that increases as the player plays microgames without losing.

_Supporting this is optional._

### `credits` (Array<String>)
This array should contain the names of people you want to credit. You may use this to credit royalty-free services too.
These credits will be displayed on a separate credits screen (eventually).

### `date_added` (String)
Date the game was added (YY/MM/DD). This is used to sort games by date.

### `is_enabled` (Bool)
Whether your game will show up when playing Loungeware. This might be turned off if your game has a breaking bug.

Test mode disregards this setting.


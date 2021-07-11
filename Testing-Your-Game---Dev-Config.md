# Preface
By default all games will run when you press play. If you'd like to run a specific game to test / develop it you must create a config file. This is not as scary as it sounds: 

# Name/Location
Navigate to `Loungeware/datafiles` outside of GMS2 ( like in windows explorer ) and duplicate `config.example.json`. Rename it to `config.dev.json`

This file contains information to use while testing your game, and is ignored by git.

# Content
Modify fields according to the information below.

### `test_mode_on` (Bool)
Whether to run the game in test mode. If test mode is off, then the contents of this file will be ignored.

### `microgame_key` (String?)
Your unique game key. This is the name of your microgame config file without the .json extension.
Defaults to "".

### `loop_game` (Bool?)
Whether to instantly restart your microgame game after winning/losing.
Defaults to false.

### `difficulty_level` (Int?)
The difficulty level to run your game at. This only has an effect if difficulty scaling is enabled in your microgame config.
Defaults to 1.

### `mute_test` (Bool?)
Whether to mute all audio while in test mode.
Defaults to false.


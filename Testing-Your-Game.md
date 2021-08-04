# Preface
By default the game will go to the title screen when you press play. If you'd like to run a specific game to test / develop it you must create a config file. This is not as scary as it sounds: 

# Name/Location
Navigate to `Loungeware/datafiles` outside of GMS2 ( like in windows explorer ) and duplicate `config.example.json`. Rename the copy as `config.dev.json`

This file lets the game know that you are a developer and tells it which game you are trying to test.

# Content
Modify fields according to the information below.

### `test_mode_on` (Bool)
Whether to run the game in test mode. If test mode is on, your microgame will automatically begin running when the game starts.
If test mode is off, then the game will run normally and default to the title screen.

### `microgame_key` (String)
Your unique game key. This is the name of your microgame config file without the .json extension.
Defaults to "". This lets the game know which microgame to test when test mode is on.

### `config_example_version` (number)
Leave this setting as it was when you duplicated this file from the example. You don't need to do anything with this.


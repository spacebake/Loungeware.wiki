# Prefix (Author ID)
Before we get started, I need to briefly mention prefixes.
When working in Loungeware you will need to make sure to prefix all of your assets with your unique **author id**.
We do this so that everyone's assets remain separate and don't conflict with each other.
For example: If my name was Johndoe and i wanted to make a wall object, I would name it `johndoe_obj_wall`

 - Your **author id** should be some variation of your name or username.
 - You are allowed to use shorthand, for example: `johnd_obj_wall` but it has to be consistent. 
 - Make sure nobody else has used the same **author id** as you.

Your **author id** will not be shown in-game, so don't worry about how it looks.
# Creating Your **developer folder**

### Make A Metadata Script
Open the "Microgames" folder inside the resource tree.
Inside you will see a script called `example metadata`.

![enter image description here](https://media.discordapp.net/attachments/855207226569392181/879917868546924574/unknown.png)

Duplicate this script, and rename the duplicate to `{Author ID}_metadata`.

### Make A **developer folder**
Create a new folder inside the "Microgames" folder. Rename it to be the same as your **author id**. This is your **developer folder**.
Move the duplicated metadata file you created in the previous step into your **developer folder**.
You can create folders for your microgame(s) inside this folder. This is where you will keep all your assets.

Here's an example of how my **developer folder** looks:
*I have my metadata file, and a folder for each of my microgames.*

![enter image description here](https://cdn.discordapp.com/attachments/855207226569392181/879928694905397278/unknown.png)


# Metadata File

Open your metadata script and uncomment the function call.
The data you provide to this function will tell the game how to run your microgame.
You can register as many microgames as you like in your metadata script by duplicating this function call, but for now let's just do one.

## Microgame Key (String)
The first thing you need to before you start filling out the metadata properties is give your game a unique key. 
This is the first argument we provide to the function.

Your microgame key needs to be unique and it has to be prefixed with your **author id**.
Johndoe is making a frog simulator so he names his microgame key `johndoe_frogsimulator`.

![enter image description here](https://media.discordapp.net/attachments/855207226569392181/879939155298246716/unknown.png)


# Property Values
Here we will take a look at each metadata property and what it does.

There is a good chance that you don't yet know exactly what your microgame is going to be yet, so feel free to use placeholder values and edit the metadata script as you go.



## `config_version` (Int)
**The current version number of the example configuration script.**
You don't need to worry about this. Leave this as it is in the example metadata.
Used in case config format is changed. 

## `game_name` (String)
**Display name for your microgame.**

This will be displayed above the gameboy before your microgame is played (See image below). It is also shown in the gallery menu and on the website.

 - Make sure it fits nicely in the game window (See below image for
   example). This is also displayed in the gallery menu.
 - This is not related to your microgame key, it can be whatever you want.

![enter image description here](https://media.discordapp.net/attachments/855207226569392181/879947679591972874/unknown.png)

## `authors` (Struct)
**Your **author id** and a display name as a key/value pair in a struct.**

Your display name is the name that will be shown to the player above the gameboy when your microgame is played. It is also shown in the gallery menu and on the website.

 - Use your unique **author id** as the `key`, and a display name (String) as the
   `value`.
 - Example: ```authors:{johndoe : "John Doe"}```
 - If your microgame was a joint effort, you can add multiple names:

```js
creator_name:{
  johndoe : "John Doe",
  janedoe : "Jane Doe"
}
```

 - If you use multiple authors like in the example above, they will be displayed in the game with an ampersand linking them, like this: `John Doe & Jane Doe`.
 - if one of  your creators doesn't have their own **author id** because they haven't made any microgames of their own, you can make one up for them.
 - You should not include minor credits in here, for that, use the "credits" property for that.
 - If you think having this property as a struct is kinda weird, you're right, but it's a long story[.](https://media.discordapp.net/attachments/862782323728318529/874479470881439754/spacenetfusion.png?width=440&height=619)

## `prompt` (String)
**Prompt to be displayed when your microgame begins.**

The prompt explains to they player what their objective is, in one or two words.

 - Try to keep this as simple as possible. For example, a game about
   putting out a fire would have a prompt like `"DOUSE"`.
 - An exclamation mark (!) will be appended automatically to the end of
   this string.

![enter image description here](https://media.discordapp.net/attachments/855207226569392181/880088372201259079/unknown.png)

## `init_room` (Room)
**The room that the game should load for your microgame.** 

 - if you haven't created a room for your microgame yet, you should probably do that now. 
 - If for some reason you want to use multiple rooms for your microgame, ask in the discord.


## `view_width` / `view_height` (Int)
**The initial view width/height for the microgame.** 

This the view size for your microgame, you can use whatever view size you want but it must be in the correct aspect ratio of `3:2` so it doesn't get squished.

 - You can change this at any time in-game by calling `camera_set_view_size()`
   on `CAMERA`.
 - Your view will be stretched to fit the gameboy screen (`480x320`, `3:2`).
 - If you are making a pixelart game then it is strongly advised you use
   one of these resolutions: `480x320`, `240x160`, `120x80`, `96x64`.
 - `-1` in these fields defaults them to room width/height.
 - If you are not sure about this property then set these values to `480x320`.
- The game will set your view size during the `room start` event, which if you weren't aware, actually comes after the object create events. If you try to change the view size in an object create event then the game is going to change it back immediately. If you want to change the view size right away you're going to have to wait until after `room start`.

## `time_seconds` (Int)
**Length of the microgame timer in seconds.** 

Every game has a timer that is displayed at the bottom of the screen (see image, below). 
When the timer expires, the microgame is over and the current win/lose state is confirmed.

- *Try to aim for `4-6` seconds. The **absolute maximum** is `12` seconds.*
 - The remaining time after you confirm your win/lose state is a good
   time to show some kind of victory/loss animation to take up the rest
   of the remaining time. [See Warioware for
   examples](https://www.youtube.com/watch?v=YSh1BXg20TA&t=607s).
 - a function exists  in the `public_functions` script for ending the timer early, but most games should not use this.
 - You cannot use floating point numbers for this property, it has to be an integer. 

![enter image description here](https://cdn.discordapp.com/attachments/855207226569392181/879950290781077524/unknown.png)


## `music_track` (Sound)
**An audio resource to use as the music for your microgame.** 

This track will be played when your game starts, and will automatically fade out when the game ends.

 - Set this to `-1` if you would rather handle the playing of music
   yourself.
 - if you want to handle playing music yourself then you must use the
   `microgame_music_start(...)` function. Details can be found in the
   `public_audio_functions` script.
 - If you don't want to make your own music, there is a `Public Music`
   folder in the project that anyone is allowed to use.

## `music_loops` (Bool)
**Whether or not to loop `music_track`.** 

## `interpolation_on` (Bool)
**Whether to interpolate colours between pixels during your microgame.**
Non-pixelart games may wish to have interpolation turned on so the edges of their game's art look smoother, this setting allows for interpolation to be turned on or off on a per-microgame basis.
- If you are making a microgame with pixelart then set this to `false`.
## `cartridge_col_primary` / `cartridge_col_secondary` (String | Array)



**The colours for your game cartridge.**
Every microgame in Loungeware has a cartridge associated with it. The cartridge will be shown in the transition scene before your microgame is played. It will also be displayed in the gallery.
These properties define what colors that cartridge should be.

 - If this is a string, it will try to be read as hex (RRGGBB). You may
   prefix your hex string with "$", "#", "0x", or no prefix.
 - If this is an array, it will try to be read as `[R, G, B]` on a scale
   of `0-255`.

![enter image description here](https://media.discordapp.net/attachments/855207226569392181/880094905609908244/unknown.png)

## `cartridge_label` (Sprite)

**A sprite to be used as the cartridge label. The sprite should be `152x72`.**

- The first frame of the sprite will be used.
- Sprites that are not sized correctly will be rejected by the game.
- This label will also appear in the gallery menu, title screen and on the website.

![enter image description here](https://media.discordapp.net/attachments/855207226569392181/880095537020416100/unknown.png)

## `default_is_fail` (Bool)
**Whether or not your microgame defaults to a lose state**

If this is true, your game will be counted as a fail if the timer runs out before `microgame_win()` is called.
If this is false, your game will be counted as a win on timeout, unless you call `microgame_fail()`.

 - Most games will have this set to `true`, but there are types of
   microgame where this could be useful.  For example: *A game where the
   prompt is "Survive!" and you have to avoid projectiles until the
   timer runs out.*

## `supports_difficulty_scaling` (Bool) 
**Whether your game supports different difficulty levels.** 

 - `DIFFICULTY` is a global variable from `1-5`(int) that increases as the player plays
   microgames without losing.
 - You can check what the current difficulty level is and tune your game based on it.
 - Supporting multiple difficulty levels is optional, but we need to know if your game supports it or not, that's why this property exists.

## `credits` (Array)
This array should contain the names of people you want to credit, as `strings`.

 - These credits will be displayed in the gallery screen for your
   microgame (see image, below), and on the website.
 - This is a good place to credit the people who contributed towards
   your microgame, such as music makers. You may also use it to credit websites / archives,
   like `freesound.org` for example.
- You can use a hyphen to show what you are crediting each person for if you want to. Example: `["John Doe - art", "Jane Doe - Music"]`
 

![enter image description here](https://media.discordapp.net/attachments/855207226569392181/880099668044963870/unknown.png)


## `date_added` (Struct)
**Date the microgame was added to the project**
You should format the date like this:
```js
{
  day : ... , // a number between 1 and 99
  month : ... , // a number between 1 and 12
  year : ... , // a number between 2000 and 2099
}
```
- New games show up first in the dev menu so it's better to fill this out now so you can more easily access your microgame for testing.
 - If you are wondering *"does this mean the date i started working on
   the game or the date i submitted it?"*, it doesn't really matter. It
   doesn't need to be exact, it's just used to sort microgames by the
   order they were made.

## `is_enabled` (Bool)
**Whether your game will show up when the game is not in developer-mode.  Set this to `true`.**

 - This might be turned off by one of the project managers if your game has a game-breaking bug or
   needs fixes. 
 - Developer-mode will always run your game regardless of this setting.
## supports_html (Bool)
**Whether or not you have tested your game with the HTML5 export and confirmed that it is works normally.**

HTML5 can be a little weird. Just because your game works on Windows doesn't mean it works in HTML5, so we need you to confirm that your game works normally when using this export. 

- Reminder that the HTML5 export is now included in the [Indie Tier](https://www.yoyogames.com/en/get) of GameMaker, which you can get for free if you already had a license before the change to subscriptions.
- If you can't test this for some reason then you could ask someone on the discord to check it works for you.
- YoYo have some good info about debugging in HTML [here](https://help.yoyogames.com/hc/en-us/articles/360011541452-HTML5-Debugging-Your-Game-In-The-Browser).
## show_on_website (Bool)
**Whether or not to show your game on the Loungeware webite.**

You should set this as `true`, this only really exists to prevent the example games from being shown.

## description (Array)
**An array of strings which very briefly describe what your microgame is. Each array entry is a new line.**

This description will be shown on the Loungeware website, and maybe the gallery at some point in the future.
Here is the description from *Penguin Blast*, as an example:
```  
description: [
	"The evil orange cat with sunglasses has kidnapped the fair Mimpy Penguin. The only problem? This penguin can't swim."
],
```
## how_to_play (Array)
 **An array of strings which very briefly describe how to play your microgame. Each array entry is a new line.**
 
These instructions will be shown on the Loungeware website and maybe the gallery at some point in the future.
Here are the instructions from *Reach For It, Mister* as an example:

```
how_to_play: [
	"Match the buttons on screen before your opponent does! Last hat standing."
]
```

# In Conclusion
Now that your metadata is all filled out, you can start developing your microgame.
See [this page](https://github.com/spacebake/Loungeware/wiki/Testing-Your-Game) to learn how to test your game.
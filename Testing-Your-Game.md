# Testing Your Game
To develop your game you will need to be able to test it quickly and often.
This page will show you how to make the project boot straight into your microgame every time you hit run. We also provide some basic debugging tools.

## Turning on developer mode 
The first time you run the project you will be greeted with the developer menu:

![enter image description here](https://media.discordapp.net/attachments/855207226569392181/879864279333994497/unknown.png)

From here you can choose if you want to play the game normally, or to test your microgame. 

For the purposes of this tutorial we will select ***"I wanna test my microgame!"***

**Arrow-keys** or **WASD** to navigate menu.
**X** or **L** to confirm selection.

## Selecting Your Game
You will now see a list of every game in the project:

![enter image description here](https://cdn.discordapp.com/attachments/855207226569392181/879871806595559484/unknown.png)

Select your game from the list.

*(note: if you do not see your game anywhere in the list then the chances are you either didn't create the metadata for your microgame yet or you filled it out incorrectly. See the [microgame config](https://github.com/spacebake/Loungeware/wiki/Microgame-Config) page for more info)*

You will now see a screen asking you to confirm your selection.
Hit **"Confirm"** and the game will begin running your microgame inside the gameboy overlay.
From now on whenever you run the project it will automatically boot into your chosen microgame and play it repeatedly on a loop!

*You can press **"P"** on your keyboard at any point if you need to return to the developer menu.*

## Additional Info
We have provided some basic debug tools to help you develop your microgame:

![enter image description here](https://media.discordapp.net/attachments/855207226569392181/879881829962887238/unknown.png)

This panel will be displayed while your game is running in developer mode. It shows some information about your current test environment.

### HOTKEYS:
* **R** ) Restart the microgame at any time.
* **1-5** ) Change the value of the difficulty variable.
* **M** ) Toggle audio on/off.
* **F8** ) Toggle fullscreen
* **T** ) Preview cartridge | *Shows a preview of what your game cart will look like based on your current metadata.*
* **Y** ) Toggle debug info | *Show or hide the debug panel at the bottom at the bottom of the screen*
* **i** ) Toggle timer mode 
* **P** ) Go to dev menu | *Returns you to the dev menu so you can change the test game, or run the full game.*


*Note: Current debug settings will be saved between runs for convenience. 
For example, if you close the game window with the difficulty set to 5, it will still be set to 5 when you next run the game.*


### DEBUG DISPLAY PANEL:
`DIFFICULTY LEVEL`
This displays the current value of the difficulty  variable (1-5). This variable does nothing on its own, but you can tune your game to behave differently based on the current value of this var. Use the `DIFFICULTY` macro to check the current difficulty level in your code.

You can switch the testing difficulty at any time using the **1**-**5** keys. 

`PROMPT`
This shows the current prompt for the game. Most games will only have 1 prompt and won't need to worry about this. However, it is possible to have more than 1 prompt for a single microgame, ask in the discord if you want to learn more about this.

`WIN STATE`
This displays the current win state of the microgame. You can use this to easily see when a win/lose has been triggered. Remember: the win state is not final until the game ends. 

`AUDIO`
While testing you can press **M** to toggle muting all audio. 
Some people find hearing the same sounds over and over again annoying, so we added this in case you want a quiet test environment. 

`TIMER MODE`
There are two timer modes: "normal" and "infinite".
In "normal" mode the timer functions as it would in the base game.
in "Infinite" mode the timer will not tick down at all, which might be useful if you want to test things without worrying about a time limit.
Press **i** to toggle between these modes.



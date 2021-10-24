Welcome to the FNF-Extra-Keys-V2 wiki!

Accessing Chart editor: Press Shift + 7 in-game, shift + enter in Freeplay or use the debug menu (press 7 on main menu). 


Debug menu: Pressing 7 on the main menu will open this menu, here you can select a character, stage, song and difficulty.
You can access the character debug, stage debug, chart editor and note type offset here.

Quick guide for character debug: Move camera with ijkl, zoom in and out with q and e, press space to play anim, 
Press w and s to change current anim, use arrow keys to move the offset (remember to add this offset to the .json before exiting).

Quick guide for stage debug: Move camera with ijkl, zoom in and out with q and e.

Quick guide for new features in Chart editor: Hold Z to draw notes, it will place any note where your mouse is,
you can do the opposite by Holding X to delete notes (WARNING: repeatedly doing this may cause a lot of LAG, and might crash the game!)

Note speed and Velocity: any Note Speed above 1 means it will use the scroll speed set by the note.
For velocity, you can set a speed multiplier and the time it changes from its regular speed to the multiplier (the time is how far back by in terms of the strumTime, so -150 is around 1 step back(i think???) )

Custom Characters Guide:
Go into assets/images/characters
Make a folder for character name,
Put in the Spritesheet and xml.
Copy paste the offsets.json from the test folder and stick it into your folder,
Open it up and stick in your offsets, anim names and any extra things,
Then go into data folder and put character into character list, now it should be there in-game.
I recommend going into the debug menu to check offsets (press 7 on the main menu).
# Stage Pieces
Go into "assets/images/customStagePieces".

Make a folder for each image used in the stage, make sure that the image/xml name is image.png/xml, it may not use an xml though, thats just for animated ones
there should be some example stage pieces included, one for a static stage piece, an animated stage piece, and a bopping stage piece. 

Copy paste a data.json from one of the examples to use in your stage pieces, in here you can set your usual stuff like positions, animations, etc.

Explanation on what danceable means: this means the piece will run the dance function every beat and play an animation, this can be used for bopping stage pieces.

# Stage Editor Menu

Once you have added all your stage pieces, open the game and press 7 on the main menu to open the debug menu,
you can then access the stage debug menu.

**IF YOU CANT TYPE IN THE TEXT BOX PRESS SPACE** (dumb workaround for the moment)

Currently this menu is unfinished, but you can still use it to make your stage.

You can start by loading into the default stage and removing all the pieces, by going onto the list (its a little buggy but after it appears in the text box, you can then click remove), then you wanna add each piece for your stage by typing its name and clicking the add button, after adding them, click "reload pieces", they should all then appear (if you see a big purple box it means its loading a sprite that doesnt exist, so you probably messed the name up)

You can use the mouse to click and drag each piece/character from the box in the top left of the sprite, if the sprites are layered over the same coordinates they will all drag at once, you can use the arrow keys to separate them (**be warned that reloading pieces resets coordinates**), once you've placed the pieces in the correct places, you have to edit the json file of each piece and change the x and y of the piece in the top left

Press TAB to cycle through each piece, hold shift to go in reverse order

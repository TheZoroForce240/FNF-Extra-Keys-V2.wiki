Go into "assets/images/customStagePieces".

Make a folder for each image used in the stage, make sure that the image name is the same as the folder name (watch out for duplicate names!)
there should be some example stage pieces included, one for a static stage piece, an animated stage piece, and a bopping stage piece. 

Copy paste a data.json from one of the examples to use in your stage pieces, in here you can set your usual stuff like positions, animations, etc.

Explanation on what danceable means: this means the piece will run the dance function every beat and play an animation, this can be used for bopping stage pieces.

Once you have added all your stage pieces, go into "assets/data/customStages.json".

Copy paste the test stage to use for your own, make sure to add a comma in between each custom stage and don't use a comma on the last.

Then you can add your stage name, zoom, offsets, and most importantly, the pieceArray. the array is the add order of your stage pieces, so for example, you would want your sky background to be the first in the array, so it is layered at the back.

Finally, you can add your stage into the stageList.txt file in the same folder as customStages.json, the stage should work in game.

You can use the Stage Debug to make sure the stage works properly (danceable stage pieces won't bop in this menu).

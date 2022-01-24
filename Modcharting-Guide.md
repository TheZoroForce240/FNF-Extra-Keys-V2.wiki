# How to start
To start with Modcharting, go to your song of choice and create a new text file,
name it "script.hscript", make sure you enable file extensions in the file explorer settings
Open it in a program such as visual studio code or notepad.

Once you've got the script open, you can start by adding some functions so you can run code,
you can add your own functions for cleaning your code!

# List of all base functions:
loadScript() - when script loads, used for setting modchart specific variables 

endScript() - anytime script ends, dying, exiting, ending the song

startSong(song) - when the song starts playing after the countdown, returns the song name

onPlayStateCreated() - when everything in playstate has loaded, most things should be accessible at this point

endSong() - only runs when ending the song

update(elapsed) - every frame, returns elapsed (time in between each frame)

stepHit(step) - every step, 4 steps per beat, returns the current step

beatHit(beat) - every beat, 4 beats per section, returns the current beat

P1NoteHit(note) - self explanatory, returns the note

P2NoteHit(note) - only for flipped/multi

P1NoteMiss(note)

P2NoteMiss(note) - only for flipped/multi

P1MissPress(direction) - returns the direction/noteData that was pressed

P2MissPress(direction)

P1CpuNoteHit(note) - only for flipped

P2CpuNoteHit(note)

P3CpuNoteHit(note) - for event notes

characterMade(character) - anytime a character is created at the start of a song, returns the character, good for offsetting or adding things like trails!

onManiaChange(mania) - when mania changes, returns mania value

onStrumsGenerated(strums) - when a strumGroup is generated, returns the strumGroup

StrumOffsets(strum) - runs for each strum every frame, how you can add extra strum effects with modcharts

NoteOffsets(note) - runs for each note every frame, how you can add extra note effects with modcharts, can also change how notes move!

cutscene() - runs if allowSongStart is set to false through the loadScript() function, you can prevent the song start to add your own in game cutscenes!,
run PlayState.instance.StartCountdown() when youre done with the cutscene

# How To access variables/functions with modcharts

When accessing something from the main code,
you've got to check its availability first, some things are private for a reason, but most things are public/public static

If something is in **PlayState** and **public**, use **PlayState.instance.variableName**, example: PlayState.instance.BopNotes(1);

If **Public Static**, use **ClassName.variableName**, example: PlayState.p1.strums.members[i].y = 50, ModchartUtil.getCharacter('bf');

# Setting variables

You literally just access the variable and change it, no functions required, unless you wanna tween, you have to set it up yourself
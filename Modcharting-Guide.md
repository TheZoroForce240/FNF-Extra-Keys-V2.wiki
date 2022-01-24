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

Remember that everything that isn't a value/base type acts as a reference in Haxe

# Modchart Specific Variables (ones to change in loadScript())

showStrumsOnStart - Set to false to make strums invisible at the start of the song

allowSongStart - Set to false to run the cutscene function for your own in game cutscenes

amountOfNoteCams - 1 by default, add more noteCams to do cool effects since the note graphics cross over between cameras, use PlayState.p1.noteCams[number] to access note cam, remember first cam is 0 because coding

amountOfExtraPlayers - increase to add more strums, need to be adjusted manually, use something like modifier offsets to offset them

example for offsetting extra Strums - 
````
var p4 = PlayState.getPlayerFromID(3);

p4.modifiers.XOffset = -2000;
````

# Script Event System 

Theres an extra system you can use to make your modchart look much cleaner and easier to read, especially with large ones

in loadScript() you can set ScriptEvents with built in functions, there are 3 types

Step - runs on the specific step - use setStepEvent()

Beat - runs on the specific beat - use setBeatEvent()

Strumtime - runs at that specific point in the song (in milliseconds) - use setStrumTimeEvent()

Script Events will run a function you've created in the script, and can never be missed from lag (well, they shouldnt be)

formatting: set"type"Event(time:Float/Int, functionToRun:String, input:Array<Dynamic>)

example:
````
function loadScript()
{
    setStepEvent(128, 'tweenMod', [['noteAlpha', 0.3, 'cubeInOut', Conductor.stepCrochet / 1000]]); //make event that reduces note alpha
    setStepEvent(256, 'boolFlipExample', [true]); //make event that reduces note alpha

}

function tweenMod(shit)
{
    PlayState.p1.tweenModifier(shit[0], shit[1], shit[2], shit[3]);
    PlayState.p2.tweenModifier(shit[0], shit[1], shit[2], shit[3]);
				//name, value, ease, time
}

var doThisWhenActive = false;

function boolFlipExample(flip)
{
    if (flip)
	doThisWhenActive = true;
    else 
	doThisWhenActive = false;	
}

function update(elapsed)
{
    if (doThisWhenActive)
    {
	//run some code when active
    }
}

````

# Extra notes/tips about modcharting

Hscript uses actual haxe code, so most code that would work in source would work in the script (with adjustments to variables obviously)

Strings in case/switch Statements Do not usually work (this is a normal programming thing btw, hscript just doesnt support seem to support it)

Check the actual Source for things you can do!, good places to look are, Player.hx, ModchartUtil.hx, HscriptShit.hx, PlayState.hx, Note.hx, BabyArrow.hx

You do not need to declare types in the script, it will just ignore any if you do declare them

Accessing a variable for an object can be annoying, ive added a modchartStorage variable in PlayState where you can store these, you use a string to label each thing

Example of modchartStorage to store a shader
````
function onPlayStateCreated()
{
    var ray = new RayMarchEffect(); //create shader

    PlayState.p1.noteCams[0].setFilters([new ShaderFilter(ray.shader)]); //add shader to cams
    PlayState.p2.noteCams[0].setFilters([new ShaderFilter(ray.shader)]);

    PlayState.p1.noteCamsSus[0].setFilters([new ShaderFilter(ray.shader), new ShaderFilter(PlayState.p1.wiggleShit.shader)]);
    PlayState.p2.noteCamsSus[0].setFilters([new ShaderFilter(ray.shader), new ShaderFilter(PlayState.p2.wiggleShit.shader)]);

    PlayState.instance.modchartStorage['ray'] = ray; //save the shader so it can be accessed later
    ray.setPoint();
}

var cam3dX = 0;
var cam3dY = 0;

function update(elapsed)
{
    cam3dX = 20 * Math.cos(PlayState.instance.currentBeat * 0.5);
    cam3dY = 25 * Math.cos(PlayState.instance.currentBeat * 0.4);
    
    var ray = PlayState.instance.modchartStorage.get('ray'); //raymarch shader
    ray.x = cam3dX;
    ray.y = cam3dY;
    ray.setPoint();
}
````







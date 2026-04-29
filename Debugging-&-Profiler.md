## Server-side logging
Logs generated from the client using the `LOGGER.as` class, are sent to the endpoint `/api/player/recorddebugdata` and are logged to the server console.

An example of how we can use the logger on the client:

```actionscript
/*
* @param {String} logType - sets the log level.
* @param {String} message - the log message to be logged.
*/
LOGGER.Log("log", "Value of var1" + var1);
LOGGER.Log("err", "We ran into an issue here");
```
<br>

## Client console
In `GameConfig.ts` we can enable `debugMode` - this flag enables a debug developer console on the client which can be enabled by pressing the `>` key (not the arrow keys) or tilde key on the keyboard, or in other cases the tilde key. This gives us direct access to `print()` statements on the client. An example:

```js
print("This is a print statement in BASE.as");
```
<br>

## Console Commands
The client has some built-in console commands which can be executed from the debug console by typing in the following:

```txt
unlockquest
lockquest
lab
academy
setfeedtime
setstarvetime
tut_stage
tutorialArrowRotation
resetfrontpage
frontpageShow
removeDP
settime
gettime
setscore
getscore
startevent
clearers
setwmi2level
kothendin
kothdata
setKorathLevel
champCageHasKoth
debugChampion
giveChampion
setChampionPL
deletechamps
sam
ROFLPWN
printMaxResources
showbuffradius
setkrallenlevel
expirationDate
renewalDate
changeAlpha
forceAFK
plannerZoom
plannerTool
plannerRedraw
showbaseresources
getsubscriptiondata
startsubscription
reactivatesubscription
changesubscription
cancelsubscription
givesubscription
trojan
wmattack
showsubscriptiondata
toggleBuildingBases
toggleBuildingTops
toggleRenderer
rendererdebug
numBuildings
version
printJS
fullscreen
ncpElligible
```
<br>
<br>

<img width="200" height="200" alt="image" src="https://github.com/user-attachments/assets/b80c1e65-e031-4727-9b21-3800e35762df" />

## Profiling SWF with Adobe Scout CC
We use Adobe Scout CC for profiling the client application to determine performance bottlenecks and better understand the client logic overhead.

1. Download [Adobe Scout CC](https://drive.google.com/file/d/1QpqmltFgLV5H23-sYGCtVhg9EQu71i66/view?usp=sharing) from our Google Drive.

2. If not already, you should get set up with compiling the client directly in a code editor by following our [client recomp guide](https://github.com/bym-refitted/backyard-monsters-refitted/wiki/Client-Setup#method-2-recompilation-via-vscode). This is because advanced telemetry is enabled in our config which compiles the application with this flag enabled, for use in Scout.

3. You're good to go! This [tutorial](https://youtu.be/icfV1TdABuA?t=359) provides some very useful information on how to use Scout.
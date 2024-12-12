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

## Client-side logging
In `DevSettings.ts` we can enabled `debugMode` - this flag enables a debug developer console on the client which can be enabled by pressing the `>` (not the arrow keys) key on the keyboard, or in other cases the tilde key. This gives us direct access to `print()` statements on the client. An example:

```js
print("This is a bring statement in BASE.as");
```
<br>

## Console Commands
The client has some built-in console commands which can be executed from the debug console:

```javascript
 Console.registerCommand("unlockquest", unlockQuest);
 Console.registerCommand("lockquest", lockQuest);
 Console.registerCommand("lab", creatureLab);
 Console.registerCommand("academy", creatureAcademy);
 Console.registerCommand("setfeedtime", setChampionFeedTime);
 Console.registerCommand("setstarvetime", setChampionStarveTime);
 Console.registerCommand("tut_stage", tutorialGetStage);
 Console.registerCommand("tutorialArrowRotation", tutorialArrowRotation);
 Console.registerCommand("resetfrontpage", resetFrontPageData);
 Console.registerCommand("frontpageShow", showFrontPageMsg);
 Console.registerCommand("removeDP", removeDamageProtection);
 Console.registerCommand("settime", setERSTime);
 Console.registerCommand("gettime", getERSTime);
 Console.registerCommand("setscore", setERSScore);
 Console.registerCommand("getscore", getERSScore);
 Console.registerCommand("startevent", startERSEvent);
 Console.registerCommand("clearers", clearERSData);
 Console.registerCommand("setwmi2level", setWMI2Level);
 Console.registerCommand("kothendin", setKOTHEndDate);
 Console.registerCommand("kothdata", getKOTHdata);
 Console.registerCommand("setKorathLevel", setKorathLevel);
 Console.registerCommand("champCageHasKoth", champCageHasKoth);
 Console.registerCommand("debugChampion", setDebugChampion);
 Console.registerCommand("giveChampion", giveChampion);
 Console.registerCommand("setChampionPL", setChampionPL);
 Console.registerCommand("deletechamps", deleteChampions);
 Console.registerCommand("sam", sam);
 Console.registerCommand("ROFLPWN", roflpwn);
 Console.registerCommand("printMaxResources", printMaxResources);
 Console.registerCommand("showbuffradius", showBuffRadius);
 Console.registerCommand("setkrallenlevel", setKrallenLevel);
 Console.registerCommand("expirationDate", setSubscriptionsExpirationDate);
 Console.registerCommand("renewalDate", setSubscriptionsRenewalDate);
 Console.registerCommand("changeAlpha", changeAlpha);
 Console.registerCommand("forceAFK", forceAFK);
 Console.registerCommand("plannerZoom", plannerZoom);
 Console.registerCommand("plannerTool", plannerTool);
 Console.registerCommand("plannerRedraw", plannerRedraw);
 Console.registerCommand("showbaseresources", showBaseResources);
 Console.registerCommand("getsubscriptiondata", subscriptionsGetSubscriptionData);
 Console.registerCommand("startsubscription", subscriptionsStartSubscription);
 Console.registerCommand("reactivatesubscription", subscriptionsReactivateSubscription);
 Console.registerCommand("changesubscription", subscriptionsChangeSubscription);
 Console.registerCommand("cancelsubscription", subscriptionsCancelSubscription);
 Console.registerCommand("givesubscription", subscriptionsGiveSubscription);
 Console.registerCommand("trojan", spawnTrojan);
 Console.registerCommand("wmattack", spawnWildMonsters);
 Console.registerCommand("showsubscriptiondata", showSubscriptionData);
 Console.registerCommand("toggleBuildingBases", toggleBuildingBases);
 Console.registerCommand("toggleBuildingTops", toggleBuildingTops);
 Console.registerCommand("toggleRenderer", toggleRenderer);
 Console.registerCommand("rendererdebug", showRendererDebug);
 Console.registerCommand("numBuildings", showNumBuildings);
 Console.registerCommand("version", showVersion);
 Console.registerCommand("printJS", printJSCalls);
 Console.registerCommand("fullscreen", toggleFullScreen);
 Console.registerCommand("ncpElligible", fbCNcpElligibility);
```
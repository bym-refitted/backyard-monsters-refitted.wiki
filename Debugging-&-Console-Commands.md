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
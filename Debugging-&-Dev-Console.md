## Overview
To see logs generated from the client, they are sent to the endpoint `/api/player/recorddebugdata` and handled by the corresponding controller on the server located at `server/src/controllers/debug/recordDebugData.ts`.


### Client logs
An example of how we can use the logger on the client:

```actionscript
// param1: set the log level
// param2: log message
LOGGER.Log("log", "Value of var1" + var1);
LOGGER.Log("err", "We ran into an issue here");
```

You can then check the server console to see the output.
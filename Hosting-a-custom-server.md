Follow the steps that are outlined in [Server & Database Setup](https://github.com/bym-refitted/backyard-monsters-refitted/wiki/Server-&-Database-Setup) in order to get setup with the server. 

In terms of deployment and configuration on your server, we will leave that up to you. In our case, we reverse proxy to port `443` to enable `HTTPS`.

## Pointing the client to your server

In order to point the client to your server, you will need to decompile the SWF binary, which you can do by downloading the [JPEXS Free Flash Decompiler](https://github.com/jindrapetrik/jpexs-decompiler/releases) and open the SWF.

From here, you should navigate to the **default-package** directory, and look for the `GLOBAL.as` file. Here you will see a variable called `serverURL`. Change this to the URL of your server, and save the file (both the save button of the file itself, and also the save button in the top-left to do a hard save on the binary).
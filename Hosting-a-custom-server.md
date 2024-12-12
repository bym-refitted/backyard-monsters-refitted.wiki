In terms of deployment and how you want to configure your server, we will leave that up to you. We do not provide dedicated support on how to deploy this application, as there are many different methods and server architectures. 

In our case, we are using a VPS running Ubuntu with Node version 18.6, with a  reverse proxy to port `443` to enable `HTTPS`. We are also using Cloudflare CDN for our assets, however, this is not a hard requirement.

Follow the steps that are outlined in [Server & Database Setup](https://github.com/bym-refitted/backyard-monsters-refitted/wiki/Server-&-Database-Setup) in order to get setup with the server. 

## Pointing the client to your server

In order to point the client to your server, you will need to decompile the SWF binary, which you can do by downloading the [JPEXS Free Flash Decompiler](https://github.com/jindrapetrik/jpexs-decompiler/releases) and open the SWF.

From here, you should navigate to the **default-package** directory, and look for the `GLOBAL.as` file. Here you will see a variable called `serverURL`. Change this to the URL of your server, and save the file (both the save button of the file itself, and also the save button in the top-left to do a hard save on the binary).
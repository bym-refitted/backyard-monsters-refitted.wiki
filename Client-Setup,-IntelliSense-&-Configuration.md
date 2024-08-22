## Client Setup 
For the decompilation and patching of the binary, we use [JPEXS Flash Decompiler](https://github.com/jindrapetrik/jpexs-decompiler/releases). This allows us to directly apply changes on the fly to the game and run it using the tool.

However, the tool is limited and does not have Intellisense or other major features of a standard IDE. To overcome this problem, we have decided to adopt [VSCode](https://code.visualstudio.com/download) with the [Apache Flex SDK](https://flex.apache.org/installer.html) to make our code changes and then simply copy and paste those changes back into JPEXS.

1. Download and install the JPEXS Flash Decompiler tool here:
https://github.com/jindrapetrik/jpexs-decompiler/releases

<br />

2. Navigate to Advanced Settings > Paths and set the following paths.
   <br />
 - Flash Player projector path: found at <code>./flashplayer_32.exe</code>
   <br />
 - Flash Player projector content debugger path: found at <code>./flashplayer_32.exe</code>
   <br />
 - PlayerGlobal (.swc) path: found at <code>./playerglobal.swc</code>

<br />

## IntelliSense & SDK Setup
1. Download the [latest Apache Flex SDK](https://drive.google.com/drive/folders/1VTg5D4bIvcd8hsOpuDd6rUkoFa-ZUezM?usp=drive_link).

2. Install the [ActionScript & MXML](https://marketplace.visualstudio.com/items?itemName=bowlerhatllc.vscode-as3mxml) extension in VSCode by clicking on your Extensions tab. (Intellisense)
<br>


3. Open the codebase in VScode, and navigate to:<br>
**`View > Command Palette > ActionScript: Select Workspace SDK > Add more SDKs to this list`**
<br>

- Select your Apache Flex installation from the dropdown
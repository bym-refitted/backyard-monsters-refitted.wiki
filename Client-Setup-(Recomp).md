## Recomp via JPEXS
Currently, the most stable and recommended method to recompile the client is by leveraging [JPEXS Flash Decompiler](https://github.com/jindrapetrik/jpexs-decompiler/releases). This tool allows for decompilation of the SWF binary and modification/patches directly.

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

## Recomp via VSCode
An alternative option which is far superior for debugging and contributions to the codebase, is compilation via our code editor of choice, [VSCode](https://code.visualstudio.com/download), which provides Intellisense and other major features of a standard IDE for fast and seamless development.

**Warning:** The major drawback about using VSCode to compile the client is, that the recompilation of a decompiled source from JPEXS is not stable, as the tool has it's own library for how to recompile and interpret AS3. Therefore as a result, issues which are not present in JPEXS, may be present when compiling and playing the game via VSCode.

<br />

1. Install Java ([JDK 11](https://www.oracle.com/europe/java/technologies/javase/jdk11-archive-downloads.html) or higher) and set the `PATH` in your Environment Variables to point to the `/bin` directory of your Java installation.

<br>

2. Download this pre-configured [Apache Flex SDK](https://drive.usercontent.google.com/uc?id=1Xz2zaWIZBwpE6ttHqtoKKGTD3_koLAzY&authuser=2&export=download).

<br>

2. Install the [ActionScript & MXML](https://marketplace.visualstudio.com/items?itemName=bowlerhatllc.vscode-as3mxml) extension in VSCode by clicking on your Extensions tab. (Intellisense)

<br>

3. Open the codebase in VSCode, and navigate to:<br>
**`View > Command Palette > ActionScript: Select Workspace SDK > Add more SDKs to this list`**

- Select your Apache Flex installation from the dropdown

<br>

4. To compile the application you will see a `tasks.json` in the `.vscode` directory.<br>This is a script which can be executed on Windows with either of the following keyboard shortcuts within VSCode:

- `Ctrl` + `Shift` + `B` 

- `Ctrl` + `Shift` + `P` and type in ">Run Build Task".

This will then allow you to either run the Debug or Release task. Select one, and allow the application to compile and run.
# Client Recompilation Guide

## Method 1: Recompilation via JPEXS

Currently, the most stable and recommended method to recompile the client is by leveraging [JPEXS Flash Decompiler](https://github.com/jindrapetrik/jpexs-decompiler/releases). This tool allows for decompilation of the SWF binary and modification/patches directly.

### Setup Instructions

1. **Download and Install JPEXS**
   - Download the latest release from the [JPEXS GitHub repository](https://github.com/jindrapetrik/jpexs-decompiler/releases)
   - Install the application

2. **Configure Advanced Settings**
   - Navigate to **Advanced Settings > Paths**
   - Set the following paths:
     - **Flash Player projector path:** `./flashplayer_32.exe`
     - **Flash Player projector content debugger path:** `./flashplayer_32.exe`
     - **PlayerGlobal (.swc) path:** `./playerglobal.swc`

---

## Method 2: Recompilation via VSCode

An alternative option which is far superior for debugging and contributions to the codebase is compilation via [VSCode](https://code.visualstudio.com/download), which provides IntelliSense and other major features of a standard IDE for fast and seamless development.

### ⚠️ Important Warning

The major drawback about using VSCode to compile the client is that the recompilation of a decompiled source from JPEXS is not stable, as the tool has its own library for how to recompile and interpret AS3. Therefore, issues which are not present in JPEXS may be present when compiling and playing the game via VSCode.

### Setup Instructions

1. **Install Java**
   - Install [JDK 11](https://www.oracle.com/europe/java/technologies/javase/jdk11-archive-downloads.html) or higher
   - Set the `PATH` in your Environment Variables to point to the `/bin` directory of your Java installation

2. **Download Apache Flex SDK**
   - Download the pre-configured [Apache Flex SDK](https://drive.usercontent.google.com/uc?id=1Xz2zaWIZBwpE6ttHqtoKKGTD3_koLAzY&authuser=2&export=download)

3. **Install VSCode Extension**
   - Open VSCode and navigate to the Extensions tab
   - Install the [ActionScript & MXML](https://marketplace.visualstudio.com/items?itemName=bowlerhatllc.vscode-as3mxml) extension (provides IntelliSense)

4. **Configure Workspace SDK**
   - Open the codebase in VSCode
   - Navigate to: **View > Command Palette > ActionScript: Select Workspace SDK > Add more SDKs to this list**
   - Select your Apache Flex installation from the dropdown

5. **Build the Application**
   - A `tasks.json` file is located in the `.vscode` directory
   - Execute the build script using either of the following keyboard shortcuts:
     - `Ctrl` + `Shift` + `B`
     - `Ctrl` + `Shift` + `P` and type ">Run Build Task"
   - Select either the Debug or Release task
   - Allow the application to compile and run
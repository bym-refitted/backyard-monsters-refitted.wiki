# Client Recompilation Guide

### Setup Instructions

1. **Install Java**
   - Install [JDK 11](https://www.oracle.com/europe/java/technologies/javase/jdk11-archive-downloads.html) or higher
   - Set the `PATH` in your Environment Variables to point to the `/bin` directory of your Java installation

2. **Download Apache Flex SDK**
   - Download this pre-configured [Apache Flex SDK](https://drive.usercontent.google.com/uc?id=1Xz2zaWIZBwpE6ttHqtoKKGTD3_koLAzY&authuser=2&export=download)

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
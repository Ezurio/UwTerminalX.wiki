##Windows



##Mac

Building UwTerminalX on Mac requires the developer tools to be installed (search for XCode on the app store). Once installed, Qt needs to be downloaded from [the Qt website](http://www.qt.io/download-open-source/), refer to the Qt site for instructions on how to install Qt.

Once installed, download the source code to UwTerminalX from the github repository and extract it somewhere on your computer, then open Qt Creator and click 'load project', navigate to the directory you extracted the UwTerminalX source code into and select 'UwTerminalX.pro' then click open. Qt will then ask for the configuration to be created for the project if it's opening the project for the first time, ensure that the Mac Qt compiler is checked and click the 'OK' button.

Change the build type from debug to release by clicking the bottom left configuration box, and now use the menu to build UwTerminalX (Build > Build All). Assuming all code compiles successfully, an application will be created. Click the 'Projects' tab on the left to see where the output file is created, then just open a new instance of Finder and navigate to this directory, inside the release folder (if a release build was selected) or debug folder (if a debug build was selected) will be the UwTerminalX executable file.

##Linux

Compiling on Linux requires that the Qt 5.x runtime and build tools are available, and the GCC compiler package is also installed, this will guide you how to compile UwTerminalX on a fresh Arch Linux install:
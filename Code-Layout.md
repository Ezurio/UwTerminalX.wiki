In UwTerminalX, the code is layed out seperately for each part of the GUI and function of the application, so for example; all functions that are part of the main window are in the main windows source file.

##LrdLogger

LrdLogger.h and LrdLogger.cpp are both part of the file logging system, this handles opening a log file, writing data and the UTF-8 BOM to it and closing it. A function exists to allow retrieving the log filesize.

##LrdScrollEdit



##main

Standard Qt main.cpp file which launches the GUI as part of UwxMainWindow.cpp

##UwxAutomation

UwxAutomation.h and UwxAutomation.cpp are part of the Automation GUI (UwxAutomation.ui is the Qt designer file for the GUI), the functions in here control sending data to the module when the various automation buttons are clicked, and handles loading/parsing/saving automation files. There is a define that controls if files are saved in UTF-8 format (with the UTF-8 BOM) and another define for the number of automation lines to support, which by default is set to 40.

##UwxMainWindow



##UwxPopup

UwxPopup.hand UwxPopup.cpp are part of the Popup message GUI (UwxPopup.ui is the Qt designer file for the GUI), there is really only a single function here which is used to change the message displayed on the GUI.
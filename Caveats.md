This page lists some caveats in UwTerminalX:

####Cancelling online requests is currently not supported

If an online request is cancelled, the online request will finish. If an online XCompile + load + run request is issued and cancelled then the XCompile will complete and the load will abort.

####(Windows) Start-In directory for shortcuts must match the full path of UwTerminalX

If a shortcut is made to UwTerminalX, then the 'Start In' directory needs to match up with the directory that UwTerminalX is in for things like local XCompilers to be found in the executable directory.

####Dragging the UwTerminalX window will freeze the current operation

Whilst dragging the UwTerminalX window, the event loop will not process so any current proceedures such as downloading a file will pause until the window stops being dragged.

####Byte count when streaming is bytes sent out to the buffer, not the total number of bytes actually sent out to the device

####(Linux) There is no application icon

On Linux, UwTerminalX does not have an icon, this is because icons are not stored as part of programs as they are on Windows/Mac.

####~~Silicon Labs CP2105 needs port opening in another application before it can be opened in UwTerminalX~~

There was a bug in Qt that would cause CP2105 devices to fail when attempting to open them, this has since been patched in Qt in a development branch. The patch for this issue has been applied to the Qt tree used when compiling the official UwTerminalX releases but will not be in mainstream Qt releases for some time so this is being kept as a reminder to those that compile their own versions of UwTerminalX on windows.

####(Mac) No support for opening/editing INI files

Mac does not have native support for opening or editing INI files, therefore INI files needs to be manually set to be opened using TextEdit.

####(Mac) Buttons all look different

This seems to be a problem with Qt, buttons of different sizes are all styled differently for reasons unknown: https://forum.qt.io/topic/51596/in-os-x-qpushbutton-spontaneously-changes-style-when-width-is-less-than-50-pixels/2

####(FreeBSD) Each serial port has 3 entries in the list of devices

When running on FreeBSD, there is a bug in Qt that will list 3 devices for each serial port in the system, \<device\>, \<device\>.lock and \<device\>.init.

The .lock and .init devices are not valid serial ports and attempting to open them will fail, the valid devices are those without .lock or .init at the end.
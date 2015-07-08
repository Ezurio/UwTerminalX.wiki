This page lists some caveats in UwTerminalX:

###Cancelling online requests is currently not supported

If an online request is cancelled, the online request will finish. If an online XCompile + load + run request is issued and cancelled then the XCompile will complete and the load will abort.

###(Windows) Start-In directory must match the full path of UwTerminalX



###Dragging the UwTerminalX window will freeze the current operation



###Byte count when streaming is bytes sent out to the buffer, not the total number of bytes actually sent out to the device



###(Linux) There is no application icon



###Silicon Labs CP2105 needs port opening in another application before it can be opened in UwTerminalX



###(Mac) No support for opening/editing INI files


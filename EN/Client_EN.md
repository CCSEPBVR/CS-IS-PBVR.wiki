# Client
The client communicates between a remote PC and the user’s PC to perform distributed visualization processing.  
It operates in Client-Server mode (hereafter referred to as client-server mode) and in Standalone mode for displaying pre-generated particle data.  

In client-server mode, the client receives particle data sent as visualization results from the server and renders them using OpenGL.  
It also allows users to input visualization parameters for volume rendering on the server and sends them to the server.  
Data transmission between the client and server is performed via socket communication using an arbitrary port number.  

In standalone mode, the client reads and displays particle data files output by the server in batch mode.  

For information on how to start the server, see [Server](Server_EN).  
For communication setup between the remote PC and the user PC, see [Tutorial](Tutorial_EN).

## Client GUI
After startup, the client not only displays visualization results but also provides a GUI for interactively controlling visualization parameters.  
Refer to the following for details on each UI:
- [MainWindow](MainWindow_EN)
- [Preference](Preference_EN)
- [Communication](Communication_EN)
- [AnimationControl](AnimationControl_EN)
- [GlyphEditor](GlyphEditor_EN)
- [ObjectEditor](ObjectEditor_EN)
- [PlotOverLineEditor](PlotOverLineEditor_EN)
- [PlotOverTimeEditor](PlotOverTimeEditor_EN)
- [PointSizeControl](PointSizeControl_EN)
- [RepetitionLevelControl](RepetitionLevelControl_EN)
- [ShadingControl](ShadingControl_EN)
- [TransferFunctionEditor](TransferFunctionEditor_EN)
- [VolumeTransform](VolumeTransform_EN)
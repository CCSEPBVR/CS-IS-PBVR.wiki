# PlotOverTimeEditor
PlotOverTime is a panel for selecting an observation point on the screen and plotting the time-series data at that point as a graph. The observation point is displayed as a point object. Received plot results are drawn in the graph display area.
<!-- Insert image -->
<p align="center">
    <img src="img/PlotOverTimeEditor/01.png" width="40%">
</p>

## Notes
The PlotOverTime function is available only in IS mode and cannot be used in CS mode.
It is intended to be operated in VR mode, and observation points cannot be specified in desktop mode.

## Zooming, Scaling, and Moving the Graph
- Drag the mouse while the cursor is over the graph to move the graph.
- Scroll the mouse while the cursor is over the graph to zoom both the vertical and horizontal axes at the same time.
- Scroll the mouse while the cursor is over the vertical or horizontal axis to zoom only that axis.

## Settings
### VR Controller Y Button
- Short press: changes the Plot Over Time observation point.
- Long press: toggles the Plot Over Time function on/off.

### Target Variable Combo Box
- Selects the variable to plot.
- Select from `q1 ~ qN`.

### Reset Plot View Button
- Restores the graph display range to the initial range.

### Plot Over Time Check Box
- Enables or disables the Plot Over Time function.
- When enabled, the observation point is displayed.
- **Do not operate this check box directly. Toggle it with a long press of the VR controller Y button.**

### Apply Button
- Sends the changed settings to the server and applies them.
- After applying, the graph display is updated when plot results are received.

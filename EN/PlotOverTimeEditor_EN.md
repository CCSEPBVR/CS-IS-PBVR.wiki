# PlotOverTimeEditor

PlotOverTime is a panel for selecting an observation point on the screen and plotting the time-series data at that point as a graph. The observation point is displayed as a point object. Received plot results are drawn in the graph display area.

<p align="center">
    <img src="img/PlotOverTimeEditor/01.png" width="40%">
</p>

## Settings

### VR Controller Y Button

- Short press: changes the Plot Over Time observation point.
- Long press: toggles the Plot Over Time function on/off.

### Target Variable Combo Box

- Selects the variable to plot.
- Select from `q1 ~ qN`.

### Point

- **Translation (X / Y / Z)** sets the translation values for the observation point.
- **Coords (X / Y / Z)** sets the coordinates of the observation point.
- Translation and Coords are linked. Changing either updates the position of the observation point.

### Reset Plot View Button

- Restores the graph display range to the initial range.

### Plot Over Time Check Box

- Enables or disables the Plot Over Time function.
- When enabled, the observation point is displayed.
- **In VR mode, use only a long press of the VR controller Y button to toggle Plot Over Time.**

### Apply Button

- Sends the changed settings to the server and applies them.
- **In CS mode, at the next time-step update, Plot Over Time calculates values at the specified coordinates for all time steps and displays them on the graph.**
- **In IS mode, the simulation reads the specified coordinates, and its results are added to the graph as they become available.**

## Zooming and Moving the Graph

- Drag the mouse while the cursor is over the graph to move the graph.
- Scroll the mouse while the cursor is over the graph to zoom both the vertical and horizontal axes at the same time.
- Scroll the mouse while the cursor is over the vertical or horizontal axis to zoom only that axis.

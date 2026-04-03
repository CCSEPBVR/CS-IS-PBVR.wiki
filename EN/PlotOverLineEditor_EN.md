# PlotOverLineEditor
PlotOverLineEditor is a panel for specifying a start point and an end point on the screen, sampling values along the line between them, and displaying the results as a plot.  
The start and end points are displayed as point objects, and the line between them is displayed as a line.  
The received plot results are rendered in the graph display area.
<p align="center">
    <img src="img/PlotOverLineEditor/01.png" width="40%">
</p>

---
## Graph Display
- The graph is drawn using the received `XAxis` and `ValueOnLine`.  
- Invalid sample points indicated by `Mask` are treated as missing values.  
- The graph supports drag and zoom operations.  
---

## Settings
### Plot View
- **Reset Plot View**
  - Resets the graph display range to the initial view.
---

### Plot Over Line
- **Enable**
  - Toggles the Plot Over Line feature on / off.  
  - When enabled, the start and end points and the line are displayed.
---

### Resolution
- **Resolution**
  - Sets the number of divisions for sampling along the line.  
  - Larger values increase the number of sample points, resulting in a finer plot.
---

### Target
- **Target**
  - Selects the target variable to sample and plot along the line.  
  - Choose from `q1 ~ qN`.
---

### Start Point
- **Start Translation (X / Y / Z)**
  - Sets the translation values of the start point.
- **Start Coords (X / Y / Z)**
  - Sets the coordinates of the start point.  
  - Translation and Coords are linked; changing either updates the point position.
---

### End Point
- **End Translation (X / Y / Z)**
  - Sets the translation values of the end point.
- **End Coords (X / Y / Z)**
  - Sets the coordinates of the end point.  
  - Translation and Coords are linked; changing either updates the point position.
---

## Operation Buttons
- **Create Line**
  - Generates / updates the line from the current start and end points.
- **Apply**
  - Sends the settings (Enable, Resolution, Target, Start Coords, End Coords) to the server and applies them.  
  - After application, when the plot results are received, the graph display is updated.
---
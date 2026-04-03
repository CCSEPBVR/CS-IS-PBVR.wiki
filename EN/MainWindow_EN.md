# MainWindow
Provides visualization result display and interactive operations via various menu bars, toolbars, and editing UI components.
<p align="center">
    <img src="img/MainWindow/01.png" width="70%">
</p>

## Screen
The screen is the area where visualization results are displayed.  
In client-server mode, particle data sent from the server is received and rendered.  
In standalone mode, particle data files are loaded and rendered.
<p align="center">
    <img src="img/MainWindow/02.png" width="70%">
</p>

### Operations
- **Rotate**
  - Left click + mouse drag
- **Translate**
  - Right click + mouse drag
- **Zoom In / Out**
  - Shift + left click + move mouse up/down
- **Reset**
  - Press Home (Mac: fn + ←)
---

## Menu Bar
Provides functions to display various widgets for interactive operations.
<p align="center">
    <img src="img/MainWindow/06.png" width="70%">
</p>

<p align="center">
    <img src="img/MainWindow/07.png" width="70%">
</p>

## Tool Bar
### Play Back Control ToolBar
A group of control buttons for moving between and playing time steps.  
Each button operates based on the settings in the TimeStepControlToolBar (Min, Max, Next, Step Interval, etc.).

#### Operations
<div style="display: flex; flex-wrap: wrap; justify-content: center; gap: 5px;">
  <div style="text-align: center;">
    <img src="img/MainWindow/first.svg" width="60">
    <br><em>first</em>
  </div>

  <div style="text-align: center;">
    <img src="img/MainWindow/previous.svg" width="60">
    <br><em>previous</em>
  </div>

  <div style="text-align: center;">
    <img src="img/MainWindow/reverse.svg" width="60">
    <br><em>reverse</em>
  </div>

  <div style="text-align: center;">
    <img src="img/MainWindow/play.svg" width="60">
    <br><em>play</em>
  </div>

  <div style="text-align: center;">
    <img src="img/MainWindow/next.svg" width="60">
    <br><em>next</em>
  </div>

  <div style="text-align: center;">
    <img src="img/MainWindow/last.svg" width="60">
    <br><em>last</em>
  </div>

  <div style="text-align: center;">
    <img src="img/MainWindow/keepLast.svg" width="60">
    <br><em>keepLast</em>
  </div>

  <div style="text-align: center;">
    <img src="img/MainWindow/jump.svg" width="60">
    <br><em>jump</em>
  </div>

  <div style="text-align: center;">
    <img src="img/MainWindow/loop.svg" width="60">
    <br><em>loop</em>
  </div>
</div>

#### Description of Each Button
- **Display Minimum Time Step (first)**
  - Displays the time step set in Min
- **Display Previous Time Step (previous)**
  - Moves one step backward from the current time step
- **Reverse Playback (reverse)**
  - Continuously displays time steps while decreasing according to Step Interval
- **Play (play)**
  - Continuously displays time steps while increasing according to Step Interval
- **Display Next Time Step (next)**
  - Moves one step forward from the current time step
- **Display Maximum Time Step (last)**
  - Displays the time step set in Max
- **Keep Latest Time Step (keepLast)**
  - Always displays the latest (maximum) time step when data is updated
- **Jump to Specified Time Step (jump)**
  - Moves to the value entered in Next Time Step
- **Loop (loop)**
  - During playback, returns to Min after reaching Max
  - During reverse playback, returns to Max after reaching Min
---

### Time Step Control Tool Bar
An area for displaying and entering parameters to configure the time step display state and playback range.
<p align="center">
<img src="img/MainWindow/03.png" width="90%">
</p>

#### Display / Setting Items
- **Current Time Step**
  - The time step currently being displayed
- **Next Time Step**
  - The time step to be displayed next
  - Moves to this value during a Jump operation
- **Min**
  - Lower limit time step for playback/movement
  - Reference for the First button
- **Max**
  - Upper limit time step for playback/movement
  - Reference for the Last button
- **(Min:X, Max:X)**
  - Time step range held by the registered object
- **Step Interval**
  - Update interval during playback/reverse playback (time step update cycle)
---

### Total Particles Tool Bar
An area that displays the number of particles of the point object currently shown on the screen.
<p align="center">
<img src="img/MainWindow/04.png" width="20%">
</p>

#### Display Item
- **Total Particles**
  - Displays the total number of particles of the currently displayed point object
---

### Color Map Selector Tool Bar
An area for configuring the legend bar (color map) displayed on the screen.
<p align="center">
<img src="img/MainWindow/05.png" width="20%">
</p>

#### Setting Item
- **Color Function**
  - Combo box to select the color transfer function (C1 ~ C[N]) displayed on the screen
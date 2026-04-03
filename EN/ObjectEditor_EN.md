# Object Editor
Object Editor is a panel for managing loaded 3D objects (point clouds, polygons, lines, etc.) in a list format,  
and for configuring display states, rendering parameters, and focus targets.
<p align="center">
    <img src="img/ObjectEditor/01.png" width="40%">
</p>

## Main Features
- Add / delete objects
- Toggle visibility on / off
- Keep display outside the time step range
- Specify focus target (update view reference)
- Configure rendering parameters by object type
- (In connection mode) Synchronize settings with the server
---

## List (TreeView)
Each object is displayed in a list format.

| Column | Description |
|--------|------------|
| Name | Object name |
| Format | Data format |
| Display | Visible / Hidden |
| Keep Initial | Fixed display at minimum TimeStep |
| Keep Final | Fixed display at maximum TimeStep |

### Description of Each Item
- **Display**
  - Toggles the object's visibility on / off
- **Keep Initial**
  - If the current TimeStep is before the minimum value, continues displaying the state at the minimum TimeStep
    |            | Step 0 | Step 1 | Step 2 | Step 3 | Step 4 |
    |------------|--------|--------|--------|--------|--------|
    | Server     | 1      | 1      | 2      | 3      | 4      |
    | Client     | 0      | 1      | 2      | 3      | None   |
- **Keep Final**
  - If the current TimeStep is after the maximum value, continues displaying the state at the maximum TimeStep
    |            | Step 0 | Step 1 | Step 2 | Step 3 | Step 4 |
    |------------|--------|--------|--------|--------|--------|
    | Server     | None   | 1      | 2      | 3      | 4      |
    | Client     | 0      | 1      | 2      | 3      | 3      |
---

## Common Settings (All Objects)
The following items can be checked / configured for the selected object:
- **Name**
- **Directory**
- **Format**
- **TimeStep (Min / Max)**
- **Focus**
- **Object Coordinates (Min / Max)**
- **External Coordinates (Min / Max)**

### Focus
- The checked object becomes the "focus target".
- Based on the coordinate range of the focus target object:
  - The overall display coordinates are updated
---

## Settings by Object Type
### Server Point Cloud (ClientServer / In-Situ)
- **Particle Limit**
  - Sets the maximum number of particles to render.
---

### Server Point Cloud (ClientServer only)
- Displays information such as number of components and elements
- **Coordinate (X / Y / Z)**
  - Fields for coordinate specification or formula input
- **Export**
  - When enabled, exports point clouds for each TimeStep in KVSML format.
---

### Polygon without Texture (mainly STL)
- **Color**
  - Double-click to change the color.
- **Opacity**
  - Sets the transparency.
---

## Operation Buttons
### Browse
- Select a data file to add an object.
- Depending on the mode, selection is local or remote.
---

### Delete
- Deletes the selected object.
- If the focus target is deleted, focus automatically moves to another object.
---

### Apply
- Confirms the modified settings.
- Recalculates the display range based on the focus target.
- In connection mode, applies the settings to the server.
---

## Basic Usage Flow
1. Load data with **Browse**
2. Select an object from the list
3. Modify visibility and various parameters
4. Press **Apply** to reflect changes
5. Delete with **Delete** if necessary
---
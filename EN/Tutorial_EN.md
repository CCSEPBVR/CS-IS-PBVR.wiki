# Tutorial
# Client-Server Connection by Socket Communication
The client and server connect using the WebSocket protocol over TCP and exchange particle data and visualization parameters.  
When connecting different machines, use SSH port forwarding.

## Local Connection
This section shows how to start the client and server standalone on one machine and connect them within the same machine.  
In this example, the server waits on port **60000** on **machineA**, and the client connects to the same port number **60000**.
1. Start the server
    ```
    machineA_trem1> ./pbvr_server
    ```
    <p align="center">
        <img src="img/Tutorial/01.png" width="80%">
        <br>
        <em>Immediately after startup</em>
    </p>
1. Start the client
    ```
    machineA_trem2> ./pbvr_client
    ```
    <p align="center">
        <img src="img/Tutorial/02.png" width="80%">
        <br>
        <em>Immediately after startup</em>
    </p>
1. Connect
    - Confirm that the destination address is correct
        - Destination address: `ws://127.0.0.1:60000`
    - Press the Connect button
    <p align="center">
        <img src="img/Tutorial/03.png" width="80%">
        <br>
        <em>Immediately after startup</em>
    </p>

## Remote Connection
This section shows an example where different machines are connected with SSH port forwarding, the client is started on **machineA**, and the server is started on **machineB**.  
After SSH port forwarding is established, the startup procedure is basically the same as standalone operation.
1. SSH port forwarding
    ```
    machineA_term1> ssh -L 60000:localhost:60000 machineB
    machineB_term1> # The prompt changes to the destination machine because machineB was connected by SSH
    ```
1. Start the server
    ```
    machineB_trem1> ./pbvr_server
    ```
1. Start the client
    ```
    machineA_trem2> ./pbvr_client
    ```
1. Connect
    - Confirm that the destination address is correct
        - Destination address: `ws://127.0.0.1:60000`
    - Press the Connect button

## Example of Connecting to an Interactive Node Through a Login Node (PBS Environment)
In an HPC cluster environment, the compute node **interactive** cannot be connected to directly from outside.  
Therefore, secure an interactive node through the login node **machineB** and connect using SSH port forwarding.
1. SSH port forwarding
    ```
    machineA_term1> ssh -L 50000:interactive:60000 machineB
    machineB_term1>
    ```
    * Specify the interactive node name assigned later for `interactive`. This applies only when the node name is fixed.
1. Secure an interactive node (PBS)
    ```
    machineB_term1> qsub -I -q sc4di -P job -l select=1:ncpus=4:mpiprocs=1:ompthreads=4 -l walltime=0:10:00
    interactive>
    ```
    * The displayed `interactive` is the interactive node name assigned for this session.
1. Start the server
    ```
    interactive> ./pbvr_server
    ```
1. Start the client
    ```
    machineA_term2> pbvr_client.exe
    ```

1. Connect
    - Confirm that the destination address is correct
        - Destination address: `ws://127.0.0.1:50000`
    - Press the Connect button

## Visualization Example Using Sample Data
The following shows an example of visualization processing using the `fld` data stored in sample_data.tar.gz.
1. Filter processing  
Edit `param.txt` stored in sample_data/fld as follows.
    ```
    #
    in_dir=/sample_data/fld
    out_dir=/sample_data/fld/out # Create the specified directory manually if it does not exist.
    out_prefix=gt5d
    field_file=gt5d.fld
    start_step=0
    end_step=4
    ```
1. Run the filter program
    ```
    ./pbvr_filter param.txt
    ```
    In the example above, the default SPLIT file format is used, and the number of domain divisions is 1. This process generates the following files in the specified directory (`out_dir`).
    ```
    gt5d.pfi                             - pfi file
    gt5d_YYYYYYY_ZZZZZZZ_connect.dat     - element connectivity file
    gt5d_YYYYYYY_ZZZZZZZ_coord.dat       - node coordinate file
    gt5d_XXXXX_YYYYYYY_ZZZZZZZ.kvsml     - kvsml file
    gt5d_XXXXX_YYYYYYY_ZZZZZZZ_value.dat - component file
    ```

1. Start the client and server
    <p align="center">
        <img src="img/Tutorial/04.png" width="80%">
        <br>
        <em>Immediately after startup</em>
    </p>
1. Connect the client and server
    <p align="center">
        <img src="img/Tutorial/05.png" width="80%">
        <br>
        <em>After connection</em>
    </p>
1. Specify the volume data (.pfi) and transfer function file (.json), and perform the initial connection
    - For a legacy `.tfe` file, follow [Converting Legacy tfe Files](TransferFunctionEditor_EN#converting-legacy-tfe-files) and select the converted JSON file.
1. Press Apply in ObjectEditor
    <p align="center">
        <img src="img/Tutorial/06.png" width="80%">
        <br>
        <em>After pressing Apply</em>
    </p>
1. Update the time series
    <p align="center">
        <img src="img/Tutorial/07.png" width="80%">
        <br>
        <em>After time-series update</em>
    </p>

### Transfer Function Design
This section introduces visualization examples that apply PBVR's advanced transfer function design features to gt5d.fld, which is structured-grid volume data with two variables.

#### Univariate Volume Rendering
Design the transfer function as shown below and check the overview of variable q1.  
In this example, q1 is used for both the color design on the left side of the transfer function panel and the opacity design on the right side to perform univariate volume rendering.
<p align="center">
    <img src="img/Tutorial/08.png" width="80%">
    <br>
</p>

| Type | Function |
|------|----------|
| Color Function Synthesizer | C1 |
| Opacity Function Synthesizer | O1 |

| Category | Item | Function | Range Min | Range Max |
|----------|------|----------|-----------|-----------|
| Color Map | C1 | f(q1) | -0.05 | 0.05 |
| Opacity Map | O1 | f(q1) | -0.05 | 0.05 |

#### Multivariate Volume Rendering
This example shows multivariate volume rendering that combines variables q1 and q2.  
In this example, q1 is used for color design, and q2 is used for opacity design.  
The opacity transfer function extracts two torus-shaped isosurfaces of q2, and the variation of q1 on those surfaces is shown by color.
<p align="center">
    <img src="img/Tutorial/09.png" width="80%">
    <br>
</p>

| Type | Function |
|------|----------|
| Color Function Synthesizer | C1 |
| Opacity Function Synthesizer | O2 |

| Category | Item | Function | Range Min | Range Max |
|----------|------|----------|-----------|-----------|
| Color Map | C1 | f(q1) | -0.05 | 0.05 |
| Opacity Map | O2 | f(q2) | 0.0 | 1.0 |

#### Cross-Section Display
This section shows a cross-section display example as an application of multivariate volume rendering.  
In this example, coordinates are used for opacity design. PBVR can use arbitrary functions in transfer function design. This example extracts a cylindrical shape defined by X^2+Z^2=const and shows the variation of q1 on that surface.
<p align="center">
    <img src="img/Tutorial/10.png" width="80%">
    <br>
</p>

| Type | Function |
|------|----------|
| Color Function Synthesizer | C1 |
| Opacity Function Synthesizer | O3 |

| Category | Item | Function | Range Min | Range Max |
|----------|------|----------|-----------|-----------|
| Color Map | C1 | f(q1) | -0.05 | 0.05 |
| Opacity Map | O3 | f(sqrt(X^2+Z^2)) | 180 | 380 |

#### Transfer Function Composition
This section explains the transfer function composition feature in PBVR. In the figure below, coordinate Y is given to opacity, a transfer function [O4] that makes the Y>0 region transparent is defined, and O4 is composed with the three transfer functions O1, O2, and O3 defined earlier as (O1+O2)*O4+O3 to extract a partial region.  
For transfer function composition, the colors of C2 and C3 are set to (R, G, B)=(0, 0, 0), and the color of C4 is set to (R, G, B)=(1, 1, 1).  
When the above composition expression is applied, the color design is defined by the q1 rainbow used in C1.  
The opacity design is defined by composing O1 and O2, multiplying the result by O4 to extract the Y<0 region, and composing that with the cylindrical surface from O3.  
The region extraction function based on transfer functions is highly flexible because it can be applied only to the target isosurfaces or volume rendering.
<p align="center">
    <img src="img/Tutorial/11.png" width="80%">
    <br>
</p>

| Type | Function |
|------|----------|
| Color Synthesizer | (C1+C2)*C4+C3 |
| Opacity Synthesizer | (O1+O2)*O4+O3 |

| Category | Item | Function | Range Min | Range Max |
|----------|------|----------|-----------|-----------|
| Color Map | C1 | f(q1) | -0.05 | 0.05 |
| Color Map | C2 | f(q1) | -0.05 | 0.05 |
| Color Map | C3 | f(q1) | -0.05 | 0.05 |
| Color Map | C4 | f(q1) | -0.05 | 0.05 |
| Opacity Map | O1 | f(q1) | -0.05 | 0.05 |
| Opacity Map | O2 | f(q2) | 0.0 | 1.0 |
| Opacity Map | O3 | f(sqrt(X^2+Z^2)) | 180.0 | 380.0 |
| Opacity Map | O4 | f(Y) | -109.0 | 109.0 |

### Combining Particle Data
The preceding sections showed an integrated example of volume rendering, isosurfaces, and cross sections using multidimensional transfer functions. Similar complex visualization processing can also be achieved using the ObjectEditor panel.  
The procedure is shown below.
1. Design the transfer function for the particles to save. Example:
    <p align="center">
        <img src="img/Tutorial/08.png" width="80%">
        <br>
    </p>

    | Type | Function |
    |------|----------|
    | Color Function Synthesizer | C1 |
    | Opacity Function Synthesizer | O1 |

    | Category | Item | Function | Range Min | Range Max |
    |----------|------|----------|-----------|-----------|
    | Color Map | C1 | f(q1) | -0.05 | 0.05 |
    | Opacity Map | O1 | f(q1) | -0.05 | 0.05 |

1. Press the `Export button` and select where to save the particles.
    <p align="center">
        <img src="img/Tutorial/13.png" width="80%">
        <br>
    </p>

1. Update the time series  
    * If `Current Time Step` is 4 at this point, reset it to `0`.
    <p align="center">
        <img src="img/Tutorial/14.png" width="80%">
        <br>
    </p>

1. Confirm that particles have been saved to the specified destination.

1. Design the transfer function to be composed. Example:
    <p align="center">
        <img src="img/Tutorial/09.png" width="80%">
        <br>
    </p>

    | Type | Function |
    |------|----------|
    | Color Function Synthesizer | C1 |
    | Opacity Function Synthesizer | O2 |

    | Category | Item | Function | Range Min | Range Max |
    |----------|------|----------|-----------|-----------|
    | Color Map | C1 | f(q1) | -0.05 | 0.05 |
    | Opacity Map | O2 | f(q2) | 0.0 | 1.0 |

1. Press the `...` button in ObjectEditor and select the particles created earlier.  
    * In the file dialog, select the `.kvsml` file and apply it.
    <p align="center">
        <img src="img/Tutorial/15.png" width="80%">
        <br>
    </p>
1. Press the `Apply` button in ObjectEditor.
1. Update the time series.
1. Confirm that the particles are combined and displayed.
    <p align="center">
        <img src="img/Tutorial/16.png" width="80%">
        <br>
    </p>

### Combining Particle Data
This section shows an example of combined display using SampleData_v3.6.0/VolumeData/spx/old/spx.inp and its boundary shape polygon SampleData_v3.6.0/LocalObject/spx_00001.stl.
1. Convert the data with kvsml-converter
    ```
    ./kvsml-converter ./spx/old/spx.inp ./spx/out
    ```
    <p align="center">
        <img src="img/Tutorial/17.png" width="80%">
        <br>
    </p>
1. Start the client and server
1. Connect the client and server
1. Specify the volume data (.pfi) and perform the initial connection
1. Press the `...` button in ObjectEditor and select spx_00001.stl.
1. Press Apply in ObjectEditor
1. Update the time series
    <p align="center">
        <img src="img/Tutorial/18.png" width="80%">
        <br>
        <em>After time-series update</em>
    </p>

### Point Cloud Data Visualization
Point cloud data represents the surface of an object in three-dimensional space as a set of points with information such as position and color.  
Typical methods for acquiring point cloud data include laser scanning, structured light, and photogrammetry, and the appropriate method is selected according to the purpose. This section shows display examples of point cloud data linked from the sample data publication page.
1. Start the client and server
1. Press the `...` button in ObjectEditor and select a `.las` or `.pts` file.
1. Press Apply in ObjectEditor
1. Update the time series
    <p align="center">
        <img src="img/Tutorial/19.png" width="80%">
        <br>
        <em>After time-series update</em>
    </p>
    <p align="center">
        <img src="img/Tutorial/20.png" width="80%">
        <br>
        <em>After time-series update</em>
    </p>

### Glyph Visualization
This section shows an example of visualizing velocity vectors as arrow glyphs using air-fluid sample data that can be downloaded from the CCSE web page. In the Glyph panel, select the variables used for glyph direction, size, and color as shown in the figure. The glyph distribution method can also be selected.

### Plot Over Line
This section shows an example of visualizing scalar values on an arbitrary line segment as a graph using the unstructured grid data spx.inp included in the sample data. By specifying the endpoints of the line segment in the Plot Over Line panel as shown in the figure, the scalar value distribution on the line segment can be displayed as a graph.
    <p align="center">
        <img src="img/Tutorial/21.png" width="80%">
    </p>

### How to Specify Files in the Client When Using a Server with Extended Data Format Support

When using a server without extended data format support, a .pfi file is specified in the client Connect panel. When using a server with extended data format support, the data to visualize can be specified directly in the client Connect panel.

|<img src="img/Tutorial/22.png" width="80%">|<img src="img/Tutorial/23.png" width="80%">|
|:-----------------------------------------:|:-----------------------------------------:|
|     Without extension                     | With extension                            |

By replacing the time-step portion of the file name with an asterisk, the files can be treated as time-series files.

|<img src="img/Tutorial/24.png" width="80%">|<img src="img/Tutorial/25.png" width="80%">|
|:-----------------------------------------:|:-----------------------------------------:|
|     Without extension                     | With extension                            |

By default, only `.pfl` and `.pfi` files can be selected.
Files with other extensions can be selected by choosing the option to display all files in the file selection dialog.

<img src="img/Tutorial/28.png" width="20%">

#### NetCDF File Support

NetCDF files can now be used with a server that has extended data format support.
Because some datasets require a procedure different from the standard one, they are described below.

- Generic, CF, and MPAS NetCDF data
    - Can be visualized using the standard procedure.

- POP NetCDF data
    - Not supported.

- CAM NetCDF data
    - Both a main file and a connectivity file must be specified.
    - Specify the main file in the volume data input field.
    - Specify the connectivity file in the dialog displayed when the connection is established for the first time.

        <img src="img/Tutorial/27.png" width="30%">

- SLAC NetCDF data
    - Both a mesh file and a mode file must be specified.
    - Specify the mesh file in the volume data input field.
    - Specify the mode file in the dialog displayed when the connection is established for the first time.

        <img src="img/Tutorial/26.png" width="30%">

- UGRID NetCDF data
    - Not supported directly because it contains polygon data.
    - It can be visualized by converting it with the KVSML Converter and specifying the converted data in the Object Editor.

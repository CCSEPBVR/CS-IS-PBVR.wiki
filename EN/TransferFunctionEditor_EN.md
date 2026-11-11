# Transfer Function Editor

The Transfer Function Editor allows users to create transfer functions that define the color and opacity assigned to physical values.

In conventional volume rendering, a transfer function is defined using a single physical quantity. However, PBVR introduces a new transfer function design that enables:

1. Assigning independent variables to color and opacity  
2. Defining each variable as an arbitrary function of coordinates (X, Y, Z) and variables (q1, q2, q3, ...)  
3. Defining 1D transfer functions using color functions C1, C2, ... and opacity functions O1, O2, ..., and composing them with arbitrary expressions to construct multidimensional transfer functions  

This enables highly flexible and expressive visualization.

<p align="center">
<img src="img/TransferFunctionEditor/TransferFunctionEditor_1.svg" alt="workload" width=100%>
</p>

- **Number of Transfer Functions**: Specifies the maximum number of transfer functions that can be created  
- **Export Button**: Saves the created transfer function to a JSON file (`.json`)  
- **Import Button**: Loads a transfer function JSON file (`.json`)  
- **Apply Button**: Applies the created transfer function  

## Converting Legacy tfe Files

Use `Client/convert_tfe_to_json.py` to convert a legacy `.tfe` file to the current transfer function JSON format. Renaming the extension alone does not convert the file. This script does not support converting `.tf` files.

### Preparation and Usage

Python 3 is required. No additional packages are needed.

The following examples use the `Client` directory in the source code as the working directory, with `input.tfe` placed in that directory.

```text
python convert_tfe_to_json.py input.tfe
```

When the output path is omitted, the script creates `input.json` in the input directory by replacing the input extension with `.json`. Use `-o` or `--output` to specify an output path.

```text
python convert_tfe_to_json.py input.tfe -o output.json
```

After conversion, load the JSON file using **Import** in the Transfer Function Editor, review the settings, and click **Apply**. To use it for the initial connection, specify the converted JSON file in **Transfer Function File Path** in [Communication](Communication_EN).

## Color Function Category
- **Synthesizer**: Specifies the composition formula using color functions C1–C[N] ※1  
- **Function**: Selects the color function C1–C[N] to edit  
- **... Button**: Opens the Color Function Editor to create composite variables used as arguments for the selected color function  

## Color Map Category
- **C[N] Min:Max**: Specifies the minimum and maximum values for applying the color function to the composite variable  
- **C[N] Server-side Range Min:Max**: Displays the minimum and maximum values of the composite variable  
- **Sync Button**: When enabled, forces the use of the server-side range values  
- **Edit Color Map**: Opens the Color Map Editor to define the colormap for the selected color function  
- **Histogram**: Displays a histogram within the range specified by C[N] Min:Max  

## Opacity Function Category
- **Synthesizer**: Specifies the composition formula using opacity functions O1–O[N] ※1  
- **Function**: Selects the opacity function O1–O[N] to edit  
- **... Button**: Opens the Opacity Function Editor to create composite variables used as arguments for the selected opacity function  

## Opacity Map Category
- **O[N] Min:Max**: Specifies the minimum and maximum values for applying the opacity function to the composite variable  
- **O[N] Server-side Range Min:Max**: Displays the minimum and maximum values of the composite variable  
- **Sync Button**: When enabled, forces the use of the server-side range values  
- **Edit Opacity Map**: Opens the Opacity Map Editor to define the opacity map for the selected function  
- **Histogram**: Displays a histogram within the range specified by O[N] Min:Max  

## Available Operators in Algebraic Expressions
+, -, *, /, ^, sqrt(), cbrt(), log(), log10(), exp(), abs(), floor(), ceil(),  
sin(), cos(), tan(), asin(), sinh(), cosh(), tanh(), asinh(), acosh(), atanh(),  
heavi(), rectfunc()  

**Binary functions:** sigmoid(,), gauss(,), min(,), max(,)  

※1: [N] is the maximum number specified in *Number of Transfer Functions*

## Color Function Editor
The Color Function Editor allows users to compose physical quantities using algebraic expressions.  
The composed quantity is used as the argument of color functions C1–C[N].

Available variables:

- **Physical quantities**: q1, q2, q3, ... q[N]  
- **Coordinates**: X, Y, Z  

<p align="center">
<img src="img/TransferFunctionEditor/TransferFunctionEditor_2.svg" alt="workload" width=50%>
</p>

- **Color Function List**: Displays created transfer functions  
- **f(algebraic formula)**: Input f(variable) corresponding to C[N]  
- **Cancel**: Closes without applying changes  
- **OK**: Applies changes and closes  

## Opacity Function Editor
The Opacity Function Editor allows users to compose physical quantities using algebraic expressions.  
The composed quantity is used as the argument of opacity functions O1–O[N].

Available variables:

- **Physical quantities**: q1, q2, q3, ... q[N]  
- **Coordinates**: X, Y, Z  

<p align="center">
<img src="img/TransferFunctionEditor/TransferFunctionEditor_3.svg" alt="workload" width=50%>
</p>

- **Opacity Function List**: Displays created transfer functions  
- **f(algebraic formula)**: Input f(variable) corresponding to O[N]  
- **Cancel**: Closes without applying changes  
- **OK**: Applies changes and closes  

## Color Map Editor
### Presets
Select a predefined colormap for C1–C[N].

<p align="center">
<img src="img/TransferFunctionEditor/TransferFunctionEditor_4.svg" alt="workload" width=70%>
</p>

### Freeform Curve
Create a colormap for C1–C[N] by drawing freehand curves with the mouse.

<p align="center">
<img src="img/TransferFunctionEditor/TransferFunctionEditor_5.svg" alt="workload" width=70%>
</p>

- **Selected Drawing Color**: Select the drawing color  
- **Reset Button**: Restore the original colormap  
- **Undo Button**: Undo the last operation  
- **Redo Button**: Redo the undone operation  

### Expression
Create a colormap for C1–C[N] using mathematical expressions.

<p align="center">
<img src="img/TransferFunctionEditor/TransferFunctionEditor_6.svg" alt="workload" width=70%>
</p>

- **R**: Expression for the red component  
- **G**: Expression for the green component  
- **B**: Expression for the blue component  

The variable is **x**, and the domain of the color function is [0, 1].

### Control Points
Create a colormap using control points for C1–C[N].

<p align="center">
<img src="img/TransferFunctionEditor/TransferFunctionEditor_7.svg" alt="workload" width=70%>
</p>

- **Number of Control Points**: Number of control points  
- **Point**: Value of each control point  
- **Red**: Red component at the control point  
- **Green**: Green component at the control point  
- **Blue**: Blue component at the control point  

Control points are interpolated using piecewise linear functions over the domain [0, 1].

## Opacity Map Editor
### Freeform Curve
Create an opacity map for O1–O[N] by drawing freehand curves.

<p align="center">
<img src="img/TransferFunctionEditor/TransferFunctionEditor_8.svg" alt="workload" width=70%>
</p>

### Expression
Create an opacity map for O1–O[N] using mathematical expressions.

<p align="center">
<img src="img/TransferFunctionEditor/TransferFunctionEditor_9.svg" alt="workload" width=70%>
</p>

### Control Points
Create an opacity map using control points for O1–O[N].

<p align="center">
<img src="img/TransferFunctionEditor/TransferFunctionEditor_10.svg" alt="workload" width=70%>
</p>

## Function Editor
The following built-in functions are available in the function editor used for transfer function composition, variable composition, colormap curves, and opacity curves.

| Operation | Syntax |
|:--|:--|
| Addition | + |
| Multiplication | * |
| Division | / |
| Sin | sin(x) |
| Cos | cos(x) |
| Tan | tan(x) |
| Log | log(x) |
| Exp | exp(x) |
| Square Root | sqrt(x) |
| Power | x^y |

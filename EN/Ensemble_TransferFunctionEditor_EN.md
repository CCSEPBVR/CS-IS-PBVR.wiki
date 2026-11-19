# Ensemble Transfer Function Editor
In the Ensemble Transfer Function Editor, as in the Transfer Function Editor, you can create transfer functions that define the color and opacity assigned to statistics of physical values.

<p align="center">
<img src="img/EnsembleTransferFunctionEditor/ETFeditor.png" alt="Ensemble Transfer Function Editor" width=50%>
</p>

- **Variable**: Specifies the function expression whose statistics are computed.
- **Statistic box**: Selects the statistic to visualize, or an ensemble member id.
- **Log10 Scale (Mean / Variance) check box**: Toggles whether the statistics are displayed in common logarithmic (log10) scale.
- **Output Member Particles check box**: Toggles whether the particle data of each ensemble member is output.
- **Export button**: Saves the created transfer function to a file.
- **Import button**: Loads a transfer function file.
- **Apply button**: Applies the current editor settings to the server.

※ For the variables and operators available in **Variable**, see [Opacity Function Editor](TransferFunctionEditor_EN#opacity-function-editor) and [Function Editor](TransferFunctionEditor_EN#function-editor).

## Selecting the Statistic to Visualize
 Three statistics are computed from the function expression: average, variance, and coefficient of variation. Select the statistic you want to display in the Statistic box and press the Apply button; the setting takes effect and the result is displayed from the next step in which particles are generated.

## Selecting an Ensemble Member
 To display an individual ensemble member, select "member" in the Statistic box. The spin box next to it is then enabled; enter the member id there. In the image above, "2/3" means that "2" is the currently selected member id and "3" is the maximum member id. After selecting, press the Apply button to display the member. Note that if Output Member Particles is **OFF**, or if you specify a time step (in the Main window) at which it was OFF, nothing is displayed because no output data exists. How to switch the output is described in the next section.

## Switching Member Particle Output
 When the Output Member Particles check box is turned ON and the Apply button is pressed, the particle data of each ensemble member is output from the time steps after it was turned ON. The output location is PARTICLE_DIR on the server side, with a separate folder for each member. Since the output processing for each member is added, the total processing time until the results are reflected becomes longer, and the disk usage increases.

## Switching the Common Logarithmic Scale
 The Variable expression supports logarithmic functions. However, using them yields the statistics of the log-transformed values (for the average, the logarithm of the geometric mean across the ensemble), not the logarithm of the arithmetic mean. To see the logarithm of the statistics themselves, use the check box described below.
 To display the logarithm of the arithmetic mean, turn ON the Log10 Scale (Mean / Variance) check box and press the Apply button. Note that this feature applies only to the average and the variance; it is not applied to the coefficient of variation.

Example: the average for f = log(q1) vs. f = q1 with Log10 Scale ON

f = log(q1) (logarithm of the geometric mean)
<p align="center">
<img src="img/EnsembleTransferFunctionEditor/スクリーンショット 2026-11-18 16.31.03.png" alt="logarithm of the geometric mean" width=30%>
</p>

f = q1 with the Log10 Scale check box ON (logarithm of the arithmetic mean)
<p align="center">
<img src="img/EnsembleTransferFunctionEditor/スクリーンショット 2026-11-18 16.31.07.png" alt="logarithm of the arithmetic mean" width=30%>
</p>


## Ensemble Transfer Function Category
The following items can be set for each statistic individually.
- **Color Map**: Displays the color map that colors the statistic of the expression specified in Variable. Double-click to open the Color Map Editor.
- **Opacity Map**: Displays the opacity map for the expression specified in Variable. Double-click to open the Opacity Map Editor.
- **Histogram**: Displays the histogram over the minimum/maximum range specified in the Ensemble MinMax category.

※ For how to use the Color Map Editor, see [Color Map Editor](TransferFunctionEditor_EN#color-map-editor).  

※ For how to use the Opacity Map Editor, see [Opacity Map Editor](TransferFunctionEditor_EN#opacity-map-editor).



## Ensemble MinMax Category
- **User Defined Min Max**: Specifies the minimum and maximum values to which the color/opacity functions are mapped for the expression specified in Variable.
- **Server Side Min Max**: Displays the minimum and maximum values of the statistic computed on the server side for the expression specified in Variable.

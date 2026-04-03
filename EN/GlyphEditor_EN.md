# Glyph Editor
Glyph Editor is a dialog for configuring glyph rendering settings.  
You can modify glyph shape, scale, direction vectors, size settings, distribution settings, color map, and color data settings.
<p align="center">
    <img src="img/GlyphEditor/01.png" width="20%">
</p>

---

## Settings
### Type
- **Type**
  - Select the glyph shape  
  - Choose from Arrow, Diamond, or Sphere
---

### Scale Factor
- **Scale Factor**
  - Sets the overall scale factor of the glyph  
  - Larger values display larger glyphs
---

### Direction
- **Direction 1**
  - Select the variable used for a direction vector component
- **Direction 2**
  - Select the variable used for a direction vector component
- **Direction 3**
  - Select the variable used for a direction vector component
---

### Size
- **Constant**
  - Treats the size as a constant value
- **Variable Array**
  - Determines the size using a variable array
- **Number of Variables**
  - Sets the number of variables used for size calculation  
  - Enabled when Variable Array is selected
- **Variable 1 ~...~ Variable[N]**
  - Select the variables used for size calculation  
  - Displayed according to the number specified in Number of Variables
---

### Distribution
- **Uniform**
  - Select sample points with a uniform distribution
- **All Points**
  - Render all points
- **Every Nth Point**
  - Select every Nth point as sample points
- **Number of Sample Points**
  - Sets the number of sample points  
  - Used depending on the distribution setting
- **Seed**
  - Sets the random seed
- **Stride**
  - Sets the sampling interval  
  - Used when Every Nth Point is selected
---

### Color Map
- **Color Map**
  - Sets the color map used for glyph rendering
- **Edit Color Map**
  - Opens the color map editing dialog
---

### Color Data
- **Constant**
  - Treats the color as a constant value
- **Variable Array**
  - Determines the color using a variable array
- **Number of Variables**
  - Sets the number of variables used for color calculation  
  - Enabled when Variable Array is selected
- **Variable 1 ~ Variable [N]**
  - Select the variables used for color calculation  
  - Displayed according to the number specified in Number of Variables
---

## Operation Buttons
- **Apply**
  - Applies the settings
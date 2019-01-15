The **Flatten** tool generates a pocketing region using a different approach:

<a href="https://raw.githubusercontent.com/vlachoudis/bCNC/doc/Screenshots/wiki-gh/bCNC_plugins_flatten-1807-1of1.png"><img src="https://raw.githubusercontent.com/vlachoudis/bCNC/doc/Screenshots/wiki-gh/bCNC_plugins_flatten-1807-1of1_700.png" align="center" alt="bCNC Plugins Flatten 1"></a>

* ****X-start**** & ****Y-start**** are relative to your WCS
* ****Width**** is the X dimension of the area to be flattened
* ****Height**** is the Y dimension of the area to be flattened
* ****Depth**** is the Z dimension to be flattened (must be negative)
* ****Raster Border**** will cause a new cut around the perimeter of the area to be flattened that is aproximately half the width of the cutting tool
* ****Pocket Type**** may be either:
    * Raster : create a Zig-Zag path from a corner to the opposite
    * Offset : create a series of bigger rectangles starting from the center 

* ****Depth**** target is reached in multiple steps with step size as defined in the Stock material ![](https://github.com/vlachoudis/bCNC/blob/master/icons/stock32.gif) from material database ![](https://github.com/vlachoudis/bCNC/blob/master/icons/material.gif).

****Note****: The path tries to maintain the desired **Stepover %** as defined in the EndMill ![](https://github.com/vlachoudis/bCNC/blob/master/icons/endmill.gif)

### When all parameters are set, click the FLATTEN button to create appropriate gcode in the editor. ### 
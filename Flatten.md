**Flatten** tool generate a pocketing region using different approach:

Most of parameters are quite self explanatory.  
Mainly there are two **approach** to flatten a surface:

* Raster : create a Zig-Zag path from a corner to the opposite
* Offset : create a series of bigger rectangle starting from center 

**Target depth** is reach with maximum step as defined in the Stock material ![](https://github.com/vlachoudis/bCNC/blob/master/icons/stock32.gif) from material database ![](https://github.com/vlachoudis/bCNC/blob/master/icons/material.gif).

The path try to maintain the desired **Stepover %** as defined in the EndMill ![](https://github.com/vlachoudis/bCNC/blob/master/icons/endmill.gif)
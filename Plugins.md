### **bCNC** offer a standard way to create custom part of software natively integrated with the user interface.

Some plugins are already provided and can be found in the "plugin" sub-directory.  
To make a new one is enough to create a python file (.py) and put it this directory to make it loaded by bCNC at startup. 
All function and data present in the program are accessible from the plugin.

Here a list of actual plugins:

- ![](https://github.com/vlachoudis/bCNC/blob/master/bCNC/icons/bowl.gif) [Bowl](Bowl)
- ![](https://github.com/vlachoudis/bCNC/blob/master/bCNC/icons/box.gif) [Box](https://github.com/vlachoudis/bCNC/wiki/Plugins:-Box)
- ![](https://github.com/vlachoudis/bCNC/blob/master/bCNC/icons/dragknife.gif) [Drag-Knife](https://github.com/vlachoudis/bCNC/wiki/Plugins:-Drag-Knife)
- ![](https://github.com/vlachoudis/bCNC/blob/master/bCNC/icons/driller.gif) [Driller](https://github.com/vlachoudis/bCNC/wiki/Plugins:-Driller)
- ![](https://github.com/vlachoudis/bCNC/blob/master/bCNC/icons/flatten.gif) [Flatten](https://github.com/vlachoudis/bCNC/wiki/Plugins:-Flatten)
- ![](https://github.com/vlachoudis/bCNC/blob/master/bCNC/icons/gear.gif) [Gear](https://github.com/vlachoudis/bCNC/wiki/Plugins:-Gear)
- ![](https://github.com/vlachoudis/bCNC/blob/master/bCNC/icons/halftone.gif) [Halftone](https://github.com/vlachoudis/bCNC/wiki/Plugins:-Halftone)
- ![](https://github.com/vlachoudis/bCNC/blob/master/bCNC/icons/heightmap.gif) [Heightmap](https://github.com/vlachoudis/bCNC/wiki/Plugins:-Heightmap)
- ![](https://github.com/vlachoudis/bCNC/blob/master/bCNC/icons/helical.gif) [Helical](Helical)
- ![](https://github.com/vlachoudis/bCNC/blob/master/bCNC/icons/hilbert.gif) [Hilbert](https://github.com/vlachoudis/bCNC/wiki/Plugins:-Hilbert)
- ![](https://github.com/vlachoudis/bCNC/blob/master/bCNC/icons/jigsaw.gif) [Jigsaw](https://github.com/vlachoudis/bCNC/wiki/Plugins:-Jigsaw)
- ![](https://github.com/vlachoudis/bCNC/blob/master/bCNC/icons/midi2cnc.gif) [Midi2CNC](https://github.com/vlachoudis/bCNC/wiki/Plugins:-Midi2CNC)
- ![](https://github.com/vlachoudis/bCNC/blob/master/bCNC/icons/pyrograph.gif) [Pyrograph](https://github.com/vlachoudis/bCNC/wiki/Plugins:-Pyrograph)
- ![](https://github.com/vlachoudis/bCNC/blob/master/bCNC/icons/sketch.gif) [Sketch](https://github.com/vlachoudis/bCNC/wiki/Plugins:-Sketch)
- ![](https://github.com/vlachoudis/bCNC/blob/master/bCNC/icons/helical.gif)[Spiral](https://github.com/vlachoudis/bCNC/wiki/Plugins:-Midi2CNC)
- ![](https://github.com/vlachoudis/bCNC/blob/master/bCNC/icons/spirograph.gif) [Spirograph](https://github.com/vlachoudis/bCNC/wiki/Plugins:-Spirograph)
- ![](https://github.com/vlachoudis/bCNC/blob/master/bCNC/icons/text.gif) [Text](https://github.com/vlachoudis/bCNC/wiki/Plugins:-Text)
- ![](https://github.com/vlachoudis/bCNC/blob/master/bCNC/icons/tile.gif) [Tile](Tile)
- ![](https://github.com/vlachoudis/bCNC/blob/master/bCNC/icons/zigzag.gif) [Zig-Zag](https://github.com/vlachoudis/bCNC/wiki/Plugins:-Zig-Zag)

****NOTE! Most of these plugins do not cause any immediate action or tool movement! They instead create a list of g-code statements similar to opening a file (you can see the gcode created using the editor function) To have the code sent to the CNC machine you MUST press the START button in the Control menu.

Help bCNC grow making a new plugin:

[How to create a plugin](https://github.com/vlachoudis/bCNC/wiki/Tutorials:-How-to-create-a-plugin)

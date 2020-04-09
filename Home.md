## Welcome to the bCNC wiki!
***
<a href="https://raw.githubusercontent.com/vlachoudis/bCNC/doc/Screenshots/wiki-gh/bCNC_home-1807-1of1.png"><img src="https://raw.githubusercontent.com/vlachoudis/bCNC/doc/Screenshots/wiki-gh/bCNC_home-1807-1of1_700.png" align="center" alt="bCNC screenshot"></a>

### Advise:
Most of the documentation here is shown using screen captures from bCNC version 0.5.  
From version 0.6 a **new interface** has been introduced, with a lot of new features and a complete restyle, but which still needs to be documented. Nevertheless all commands and concepts presented here are available in the new version, maybe in a different place or form.

# Contents
* ![](https://github.com/vlachoudis/bCNC/blob/master/bCNC/icons/terminal.gif) [Installation](Installation)
  - [Linux / BSD](Installation#linux--bsd)
  - [Windows](Installation#windows)
  - [Mac OSX](Installation#mac-osx)

* ![](https://github.com/vlachoudis/bCNC/blob/master/bCNC/icons/serial.gif) [Connecting](Connecting)

* ![](https://github.com/vlachoudis/bCNC/blob/master/bCNC/icons/config.gif) [Configuration](Configuration)
  - ![](https://github.com/vlachoudis/bCNC/blob/master/bCNC/icons/font.gif) [Customize DRO](Customize-DRO)
  - ![](https://github.com/vlachoudis/bCNC/blob/master/bCNC/icons/event.gif) [Customize Events](Customize-Events)
  - ![](https://github.com/vlachoudis/bCNC/blob/master/bCNC/icons/flip_horizontal.gif) [Customize GUI](Customize-GUI)
  - ![](https://github.com/vlachoudis/bCNC/blob/master/bCNC/icons/control.gif) [Customize Menu](Customize-Menu)
  - ![](https://github.com/vlachoudis/bCNC/blob/master/bCNC/icons/shortcut.gif) [Customize Shortcuts](Customize-Shortcuts)

* ![](https://github.com/vlachoudis/bCNC/blob/master/bCNC/icons/hand.gif) [Jogging](Jogging)

* ![](https://github.com/vlachoudis/bCNC/blob/master/bCNC/icons/axes.gif) [WCS/Workspaces](WorkSpaces)

* ![](https://github.com/vlachoudis/bCNC/blob/master/bCNC/icons/measure.gif) [Probe/Auto Level](AutoLevel)

* ![](https://github.com/vlachoudis/bCNC/blob/master/bCNC/icons/camera.gif) [Probe/Camera Alignment](Probe-Camera-Alignment)

* ![](https://github.com/vlachoudis/bCNC/blob/master/bCNC/icons/edit.gif) [Editor](Editor)

* ![](https://github.com/vlachoudis/bCNC/blob/master/bCNC/icons/load.gif) [FileFormat](FileFormat)
  - ![](https://github.com/vlachoudis/bCNC/blob/master/bCNC/icons/new.gif) [SVG-support](SVG-support)

* ![](https://github.com/vlachoudis/bCNC/blob/master/bCNC/icons/tools.gif) [Tools](Tools)

* ![](https://github.com/vlachoudis/bCNC/blob/master/bCNC/icons/start_pendant.gif) [Pendant Web remote control](Pendant)

* ![](https://github.com/vlachoudis/bCNC/blob/master/bCNC/icons/terminal.gif) [Command Line](CommandLine)

* ![](https://github.com/vlachoudis/bCNC/blob/master/bCNC/icons/gear.gif) [Plugins](Plugins)
  - ![](https://github.com/vlachoudis/bCNC/blob/master/bCNC/icons/box.gif) [Box](https://github.com/vlachoudis/bCNC/wiki/Plugins:-Box)
  - ![](https://github.com/vlachoudis/bCNC/blob/master/bCNC/icons/dragknife.gif) [Drag Knife](https://github.com/vlachoudis/bCNC/wiki/Plugins:-Drag-Knife)
  - ![](https://github.com/vlachoudis/bCNC/blob/master/bCNC/icons/driller.gif) [Driller](https://github.com/vlachoudis/bCNC/wiki/Plugins:-Driller)
  - ![](https://github.com/vlachoudis/bCNC/blob/master/bCNC/icons/flatten.gif) [Flatten](https://github.com/vlachoudis/bCNC/wiki/Plugins:-Flatten)
  - ![](https://github.com/vlachoudis/bCNC/blob/master/bCNC/icons/gear.gif) [Gear](https://github.com/vlachoudis/bCNC/wiki/Plugins:-Gear)
  - ![](https://github.com/vlachoudis/bCNC/blob/master/bCNC/icons/halftone.gif) [Halftone](https://github.com/vlachoudis/bCNC/wiki/Plugins:-Halftone)
  - ![](https://github.com/vlachoudis/bCNC/blob/master/bCNC/icons/heightmap.gif) [Heightmap](https://github.com/vlachoudis/bCNC/wiki/Plugins:-Heightmap)
  - ![](https://github.com/vlachoudis/bCNC/blob/master/bCNC/icons/hilbert.gif) [Hilbert](https://github.com/vlachoudis/bCNC/wiki/Plugins:-Hilbert)
  - ![](https://github.com/vlachoudis/bCNC/blob/master/bCNC/icons/jigsaw.gif) [Jigsaw](https://github.com/vlachoudis/bCNC/wiki/Plugins:-Jigsaw)
  - ![](https://github.com/vlachoudis/bCNC/blob/master/bCNC/icons/midi2cnc.gif) [Midi2CNC](https://github.com/vlachoudis/bCNC/wiki/Plugins:-Midi2CNC)
  - ![](https://github.com/vlachoudis/bCNC/blob/master/bCNC/icons/pyrograph.gif) [Pyrograph](https://github.com/vlachoudis/bCNC/wiki/Plugins:-Pyrograph)
  - ![](https://github.com/vlachoudis/bCNC/blob/master/bCNC/icons/sketch.gif) [Sketch](https://github.com/vlachoudis/bCNC/wiki/Plugins:-Sketch)
  - ![](https://github.com/vlachoudis/bCNC/blob/master/bCNC/icons/spirograph.gif) [Spirograph](https://github.com/vlachoudis/bCNC/wiki/Plugins:-Spirograph)
  - ![](https://github.com/vlachoudis/bCNC/blob/master/bCNC/icons/text.gif) [Text](https://github.com/vlachoudis/bCNC/wiki/Plugins:-Text)
  - ![](https://github.com/vlachoudis/bCNC/blob/master/bCNC/icons/zigzag.gif) [Zig Zag](https://github.com/vlachoudis/bCNC/wiki/Plugins:-Zig-Zag)

* ![](https://github.com/vlachoudis/bCNC/blob/master/bCNC/icons/comment.gif) [Scripting](Scripting)

* ![](https://github.com/vlachoudis/bCNC/blob/master/bCNC/icons/new.gif) [Tutorials](Tutorials)
  - ![](https://github.com/vlachoudis/bCNC/blob/master/bCNC/icons/new.gif) [Simple Clamps](https://github.com/vlachoudis/bCNC/wiki/Tutorials:-Simple-Clamps)
  - ![](https://github.com/vlachoudis/bCNC/blob/master/bCNC/icons/new.gif) [Hello World! Mill a bowl](https://github.com/carlosgs/grblForCyclone/wiki/2%29-Hello-World!-Mill-a-bowl-with-bCNC)
  - ![](https://github.com/vlachoudis/bCNC/blob/master/bCNC/icons/new.gif) [Hello Makey! Beginners tutorial](http://www.weigu.lu/other_projects/cnc/bCNC/index.html)
  - ![](https://github.com/vlachoudis/bCNC/blob/master/bCNC/icons/new.gif) [How to create a plugin](https://github.com/vlachoudis/bCNC/wiki/Tutorials:-How-to-create-a-plugin)
  - ![](https://github.com/vlachoudis/bCNC/blob/master/bCNC/icons/new.gif) [How to contribute a translation to your own language](https://github.com/vlachoudis/bCNC/wiki/Tutorials:-How-to-contribute-a-translation)
  - ![](https://github.com/vlachoudis/bCNC/blob/master/bCNC/icons/new.gif) [Orientation of gcode](https://github.com/vlachoudis/bCNC/wiki/Tutorials:-Orientation-of-gcode)
  - ![](https://github.com/vlachoudis/bCNC/blob/master/bCNC/icons/new.gif) [PCB 101 First time](https://github.com/vlachoudis/bCNC/wiki/Tutorials:-PCB-101-First-time)
  - ![](https://github.com/vlachoudis/bCNC/blob/master/bCNC/icons/new.gif) [Tabs tool](https://github.com/vlachoudis/bCNC/wiki/Tutorials:-Tabs-tool)
  - ![](https://github.com/vlachoudis/bCNC/blob/master/bCNC/icons/new.gif) [Tool Change with bCNC, FreeCAD & grbl](https://github.com/vlachoudis/bCNC/wiki/Tutorials:-Tool-Change-with-bCNC,-FreeCAD-&-grbl)
  - ![](https://github.com/vlachoudis/bCNC/blob/master/bCNC/icons/new.gif) [Installing a fixed Touchplate for tool changes](https://github.com/vlachoudis/bCNC/wiki/Installing-a-fixed-Touchplate-for-tool-changes)

* ![](https://github.com/vlachoudis/bCNC/blob/master/bCNC/icons/start.gif) [Video Tutorials](https://github.com/vlachoudis/bCNC/wiki/Tutorials#video-tutorials)
  - ![](https://github.com/vlachoudis/bCNC/blob/master/bCNC/icons/start.gif) [Shapeoko 3 bCNC Beginner Tutorial](https://youtu.be/c-2k48TwU-8)
  - ![](https://github.com/vlachoudis/bCNC/blob/master/bCNC/icons/start.gif) [Milling with Cyclone PCB Factory and bCNC](https://youtu.be/tWrt1B1CeP0)
  - ![](https://github.com/vlachoudis/bCNC/blob/master/bCNC/icons/start.gif) [RaspberryPI CNC](https://youtu.be/0t_-ktP29gY)
  - ![](https://github.com/vlachoudis/bCNC/blob/master/bCNC/icons/start.gif) [Step-by-step milling of a PCB (Cyclone & bCNC)](https://www.youtube.com/watch?v=QUczwHr8ieY)

* ![](https://github.com/vlachoudis/bCNC/blob/master/bCNC/icons/info.gif) [FAQ and Troubleshooting](FAQ-and-Troubleshooting)

***
### Supporting the program
There are several ways to support the program.
- [Donations](Donations)
- **Bug reporting**: The code is quite stable, however there should be plenty of bugs. Please try to be concise and provide all necessary material/files/information to reproduce the bug. 
- **Documentation**: This is of primary importance to keep the wiki up to date and synchronized with the code. Any help is appreciated, simple typo corrections, better or up to date screen shots, better explanations, tutorials, like to video-tutorials on youtube etc.
- **Translations**: Translating the program to other languages. Look at the tutorial on [How to contribute a translation to your own language](https://github.com/vlachoudis/bCNC/wiki/Tutorials:-How-to-contribute-a-translation)
- **Plugins**: There is a powerful mechanism to [create custom plugins](https://github.com/vlachoudis/bCNC/wiki/Tutorials:-How-to-create-a-plugin) for generating or manipulating the gcode. If you develop something that can be of general interest please send it to the author to include in the program
- **Code development**: Any help from code writing, ideas, constructive criticism,... in the code development is more than welcome.
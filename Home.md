Welcome to the bCNC wiki!
=========================

![bCNC screenshot](https://raw.githubusercontent.com/vlachoudis/bCNC/doc/Screenshots/bCNC.png)

###Advise:
Most of the documentation here is shown using screen captures from bCNC version 0.5.  
From version 0.6 a **new interface** has been introduced, with a lot of new features and a complete restyle, but which still needs to be documented. Nevertheless all commands and concepts presented here are available in the new version, maybe in a different place or form.

# Contents
- ![](https://github.com/vlachoudis/bCNC/blob/master/icons/serial.gif) [Connecting](Connecting)
- ![](https://github.com/vlachoudis/bCNC/blob/master/icons/config.gif) [Configuration](Configuration)
  - ![](https://github.com/vlachoudis/bCNC/blob/master/icons/font.gif) [Customize DRO](Customize DRO)
  - ![](https://github.com/vlachoudis/bCNC/blob/master/icons/control.gif) [Customize Menu](Customize Menu)
  - ![](https://github.com/vlachoudis/bCNC/blob/master/icons/shortcut.gif) [Shortcut](Shortcut)
- ![](https://github.com/vlachoudis/bCNC/blob/master/icons/hand.gif) [Jogging](Jogging)
- ![](https://github.com/vlachoudis/bCNC/blob/master/icons/axes.gif) [WCS/Workspaces](WorkSpaces)
- ![](https://github.com/vlachoudis/bCNC/blob/master/icons/measure.gif) [Probe/Auto Level](AutoLevel)
- ![](https://github.com/vlachoudis/bCNC/blob/master/icons/camera.gif) [Probe/Camera Alignment](Probe-Camera-Alignment)
- ![](https://github.com/vlachoudis/bCNC/blob/master/icons/edit.gif) [Editor](Editor)
- ![](https://github.com/vlachoudis/bCNC/blob/master/icons/load.gif) [FileFormat](FileFormat)
- ![](https://github.com/vlachoudis/bCNC/blob/master/icons/tools.gif) [Tools](Tools)
- ![](https://github.com/vlachoudis/bCNC/blob/master/icons/startPendant.gif) [Pendant Web remote control](Pendant)
- ![](https://github.com/vlachoudis/bCNC/blob/master/icons/terminal.gif) [Command Line](CommandLine)
- ![](https://github.com/vlachoudis/bCNC/blob/master/icons/gear.gif) [Plugins](Plugins)

=========================
### Installation
- [Requirements](Requirements)
- List of successful [OS](OS) installations

=========================
### File formats
- **G-Code** Native import/export of g-code, with automatic expansion of canned cycles
- **DXF** importing and exporting with some limitations (e.g. text is ignored, unless exploded)
  Setting the

  `[File]`
  `dxfloopmerge=1`

  in the `.bCNC` ini file will try to merge closed path loops with others.
  It can be time consuming, but will result in more optimized g-code. Default is off.

- **STL** exporting probe data in STL format

- **PROBE** import/exporting probe data as plain text format

- **EPS** Convert EPS to DXF with `pstoedit`

  `pstoedit -f 'dxf: -mm' file.eps file.dxf`
  
   useful options:
   - `-xscale ##` `-yscale ##` (after pstoedit command) to scale by a fixed amount.
   - `-mm` inside the `-f 'dxf: ...'` to convert to mm from inches
   - `-psarg "-r90x90"` to change the dpi resolution from 72(default) to 90 

- **SVG** Convert SVG or EPS with `inkscape`

  `inkscape -E file.eps file.svg`

=========================
### Tutorials
- [Simple Clamps](Simple Clamps)
- [Hello World! Mill a bowl](https://github.com/carlosgs/grblForCyclone/wiki/2%29-Hello-World!-Mill-a-bowl-with-bCNC)
- [How to create a plugin](How to create a plugin)
- [How to contribute a translation to your own language](How to contribute a translation)
- [PCB 101 First time](PCB-101-First-time)

### Video Tutorials
- [Shapeoko 3 bCNC Beginner Tutorial](https://youtu.be/c-2k48TwU-8)
- [Milling with Cyclone PCB Factory and bCNC](https://youtu.be/tWrt1B1CeP0)
- [RaspberryPI CNC](https://youtu.be/0t_-ktP29gY)
- [Step-by-step milling of a PCB (Cyclone & bCNC)](https://www.youtube.com/watch?v=QUczwHr8ieY)
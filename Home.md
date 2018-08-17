## Welcome to the bCNC wiki!
***
<a href="https://raw.githubusercontent.com/vlachoudis/bCNC/doc/Screenshots/wiki-gh/bCNC_home-1807-1of1.png"><img src="https://raw.githubusercontent.com/vlachoudis/bCNC/doc/Screenshots/wiki-gh/bCNC_home-1807-1of1_700.png" align="center" width="700" height="546" alt="bCNC screenshot"></a>

### Advise:
Most of the documentation here is shown using screen captures from bCNC version 0.5.  
From version 0.6 a **new interface** has been introduced, with a lot of new features and a complete restyle, but which still needs to be documented. Nevertheless all commands and concepts presented here are available in the new version, maybe in a different place or form.

# Contents
- ![](https://github.com/vlachoudis/bCNC/blob/master/icons/serial.png) [Connecting](Connecting)
- ![](https://github.com/vlachoudis/bCNC/blob/master/icons/config.png) [Configuration](Configuration)
  - ![](https://github.com/vlachoudis/bCNC/blob/master/icons/font.png) [Customize DRO](Customize-DRO)
  - ![](https://github.com/vlachoudis/bCNC/blob/master/icons/event.png) [Customize Events](Customize-Events)
  - ![](https://github.com/vlachoudis/bCNC/blob/master/icons/flip_horizontal.png) [Customize GUI](Customize-GUI)
  - ![](https://github.com/vlachoudis/bCNC/blob/master/icons/control.png) [Customize Menu](Customize-Menu)
  - ![](https://github.com/vlachoudis/bCNC/blob/master/icons/shortcut.png) [Customize Shortcuts](Customize-Shortcuts)
- ![](https://github.com/vlachoudis/bCNC/blob/master/icons/hand.png) [Jogging](Jogging)
- ![](https://github.com/vlachoudis/bCNC/blob/master/icons/axes.png) [WCS/Workspaces](WorkSpaces)
- ![](https://github.com/vlachoudis/bCNC/blob/master/icons/measure.png) [Probe/Auto Level](AutoLevel)
- ![](https://github.com/vlachoudis/bCNC/blob/master/icons/camera.png) [Probe/Camera Alignment](Probe-Camera-Alignment)
- ![](https://github.com/vlachoudis/bCNC/blob/master/icons/edit.png) [Editor](Editor)
- ![](https://github.com/vlachoudis/bCNC/blob/master/icons/load.png) [FileFormat](FileFormat)
- ![](https://github.com/vlachoudis/bCNC/blob/master/icons/tools.png) [Tools](Tools)
- ![](https://github.com/vlachoudis/bCNC/blob/master/icons/start_pendant.png) [Pendant Web remote control](Pendant)
- ![](https://github.com/vlachoudis/bCNC/blob/master/icons/terminal.png) [Command Line](CommandLine)
- ![](https://github.com/vlachoudis/bCNC/blob/master/icons/gear.png) [Plugins](Plugins)
- ![](https://github.com/vlachoudis/bCNC/blob/master/icons/comment.png) [Scripting](Scripting)

***
### Installation
- [Requirements](Requirements)
  - [General requirements](Requirements#general-requirements-to-run-bcnc-are)
  - [Special requirements (Optional)](Requirements#special-requirements-optional)
- List of successful [OS](OS) installations
  - [Linux](OS#linux)
  - [OpenBSD](OS#openbsd)
  - [Windows](OS#windows)
  - [Mac OSX](OS#mac-osx)
  - [Raspberry Pi](OS#raspberry-pi)
  - [BananaPi](OS#bananapi)
  - [Olimex](OS#olimex-olinuxino)

***
### Tutorials
- [Simple Clamps](https://github.com/vlachoudis/bCNC/wiki/Tutorials:-Simple-Clamps)
- [Hello World! Mill a bowl](https://github.com/carlosgs/grblForCyclone/wiki/2%29-Hello-World!-Mill-a-bowl-with-bCNC)
- [How to create a plugin](https://github.com/vlachoudis/bCNC/wiki/Tutorials:-How-to-create-a-plugin)
- [How to contribute a translation to your own language](https://github.com/vlachoudis/bCNC/wiki/Tutorials:-How-to-contribute-a-translation)
- [PCB 101 First time](https://github.com/vlachoudis/bCNC/wiki/Tutorials:-PCB-101-First-time)
- [Tabs tool](https://github.com/vlachoudis/bCNC/wiki/Tutorials:-Tabs-tool)

### Video Tutorials
- [Shapeoko 3 bCNC Beginner Tutorial](https://youtu.be/c-2k48TwU-8)
- [Milling with Cyclone PCB Factory and bCNC](https://youtu.be/tWrt1B1CeP0)
- [RaspberryPI CNC](https://youtu.be/0t_-ktP29gY)
- [Step-by-step milling of a PCB (Cyclone & bCNC)](https://www.youtube.com/watch?v=QUczwHr8ieY)

***
### Supporting the program
There are several ways to support the program.
- [Donations](Donations)
- **Bug reporting**: The code is quite stable, however there should be plenty of bugs. Please try to be concise and provide all necessary material/files/information to reproduce the bug. 
- **Documentation**: This is of primary importance to keep the wiki up to date and synchronized with the code. Any help is appreciated, simple typo corrections, better or up to date screen shots, better explanations, tutorials, like to video-tutorials on youtube etc.
- **Translations**: Translating the program to other languages. Look at the tutorial on [How to contribute a translation to your own language](https://github.com/vlachoudis/bCNC/wiki/Tutorials:-How-to-contribute-a-translation)
- **Plugins**: There is a powerful mechanism to [create custom plugins](https://github.com/vlachoudis/bCNC/wiki/Tutorials:-How-to-create-a-plugin) for generating or manipulating the gcode. If you develop something that can be of general interest please send it to the author to include in the program
- **Code development**: Any help from code writing, ideas, constructive criticism,... in the code development is more than welcome.
# WARNING: This is only a preliminary wiki, copied from an Issues post, but better than nothing for now.


The long awaited Tool change function is now inside bCNC.

In the tab "Probe" click on "Tool" and you can setup how bCNC will treat the M6 (Tool change commands)

1. Send to Grbl as is
2. Ignore completly
3. Replace with a "tool change" macro


To use the tool change function you have to set obviously the choice n° 3.

## Initial setup

You have to set  two locations, which are set in absolute machine coordinates X,Y,Z:

1. the  Tool Change location

2. The Tool Probe location

To do so you have to jog to the desired locations and click the "get" button.
  
The probez / distance should be selected such as to cover the range of all possible tools to use.
A little warning set the Z height in the Probe location high enough to accomodate your longest tool and set enough distance so the tool will touch the probe (otherwise GRBL will raise an error and you have to reset, home your machine and start all again.)  

The first time you need to perform a calibration cycle so bCNC to find the height of the probe tester (plate or switch) vs the 0 of your surface. 

## Calibration cycle

First zero your z-axis with the current tool on your workpiece

if you have done the initial setup click on the "Calibrate" button.

Doing so bCNC will move the gantry to the change -> probe location and start a probe cycle.

Once the probe is finished, the calibration field will be set, with the height of the probe plate/switch versus the 0 of your work piece.

## The tool change macro

The tool change macro will perform these operations:

* Stops the spindle
* Raises to the Change-Z height
* Rapid move to Change X,Y
* Wait until you change the tool with a feed hold
* Click on resume (hardware or pause software button)
* go to Probe X,Y
* lower to Probe Z 
* perform a probe scanning from ProbeZ to ProbeZ - Distance
* reset the 0 of the workspace to match the new tool (maybe I should set it to the offset)
* and go back inverting the order -> Raise to Change-Z -> ChangeX,Y and continue the gcode

You can also activate manually the tool change by clicking on the "Change" button.

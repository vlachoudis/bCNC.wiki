The ***WCS*** tab provides:
- [Work Coordinate Systems](http://www.shapeoko.com/wiki/index.php/G-Code#Using_the_Work_Coordinate_Systems) and TLO  (Tool Length Offset)
- An easy way to use the probe function of Grbl  
- Z mapping of a desired area for possible deformation in the z, and to compensate during the milling process, very useful for PCB milling when errors of a few microns can destroy the board  

### WCS (Work Coordinate System)
- **G54** to **G59** buttons switch between different coordinate system  
- **set** button force coordinate for non null values of X,Y and Z input box  
- **Zero** button force all coordinate to zero  
- **X=0**, **Y=0** and **Z=0** force specific axis reference to zero  
- **TLO set** button save Tool Offset as specify into input box  
- [**G28**, **G30**](http://www.shapeoko.com/wiki/index.php/G-Code#What_about_G28_and_G30.3F) and [**G92**](http://www.shapeoko.com/wiki/index.php/G-Code#What_about_G92.3F) send their relative commands to grbl  

### Probe
 Just enter the 3 coordinates of the probe direction and click ***Probe***. Once the probe hits or the path is ended the probed coordinate (Machine coordinate) will be displayed

### Autolevel
![](https://groups.google.com/group/cyclone-pcb-factory/attach/93255ac3d3141/bCNC_autolevel_info.png?part=0.1)  

1. Be sure the machine has been homed.

2. Enter the values of the working area you wish to probe on X/Y min and maximum coordinates.<br>
  Alternatively, you can click on the button ***Margins*** which will get the margins of the loaded g-code file

3. Set the number of steps in X and Y you wish to scan.

4. Enter the Zmin for probing and Zmax (equivalent to Zsafe) and the desired feed rate for probing.
  Too high feed rates might results in inaccurate probing. Too slow will take quite some time.
  Height of probe tip must be less than Zmax above the work surface.

5. When everything is ready and the probe tool is connected click on ***Scan***. bCNC will run a probing cycle testing every individual point and its z coordinate will be displayed on the canvas. (If you have the Menu->View->Probe selected)

6. Once the probe cycle is finished move the gantry to any location you wish to set the z coordinate as known/set and click the ***Zero*** (on the autoLevel screen). This action will make the z-height map relative to this X/Y location. Then set z-axis to zero.<br>
Notes:<br>
 - Failure to click ***Zero*** under Probe -> Autolevel will prompt you with a dialog box. This is a safety feature to prevent machine crashes when loading a probe file.
 
    - ![Dialog box of Error](http://i.imgur.com/9yWPdm7.png)

 - An easy way is to move to any desired location X/Y inside probed area
 - Use the Probe command on the Probe Group Box to probe only in negative Z direction 
 - When the tool touches the surface click on the ***Set Zero***
 - Set the Z coordinate as zero using the **Z=0** button

7. Now if you run a g-code with the probe information loaded the g-code will be altered during run-time to take care of the z-deformation.<br>

***Notes***<br>
1. G1 commands will be split in multiple segments if needed.<br>
2. G2/G3 commands will be converted to multi-line segments (unfortunately). The precision
    of the conversion is controlled in the [Configuration](Configuration) with the variable
    accuracy.<br>
3. Probing information can be saved/recall from a file. Menu->File->probe.<br>
4. The probe information file must be given a .probe extension.<br>
   ***WARNING***
   If a file exists with the same filename as the g-code and with an extension .probe it will
   automatically be loaded. ***This can be dangerous if it is done by mistake!***<br>
   ***WARNING***
   After the scan is complete, any gcode sent to the controller is autoleveled on the fly using the measured data, no need 
   to click "Autolevel". If you click the "Autolevel" button, the gcode is modified with the leveling data before sending 
   to the controller, so if you have the measured data saved, the correction is then applied twice and you will ruin your 
   board!

### Alternate AutoLevel Procedure 
    ( from an email posted by Marcustuck 16 March 2019)

    here are my instructions for Autolevel:-
    1. Load file for area to be scanned
    2. Move probe to origin you want to use and set XYZ to zero
    3. Go to Probe tab
    4. Carry out a probe in that location and accurately set Z to zero
    5. Go to Autolevel tab
    6. Clear probe data
    7. Set margin and adjust Autolevel XYZ and steps values as required
    8. Zero – so that the probe in the origin location is the bases for Autolevel calculations
    9. Scan
    10. Once scan complete just run the G-code (don’t use the Autolevel button to modify the G-code)

***External Reference***

- A good post on [PCB-Milling](https://frankpiesik.wordpress.com/2014/11/24/my-pcb-milling-toolchain/) experience using bCNC as autoleveler (courtesy of Frank Piesik)
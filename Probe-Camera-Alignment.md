# Probe Camera Alignment
The Camera alignment system permits the user to align in X/Y with accuracies of the order of tens of micrometer using a web camera mounted on the Z-axis next to the spindle.

## Configuration
- The camera alignment system requires the presence of **python-opencv** module
- Select the camera from "Tools -> Config -> Camera".
- Select the appropriate rotation.
**Note**: for the moment v0.9.2 the configuration is disabled, you have to manually edit the .bCNC file

## Hardware
Any USB camera that can be recognized by **opencv** will work with bCNC. 
In my machine
- I've bought a cheap web camera, with a clip that mounts on top of the laptop screen.
- I removed the plastic cover and milled a plexiglass base.
- I've inserted the camera using a double sided adhesive tape,
- On the side I've added 2 high power leds connected to the USB 5V via a 100Ohm resistor. The resistors are used to reduce a bit the light from the high power leds otherwise the camera is blinded.
- The plastic base is mounted on an aluminium angle with 3 screws and a spring in between to align the camera perpendicular to the X-Y plate.
![My web camera](https://raw.githubusercontent.com/vlachoudis/bCNC/doc/Screenshots/Camera/Camera_01.jpg)
- I've mounted the camera with an aluminium bar that I've drilled a few holes to adjust the height
![Mounting bracket](https://raw.githubusercontent.com/vlachoudis/bCNC/doc/Screenshots/Camera/Camera_02.jpg)

![Drilling marker hole](https://raw.githubusercontent.com/vlachoudis/bCNC/doc/Screenshots/Camera/Camera_03.jpg)
![Mark Spindle position](https://raw.githubusercontent.com/vlachoudis/bCNC/doc/Screenshots/Camera/Camera_04.png)
![Aligning Camera to hole](https://raw.githubusercontent.com/vlachoudis/bCNC/doc/Screenshots/Camera/Camera_05.jpg)
![Mark Camera](https://raw.githubusercontent.com/vlachoudis/bCNC/doc/Screenshots/Camera/Camera_06.png)
![Switch to Camera system](https://raw.githubusercontent.com/vlachoudis/bCNC/doc/Screenshots/Camera/Camera_07.png)
![Add 1st Orientation marker](https://raw.githubusercontent.com/vlachoudis/bCNC/doc/Screenshots/Camera/Camera_08.png)
![Jog to 2nd marker](https://raw.githubusercontent.com/vlachoudis/bCNC/doc/Screenshots/Camera/Camera_09.png)
![Zoom on 2nd marker](https://raw.githubusercontent.com/vlachoudis/bCNC/doc/Screenshots/Camera/Camera_10.png)
![Add 2nd Marker](https://raw.githubusercontent.com/vlachoudis/bCNC/doc/Screenshots/Camera/Camera_11.png)
![Jog to 3rd marker](https://raw.githubusercontent.com/vlachoudis/bCNC/doc/Screenshots/Camera/Camera_12.png)
![Add 3rd Marker](https://raw.githubusercontent.com/vlachoudis/bCNC/doc/Screenshots/Camera/Camera_13.png)
![Orientation gcode](https://raw.githubusercontent.com/vlachoudis/bCNC/doc/Screenshots/Camera/Camera_14.png)
![Change to gantry view](https://raw.githubusercontent.com/vlachoudis/bCNC/doc/Screenshots/Camera/Camera_15.png)
![Inspect #1](https://raw.githubusercontent.com/vlachoudis/bCNC/doc/Screenshots/Camera/Camera_16.png)
![Inspect #2](https://raw.githubusercontent.com/vlachoudis/bCNC/doc/Screenshots/Camera/Camera_17.png)
![Inspect #3](https://raw.githubusercontent.com/vlachoudis/bCNC/doc/Screenshots/Camera/Camera_18.png)

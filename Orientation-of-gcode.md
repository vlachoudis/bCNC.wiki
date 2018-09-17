- This is an example on how to orientate the g-code to fit the object present in the machine.
- For testing I've placed at a random position and orientation, a PCB that I made some time ago.

<img src="https://raw.githubusercontent.com/vlachoudis/bCNC/doc/Screenshots/Camera/Camera_07.png" alt="Switch to Camera system" width="900"><br>
- Switch to the camera system, by clicking the "Switch" button on the ribbon.
  The button creats a virtual offset with **G92** on the present workspace as the centre is moved
  to the camera location.
- By switching back to the spindle, the offset is cancelled with a **G92.1** command

<img src="https://raw.githubusercontent.com/vlachoudis/bCNC/doc/Screenshots/Camera/Camera_08.png" alt="Add 1st Orientation marker" width="900"><br>
- Change to the "Probe -> Probe" tab
- In the PCB the holes are 0.6mm, so I set the Diameter to 0.6mm
- Jog the camera to a known location. In this example I've used a couple of drilled holes.
- Click on the **Orient -> Add** button
- Click with the mouse to the line on the centre of the hole.
  **Note:** there is a snapping mechanism in bCNC, that will snap to the closest gcode control point

<img src="https://raw.githubusercontent.com/vlachoudis/bCNC/doc/Screenshots/Camera/Camera_09.png" alt="Jog to 2nd marker" width="900"><br>
- Jog to the 2nd marker

<img src="https://raw.githubusercontent.com/vlachoudis/bCNC/doc/Screenshots/Camera/Camera_10.png" alt="Zoom on 2nd marker" width="900"><br>
- Zoom and align the camera on the second marker
- In this quick example I had to make steps of 20um to align the holes

<img src="https://raw.githubusercontent.com/vlachoudis/bCNC/doc/Screenshots/Camera/Camera_11.png" alt="Add 2nd Marker" width="900"><br>
- Click on **Orient->Add**
- Click on the second marker gcode point on the canvas

<img src="https://raw.githubusercontent.com/vlachoudis/bCNC/doc/Screenshots/Camera/Camera_12.png" alt="Jog to 3rd Marker" width="900"><br>
- Repeat with a 3rd marker

<img src="https://raw.githubusercontent.com/vlachoudis/bCNC/doc/Screenshots/Camera/Camera_13.png" alt="Add 3nd Marker" width="900"><br>
- Add the 3rd marker
- **Note:** 2 markers are sufficient, but the more you provide the more accurate the system is going to be determined. bCNC is solving an overdetermined system to find the best match.
- **Note:** always observe the error for each marker. If too high, you can move the marker with the mouse or delete and add again.

<img src="https://raw.githubusercontent.com/vlachoudis/bCNC/doc/Screenshots/Camera/Camera_14.png" alt="Orientation gcode" width="900"><br>
- At this point clicking on the **Orient -> Orient** button the gcode will be transformed to match the markers.

<img src="https://raw.githubusercontent.com/vlachoudis/bCNC/doc/Screenshots/Camera/Camera_15.png" alt="Change to gantry view" width="900"><br>
- I've changed the location of the Camera display from **Bottom Right** to **Gantry** so that the camera image
follows the gantry location when displayed in **X-Y**

<img src="https://raw.githubusercontent.com/vlachoudis/bCNC/doc/Screenshots/Camera/Camera_16.png" alt="Inspect #1" width="900"><br>
- Inspect some points and see the camera image with the gcode overlay.
- **Note:** The image distortion from the macro focusing is visible. The gcode is matching close to the
  center but at larger distances is distorted.

<img src="https://raw.githubusercontent.com/vlachoudis/bCNC/doc/Screenshots/Camera/Camera_17.png" alt="Inspect #2" width="900"><br>
<img src="https://raw.githubusercontent.com/vlachoudis/bCNC/doc/Screenshots/Camera/Camera_18.png" alt="Inspect #3" width="900"><br>

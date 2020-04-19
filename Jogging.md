## Keyboard
Note: Keyboard jogging works only when the Canvas is selected or any non-editable field. If you are in the text editor or in the command line, press **&lt;Esc&gt;** to select the Canvas and use the arrows for jogging

### Keys
**&lt;Right&gt;** pan +X<br>
**&lt;Left&gt;** pan -X<br>
**&lt;Up&gt;** pan +Y<br>
**&lt;Down&gt;** pan -Y<br>
**&lt;PgUp&gt;** pan +Z<br>
**&lt;PgDn&gt;** pan -Z<br>
**&lt;Comma&gt;** rotate -A<br>
**&lt;Period&gt;** rotate +A<br>
**&lt;+&gt;** or **&lt;=&gt;** Increase step by one unit (=current decade)<br>
**&lt;-&gt;** or **&lt;_&gt;** Decrease step by one unit (=current decade)<br>
**&lt;1&gt;** Set as step the step1 (default 0.1) value from the configuration<br>
**&lt;2&gt;** Set as step the step2 (default 1) value from the configuration<br>
**&lt;3&gt;** Set as step the step3 (default 10) value from the configuration<br>
**&lt;*&gt;** Multiply step by x10<br>
**&lt;/&gt;** Divide step by /10<br>

### Mouse
Use the  ![Gantry](https://github.com/vlachoudis/bCNC/blob/master/icons/gantry.gif) button or the **[g]** shortcut (gantry) or
**&lt;Control&gt;** + **&lt;Shift&gt;** + **&lt;Left Mouse Button&gt;** on the canvas, to move gantry to the hit location.**Be careful!**

### Command line
Enter directly a ***G0 X## Y## Z##*** in the command line to move to the desired location
See even more at [Command Line](CommandLine)

### External Keypad
You can use an external keypad (USB or wireless) for jogging. This is a cheap and easy method for moving the gantry.<br>
<br> 
**&lt;4&gt;** pan +X<br>
**&lt;6&gt;** pan -X<br>
**&lt;2&gt;** pan +Y<br>
**&lt;8&gt;** pan -Y<br>
**&lt;9&gt;** pan +Z<br>
**&lt;3&gt;** pan -Z<br>
**&lt;+&gt;** Increase step by one unit (=current decade)<br>
**&lt;-&gt;** Decrease step by one unit (=current decade)<br>
**&lt;*&gt;** Multiply step by x10<br>
**&lt;/&gt;** Divide step by /10<br>
**&lt;1&gt;** Homing<br>

If the orientation of the pan keys doesn't fit your setup you can enter a 'swap' parameter in the [Control] section of your .${HOME}/.bCNC file.<br>
The default is '0'. '1' will rotate the axis clockwise, '-1' counter clockwise.

Note: the current implementation of a jogging feature in bCNC has not incorporated the new jogging capability from Grbl 1.1, which allows the user to cancel the movement in real time. For this reason, **be careful when sending multiple jogging commands** as you will not be able to cancel commands that are already in the buffer and therefore may crash the machine or hit the limit switches.

### DRO

Also you might want to modify coordinates directly without jogging. You can type them into DRO and hit enter. Also you can use math formulas in there:

![](https://user-images.githubusercontent.com/276504/51218163-75135480-192b-11e9-8956-3f0af45bf33f.png)
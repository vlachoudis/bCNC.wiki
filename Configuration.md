For the moment there is no graphical interface to modify the configuration, one will be created one in the future.

The easiest way is first to launch bCNC and close it. The first time it will create a clone
of the bCNC.ini in your $HOME directory as $HOME/.bCNC 

> Even in windows the **.bCNC** file is created in the user folder. You can reach it easily using the Environment variable %UserProfile% . Hit [Windows key + R] paste %UserProfile% in the Run prompt, then click OK. The user folder will open and there you'll find the **.bCNC** file. Right click and choose "open with" then select notepad.

You can even view the file using the button in Tool --> Config --> User file.

Open the file with a text editor. Change will be overwritten by bCNC on exist, so close bCNC before save the file.  
The sections that may be necessary to modify are:
***
*[Connection]*
- baud = 115200
- port = /dev/ttyACM0
- pendant = 0/1
   ***; 1 to start automatically the pendant web server***
- pendantport = 8080
   ;specify the port where bCNC will listen for browser
- openserial = 0/1 ; allow to automatically open serial connection to grbl upon startup

*[CNC]*  
_(CNC section is also modifiable from Tools Tab in bCNC software)_
- units = 0
   ***; 0=mm, 1=inches***

- acceleration_x = 25<br>
  acceleration_y = 25<br>
  acceleration_z = 50<br>
  ***; acceleration in units/s^2 for time calculation***

- feedmax_x = 3000<br>
  feedmax_y = 3000<br>
  feedmax_z = 2000<br>
  ***; maximum feed rates in units/min for time calculation***

- travel_x = 200<br>
- travel_y = 200<br>
- travel_z = 100<br>
  ***; maximum travel of your machine in the three axes***  
_These values will define the WorkArea in the main canvas (enabled/disable from View-->WorkArea)_  
***Be aware: for historical reasons  values are always referenced from top/right corner even if your home switch position is in the bottom/left corner.***

-  round = 4
   ***; rounding accuracy in decimal digits .dddd***

- accuracy = 0.1
  ***; accuracy of displaying arcs (maximum allowed sagita)***

- startup = G90
  ***; startup G-code to send to machine before executing any program***

- safe_z = 3
  ***; safe Z height on free moves***

- spindlemin = 0<br>
  spindlemax = 12000<br>

  ***; spindle maximum/minimum in rpm/min***

## Using different Z-scale for jogging
You have to insert one line in the [Control] section

zstep = 1.0.


***

## How to add the run/pause/stop buttons on the probe tab ? 
In the .bCNC configuration file add this line :

    probe.ribbon = Connection Probe Run

The default configuration doesn't give you the "Run" ribbon in the probe tab. But you can modify some settings to customize the tab and give you a configuration like this:

![Custom Start Stop](https://cloud.githubusercontent.com/assets/1007007/15274727/457d239e-1aba-11e6-8f6a-ec8e0b8a9b0a.png)

To do this you have to manually change the configuration file. Unfortunately this have to be done with an external editor. 

_The file is created in your user directory. **NOT** the "bCNC.ini" file in the bCNC folder. The exact location of this file depends on you operating system here for windows:You can reach it easily using the Environment variable %UserProfile% . Hit [Windows key + R] paste %UserProfile% in the Run prompt, then click OK. The user folder will open and there you'll find the .bCNC file. Right click and choose "open with" then select notepad._

Now you have to add this line in [bCNC] section: **probe.ribbon = Connection Probe Run**

The **Run** option will add the buttons you need. Maybe in the future it will be better integrated.

Another customization I like in my setup is to bind some shortcut to the run-stop buttons. In this way I have some physical button to use. Go to Tools-->Shortcut and customize some buttons:

![Custom Shortcut](https://cloud.githubusercontent.com/assets/1007007/15274807/fc019f0e-1abb-11e6-9054-353a65462c69.png)

Response to stop command is fast, but if you need a more reliable and secure way to stop your machine consider to add some real physical buttons, GRBL is ready to accept them.
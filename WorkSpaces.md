## Workspaces
bCNC automatically gets the coordinates of the set workspaces from Grbl.
<!--when the 
![WCS](https://github.com/vlachoudis/bCNC/bCNC/icons/axes.gif) ***WCS***
tab is selected. -->
You can select the desired workspace or modify the coordinates of a workspace.
<p>
For all actions: _Grbl should be connected and unlocked_

For this feature to work correctly, your machine should have limit switches properly configured. Perform a homing sequence before setting a workspace.

### Selecting a workspace
Click on the workspace button with the appropriate G-code.<br>

### Setting a workspace
1. Select the desired workspace
2. Jog your machine to the desired location
3. Enter the intended display coordinates for the present location in the entry boxes at the bottom of the page. ***Only the ones with a decimal value will be set***<br>
For example if you want to set only the Z coordinate to 0.1mm (the thickness of paper)
enter 0.1 in the third entry box and click set.
4. Click on the ***set*** button
5. Optionally enter also the Tool offset in ***TLO***


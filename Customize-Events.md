## bCNC can execute some user software when certain events are raised.  

Here is the description of managed events:
- onstart: executed at the beginning of gcode execution.
- onstop: executed when the stream of gcode is stopped.

To define the command executed you can fill the text field in:
Tools->Config->Events

<a href="https://raw.githubusercontent.com/vlachoudis/bCNC/doc/Screenshots/wiki-gh/bCNC_customize_events-1807-1of1.png"><img src="https://raw.githubusercontent.com/vlachoudis/bCNC/doc/Screenshots/wiki-gh/bCNC_customize_events-1807-1of1_700.png" align="center" width="700" height="546" alt="bCNC Customize Events"></a>

or you can customize your configuration file **.bCNC** present in your user folder.  
You'll find a section called [Events], name the event you need to handle = the command you need to execute by your os.   Here an example:

```ini
[Events]  
onstart = date.exe  
onstop = c:\SendMail.py  
```

This allow to run any software (send email, take snapshot, pay the rent) external to bCNC.

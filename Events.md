# Events

bCNC allow to execute some user software when certian events are raised.  
Here the description of menaged events:
- onstart : executed at the beginig of gcode execution.
- onstop: executed when the stream of gcode is stopped.

To define the command executed you need to customize your configuration file **.bCNC** present in your user folder.  
You'll find a section called [Events], name the event you need to handle = the command you need to execute by your os.   Here an example:

```ini
[Events]  
onstart = date.exe  
onstop = c:\SendMail.py  
```

This allow to run any software (send email, take snapshot, pay the rent) external to bCNC.

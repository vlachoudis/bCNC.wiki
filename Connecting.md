- Starting from Grbl firmware v0.9h the default ***Baud rate*** is now set to 115200. For this reason bCNC uses 115200 as the default baud rate too. If you need to change, please refer to [Configuration](Configuration) where you can manually adjust some specific settings

- Select the correct ***Serial port*** using the inputBox in the "Connection" groupBox either by writing the correct string or selecting one of the discovered ports enumerated in the comboBox 

![Connecting](https://raw.githubusercontent.com/vlachoudis/bCNC/doc/Screenshots/Connecting.PNG)  

- Press the ![Open](https://github.com/vlachoudis/bCNC/blob/master/icons/serial.gif)
  ***Open*** button (this operation can be automated by setting openserial=1 in [Configuration](Configuration) file)

- For versions prior to 0.6: Once connected the status will display ***Locked*** use the ![Unlock] (https://github.com/vlachoudis/bCNC/blob/master/icons/unlock.gif) ***unlock*** button to move grbl to an idle [state](States).  For versions after 0.9.6, bCNC will display idle state after grbl executes valid g-code so there is no requirement to ***unlock***. Jogging, play, pause, resume, stop will clear the connection status and will show grbl state.

- Click on the ![Terminal](https://github.com/vlachoudis/bCNC/blob/master/icons/terminal.gif)
  ***Terminal*** tab to see the welcome message of Grbl or any possible error messages

- Now you're ready to do some work, **load**![Load](https://github.com/vlachoudis/bCNC/blob/master/icons/load.gif) a G-code file, use some of the [Tools](Tools) to create, or **modify** something using the integrated [Editor](Editor).




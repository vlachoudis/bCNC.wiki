- Starting from grbl firmware v0.9h the default ***Baud rate*** is now set to 115200. For this reason bCNC use 115200 as default baud rate too so usually you don't need to change it, in case please refer to [Configuration](Configuration) where you can manually adjust some specific settings

- Select the correct ***Serial port*** using the inputBox in the "Connection" groupBox either by writing the correct string or selecting one of the discovered ports enumerated in the comboBox
- Press the ![Open](https://github.com/vlachoudis/bCNC/blob/master/icons/serial.gif)
  ***Open*** button (this operation can be automated by setting openserial=1 in [Configuration](Configuration) file)

- Once connected the status will display ***Locked***

- Click on the ![Terminal](https://github.com/vlachoudis/bCNC/blob/master/icons/terminal.gif)
  ***Terminal*** tab to see the welcome message of Grbl or any possible error messages




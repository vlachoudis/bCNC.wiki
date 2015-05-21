## What is?
Pendant it's a nice feature available in bCNC that consist in a simple web pages running silent in background  that allow easy remote control of your machine.

### How to access
Open your web browser to the link <http://IP:8080> where IP is the ip addres where bCNC is running. If you want to have a test in the same machine bCNC is running you can use <http://localhost:8080>.  
  
If you use this feature from your cabled/wirelss network pc/table you need to know the ip address where bCNC is running. It's usualy four numbers like 192.168.0.100 but real numbers changes based on many factors. To have them in windows os you can use ipconfig command in unix you can use ifconfig (but you should already know ;)  

Accessing pendant from external network involve configuring your router by port forwarding external request to bCNC. This is unsafe if managed in improper way and it's beyond the scope of this wiki.


### Using pendant
After page loaded you'll see some familiar buttons and with the same functionality of the usual interface. Enjoy the progress of your work comfortably away.

### Configuring
You can stop running pendant or specify a different listening port using the [Configuration](Configuration) file.

###Under the hood
Pendant works thanks a local web server created by bCNC. It also accepts a couple of special requests:  
**/send?cmd=xxx** as something being typed from the command line  
**/send?gcode=xxx** send gcode directly to the machine, multiple lines with %0D  
**/state** return the position and state of the machine as json  
**/config** returns the rpmmax of the spindle  
**/icon?name** serve any icon name.gif file from the icons folder  
**/** return the index.html  


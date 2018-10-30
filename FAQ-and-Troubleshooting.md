### bCNC is not starting

Do you have latest git master or latest stable version?
Do you have all dependencies installed?

### My machine sometimes suddenly stops in mysterious way

Do you have unshielded cables too close to each other? Too long USB cable?

### I think that bCNC sends bullcrap to my motion controller

You can use following command to connect to debug serial traffic. ttyUSB0 is real HW, ttyUSB23 is gonna be new fake device to which you'll connect the bCNC in order to intercept trafic:

`interceptty -l /dev/ttyUSB0 /dev/ttyUSB23 | interceptty-nicedump`

It work on this platform:
[Olimex A20-Olinuxino-Micro](https://www.olimex.com/wiki/A20-OLinuXino-MICRO)

Using the Olimex official  Debian Wheezy image (Tested on the A20_OLinuxino_Micro_debian_34_90_release_10.torrent on the site).

After writing the image on the SD card.


The instruction says:

"The default SD card setup is made with settings for HDMI 720p/60H"


I'm working with the VGA output so i follow the instruction on the above page at the FAQ: "How to change HDMI, VGA and LCD resolutions in the official Debian image?" and set your resolution, or preferred display (it can use the HDMI and even a dedicated LCD attached to the board)

To do so you need two accesories:

1. The "A20-VGA-CABLE" to connect the monitor
2. The "USB-Serial-Cable-F"

You have to connect the "USB-Serial-Cable-F" at the required pins (UART0)

The RX line of the cable (GREEN wire) should go to TX line of the target board; the TX line of the cable (RED wire) should go to the RX line of the target board. The BLUE wire should go to the target's GND line.
After you install the drivers the default terminal settings for the port associated with USB-SERIAL-CABLE-F are: 115200 baud, 8-N-1

When you are connected with the board you are in a serial console and you can launch the command needed to install the required additional software and to set the display resolution.

I have installed the required software to run bCNC plus the Arduino IDE to compile and flash GRBL on the Arduino connected to the board plus some other software to control the CNC.

The VGA output is disturbed a little (maybe a lack of some shielding in my istallation), but an important note is to connect the Monitor Power to the same Power outlet of those powering the A20-Olinuxino to avoid potential ground loops or differential ground potential that could destroy the VGA output of the board.


It work on this platform:
[**Olimex A20-Olinuxino-Micro**](https://www.olimex.com/wiki/A20-OLinuXino-MICRO)

## Preparation

Using the **Olimex official  Debian Wheezy image** (Tested with the A20_OLinuxino_Micro_debian_34_90_release_10.torrent on the site).

After writing the image on the SD card you should do some tweaking as  as stated on the site _"The default SD card setup is made with settings for HDMI 720p/60H"_


I'm using an old VGA monitor so i have to use the VGA output and I followed the instruction on the above page at the FAQ: _"How to change HDMI, VGA and LCD resolutions in the official Debian image?"_ and set your resolution, or preferred display (it can use the HDMI and even a dedicated LCD attached to the board)

To do so you need two accesories:

**1. The "A20-VGA-CABLE" to connect the monitor**

**2. The "USB-Serial-Cable-F"**

You have to connect the "USB-Serial-Cable-F" at the required pins (UART0) the instructions say:

The RX line of the cable (GREEN wire) should go to TX line of the target board; the TX line of the cable (RED wire) should go to the RX line of the target board. The BLUE wire should go to the target's GND line.
After you install the drivers the default terminal settings for the port associated with USB-SERIAL-CABLE-F are: 115200 baud, 8-N-1

When you are connected with the board you are in a serial console and you can launch the command needed to install the required additional software (apt-get and friends) and to set the display resolution.

The VGA output is disturbed a little (maybe a lack of some shielding in my istallation), but an important note is to connect the Monitor Power to the same Power outlet of those powering the A20-Olinuxino to avoid potential ground loops or differential ground potential that could destroy the VGA output of the board.

## Software

I have installed the required software to run bCNC plus the Arduino IDE to compile and flash GRBL on the Arduino connected to the board plus some other software to control the CNC, the MATE desktop environment (replacing the LXDE supplied in the SD image) and JAVA to test the Universal-G-Code-Sender but I have no luck on make it work (a problem with conflicting java library).

Inkscape is slow but it is working but i can't figure out how to use it.

I have installed also F-engrave and it work out of the box.

I have tested also some python G-code generators in the control box (an old computer case with the Olinuxino, Arduino+one the GShield chinese clone, a 12V power supply for the logic, a 24V power supply for the stepper motors and some other stuff like filter capacitors and so on).

I can't wait as bCNC implement a scripting functionality so i can use the control box to interactively control the machine (an eShapeoko 750x1000mm).

   



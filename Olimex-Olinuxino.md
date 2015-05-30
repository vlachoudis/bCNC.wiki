It work on this platform:
[**Olimex A20-Olinuxino-Micro**](https://www.olimex.com/wiki/A20-OLinuXino-MICRO)

## Preparation

You can order the SD card with the **Olimex official  Debian Wheezy image (rel 10)**

Or you can download and write the same image on a  SD card as described in the above link, around the mid of the page (it is a long page and there you will find all the information you need)  

## VGA Output

_"The default SD card setup is made with settings for HDMI 720p/60H"_ so if you want to use a VGA monitor you have to:

* use the board VGA output (the cheap "A20-VGA-CABLE" is needed or you can DIY it with the appropriated connectors). An **important warning** is to connect the Monitor Power to the same Power outlet of those powering the A20-Olinuxino to avoid potential ground loops or differential ground potential that could destroy the VGA output of the board. The VGA output is disturbed a little (maybe a lack of some shielding in my installation) but many people have an old VGA monitor somewhere and this is a perfect way to use it.
* follow the instructions under the FAQ: _"How to change HDMI, VGA and LCD resolutions in the official Debian image?"_ to set the resolution, and/or the preferred display type (The board  could use HDMI, VGA and even a dedicated LCD attached to a dedicated connector on the board). To do so you have to connect to the board to launch the proper commands.


## Connecting to the board

Follow the direction in the **How To..**

* **I don't have neither serial cable, nor HDMI monitor. I also can't access the local Ethernet network. Can I somehow access the board anyway?**

* Using the the [USB-Serial-Cable-F](https://www.olimex.com/Products/Components/Cables/USB-Serial-Cable/USB-Serial-Cable-F/) connected to the UART0,  The RX line of the cable (GREEN wire) should go to TX line of the target board; the TX line of the cable (RED wire) should go to the RX line of the target board. The BLUE wire should go to the target's GND line. 
After you install the drivers the default terminal settings for the port associated with USB-SERIAL-CABLE-F are: 115200 baud, 8-N-1

When you are connected with the board you are in a serial console and you can launch the command needed to install the required additional software (apt-get and friends) and to set the display resolution.



## Software

I have installed the required software to run bCNC plus the Arduino IDE to compile and flash GRBL on the Arduino connected to the board plus some other software to control the CNC, the MATE desktop environment (replacing the LXDE supplied in the SD image) and JAVA to test the Universal-G-Code-Sender but I have no luck on make it work (a problem with conflicting java library).

Inkscape is slow but it is working but i can't figure out how to use it.

I have installed also F-engrave and it work out of the box.

I have tested also some python G-code generators in the control box (an old computer case with the Olinuxino, Arduino+one the GShield chinese clone, a 12V power supply for the logic, a 24V power supply for the stepper motors and some other stuff like filter capacitors and so on).


   
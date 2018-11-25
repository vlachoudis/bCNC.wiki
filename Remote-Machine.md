# Remote Machine over LAN / IP

This page describes how you can use bCNC to connect to the remote CNC machine through internet.

## Server side

On the server (where GRBL is) you don't run bCNC. Instead you run software that will make the GRBL available over network.

### Mikrotik
You can connect your existing GRBL to Mikrotik router with USB (or serial) port and configure it to share the port over IP:
https://wiki.mikrotik.com/wiki/Serial_Port_Usage#Accessing_a_serial_device_as_if_it_were_physically_connected_to_your_PCs.27_COM_port

### Linux/Raspberry PI
You can run ser2net daemon to make your serial port (ant therefore existing GRBL setup) accessible over IP:
http://ser2net.sourceforge.net/

### ESP32 GRBL
You can run GRBL on ESP32 board and therefore get bluetooth and wifi support
https://github.com/bdring/Grbl_Esp32/wiki/ESP3D-Web-UI-for-Grbl_ESP32

## Client side

On the client side (where you run bCNC) you have to first attach the remote serial port. It will then be available localy and therefore usable with any application (including bCNC) as if it was directly attached to local system.

### Linux

    socat pty,link=/dev/ttyS23 tcp:towel.blinkenlights.nl:23

### Windows

  * TCPCOM32 https://sourceforge.net/projects/tcpcom32/
  * HW VSP3 https://www.hw-group.com/software/hw-vsp3-virtual-serial-port
  * VPSE http://www.eterlogic.com/Products.VSPE.html
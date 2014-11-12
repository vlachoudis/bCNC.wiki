Configuration

For the moment there is no graphical interface to modify the configuration, it will be created one once in the future.

The easiest way is first to launch bCNC and close it. The first time it will create a clone
of the bCNC.ini in your $HOME directory as $HOME/.bCNC 

Open with a text editor the .bCNC and modify it according to your CNC machine setup.
The sections that maybe need to be modified are:

[Connection]
baud = 115200
port = /dev/ttyACM0
pendant = 0/1                  ; 1 to start automatically the pendant web server

[CNC]
; 0=mm, 1=inches
units = 0

; acceleration in units/s^2 for time calculation
acceleration_x = 25
acceleration_y = 25
acceleration_z = 50

; maximum feed rates in units/min for time calculation
feedmax_x = 3000
feedmax_y = 3000
feedmax_z = 2000

; maximum travel of your machine in the three axes
travel_x = 200
travel_y = 200
travel_z = 100

; rounding accuracy in decimal digits
round = 4

; accuracy of displaying arcs (maximum allowed sagita)
accuracy = 0.1

; startup g-code to send to machine before executing any program
startup = G90

; safe z height on free moves
safe_z = 3

; spindle maximum/minimum in rpm/min
spindlemax = 12000
spindlemin = 0
Here a plugin to create holes along selected block of code.
The plugin avoid G0 rapid movement and all movement with same Z (it make little sense to pile hole one over the other). Then it calculate the length of the path and make holes at fixed distance. Remaining space is equally distributed at begin and end of path.
Elaborated block are disabled after the process.

It works also with G2/G3 arcs

![Example](https://cloud.githubusercontent.com/assets/1007007/11074117/3fbfae22-87ee-11e5-8804-4d1203aec467.PNG)

Parameters:

*  Distance between holes : is the distance from the center of one hole to the next one.
*  Target depth : is the Z deep to reach
*  Peck : is the distance drilled before exiting to clean the hole from chips. If 0 the hole is drilled in one pass.
*  Dwell time : is a waiting time at the bottom of the hole. This increase the accuracy of the hole depth.
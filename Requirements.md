# This page might be outdated. See [Installation](Installation)

***



# General requirements to run bCNC are:
- [Python](https://www.python.org/downloads/) installed on your Operating System (the [most recent v2](https://www.python.org/downloads/release/python-2710/) should work, v3 not supported at this time).
- Tkinter the graphical toolkit for python. 
  * Depending your Python/OS it should be installed with Python, either as a default, or module.
- [pyserial](http://pyserial.sourceforge.net/) module for serial communication.
  * Can be found under the name python-serial, python-pyserial. [Installation links](https://pypi.python.org/pypi/pyserial).

# Special requirements (Optional)
## Autolevel color map
- [PIL](https://python-pillow.github.io/) pillow library is needed for displaying the elevation as a colour map.
  * For most Linux OS, it can be found under the name `python-imaging-tk`.
  * For OpenBSD, it's in the `graphics/py-Pillow` port.
  * As well the numeric python `python-numpy`

## Camera
- [OpenCV](http://opencv.org) is needed for capturing and streaming camera images.
  * For OpenBSD, it's in the `graphics/opencv` port.

Some other tweaks could be needed for particular [OS](OS).
Install
==

Prerequisities
---

* Firmware file from the [Releases page](https://github.com/qba667/FlySkyI6/releases|Releases page).
  Use the `noswe` version for stock hardware, and `swe` one for FS-i6
  with added SwE switch.
* [FlySky Updater](https://github.com/mhils/flysky-updater) from the mhils'
  repository. Put it to the same directory as the firmware file.
* USB-to-RS232/TTL interface. Any FTDI FT232RL-based board will do.


Connecting it together
---

The mini-DIN connector on the back of the FS-i6 has GND on the ring,
PPM in and out for Teacher/Student connection on the upper two pins,
and the Tx and Rx pins for firmware upgrade on the lower two pins.
Connect these two pins and the GND pin to the FT232 interface as described.

![FS i6 connection](fs-i6-back.jpg)

The FT232 board has to be plugged to the USB port of your computer, of course.

Entering the Firmware update mode
---
There are two ways to upload the firmware to FS-i6:

* In the main menu, go to System⭢Firmware Update (it is on the second page
of the System menu); Select Yes and OK
* When something goes wrong, it is also possible to use the following:
    - switch the FS-i6 off
    - push the trims of the left stick rigthwards and downwards, respectively
    - while holding the trims in that position, switch the FS-i6 on

![Entering FW update](fs-i6-update.jpg)


Installing the firwmare
---

On Windows, double click on the updater.

Alternatively, the updater can be run from the command line:

```
./flysky-updater-win64.exe --port COM3 --image fs-i6_updater_MM_DD_HH_MM.bin
```

On Linux, the command line is similar (run it as root):

```
./flysky-updater-linux64 --port COM3 --image fs-i6_updater_MM_DD_HH_MM.bin
```


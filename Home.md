**minimu9-ahrs** is a program for reading data from the [Pololu MinIMU-9](http://www.pololu.com/catalog/product/1268) (all versions) over I²C.  It can output the raw sensor data from the magnetometor, accelerometer, or it can use that raw data to compute the orientation of the IMU.  This program was designed and tested on the [Raspberry Pi](http://www.raspberrypi.org/), but it will probably work on any embedded Linux board that supports I²C with a device named `/dev/i2c-0`.  A Debian package is available for easy installation and the [https://github.com/DavidEGrayson/minimu9-ahrs](minimu9-ahrs source code) is on github.

## Getting Started

### Enabling I²C

First, you need to make sure your system supports I²C.  Try typing `ls /dev/i2c*`: if you don't see a device there named `/dev/i2c-0` then you I²C is not enabled properly.

On a **Raspberry Pi running Debian**, the I²C support is provided by a module named `i2c_dev`.  If this module is available, you can load it into the kernel by running `sudo modprobe i2c_dev`.  Once you get the working, you will probably want this module to load automatically on boot, so you will need to add it to the list in `/etc/modules`.

If this information doesn't work for you, please search Google for tips about how to enable I²C for your particular board and your particular Linux distribution.  When you find the answer, please add information here.

### Device permissions

You will probably want to add your Linux user to the `i2c` group so that you can access the `i2c` bus without being root.  The command to do this is `usermod -a -G i2c david` where `david` is the name of the user.  You will probably have to log in again after making that change.  If you get an error about permission being denied, double check that you have done this step correctly.


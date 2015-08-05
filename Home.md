**This is wiki of PX4 firmware for the UAVbook, see http://uavbook.byu.edu/doku.php !!!** 

Building steps for Ubuntu Linux 14.04 (see [pixhawk.org](https://pixhawk.org/dev/toolchain_installation_lin))

open a terminal - `ctrl-alt-t`

Update the package list:

`sudo apt-get update`
First install the following dependencies:

`sudo apt-get install python-serial python-argparse openocd \`
    `flex bison libncurses5-dev autoconf texinfo build-essential \`
    `libftdi-dev libtool zlib1g-dev genromfs git-core wget zip \`
    `python-empy`
32 bit support libraries are also required (taken from here). These libraries could be skipped on a 32 bit system.

Install the 32 bit support libraries for both Ubuntu

`sudo apt-get install libc6:i386 libgcc1:i386 gcc-4.6-base:i386 libstdc++5:i386 libstdc++6:i386`
Groups
The user needs to be added to the group “dialout”:

`sudo usermod -a -G dialout $USER`
After that, logging out and logging back in is needed.
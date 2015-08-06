** This is wiki of PX4 firmware for the UAVbook, see http://uavbook.byu.edu/doku.php ** 

Building steps for Ubuntu Linux 14.04 (see [pixhawk.org](https://pixhawk.org/dev/toolchain_installation_lin))

open a terminal - `ctrl-alt-t`

Update the package list:

    sudo apt-get update

First install the following dependencies:

    sudo apt-get install python-serial python-argparse openocd \
    flex bison libncurses5-dev autoconf texinfo build-essential \
    libftdi-dev libtool zlib1g-dev genromfs git-core wget zip \
    python-empy

32 bit support libraries are also required (taken from here). These libraries could be skipped on a 32 bit system. Install the 32 bit support libraries for Ubuntu

    sudo apt-get install libc6:i386 libgcc1:i386 gcc-4.6-base:i386 \
    libstdc++5:i386 libstdc++6:i386

The user needs to be added to the group “dialout”:

    sudo usermod -a -G dialout $USER

After that, logging out and logging back in is needed.

Get the firmware from this repo.

    cd ~/uavbook
    git clone https://github.com/MAGICC-UAVbook/Firmware.git

Fetch the git submodules:

    cd Firmware
    git submodule init
    git submodule update

Switch to the branch that you want to work on

    git checkout $BRANCH_NAME

Build the firmware

    cd ~/uavbook/Firmware
    make distclean
    make archives
    make -j8

After this step the FMU and IO binaries are in the Firmware/Images folder.

From now on you will only need

    make -j8 px4fmu-v2_default

Upload the firmware to the pixhawk from the USB cable

    make upload px4fmu-v2_default

If you would like you can use qtcreator to edit the project. 
First get qtcreator.

    sudo apt-get install qtcreator

Now open qtcreator 

    cd ~/uavbook
    qtcreator

Create a project in qtcreator by going to 'new project>import project>import existing project'
Give the project a name like 'pixhawk' 
Select the firmware folder and hit next and finish.

The project tree can now be seen and edited but it is best to build it from the command line.

In the future the project can be opened by typing  

    cd ~/uavbook
    qtcreator pixhawk.creator

A useful tool for getting it setup is qgroundcontrol.  It can be install using the following

    sudo add-apt-repository ppa:beineri/opt-qt541-trusty
    sudo add-apt-repository ppa:qgroundcontrol/ppa
    sudo apt-get update && sudo apt-get install qgroundcontrol
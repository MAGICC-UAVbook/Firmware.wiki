This is **ALPHA** version of page!!!

## Getting IDE
- [Windows x32/x64][ide-win-inst] -  Eclipse with all drivers installed

- [Java (all platforms)][java-inst] - required for Eclipse

## Download PX4 Firmware source
Start → All Programs → PX4 Toolchain → PX4 Software download

## Configuring IDE
Start Eclipse (Start → All Programs → PX4 Toolchain → PX4 Eclipse). Select your workspace

Now you need to import existing PX4 Firware project into Eclipse. Select File → New → Makefile Project with Existing Code. Choose Cross GCC and Browse for the folder: c:\px4\Firmware

Now open the tab on the right “Make Target” and press “New Make Target”. You should create the following Targets with "Same as the target name" checked:

- archives
- all
- distclean
- clean
- upload px4fmu-v2_default




[ide-win-inst]:http://www-oldurls.inf.ethz.ch/personal/lomeier/downloads/px4_toolchain_installer_v14_win.exe
[java-inst]:http://www.java.com/en/download/

## Upload PX4 Firmware onto controller
This step is required only if you start from clean controller (no firmware).

Start the PX4 Console ("Start → All Programs → PX4 Toolchain → PX4 Console") and enter:

```Shell
cd Firmware/
make distclean 
make archives  
make
make upload px4fmu-v2_default
```

## Hello World!
### File setup
In Eclipse's source viewer find src/modules. Create directory px4_simple_app.  In this directory, create a new file named module.mk and add this content:
```
MODULE_COMMAND		= px4_simple_app
SRCS			= px4_simple_app.c 
```
### Code
Create a new C file named px4_simple_app.c in the px4_simple_app folder. Add this content:
```C
/**
 * @file px4_simple_app.c
 * Minimal application example for PX4 autopilot.
 */
 
#include <nuttx/config.h>
#include <stdio.h>
#include <errno.h>
 
__EXPORT int px4_simple_app_main(int argc, char *argv[]);
 
int px4_simple_app_main(int argc, char *argv[])
{
	printf("Hello Sky!\n");
	return OK;
}
```
### Register application
The application is now complete and could be run, but it is not registered as NuttShell command yet. To enable the compilation of the application into the firmware, add it to the list of modules to build, which is here:

[makefiles/config_px4fmu-v2_default.mk](https://github.com/PX4/Firmware/blob/master/makefiles/config_px4fmu-v2_default.mk). Add this content:
```
MODULES		+= modules/px4_simple_app
```

### Build
Start the PX4 Console ("Start → All Programs → PX4 Toolchain → PX4 Console".

If app hasn't been registered yet, enter:
```
make archives
make clean
make px4fmu-v2_default
```

If app has already been registered (incremental build), enter:
```
make px4fmu-v2_default
```

### Upload
Start the PX4 Console ("Start → All Programs → PX4 Toolchain → PX4 Console"), if not started yet, and enter:
```
make upload px4fmu-v2_default
```

After that reset the board. Before resetting, this output will be shown:
```
Generating /Users/user/src/Firmware/Images/px4fmu.px4
Loaded firmware for 5,0, waiting for the bootloader...
```

Once the board is reset, this output will be shown:
```
Found board 5,0 on /dev/tty.usbmodem1
erase...
program...
verify...
done, rebooting.
```

### Run application
Go to NSH console. It should look like this:
```
nsh>
```


Type `px4_simple_app` and hit Enter:
```
nsh> px4_simple_app
Hello Sky!
```

The application is now correctly registered with the system and can be extended to actually perform useful tasks.
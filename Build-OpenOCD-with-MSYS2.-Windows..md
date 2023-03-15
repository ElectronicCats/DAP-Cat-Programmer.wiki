To make building OpenOCD as easy as possible, we will use MSYS2. To quote their website: "MSYS2 is a collection of tools and libraries providing you with an easy-to-use environment for building, installing and running native Windows software."

Download and run the installer from https://www.msys2.org/.

Start by updating the package database and core system packages with:

$ pacman -Syu

![Captura de pantalla 2023-03-15 160324](https://user-images.githubusercontent.com/122187221/225454101-b6173ec5-219e-4789-948c-4534e3737501.png)

If MSYS2 closes, start it again (making sure you select the 64-bit version) and run

$ pacman -Su

to finish the update.

Install required dependencies:

$ pacman -S mingw-w64-x86_64-toolchain git make libtool pkg-config autoconf automake texinfo mingw-w64-x86_64-libusb

Pick all when installing the mingw-w64-x86_64 toolchain by pressing enter.

![Captura de pantalla 2023-03-15 160403](https://user-images.githubusercontent.com/122187221/225454193-3daba9d6-7ffe-4d5c-b43c-96fde6327f70.png)

Close MSYS2 and reopen the 64-bit version to make sure the environment picks up GCC.

$ git clone https://github.com/raspberrypi/openocd.git --branch rp2040 --depth=1
$ cd openocd
$ ./bootstrap
$ ./configure --enable-picoprobe --disable-werror ①
$ make -j4

1. Unfortunately disable-werror is needed because not everything compiles cleanly on Windows

Finally, run OpenOCD to check it has built correctly. Expect it to error out because no configuration options have been passed.

$ src/openocd.exe
Open On-Chip Debugger 0.10.0+dev-gc231502-dirty (2020-10-14-14:37)
Licensed under GNU GPL v2
For bug reports, read
http://openocd.org/doc/doxygen/bugs.html
embedded:startup.tcl:56: Error: Can't find openocd.cfg
in procedure 'script'
at file "embedded:startup.tcl", line 56
Info : Listening on port 6666 for tcl connections
Info : Listening on port 4444 for telnet connections
Error: Debug Adapter has to be specified, see "interface" command
embedded:startup.tcl:56: Error:
in procedure 'script'
at file "embedded:startup.tcl", line 56


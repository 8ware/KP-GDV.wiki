Prerequisites
=============

This page describes the setup of *Kinjo* on both Linux and Windows. The
applications requires OpenNI 1.x (due to licensing issues with version 2.x
[[1][]]) as well as OpenCV 2.x to be installed.
To enable OpenNI to detect the Kinect camera as production node for depth and
RGB images, an additional driver is required which can be found on
[github](https://github.com/avin2/SensorKinect).
The Jaco arm uses the driver located under `external/libkindrv` which is
actually an adjusted version of the pure C++ driver found on
[fawkesrobotics.org](http://www.fawkesrobotics.org/projects/libkindrv) and only
requires LibUSB 1.0 as dependency.


Linux
-----

The following instructions were tested under Debian jessie with kernel 3.16 on
a 64 Bit architecture.

### Dependencies

```sh
sudo apt-get install libusb-1.0-0-dev libopencv-dev libopenni-dev
```

The packages `g++` and `python` are also required but should be already
installed.

**NOTE:** If you are building on a 32bit Linux you have to patch OpenNI:
In "/usr/include/ni/XnPlatform.h" ~line 64 the incorrect define `i386` in
`#elif (__linux__ && (i386 || __x86_64__))` has to be replaced with `__i386__`.

#### Kinect Driver

Since the driver is not available as deb-package it must be build from sources:
```sh
git clone https://github.com/avin2/SensorKinect && \
cd SensorKinect/Platform/Linux/CreateRedist && \
./RedistMaker && \
cd ../Redist/* && \
sudo ./install.sh
```

### udev rules for Jaco Arm

Simply add following lines to `/etc/udev/rules.d/10-libkindrv.rules`:
```
#libkindrv Kinova arm rules
SUBSYSTEM=="usb", ATTR{idVendor}=="22cd", MODE="0666", GROUP="x245"
```
Then reload the rules with `udevadm control --reload`. For more information
refer to [[2][]].


Windows
-------

### Dependencies

#### OpenNI

There had been official OpenNI binaries on openni.org, but since the site has
been shut down there is no official source. A precompiled OpenNI installer
(*OpenNI 1.5.4 (patched)*, 32 Bit) is available at
[pointclouds.org](http://pointclouds.org/downloads/windows.html).

To use it with Visual Studio 2013 you have to comment out the check in
'XnPlatform.h', line 57-59:
```
#if _MSC_VER > 1600 // After MSVC8 (2010)
#error Xiron Platform Abstraction Layer - Win32 - Microsoft Visual Studio versions above 2010 (10.0) are not supported!
#endif
```

#### Kinect Driver

Install the Kinect for Windows Runtime `KinectRuntime-v1.6-Setup.exe` from
[here](http://www.microsoft.com/en-us/download/details.aspx?id=34811)

Install the MSSDK-Openni bridge version v1.6.0.0 from
[here](https://code.google.com/p/kinect-mssdk-openni-bridge) (run the
`install.bat` with admin rights).

#### Jaco Arm Driver

Since the driver is written in C++ and incorporated into this repository no
additional driver has to be installed. Instead, the driver's dependency LibUSB 
must be provided. A download is available on
[sourceforge.net](http://sourceforge.net/projects/libusb/files/libusb-1.0). 

**Note:** An apparent Windows Driver issue is that LibUSB doesn't support all
drivers out of the box. The [Zadig-tool](http://zadig.akeo.ie) can help to
solve this problem. Run the `.exe` and click options &rarr; `list all devices`.
The Jaco arm should appear in the dropdown menu. Select winusb and start the
process (replace driver) after the arm was recognized.

#### OpenCV

Version 2.4.10 [here](http://opencv.org/downloads.html)



Building Kinjo
==============

The sources can be obtained by cloning the repository:
```
$ git clone git://github.com/8ware/KP-GDV.git
```
Afterwards the rapidjson submodule must be initialized and updated from within
the cloned repository:
```
$ git submodule update --init
```
Finally the application can be built following a system specific description
below.

Linux
-----

In the root directory of the repository enter following commands:
```sh
mkdir build && \
cd build && \
cmake .. && \
make
```

After successfully building the application *Kinjo* can be run by executing
```
sudo ./kinjo
```
**Note:** that root permissions are required to access the arm.

Windows
-------

We are using *cmake* to allow building platform independent. Version 2.8.12 is
the minimum. Version 3.x from [here](http://www.cmake.org/download) works best.

Either use cmake-gui and add the keys *OpenCV_DIR* and *LIBUSB_1_ROOT* pointing
to the root directories of the libraries. Change the build directory to
something like 'kinjo/build/vc12'.

You can use the command line: 
```batch
cd C:/Path/To/Kinjo/
mkdir build
cd build
mkdir vc12
cd vc12
cmake -G "Visual Studio 12" -DOpenCV_DIR="Path/To/OpenCV/build" -DLIBUSB_1_ROOT="Path/To/LibUsb/" Path/To/Our/CMakeLists.txt
```

Note that you need access to the OpenCV dll's either by adding them to the
system path or copying them into your build directory. Required are the core, highgui and imgproc dlls.


Configuration & Running
=======================

The settings can be changed by editing the file `resources/config.json`.
The configuration file is either given by the *first command line argument* or
there has to be a file called *`config.json` in the execution directory*.



[1]: http://robotica.unileon.es/mediawiki/index.php/PCL/OpenNI_tutorial_1:_Installing_and_testing
     "PCL/OpenNI tutorial 1: Installing and testing"
[2]: https://wiki.archlinux.org/index.php/Udev
     "udev (Arch Linux Wiki)"

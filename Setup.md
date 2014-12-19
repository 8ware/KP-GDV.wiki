Setup
===

# Kinect

OpenNI Version 1.x is required because version 2.x does not support linux due to licensing issues see http://robotica.unileon.es/mediawiki/index.php/PCL/OpenNI_tutorial_1:_Installing_and_testing

## Linux

1. Install required dependencies: `apt-get install g++ python libusb-1.0-0-dev freeglut3-dev`
2. Install OpenNI either via `apt-get install libopenni-dev` or by building and installing it from [sources](https://github.com/OpenNI/OpenNI)
3. Install drivers (?) by building and installing it from
   [sources](https://github.com/avin2/SensorKinect)
4. Build example, e.g. `Samples/NiSimpleViewer`, with  
   `g++ -I/usr/include/ni -o NiSimpleViewer NiSimpleViewer.cpp -lGL -lglut -lOpenNI`  
   **Note**, that the path to the `SamplesConfig.xml` file (line 38) have to be
   adjusted in order to work after compilation.
5. Also the OpenNI's module (?) for PrimeSense must be installed...for some reason: `apt-get install libopenni-sensor-primesense-dev`

**NOTE:** If you are building on a 32bit Linux you have to patch OpenNI:
In "usr/include/ni/Include/XnPlatform.h" ~line 64 the incorrect define i386 in
`#elif (__linux__ && (i386 || __x86_64__))` has to be replaced with `__i386__`.

## Windows

There had been official OpenNI binaries on openni.org, but since the site has been shut down there is no official source.
You can use the precompiled OpenNI installer (*OpenNI 1.5.4 (patched)*) e.g. from [PCL](http://pointclouds.org/downloads/windows.html). (32 Bit)

To use it with Visual Studio 2013 you have to comment out the check:
```
#if _MSC_VER > 1600 // After MSVC8 (2010)
#error Xiron Platform Abstraction Layer - Win32 - Microsoft Visual Studio versions above 2010 (10.0) are not supported!
#endif
```
in 'XnPlatform.h' line 57-59.

Install the Kinect for Windows Runtime `KinectRuntime-v1.6-Setup.exe` from [here](http://www.microsoft.com/en-us/download/details.aspx?id=34811)

Install the mssdk openni bridge `kinect-mssdk-openni-bridge-v1.6.0.0-for-1.5.2.23` from [here](https://code.google.com/p/kinect-mssdk-openni-bridge/). To do this run the install.bat with admin rights.

# Jaco Arm

## Driver

The pure C++ driver which is located under `external` is a modified version of a
[project of fawkesrobotics.org](http://www.fawkesrobotics.org/projects/libkindrv)
and only requires LibUSB as dependency.

### Windows 7

1. Plug in Arm
    - Abort the search for drivers, you won't find it...
2. 'Hardwaremanager' rightclick arm
    - update Driversoftware
    - search on local PC
    - Stick:\Research_2013-06-26\1 - Jaco\driver

This is only required if you want to test the arm functionality with the vendor tool:

1. Install Software
    - Stick:\Research_2013-06-26\2 - Jacosoft [3.2.5.3] \setup.exe
2. Start software after you pluged in the Arm

### Windows 8+

In Windows 8 and up you can not install drivers with invalid signature in step 3.
 You have to restart windows in a special mode to allow the installation and usage of the driver (each time you use it!)
 See: http://nt-guys.com/treiber-ohne-digitaler-signatur-installieren-windows-8/

### Linux

Nothing to do... :)

## kindrv dependencies

### LIBUSB

Download is available [HERE](http://sourceforge.net/projects/libusb/files/libusb-1.0/). 

**Windows:**
libusb doesn't support all drivers out of the box. Again thats a Windows Driver Issue, It could work with linux.
I Downloaded [THIS](http://zadig.akeo.ie/) Tool. Run the .exe and click options -> "list all devices".
The jaco arm should appear in the dropdown menu. Select winusb and start the process (replace driver)
After this the arm will be recognized. Jacosoft will still work after this.
With all that said and done I hope we are ready to start the real work.

**Linux:**
`apt-get install libusb-1.0-0-dev`

# OpenCV

Version 2.4.10 [here](http://opencv.org/downloads.html)

Build
===

We are using *cmake* to allow building platform independent. Version 2.8.12 is the minimum.
Version 3.* from [here](http://www.cmake.org/download/) is best.

**Windows:**
Either use cmake-gui and add the keys *OpenCV_DIR* and *LIBUSB_1_ROOT* pointing to the root directories of the libraries.
Change the build directory to something like 'kinjo/build/vc12'.

You can use the command line: 
```batch
cd C:/Path/To/Kinjo/
mkdir build
cd build
mkdir vc12
cd vc12
cmake -G "Visual Studio 12" -DOpenCV_DIR="Path/To/OpenCV/build" -DLIBUSB_1_ROOT="Path/To/LibUsb/" Path/To/Our/CMakeLists.txt
```

Note that you need access to the opencv dll`s either by adding them to the system path or copying them into your build directory.

**Linux:**
```batch
mkdir build
cd build
mkdir make
cd make
cmake -G "Unix Makefiles" ../../
```

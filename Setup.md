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

## Windows

There had been official OpenNI binaries on openni.org, but since the site has been shut down there is no official source. 
You can use the precompiled OpenNI installer e.g. from [PCL](http://pointclouds.org/downloads/windows.html).

If you really want to build it yourself you have to do the following:

1. Download OpenNI source e.g. from [Github](https://github.com/OpenNI/OpenNI)
2. Open the readme and install the requirements as given there but note:
    - The **Express Edition** of Visual Studio 2010 did **not work** for me, I had to install Ultimate because the build script searches for hard-coded registry paths not set by the Express Edition. For some of the projects a **C# compiler** is required. So you have to include this during the Visual Studio installation.
    - **Python 3.4 does not work**. It will crash during the build with `UnicodeDecodeError: 'charmap' codec can't decode byte 0x81 in position 181: character maps to <undefined>`. Python 2.7.8 worked for me. You need to install the proper pywin version for Python 2.7.
    - JDK 8 does not work, jdk-6u45-windows-i586.exe did work for me.
    - To get the compilation of the OpenNI.java wrapper compiling I had to replace line 82 in the file `OpenNI\Platform\Win32\Build\BuildJava.py`, which is using a asterisk for wildcard inclusion with the explicit version:
```python
cmd += '-d "' + TEMP_BUILD_DIR + '"'
listing = os.listdir(source_dir)
for file in listing:
    if file.endswith('.java'):
        cmd += ' "' + os.path.join(source_dir, file) + '"'
```

# Jaco Arm

## Driver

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

## kindrv dependencies

### LIBUSB

Download is available [HERE](http://sourceforge.net/projects/libusb/). 

**Windows:**
in the msvc folder find the matching visual studio version of the libusb static project. Launch it and build the project. Your generated lib is now at libusb-1.0.19\Win32\Debug\lib in case your build target was debug... otherwise it is in Release/lib... Copy that file to a place where your compiler should find it.

In your Visual studio Project you will have to make that .lib file a dependency. Right click your project -> Properties -> Linker -> Input -> Additional Dependencies and add the libusb-1.0.lib. The .exe file will need the .dll file anyways.

libusb doesn't support all drivers out of the box. Again thats a Windows Driver Issue, It could work with linux.
I Downloaded [THIS](http://zadig.akeo.ie/) Tool. Run the .exe and click options -> "list all devices".
The jaco arm should appear in the dropdown menu. Select winusb and start the process (replace driver)
After this the arm will be recognized. Jacosoft will still work after this.
With all that said and done I hope we are ready to start the real work.

**Linux:**
TODO

### BOOST

In our version Boost [Website](http://www.boost.org/) is **optional**. It is used to synchronize sending of commands to the arm if KINDRV_THREAD_SAFE is defined.

# OpenCV

Version 2.4.9
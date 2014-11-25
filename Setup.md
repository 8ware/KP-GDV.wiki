Setup
=====

Kinect
------

OpenNI Version 1.x is required because version 2.x does not support linux due to licensing issues see http://robotica.unileon.es/mediawiki/index.php/PCL/OpenNI_tutorial_1:_Installing_and_testing

### Linux

1. Install required dependencies: `apt-get install g++ python libusb-1.0-0-dev freeglut3-dev`
2. Install OpenNI either via `apt-get install libopenni-dev` or by building and installing it from [sources](https://github.com/OpenNI/OpenNI)
3. Install drivers (?) by building and installing it from
   [sources](https://github.com/avin2/SensorKinect)
4. Build example, e.g. `Samples/NiSimpleViewer`, with  
   `g++ -I/usr/include/ni -o NiSimpleViewer NiSimpleViewer.cpp -lGL -lglut -lOpenNI`  
   **Note**, that the path to the `SamplesConfig.xml` file (line 38) have to be
   adjusted in order to work after compilation.
5. Also the OpenNI's module (?) for PrimeSense must be installed...for some reason: `apt-get install libopenni-sensor-primesense-dev`

### Windows

1. Download OpenNI source e.g. from https://github.com/OpenNI/OpenNI
2. Open the readme and install the requirements
    - The Express Edition of Visual Studio 2010 did not work for me, I had to install Ultimate because the build script searches for hard-coded registry paths not set by the Express Edition.
    - Python 3.4 does not work. It will crash during the build with "UnicodeDecodeError: 'charmap' codec can't decode byte 0x81 in position 181: character maps to <undefined>". Python 2.7.8 worked for me.
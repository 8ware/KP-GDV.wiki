Setup
=====

Kinect
------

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
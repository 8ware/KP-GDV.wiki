Setup
=====

Kinect
------

### Linux

1. Install OpenNI either via `apt-get install libopenni-dev` or by building and
   installing it from [sources](https://github.com/OpenNI/OpenNI)
2. Install drivers (?) by building and installing it from
   [sources](https://github.com/avin2/SensorKinect)
3. Build example, e.g. `Samples/NiSimpleViewer`, with

	g++ -I/usr/include/ni -o NiSimpleViever NiSimpleViewer.cpp -lGL -lglut -lOpenNI

   **Note**, that the path to the `SamplesConfig.xml` file (line 38) have to be
   adjusted in order to work after compilation.


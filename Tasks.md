General Description
===================

Automatically calibrate setup of Kinect and Jaco-arm by mapping their 3D coordinate systems. After calibration recognize a known object, i.e. a red bouncy ball, and instruct arm to grab it.

Calibration of Kinect-Jaco Setup
===========

* Recognize at least 3 positions in 3D-space
* Map coordinate systems with rigid body transformation
* Optionally test estimated mapping

Grabbing the Bouncy Ball (BB)
========================

* Buy a red bouncy ball
* Recognize the bound ball through Kinect
* Determine action range of Jaco-arm
* Calculate position of BB within the arm's coordinate system
* Grab it!
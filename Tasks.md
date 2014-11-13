General Description
===================

Automatically calibrate setup of Kinect and Jaco-arm by mapping their 3D
coordinate systems. After calibration recognize a known object, i.e. a red
bouncy ball (BB), and instruct the arm to grab it.

Calibration of Kinect-Jaco Setup
===========

* Recognize at least 3 positions in 3D-space
  * Get red BB
  * Recognize BB with OpenCV
  * Rotate arm till BB is recognized
  * Find at least 3 linear-independent points
* Map coordinate systems with rigid body transformation
  * Investigate algorithms and pre-existing solutions, e.g. OpenCV
* Optionally test estimated mapping

Grabbing the Bouncy Ball (BB)
========================

* Buy a red bouncy ball
* Recognize the bound ball through Kinect
* Determine action range of Jaco-arm
* Calculate position of BB within the arm's coordinate system
* Grab it!

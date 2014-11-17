# Calibration
This Page describes the Calibration Process.  Stage: Concept
## 1. Step - hardcoded Calibration

The Hand grabs a red Ball manually. Start Procedure.
The Hand rotates to grab the ball form above.
Arm goes to three fixed Locations which are linear independent in the arms coordinate system.
At each Location the Hand rotates a few degrees and wait a second.
In that second the Kinect should read the position of the ball, if it can see it.
So we get a few positions in Kinects Coordinate System for each of the 3 Positions.
We may not need this. But in this way we can do the math to improve the transformation simply by calculating the average value of the position.

After the 3 Locations are measured the Rigid Body Transformation kicks in.

## 2. Step - Improvement of the Calibration

After the Coordinate Systems should be equalized we improve this.
The Red ball in the hand of the Arm is still there.
A Second Ball, Green or whatever, is placed on the Table.
The Kinect measures it's position and hands the information to the arm. 
Jaco will then move to the Green Balls Location except for the z Position, that should be a few centimeters higher so the Arm won't touch the ball. As soon as the arm gets there the kinect measures its position again to find out if the coordinate systems match and if not to improve the Calibration. 
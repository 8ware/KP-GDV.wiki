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


Calibration process (Pseudo):

	grab ball
	start calibration
	//n linear independent calibration points [c_1, ... , c_n] with i:[0,n]
	for(std::size_t i(0); i<n; ++i)
		c_i = calcNewPosition(c_i-1);
		//multiple hand rotations j (at same position c_i) to prevent occultation
		for(std::size_t j(0);j<m;++j)
			multiple kinect images m [k_1, ... , k_m]
			-> 'combine' images (better quality): k = combine(k_1, ..., k_m)
			-> estimate ball kinect position (how?): p_ij = getBallPosition(k)
		// average kinect positions 
		p_i = (Sum j p_ij)/m
	// get transform tf
	tf = ComputeTransformation([p_1, ... , p_n], [c_1, ... , c_n])
        // We can not use opencv::estimateAffine3D() see: http://stackoverflow.com/questions/11976059/opencv-estimateaffine3d-breaks-for-coplanar-points

## 2. Step - Improvement of the Calibration

After the Coordinate Systems should be equalized we improve this.
The Red ball in the hand of the Arm is still there.
A Second Ball, Green or whatever, is placed on the Table.
The Kinect measures it's position and hands the information to the arm. 
Jaco will then move to the Green Balls Location except for the z Position, that should be a few centimeters higher so the Arm won't touch the ball. As soon as the arm gets there the kinect measures its position again to find out if the coordinate systems match and if not to improve the Calibration. 

## 3. Continuos Update

Because the arm [might have / has] a drift away from its initial coordinate system it could be an improvement to continuosly update the transformation between the arm and the kinect.
This could be done by holding ring-buffers of known arm positions and correcponding kinect coordinates.
Initially these buffers are filled with the 3+ points from the calibration step but each newly reached position can be written to the buffer. After each addition the transformation is updated / newly computed.
After some time the ring buffer wraps around and the new points overwrite the old ones, which due to continuos drift are the most incorrect.
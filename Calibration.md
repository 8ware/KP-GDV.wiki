# Calibration

There are two calibrators implemented:
* `HardCodedCalibrator`
* `AutomaticCalibrator`

## `HardCodedCalibrator`

The `HardCodedCalibrator` uses a given calibration matrix.
This matrix can either be loaded from a configuration file or given in code.

## `AutomaticCalibrator`

The calibration runs asynchronously to allow parallel displaying of the current vision image.

### Preconditions
* The `AutomaticCalibrator` needs an `arm::Arm`, a `vision::Vision`, a `recognition::Recognizer` and a `calibration::CalibrationPointGenerator`.
* The Arm is required to hold the calibration object (ball) before initiating the calibration process.

### Calibration Process

1. The Hand rotates to grab the ball form above.
2. The arm moves to the number of calibration positions required by the user. The coordinates are fetched from the given `CalibrationPointGenerator`. 
At each location the calibration objects vision position is estimated.
If the vision position is not valid (no depth in kinect image / not recognized), an additional point is approached.
If the vision position is valid, the current arm end effector position is stored together with the vision position in an array.
3. After the given number of corresponding positions have been aquired, the transformation from the vision coordinate system to the arm coordinate system is calulated by [Least-Squares Rigid Motion Using SVD](http://igl.ethz.ch/projects/ARAP/svd_rot.pdf). The paper disallows reflections to calculate a rigid body transformation. We explicitly left out this step because the coordinate systems of the vision and the arm do not necessarily have the same handedness (e.g. kinect right handed vs Jaco arm left handed).

### For each calibration position

1. Create an empty list of vision positions.
2. The arm rotates its hand into the given number of rotations.
At each rotation the number of recognition attempts defined by the `Recognizer` are executed.
The `ManualRecognizer` only needs one attempt (one click into the image).
The `ColorBasedCircleRecognizer` takes a user defined number of attempts.
    1. For each attempt the `Recognizer` returns the 2D image position of the calibration object.
    If this position is valid, the `Vision` transforms this 2D position to a 3D position in its coordinate system.
    If this 3D position has a depth, it is stored in the list of vision positions.
3. The vision position list is filtered.
The filtering is done one point at a time by sorting them by distance to their average and removing the point with the highest distance until all points statisfy the given maximum distance. This lets the object with the majority of points recognized win (if there are multiple recognized objects).
4. If the number of valid points is lower then the given percentage of all recognition attempts per arm position, the list of vision positions is cleared.
5. The returned vision position at the arm position is the average of the remaining points.

## Future Work

### Continuos Update

Because the arm [might have / has] a drift away from its initial coordinate system, or even it there is no drift it would be an improvement to continuosly update the transformation between the arm and the kinect.

This could be done by holding ring-buffers of known arm positions and correcponding positions in the vision.
Initially these buffers are filled with the points from the standard calibration step. After the calibration each newly reached arm position can be written to the buffer. To get the new arm position within the grab mode a new way to recognize the arm would be required. The best thing would be markers (color, IR, ...) on the fingers.
After each addition the transformation is updated / newly computed.
After some time the ring buffer wraps around and the new points overwrite the old ones, which due to possible continuos drift are the most incorrect.
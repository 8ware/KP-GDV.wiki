First of all, we found that our Jaco Arm is always too low in z-direction (upwards) for about 2.0 cm. Our deviation-calculations are already cleaned from that fact, by simply adding 2cm to any reached position's Z-Coordinate.

**Test-setup:**

The Arm moves to a starting position above the table (0 m, -0.6 m, 0.1 m) and moves it's hand to "from above", so that it could easily grad a ball on the table, as the project requires.
Then it moves in every axis-direction, by expanding distances. For example, first it moves 5 cm in X-Axis, then 5 cm back to the starting position. Then, the distance increases to 15 cm, it moves back and forth, and so on.
Every time such a position is reached, the actual arm-position gets measured programmatically and the deviation to the destination position is recorded. After finishing three of these runs, an average deviation is calculated for every coordinate axis.
This routine is executed for every axis-direction (x,y,z).

### **Results:**

The results of the 3 test runs, one for every axis, are displayed below.
The first bars shows the destination delta movement, the second bar how far the arm has actually moved, and the third bar shows the difference between these two. The unit for all lenght values is centimeters.

X-Axis:
[[/graphics/Deviation_Jaco_X.png]]

Y-Axis:
[[/graphics/Deviation_Jaco_Y.png]]

Z-Axis:
[[/graphics/Deviation_Jaco_Z.png]]

### **Summary:**

Averages:
[[graphics/Deviation_Jaco_avg.png]]

The arm is relatively accurate in x-axis. In y-and z-direction, there is only about 1cm deviation.

**Found Problem:**
A problem not yet addressed is the rotation of the hand during any movement, which needs to be corrected to the default position ("from above") by an additional moveTo-instruction after any movement. Otherwise, that will lead to inaccuracies in the reached positions.


### **Papers about Arm-deviation:**

**Paper about usability of Jaco-arm in selected 3D points**

http://scholarcommons.usf.edu/cgi/viewcontent.cgi?article=4755&context=etd

Summary:
Describes for axis-aligned planes, how well the arm is able to operate.

Horizontal (YZ)-Plane: Page 63 (PDF: 74) to 81(92)

Vertical (XY)-Plane: Page 84 (95) to 98 (108)

To use this information, it would require an algorithm to avoid "dead" zones with the described values of the usability ("n" in the paper) close to 0.0. This may be something to add in the future or in further projects.

**Jaco Specifications** 

With standard deviations. According to this, max. mechanical deviation is 8mm.

http://www.clearpathrobotics.com/wp-content/uploads/2013/11/kinova-jaco-spec-sheet-2012.pdf
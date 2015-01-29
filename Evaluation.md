**Current Test-Result:**

Arm is always too low in z-direction (upwards) for about 2 cm. The deviations in the other axis (x,y) are relatively accurate (<1cm). 
A problem not yet addressed is the rotation of the hand during any movement, which needs to be corrected to the default position ("from above") by another move-instruction.

http://rll.berkeley.edu/RSS2014Workshop/12-abstract.pdf

**Userguide:**

http://kinovarobotics.com/wp-content/uploads/2012/04/JACO_User_Guide-1.2.7_RELEASED.pdf

**Paper about Arm-deviation:**

http://scholarcommons.usf.edu/cgi/viewcontent.cgi?article=4755&context=etd

Short Summary of useful stuff inside:
Describes for axis-aligned planes, how well the arm is able to operate.

Horizontal (YZ)-Plane: Page 63 (PDF: 74) to 81(92)

Vertical (XY)-Plane: Page 84 (95) to 98 (108)

It's interesting to know, however I'm not sure if that data is of any use for our purposes, as it would require an algorithm to avoid "dead" zones with values of the "n" around 0.0.

**Jaco Specifications** with standard deviations. According to this, max. mechanical deviation is 8mm.
http://www.clearpathrobotics.com/wp-content/uploads/2013/11/kinova-jaco-spec-sheet-2012.pdf

[[/graphics/Evaluation_Jaco-Arm.png]]


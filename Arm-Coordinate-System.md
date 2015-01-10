#Arm Coordinate System#

On this page is described how the Jaco arm is configured in means of its coordinate system.
The arm knows the following information about its positions.

## Position ##
Position is meassured in meters. The direction towards the table is the negative Y direction.
Z determines the hight of the arm, 0 is in most cases the hight of the table, unfortunatly you can't rely on that and the arm may push against the table, to abord via joystick is essential.
The X axis is positive on the 'left' side of the arm, looking in table direction.

## Rotation ##
The arm rotation consists of 3 euler variables between -PI and +Pi.

X axis defines ...

Y axis defines ... see picture... TODO

Z axis seems to control/rotate the hand only.

## Finger Position ##

This defines if the fingers are opened or closed. The range seems to be between 0 and 64. However, the lowest value we got was around 5 and the highest around 55.

## Trajectories ##

The arm has 6 actuators which can be set individually. More research could provide more detail in that. Via Kindrv::setcontrolang and Kindrv::setcontrolcart you can change the physical joystick's mode. With ang you can rotate each of the actuators. With cart you can move the hand in the coordinate system.
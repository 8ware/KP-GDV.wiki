#Arm Coordinate System#

On this page is described how the Jaco arm is configured in means of its Coordinate System.
The Arm knows the following information about its Positions.

## Position ##
Position is meassured in Meters. The Direction towards the table is the negative Y direction.
Z determines the hight of the arm, 0 is in most cases the hight of the table, unfortunate you can't rely on that and the arm pushes the table, to aboard via joystick is essential.
The X Axis is positive on the 'left' site of the arm, looking in table direction.

## Rotation ##
The Arm Rotation consists of 3 Euler Variables between - PI and +Pi.

X Axis defines ...

Y Axis defines ... see picture... TODO

Z Axis seems to control/rotate the Hand only.

## Finger Position ##

These define if the Fingers are opened or closed. The Range seems to be between 0 and 64. However, the lowest value we got was around 5 and the highest around 55.

## Trajectories ##

The arm has 6 actuators which can be set individually. More research could provide more detail in that.
#Arm Coordinate System#

In this section is described how the Jaco arm is configured in means of its coordinate system.
The arm knows the following information about its positions.

## Position ##
Position is meassured in meters. The direction towards the table is the negative Y direction.
Z determines the hight of the arm, 0 is in most cases the hight of the table, unfortunatly you can't rely on that and the arm may push against the table, to abord via joystick is essential.
The X axis is positive on the 'left' side of the arm, looking in table direction.

## Rotation ##
The arm rotation consists of 3 euler variables between -PI and +Pi.
With pi, 0.0f, 0.0f we set the arm to grab from above.
Doing so Z axis seems to control/rotate the hand only.

## Finger Position ##

This defines if the fingers are opened or closed. The range seems to be between 0 and 64. However, the lowest value we got was around 5 and the highest around 55.

## Trajectories ##

The arm has 6 actuators which can be set individually. Via Kindrv::setcontrolang and Kindrv::setcontrolcart you can change the physical joystick's mode. With ang you can rotate each of the actuators. With cart you can move the hand in the coordinate system. With set_target_ang() each of the actuators can be rotated. The Array begins with 0 which represents the actuator at the base, counting from there the other acutators are lined up.

# Move the Arm

There are different ways to make the arm move via LibKinDrv. You can use the set_target_cart() method, set_target_ang() or the virtual joystick.

## set_target_cart()

We use this in most of our move methods. It takes the position, rotation and finger_position that should be reached as arguments. When called once the rotation will most likely be ignored.

This method bears some problems. When used to rotate the hand or to move the fingers it changes position too. So the hand is droped a few centimeters if we want do rotate the hand. This results in this method to be inadequate for this purpose. Therefor we use it only if the arm is moved as well.

## set_target_ang()

This Method takes the joints positions and the finger positions as arguments. The joints are the motor positions of the arm. That is only useful for rotating the arm and opening/closing. Sometimes a problem occurs after using set_target_ang() which sets the arm to error_mode. To Solve this issue we press the reject key (button 2) with the virtual joystick for about half a second.
A second Problem with this mode is, that you can't rotate infinitly. After rotating 9999 degrees in one direction the Hand won't rotate any further in that direction. After rotating back or restarting the arm it will be fine again. We handle this issue by printing a warning when the rotation reaches 8000 and we rotate back to 360 when it reaches 9500, which takes about X minutes.   

## virtual joystick

The virtual joystick can be used to move and rotate the arm. Fingers seem not to be included.

The following code is used to press the yellow RejectButton at the virtual joystick
```
TheJacoArm->start_api_ctrl();
TheJacoArm->set_control_cart();
std::this_thread::sleep_for(std::chrono::milliseconds(1000));
TheJacoArm->push_joystick_button(2);
printf("push\n");
std::this_thread::sleep_for(std::chrono::milliseconds(500));
TheJacoArm->release_joystick();
TheJacoArm->stop_api_ctrl();
```

With the following sequence it is possible to move the arm via virtual joystick.  For more information visit the github page of the libkindrv. https://github.com/personalrobotics/libkindrv

```
jaco_joystick_axis_t axes = {0};
printf("* translate forth \n");
axes.trans_fb = -2.5;
arm->move_joystick_axis(axes);
usleep(2e6);
arm->release_joystick();
```
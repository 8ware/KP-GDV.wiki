# Grab the ball

Since we use left mouse click for simple arm movement we should use a rightclick if we want to grab something.

Aim: grab a ball (or something else) and put it somewhere else. (in a box)

Steps to grab a ball:

1. to avoid any unpleasent arm/something contact the arm first goes to a fix start position and opens its fingers in advance.

1. navigate above the Item

1. At this point adjust the handrotation (Ball -> Above, Cylindric Object -> sideways,...)

1. lower the hand carefully 

1. close fingers

1. go back to starting position to prove the Arm took the object

Steps to drop the object at a given location:

1. make sure we are in start position. (we assume the item is in the hand at this point, validate?)

1. navigate x and y coordinates of the dropzone

1. lower hand until done

1. drop item

Not considered:

grab/drop items higher than the start position

deadzones, arm will just not move if not reachable and go to the next coordinates, change state etc as if everything went right.

the direction from which the arm should grab a cup of tea or something, we only grab from above and maybe sideways

## possible Demo

* grab ball and drop it into a box

* grab ball and give it to a person

* take 3 balls laying around and put them in order relative to kinect
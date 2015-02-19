# Recognition

The only function of a `Recognizer` is to find the recognition objects 2D position in the vision color image.

Currently two recognizers are implemented:
* `ManualRecognizer`
* `ColorBasedCircleRecognizer`

## `ManualRecognizer`

The manual recognizer does not recognize anything it just displays the image and waits for the user to click on the calibration object position.

## `ColorBasedCircleRecognizer`

This recognizer is parametrized by the circle HSV color and other parameters.

1. RGB -> HSV conversion for easier masking in step 2.
2. Mask objects with the expected color to get only the calibration object.
3. Morphological operations on mask to remove some occluders and non cirlce objects.
4. Blur for better circle detection.
5. Circle detection via Hough transform.
6. Rating of all recognized cirle objects and return the best.
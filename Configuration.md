This is an overview about configuration possibilities that are implemented,
yet. To change a specific value update the `config.json` file found in the
`/resources` directory.

### Logging
* `ConfigFile` (`string`): The path to the logging configuration file.

### GUI
* `ShowDepthImage` (`bool`): Flag to indicate whether to show the depth image
  initially.
* `ShowGrid` (`bool`): Flag to indicate whether to show the grid initially.

### other
* `bMinimalVisionOnly` (`bool`): Flag to indicate whether to show just the image of the kinect

### mock
* `bUseMockImplementation` (`bool`): flag indicating whether the mock
  implementation shall be used

### JacoArm
* `fingers closed X,Y,Z` (`int`): goal values for closing process
* `fingers open X,Y,Z` (`int`): goal values for opening process

### MockArm
* `offset position, rotation, fingers` (`float`): deviation values used to
  simulate inaccuracies of the arm
* `initial position X, Y, Z` (`float`): arm position
* `initial rotation X, Y, Z` (`float`): arm rotation
* `initial fingerpos X, Y, Z` (`float`): finger position

### calibration
* `bUseHardCodedCalibration` (`bool`): Use `HardCodedCalibrator` flag if true, 
  `AutomaticCalibrator` else
* `uiRandomCalibrationPointGeneratorSeed` (`int`): Seed for generating random 
  calibration points

### hardCodedCalibrator
* `matrixFileName` (`string`): Path to the matrix json file

### automaticCalibrator
* `uiCalibrationPointCount` (`int`): Number of calibration point correspondences to successfully recognize to calculate the transformation matrix (The calibration process will proceed until the number is reached)
* `uiCalibrationRotationCount` (`int`): Number of rotations done per calibration point. The angle of each rotation is 360°/(uiCalibrationRotationCount+1).
* `uiMinimumValidPositionsAfterFilteringPercent` (`int`): minimum percentage of
  valid points per calibration position
* `fMaximumFilterEuclideanDistancePointToAverage` (`float`): Points that have a higher distance than this value from the current average recognized position are filtered out.

### recognition
* `bUseManualRecognizer` (`bool`): Use `ManualRecognizer` flag

### colorBasedCircleRecognizer
* `uiRecognitionAttemptCount` (`int`): Number of recognition attempts for each image.
* `iMorphSizeDilatePx` (`int`): The dilation filter size in pixels.
* `iMorphSizeErodePx` (`int`): The erosion filter size in pixels.
* `iGaussianBlurFilterWidthHalf` (`int`): The gaussian blur filter half width in pixels.
* `iInvRatioAccuSize` (`int`): Accumulation size is image_size/iInvRatioAccuSize
* `iMinCircleDistImageHeightPercent` (`int`): The minimum distance between two recognized objects in the same image in percent of the images pixel height.
* `iCannyEdgeThreshold` (`int`): The edge detection threshold.
* `iHoughAccuThreshold` (`int`): The hough accumulation threshold.
* `iMinCircleRadiusImageHeightPercent` (`int`): The minimum radius of recognized objects in percent of the images pixel height.
* `iMaxCircleRadiusImageHeightPercent` (`int`): The maximum radius of recognized objects in percent of the images pixel height.
* `iMinHuePercent` (`int`): The minimum of the hue range of the recognized object (linearized to 0-100).
* `iMaxHuePercent` (`int`): The maximum of the hue range of the recognized object (linearized to 0-100).
* `iMinSatPercent` (`int`): The minimum saturation of the recognized object (linearized to 0-100).
* `iMinValPercent` (`int`): The minimum value of the recognized object (linearized to 0-100).

### grasping 
* `x,y,z-offset` (`int`): values to correct inaccuracy tendencies along the axes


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
* `bUseHardCodedCalibration` (`bool`): use `HardCodedCalibration` flag
* `uiRandomCalibrationPointGeneratorSeed` (`int`): seed for generating random
  calibration points

### hardCodedCalibrator
* `matrixFileName` (`string`): path to the matrix saving file

### automaticCalibrator
* `uiCalibrationPointCount` (`int`): number of calibration points
* `uiCalibrationRotationCount` (`int`): number of calibration rotations
* `uiMinimumValidPositionsAfterFilteringPercent` (`int`): minimum percentage of
  valid points per calibration position
* `fMaximumFilterEuclideanDistancePointToAverage` (`float`): points that have a
  higher distance than this value from average are ignored in the filtering
  process

### recognition
* `bUseManualRecognizer` (`bool`): use `ManualRecognizer` flag

### colorBasedCircleRecognizer
* `uiRecognitionAttemptCount` (`int`): number of recognition attempts
* `iMorphSizeDilatePx` (`int`): 4
* `iMorphSizeErodePx` (`int`): 8
* `iGaussianBlurFilterWidthHalf` (`int`): 8
* `iInvRatioAccuSize` (`int`): 2
* `iMinCircleDistImageHeightPercent` (`int`): 50
* `iCannyEdgeThreshold` (`int`): 100
* `iHoughAccuThreshold` (`int`): 15
* `iMinCircleRadiusImageHeightPercent` (`int`): 1
* `iMaxCircleRadiusImageHeightPercent` (`int`): 25
* `iMinHuePercent` (`int`): 11
* `iMaxHuePercent` (`int`): 15
* `iMinSatPercent` (`int`): 30
* `iMinValPercent` (`int`): 40

### grasping 
* `x,y,z-offset` (`int`): values to correct inaccuracy tendencies along the axes


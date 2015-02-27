This is an overview about configuration possibilities that are implemented yet.
To change a specific value update it in the config.json file found in the /resources folder.

### Logging
* **ConfigFile:** The path to the logging configuration file.

### GUI
* **ShowDepthImage:** Flag to indicate whether to show the depth image initially.
* **ShowGrid:** Flag to indicate whether to show the grid initially.

### other
* **bMinimalVisionOnly:** if set to true, just the image of the kinect is shown

### mock
* **bUseMockImplementation:** bool if the mock implementation shall be used

### JacoArm
* **fingers closed X,Y,Z:** goal values for closing process
* **fingers open X,Y,Z:** goal values for opening process

### MockArm
* **offset position, rotation, fingers:** deviation values used to simulate inaccuracy of the arm
* **initial position X, Y, Z:** self-explaining
* **initial rotation X, Y, Z:** self-explaining
* **initial fingerpos X, Y, Z:** self-explaining

### calibration
* **bUseHardCodedCalibration:** bool for setting HardCodedCalibration on or off
* **uiRandomCalibrationPointGeneratorSeed:** seed for generating random calibration point

### hardCodedCalibrator
* **matrixFileName:** name of the matrix file

### automaticCalibrator
* **uiCalibrationPointCount:** number of calibration points
* **uiCalibrationRotationCount:** number of calibration rotations
* **uiMinimumValidPositionsAfterFilteringPercent:** minimum percentage of valid points per calibration position
* **fMaximumFilterEuclideanDistancePointToAverage:** points that have a higher distance than this value from average are ignored at the filtering process

### recognition
* **bUseManualRecognizer:** bool for enabling the ManualRecognizer

### colorBasedCircleRecognizer
* **uiRecognitionAttemptCount:** number of recognition attempts
* **iMorphSizeDilatePx:** 4
* **iMorphSizeErodePx:** 8
* **iGaussianBlurFilterWidthHalf:** 8
* **iInvRatioAccuSize:** 2
* **iMinCircleDistImageHeightPercent:** 50
* **iCannyEdgeThreshold:** 100
* **iHoughAccuThreshold:** 15
* **iMinCircleRadiusImageHeightPercent:** 1
* **iMaxCircleRadiusImageHeightPercent:** 25
* **iMinHuePercent:** 11
* **iMaxHuePercent:** 15
* **iMinSatPercent:** 30
* **iMinValPercent:** 40

### grasping 
* **x,y,z-offset:** values to correct inaccuracy tendencies
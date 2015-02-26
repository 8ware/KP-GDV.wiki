This is an overview about configuration possibilities that are implemented yet.
To change a specific value update it in the config.json file found in the /resources folder.

### other
bMinimalVisionOnly : 

### mock
bUseMockImplementation : 

### JacoArm
fingers closed X,Y,Z : goal values for the grasping process of the hand
fingers open X,Y,Z : goal values for the opening process of the hand

### MockArm
offset position, rotation, fingers : deviation values used to simulate inaccuracy of arm
initial position X, Y, Z : self-explaining
initial rotation X, Y, Z : self-explaining
initial fingerpos X, Y, Z : self-explaining

### calibration
bUseHardCodedCalibration : bool for setting HardCodedCalibration on or off
uiRandomCalibrationPointGeneratorSeed : seed for generating random calibration point

### hardCodedCalibrator
matrixFileName : name of the matrix file

### automaticCalibrator
uiCalibrationPointCount : number of calibration points
uiCalibrationRotationCount : number of calibration rotations
uiMinimumValidPositionsAfterFilteringPercent : minimum percentage of valid points per calibration position
fMaximumFilterEuclideanDistancePointToAverage : points that have a higher distance than this value from average are ignored at the filtering process

### recognition
bUseManualRecognizer : bool for enabling the ManualRecognizer

### colorBasedCircleRecognizer
uiRecognitionAttemptCount : number of recognition attempts
iMorphSizeDilatePx : 4
iMorphSizeErodePx : 8
iGaussianBlurFilterWidthHalf : 8
iInvRatioAccuSize : 2
iMinCircleDistImageHeightPercent : 50
iCannyEdgeThreshold : 100
iHoughAccuThreshold : 15
iMinCircleRadiusImageHeightPercent : 1
iMaxCircleRadiusImageHeightPercent : 25
iMinHuePercent : 11
iMaxHuePercent : 15
iMinSatPercent : 30
iMinValPercent : 40

### grasping 
x,y,z-offset : values to correct inaccuracy tendencies (tests have shown x=0,y=0,z=30 are good values)
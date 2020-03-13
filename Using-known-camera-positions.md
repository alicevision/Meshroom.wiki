WIP (experimental feature)

**modifying existing cameras.sfm file**

1) Compute the default pipeline with a set of images to the SFM node.
2) Open the SFM node folder
3) Inspect the cameras.sfm file (you can compare it to the cameraInit.sfm to see what lines need to be added with your known camera positions.) Create a new cameras.sfm file with your known camera data in a new folder somewhere.

When creating your own sfm file, remove

`"featuresFolders":... and "matchesFolders":

also set "locked": "0" to "locked": "1"

Create a new cameras.sfm file with your known camera data in a new folder somewhere.

remove the input connection for the SfM node and paste the path to your new sfm file.

in the SfM node settings, activate "Lock Scene Previously reconstructed" and "Force Lock of all Intrinsic camera.."

(It should also be possible to set matchFromKnownCameraPoses attribute to True in the FeatureMatching node, but you need to build meshroom from source to get this fix https://github.com/alicevision/AliceVision/pull/748 )

References:
#399, #740, #453, #475, #300, #787, #788, #747, #807, #, #721, #725, #829

(Note: pose and rotation values may change from the 16+ digits after the decimal point)
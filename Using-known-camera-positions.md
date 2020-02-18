WIP !!!!

**Method A - modifying existing cameraInit.sfm**

1) Compute the default pipeline with a set of images to the SFM node.
2) Open thw SFM node folder
3) Inspect the cameras.sfm file (you can compare it to the cameraInit.sfm to see what lines need to be added with your known camera positions. Create a new cameraInit.sfm file with your known camera data.
4) Create a new project, import your images and run the CameraInit node only.
5) Replace the cameraInit.sfm file with your own file
6) Now change the pipeline as follows:

![knowncamera](https://user-images.githubusercontent.com/8138537/74738952-2df74180-5258-11ea-9416-9496cae4f281.JPG)

**Method B - provide a path to your sfm file in the SFM node**

1) change the pipeline as follows:

![knowncamera2](https://user-images.githubusercontent.com/8138537/74739570-68151300-5259-11ea-88ba-92dbe30605dc.JPG)

2) set the node INPUT for the sfm node to your sfm file with known camera positions


References:
#399, #740, #453, #475, #300

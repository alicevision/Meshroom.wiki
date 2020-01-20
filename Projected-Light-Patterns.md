Using _Structured Light / Projected Light Patterns_ can drastically improve the quality of the reconstruction (especially for featureless or single coloured surfaces).

Use projectors or other light sources to produce patterns on your object of interest.
Capture two images from each perspective. One with the pattern, one without for texturing.
Use a tripod or camera rig, as both images need to be in the same position.
Do not change / move the light pattern or the object of interest while capturing.

Place the two image sets in different folders and rename the files so both corresponding images have the same file name.
Here are some [sample datasets](http://www.pi3dscan.com/index.php/download/category/sample-scan-files)

Import the images with the light patterns in Meshroom. Set the image dataset _without_ the light patterns in the PrepareDenseScene node (_Images Folders_ (+) ). 

![im1](https://user-images.githubusercontent.com/8138537/72688055-136c6400-3b04-11ea-9e5c-e6dfba01cdf8.JPG)

Now you can start the reconstruction. 
(The images with patterns will be used for the reconstruction. For texturing the images set in the PrepareDenseScene node (Images Folders) will be used.)

Summary:
![anl](https://user-images.githubusercontent.com/8138537/72749885-8b499580-3bbb-11ea-990d-3838597d07e9.jpg)


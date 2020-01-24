Using _Structured Light / Projected Light Patterns_ can drastically improve the quality of the reconstruction (especially for featureless or single coloured surfaces).

Use projectors or other light sources to produce patterns on your object of interest.
Capture two images from each perspective. One with the pattern, one without for texturing.
Use a tripod or camera rig, as both images need to be in the same position.
Do not change / move the light pattern or the object of interest while capturing.

Place the two image sets in different folders and rename the files so both corresponding images have the same file name.
Here are some [sample datasets](http://www.pi3dscan.com/index.php/download/category/sample-scan-files). The following example is based on 19 images of the "[dog](http://www.pi3dscan.com/index.php/download/item/example-model-dog)" dataset.

Import the images with the light patterns in Meshroom. 
Duplicate the PrepareDenseScene node and connect the outputUndistorted (or output when using MR2019.1) to the Texturing ImageFolder input. Set the image dataset _without_ the light patterns in the new PrepareDenseScene node (_Images Folders_ (+) ). 

![gra](https://user-images.githubusercontent.com/8138537/73061432-752d2500-3e9a-11ea-8fc2-2b824df45d71.JPG)

![scr](https://user-images.githubusercontent.com/8138537/73061434-752d2500-3e9a-11ea-8bd4-ccf218a5f4b2.JPG)

Now you can start the reconstruction. 
(The images with patterns will be used for the reconstruction. For texturing the images set in the PrepareDenseScene node (Images Folders) will be used.)

Example:

Without light pattern:
![wo](https://user-images.githubusercontent.com/8138537/73061429-74948e80-3e9a-11ea-9635-de91706589a8.JPG)

With light pattern:
![wp](https://user-images.githubusercontent.com/8138537/73061430-74948e80-3e9a-11ea-980b-17a8e573f6c5.JPG)


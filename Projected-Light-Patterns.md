Using _Structured Light / Projected Light Patterns_ can drastically improve the quality of the reconstruction (especially for featureless or single coloured surfaces).

Use projectors or other light sources to produce patterns on your object of interest.
Capture two images from each perspective. One with the pattern, one without for texturing.
Use a tripod or camera rig, as both images need to be in the same position.
Do not change / move the light pattern or the object of interest while capturing.

Place the two image sets in different folders and rename the files so both corresponding images have the same file name.
Here are some [sample datasets](http://www.pi3dscan.com/index.php/download/category/sample-scan-files)

Import the images with the light patterns in Meshroom. 
Duplicate the PrepareDenseScene node and connect the output to the Texturing ImageFolder input. Set the image dataset _without_ the light patterns in the new PrepareDenseScene node (_Images Folders_ (+) ). 

![image](https://user-images.githubusercontent.com/8138537/72788125-88898780-3c31-11ea-93c6-840413461a55.png)

Now you can start the reconstruction. 
(The images with patterns will be used for the reconstruction. For texturing the images set in the PrepareDenseScene node (Images Folders) will be used.)



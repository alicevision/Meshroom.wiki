Using _Projected Light Patterns_ can drastically improve the quality of the reconstruction (especially for featureless or single coloured surfaces).

(The following examples are based on 19 images of the "[dog](http://www.pi3dscan.com/index.php/download/item/example-model-dog)" dataset.)

![comp](https://user-images.githubusercontent.com/8138537/73062331-6fd0da00-3e9c-11ea-9d8b-a93cc826aed1.jpg)

Use projectors or other light sources to produce patterns on your object of interest.
It is possible to use different kinds of patterns. Random noise patters are recommended.
(Read "[Evaluating Feature Extraction Methods with Synthetic Noise Patterns for Image-Based Modelling of Texture-Less Objects](https://mdpi-res.com/d_attachment/remotesensing/remotesensing-12-03886/article_deploy/remotesensing-12-03886.pdf)" for details.)

![pat](https://user-images.githubusercontent.com/8138537/73062545-f71e4d80-3e9c-11ea-97ea-6914443cdbd7.JPG)

Capture two images from each perspective. One with the pattern, one without pattern for texturing.
Use a tripod or camera rig, as _both images need to be in the same position_.
Do not change / move the light pattern or the object of interest while capturing.
If this is not possible for you, take a look at [Using-separate-set-of-pictures-for-texturing](https://github.com/alicevision/Meshroom/wiki/Using-separate-set-of-pictures-for-texturing).

Place the two image sets in different folders and rename the image files so **corresponding images have the same file name**.

For testing, the [sample datasets](http://www.pi3dscan.com/index.php/download/category/sample-scan-files) by _pi3dscan_ or the dataset ["American Rodeo Cowboy"](https://www.dropbox.com/sh/rbegeqgihpp6xwj/AAAWZFLvBCG5PlPIk059vVJpa?dl=0) provided by Meshroom user _hargrovecompany_ can be used. 

Import the images with the projected light patterns in Meshroom. 
Duplicate the PrepareDenseScene node and connect the output to the Texturing ImageFolder input. Set the image dataset _without_ the light patterns in the new PrepareDenseScene node (_Images Folders_ (+) ). 

![gra](https://user-images.githubusercontent.com/8138537/73061432-752d2500-3e9a-11ea-8fc2-2b824df45d71.JPG)

![scr](https://user-images.githubusercontent.com/8138537/73061727-1e741b00-3e9b-11ea-87a8-8631c6ba6622.JPG)

Now you can start the reconstruction. 
(The images with patterns will be used for the reconstruction. For texturing the images set in the PrepareDenseScene node (Images Folders) will be used.)

**Note:** The same workflow could also be used when taking polarised and unpolarized photos. See [763#issuecomment-583904068](https://github.com/alicevision/meshroom/issues/763#issuecomment-583904068) for a detailed comparison.

Using polarized photos, with unpolarized photos used for texturing with a new PrepareDenseScene node:
![combined2](https://user-images.githubusercontent.com/49287303/74112096-bd825d80-4b91-11ea-9483-2a3532c369c5.jpg)
Image provided [tpieco](https://github.com/tpieco)

Great advice on the topic can be found here: https://www.reddit.com/r/photogrammetry/comments/n9jlf5/questions_on_using_polarizing_filters/
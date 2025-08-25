(Note: This is a pre-release article. More details and Images will be added within the next days)

This is a short overview of some amazing new features of the Meshroom 2025.1 Release.<br>
_It is a huge release with 330 implemented changes in Meshroom and 253 in AliceVision._<br>
You will be able to read the full release notes (here AliceVision) and (here Meshroom)

There are many User Interface updates throughout Meshroom.<br>
Please indulge us, as some features are not yet fully refined.<br>
<br>You can filter for known issues using this [link](https://github.com/alicevision/Meshroom/issues?q=state%3Aopen%20label%3A%222025.1%22) <br>
Feel free to create a [Feature Request (New Issue)](https://github.com/alicevision/Meshroom/issues).

# System requirements

For use of external plugins, the system requirements of the embedded projects apply:

- https://github.com/meshroomHub/mrDepthEstimation (using https://github.com/microsoft/MoGe and https://github.com/DepthAnything/Video-Depth-Anything)
- https://github.com/meshroomHub/mrSegmentation (using [Recognize Anything Plus Model (RAM++)](https://github.com/xinyu1205/recognize-anything?tab=readme-ov-file#toolbox-checkpoints), [Grouding DINO](https://github.com/IDEA-Research/GroundingDINO?tab=readme-ov-file#hammer_and_wrench-install), [Segment Anything Model (SAM)](https://github.com/facebookresearch/segment-anything?tab=readme-ov-file#segment-anything) )
- https://github.com/meshroomHub/mrGSplat (using https://github.com/nerfstudio-project/gsplat)
- https://github.com/meshroomHub/mrDebluring (using https://kaist-viclab.github.io/fmanet-site/)

Note: mrSegmentation is currently the only plugin shipped with Meshroom


# UI updates and changes

When you start the new release, you will notice the new project page:

<img width="526" height="322" alt="grafik" src="https://github.com/user-attachments/assets/65d944af-2515-4152-af93-e5f9c031184f" />

From here you will be able to start Meshroom with your preferred Pipeline template or open existing Projects.

You can choose from 24 different Pipeline Templates, start from scratch or upgrade an existing project.

The main Meshroom application will look familiar to you, but there are noticeable changes.

<img width="1341" height="785" alt="grafik" src="https://github.com/user-attachments/assets/41050171-9857-490b-b6bd-668ef44b3525" />



The menu has more entries, allowing to manage projects and templates, clearing images or starting/stopping the graph computation.
You still have the option to start/stop the graph computation with a single button, but it is less prominent than before in the upper middle of the screen.

The Image Viewer now has a sequence player, which is useful for preview.

The 3D Viewer now has a light controller, which can be used to change lightning in the 3D scene.

You will also notice a new tab next to the Graph Editor and Task Manager called "Script Editor". <br>
It is part of the new Plugin System.

# The new Plugin System [experimental]
A reason, why this release took this much time, was the internal restructuring of Meshroom to make it a more versatile
node-based visual programming toolbox that allows to easily implement custom nodes.<br>
This required some untangling of Meshroom and AliceVision. <br>
Meshroom is still bundled with AliceVision, but it is now easier than ever to add your own nodes or support for custom code/AI/ML models and software.

_Note: Currently you will need a Developer Version of Meshroom to test the new Plugins on Meshroom Hub._

We're excited to introduce new experimental Machine Learning plugins available on [github.com/meshroomHub](http://github.com/meshroomHub). These plugins showcase the future of Meshroom workflows, though they currently require some development expertise (cloning repositories, installing dependencies, and configuring Python environments) and cannot be installed through the user interface yet.

- mrGSplat: Gaussian Splat optimization and rendering
- mrDepthEstimation: Monocular depth inference
- mrDenseMotion: Optical flow estimation
- mrRoma: Dense deep feature matching
- mrIntrinsicImageDecomposition: Albedo, normals, and material extraction
- mrDeblurring: Video deblurring
- mrGeolocation: GPS extraction and geographic models download

As you can see, it is not possible to bundle all features that are available as Plugins in the main Meshroom release due to the many dependencies and file size.<br>
With the Plugin system you will be able to only install the functionality you need.<br>

The new AI generated documentation will be of huge help https://deepwiki.com/alicevision/Meshroom to easily create your own nodes for Meshroom.

# Photogrammetry

First tests showed that the computation time of the default pipeline did not change much. It can be compared to the 2023 release.<br>
However the quality of the reconstruction improved, especially if you use the new segmentation node to generate masks.
In one case, DepthMap computation time was reduced from 15 minutes to 5 minutes by using the new masking/segmentation feature.
The speed up is possible, because areas we don´t need anyway will not be calculated.
It also drastically improved the final model completeness and quality.
<img width="1523" height="257" alt="grafik" src="https://github.com/user-attachments/assets/e2f2ed5d-9fc1-4b69-a9a1-706d811dc9c2" />
View on Sketchfab: [2023.2](https://skfb.ly/pApVQ), [2025.1 Draft Meshing](https://sketchfab.com/3d-models/chinese-stone-pillar-draft-meshing-fdd45b3f59f9405ea30ac1081730fd6c), [Default Photogrammetry Pipeline with Depth reconstruction](https://skfb.ly/pApTV)

# Object Reconstruction & Segmentation

<img width="484" height="274" alt="grafik" src="https://github.com/user-attachments/assets/38f800e2-fccd-43df-aec7-c38084fcf5e7" />

[View on Sketchfab](https://skfb.ly/pA7n9)

It is now possible to perform targeted reconstruction with automatic object segmentation.<br>
The ImageDetectionPrompt and ImageSegmentationBox nodes generate bounded boxes corresponding to the input text prompt.<br>
The Segment Anything model is used to generate a binary mask. This will vastly improve the results of turntable reconstructions or object reconstruction that requires merging two sides.<br>
The segmentation model is bundled with Meshroom and allows for convenient mask generation and you have the option to choose between cpu and gpu.
Once the Mask has been fed into the PrepareDenseScene node and executed, it is possible to double click o the node to preview the images with masks applied.

There are three modes:
- Object Reconstruction:<br>
New ImageDetectionPrompt and ImageSegmentationBox nodes are added to the default pipeline, parallel to the Sfm related nodes. This is done in parallel, so the surrounding can be used if needed. Image segmentation can than be used to focus on the object of interest.
<img width="1100" height="208" alt="grafik" src="https://github.com/user-attachments/assets/db587a5e-1915-4d8b-8b6c-7fe18366739a" />

- Object Reconstruction Turn Table:<br>
ImageDetectionPrompt and ImageSegmentationBox are inserted into the default photogrammetry pipeline prior FeatureExtraction. This is done to remove the static background that otherwise would cause trouble with the reconstruction.
<img width="1429" height="153" alt="grafik" src="https://github.com/user-attachments/assets/1163f62a-188d-4ff9-a1cc-3abd166636bc" />
<br>Turn table image and segmented image:<br>
<img width="628" height="359.5" alt="grafik" src="https://github.com/user-attachments/assets/f72c13a9-970d-4c75-b2f1-9135824dbc43" />


- Object Reconstruction Two Sides:<br>
A more complex pipeline having two Object Reconstruction pipelines, one for each side and a step to merge both.
<img width="1157" height="379" alt="grafik" src="https://github.com/user-attachments/assets/f1f2cbb1-c4e9-4108-94ca-67075d8949b8" /> <br>
To add images from Side A, add them to Image Viewer group 1 <br>
<img width="260" height="154" alt="grafik" src="https://github.com/user-attachments/assets/af6843e7-0731-40bc-88a2-fed957b00d1b" /> <br>
To add images from Side B, add them to Image Viewer group 2 <br>
To merge reconstruct two sides, we have two reconstruction pipelines with background removal using masks generated by image segmentation.
The masked out parts are matched to each other and the two individual reconstructed sides are merged. After the SfM the steps finish with default depth reconstruction.






# RTI and Multiview Photometric Stereo

The capabilities of Meshroom for Reflectance Transformation Imaging (RTI) has been improved by adding an interactive visualization of albedo and normal maps with real-time lighting control to the Viewer. What is unique is the new MultiView Photometric Stereo pipeline that allows to reconstruct advanced surface detail with multiple light sources for each viewpoint.<br>
For best results a [ScanRig](https://github.com/alicevision/ScanRig) or a LightDome (TBA) is recommended to fully utilise this capability. Manually moving the light source is also possible.<br>
_There currently is no other free open source software solutions with _ready to use Multiview Photometric Stereo capability_ on the market._

<img width="784" height="608" alt="grafik" src="https://github.com/user-attachments/assets/8a8092b8-5f91-42b4-8f7f-a4ba312e4485" />


<img width="784" height="24" alt="250147770-4b2f9a3c-a2b2-4c70-a3a0-21859e4dbb83" src="https://github.com/user-attachments/assets/4599c52c-f17b-4e80-aacd-73d366b0427e" />


## Photometric Stereo (RTI)

Please check out the tutorials on how to capture images:<br>
[Introduction to Reflectance Transformation Imaging (RTI) ->YT](https://www.youtube.com/watch?v=W-T5Sqp5C0U)<br>
[Reflectance Transformation Imaging: Dataset Capturing with Highlight RTI ->YT](https://www.youtube.com/watch?v=ZfSWWfMqIQM)

Before starting, add the prefix **ps_** the folder with your images, otherwise the Photometric Stereo node will not be able to process the images and throw the "[warning] No images shared the same pose ID. Input images need to be located in a folder that starts with 'ps_' to be grouped together using their pose ID. The photometric stereo cannot run otherwise.".

Add the images to the Photometric Stereo graph.

You can try "Automatic Sphere Detection", however if you get the "[warning] Mismatch between the number of images and the number of light intensities (% images, % light intensities). This might happen when no sphere was detected for an image in the list, and thus light was not calibrated for it." you need to manually set the Sphere.<br>

<img width="515" height="880" alt="grafik" src="https://github.com/user-attachments/assets/cfbaff44-fb00-4126-8828-147cae00b89d" />

Once computation is complete, multiple results can be shown in the Image Viewer:<br>
<img width="709" height="306" alt="grafik" src="https://github.com/user-attachments/assets/bfad7031-dcfd-4018-9f88-9e9aa8b56cc3" />



Image Gallery, Albedo Maps, Normal Maps World, Normal Maps Camera (false colors), Normal Maps Camera
<img width="1318" height="242" alt="grafik" src="https://github.com/user-attachments/assets/b05fa287-827a-483f-9d2d-1dbf978068ea" />


Note: While the "Display Phong Lighting: Photometric Stereo" is active, the other view modes cannot be used<br> 
<img width="991" height="620" alt="grafik" src="https://github.com/user-attachments/assets/4c6459df-f13b-46fc-98eb-f7d6d9aca769" />

Now we can change the lighting:
<img width="800" height="499" alt="grafik" src="https://github.com/user-attachments/assets/752c9fb8-91b3-4510-998d-6812f0ecf3f3" />

## MultiView Photometric Stereo

We now have a graph template to run Photometric Stereo on multiple views.
<img width="1374" height="457" alt="grafik" src="https://github.com/user-attachments/assets/9786aad9-e543-4de4-be0f-95753b026b8b" />

The folder also has to start with **ps_** additionally, the image set without changing light conditions must have "ambient" in the file name. Those files will be used for SfM. The SfM Filter node separates the images and passes them on to the SfM or Photometric nodes.
<img width="496" height="241" alt="grafik" src="https://github.com/user-attachments/assets/5527be76-d9e9-4119-9e30-18a85c4e81bb" />


The final model can then be relit: 

![E6CA087A-7121-4914-AC30-37AD3B2B216D](https://github.com/user-attachments/assets/2fc327eb-c9c4-4fef-aa94-ba583f69fbf4)




# Point cloud and LIDAR

There is first experimental support for point clouds and (E57, pc.ply) and meshing capabilities, allowing to add Lidar Scans to the mix.

# Blender preview

The ScenePreview node uses Blender to visualize a 3D model from a given set of cameras. The cameras must be a SfMData file in JSON format. For the 3D model it supports both point clouds in Alembic format and meshes in OBJ format. One frame per viewpoint will be rendered, and the undistorted views can optionally be used as background.

# Survey point injection

Inject survey points (3D world coordinates + 2D coordinates in a given frame) using a json file generated from 3D equalizer.
Add survey points to sfmData and use survey points to constraint the pose estimation in the bundle adjustement.

# Graph Editor - Selecting Nodes

<img width="762" height="269" alt="grafik" src="https://github.com/user-attachments/assets/3de94b35-0730-482e-b4ef-aea31689aa33" />
Shift+dragging the mouse will open a selection area
CTR+Click can select/deselect nodes

Node Attributes can now be reduced:
<img width="497" height="301" alt="grafik" src="https://github.com/user-attachments/assets/4ef94553-372d-4ad9-afe5-f3b8e27c8d4a" />

A search for attributes is also available:
<img width="497" height="277" alt="grafik" src="https://github.com/user-attachments/assets/326b6121-7d84-4339-8c5a-94886e1fb32d" />



----

...more to come


Note:
The "Live Reconstruction" feature has been removed from the 2025.1 release.
1. [New Photometric Stereo nodes](https://github.com/alicevision/Meshroom/wiki/New-Features-in-Meshroom-2023.2#1-New-Photometric-Stereo-nodes) 
2. [New Camera Tracking Pipeline](https://github.com/alicevision/Meshroom/wiki/New-Features-in-Meshroom-2023.2#2-New-Camera-Tracking-Pipeline)
3. [New UI feature : Display an icon on nodes that have viewable outputs](https://github.com/alicevision/Meshroom/wiki/New-Features-in-Meshroom-2023.2#3-New-UI-feature)

## 1. New Photometric Stereo nodes

There is a new Photometric Stereo pipeline where the depth map is obtained with several photographs taken from the same viewpoint, but under different lighting conditions - unlike the geometric approach, which uses a geometric model to derive depth information from the parallax available between acquisitions made from different viewpoints.
For the current version, the inputs are the captured images with the direction and the intensity of the lights, and the outputs are the normal maps and the albedo.
The light direction and intensity are provided with light balls - that need to be integrated in the shooting set. These light balls are  then automatically detected in Meshroom with Machine Learning technique.

<img width="1396" alt="meshroom_PS1" src="https://github.com/alicevision/Meshroom/assets/1528446/206c7024-d70b-49c0-90a3-9294a18b6390">
<img width="1840" alt="meshroom_PS2" src="https://github.com/alicevision/Meshroom/assets/1528446/4b2f9a3c-a2b2-4c70-a3a0-21859e4dbb83">

Input images need to be located in a folder that starts with ‘ps_’ to be grouped together using their pose ID. The photometric stereo cannot run otherwise. A sample dataset can be found here https://github.com/alicevision/dataset_photometricStereo

![grafik](https://github.com/alicevision/Meshroom/assets/8138537/e8080d4c-c4ec-4645-bc61-4fd44b719c5b)

It is possible to use the <- and -> arrows in the node settings to position the circle on the sphere.


## 2. New Camera Tracking Pipeline

We introduced a new camera tracking pipeline with distortion calibration (calculated with checkerboard detection), keyframes selection to separate tracking into 2 reconstruction phases (increase robustness) and scene geometry estimation with exports and preview.
This new pipeline can take advantage of a pre-existing photogrammetry of the shooting set.

The pipeline now has three CameraInit nodes, labelled as follows:

- "InitPhotogrammetry", which is meant to be set with the images for the photogrammetry.
- "InitLensGrid", which should be provided with the checkerboard (if it exists) for the distortion calibration. If no calibration grid is available, then the group of nodes (or the connection to ApplyCalibration) can be removed.
- "InitShot", which is meant to be set with the images for the tracking.


<img width="1919" alt="meshroom_CamTrack" src="https://github.com/alicevision/Meshroom/assets/1528446/61870989-1231-4892-98a3-47cc3eed19bc">


## 3. New UI feature

![grafik](https://github.com/alicevision/Meshroom/assets/8138537/23f44eab-82e1-4258-ba06-79947bb8b8eb)

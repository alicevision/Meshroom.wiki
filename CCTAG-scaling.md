Good reference: http://www.archeo3d.net/?page_id=3693 (FR)

CCTAGs can be used to scale a model (Introduced in Meshroom Version 2020)

**Notes on CCTAG Markers:** 
- cctag3 markers https://github.com/alicevision/CCTag/tree/develop/markersToPrint
  note that cctag ids go from 0-31 https://github.com/alicevision/CCTag/issues/141 so 00001.pdf = cctag id 0
- generated CCTAG3 markers with cross and id can be downloaded here if you are not familiar with python[cctag3-id-cross.zip](https://github.com/alicevision/meshroom/files/5588334/cctag3-id-cross.zip)
- cctag generator https://github.com/alicevision/CCTag/tree/develop/markersToPrint/generators
- cctag usage https://cctag.readthedocs.io/en/latest/markers/markers.html


**CCTAG scaling**
- Place _two_ markers in your scene and capture the dataset (you should know the two marker IDs, as they can not be shown in the GUI at the moment)
Measure the distance between the to Marker centre points. (Best use a distance of 10, 20,..., 100, ... mm)

- Enable the DescriberType "CCTAG (3)" in _FeatureExtraction_ (Do not disable SIFT here, it is still required)

- Add the _SfMTranform_ node:

![sfmt1](https://user-images.githubusercontent.com/8138537/97085291-ec0b7000-161c-11eb-99c4-97d25064c1ba.JPG)

**OR**

![sfmt2](https://user-images.githubusercontent.com/8138537/97085292-eca40680-161c-11eb-8961-12c02cd5c065.JPG)


- In _SfMTranform_ only select cctag3

- As _Transformation Method_ select _from_markers_ and add two markers. Insert the two marker IDs.

- Let´s assume the distance between _Marker0_ and _Marker1_ is 100mm.
  To scale the Model to this known size, set the _Marker1_ x-coord to 1 (1 -> 100mm) and the _Additional Scale_ to 1. (100*1).
  (The Coord. scale is 100mm per unit. In addition with the _Additional Scale_  (multiplicand) other distances can be set).
  The origin of the coordinate system is set in the centre of the first Marker.

![cctag](https://user-images.githubusercontent.com/8138537/96728148-1a3a4700-13b4-11eb-9caf-a1e4645a23d9.JPG)



- To apply the correct model orientation use a new _SfMTranform_ node with _Transformation Method_ [manual transformation](https://github.com/alicevision/meshroom/issues/256#issuecomment-709983331) or _Transformation Method_ "From_Single_Camera".

- CCTAGs can also be used to align two models using the SFMAlignment node


---
https://groups.google.com/forum/#!topic/alicevision/t4kcSceAFD4
Similar to https://github.com/alicevision/meshroom/issues/1135

---

**Using multiple markers for scaling and orientation**

It is possible to use multiple markers for orientation and scaling. This is for advanced users.
Before you try this, make sure the reconstruction works with the default graph. Then enable CCTAG3 on all required nodes:
CCTAG describer in FeatureExtration, FeatureMatching, StructureFromMotion and SFMTransform. Check in the Feature viewer that enough CCTAG markers are detected. You may need to set FeatureExtraction to High or Ultra in difficult scenes.

At the moment it is not possible to display the marker ID in the Meshroom GUI.
It is recommended to print markers with centre point and id or manually add the marker id on the paper as reference.

For the scaling and orientation to work, the CCTAG markers need to be positioned in a known distance.

Example for four markers on a paper sheet, placed in a square, clockwise, with object of interest in the middle:

cctag3: id0, id1, id2, id3, placed in a square with an equal distance of 200mm (set the scaling factor to 2)

In the FromMarker settings you now set the XYZ coordinates for the markers. Since the markers are placed on a flat paper, placed on a desk, **the workplane is the XZ plane**, therefore Y=0

clockwise (id0-3)

id0 -> X1 Y0 Z1

id1 -> X-1 Y0 Z1

id2 -> X-1 Y0 Z-1

id3 -> X1 Y0 Z-1

(3D viewer axis: x=red y=green z=blue line=positive direction)

![cct](https://user-images.githubusercontent.com/8138537/104478342-74693380-55c2-11eb-9838-ffd60d5e965d.jpg)


This will place the object in the middle of the area surrounded by the four cctags in the centre of the coordinate system.

![cctag222](https://user-images.githubusercontent.com/8138537/99889290-e7ee6480-2c53-11eb-92b0-8ca3b25c652d.JPG)


---------
**Improve CCTAG detection**

As the CCTag encodes a unique ID, avoid the geometric validation on the FeatureMatching by using a different FeatureMatching node to perform the matching of the CCTags on which you could disable the geometric validation.
Then connect the output of the 2 FeatureMatching nodes (one with CCTag and the other one with SIFT&AKAZE) on the input of the StructureFromMotion node. (https://groups.google.com/g/alicevision/c/t4kcSceAFD4)

![cctag44](https://user-images.githubusercontent.com/8138537/100210775-a851a200-2f0b-11eb-9802-48a5a8a3825c.jpg)
![grafik](https://user-images.githubusercontent.com/8138537/234966360-2ffcf792-279f-4076-bbc8-1009f611ccee.png)

(Create a new node or duplicate the existing node, note: if you duplicate the existing node, you have to detach the describer types connection to ba able to change the settings)

Here you can find the advanced settings for geometric validation (Geometric filter type: no_filtering):
![grafik](https://github.com/alicevision/Meshroom/assets/8138537/cb66b243-6867-43ae-8191-250495cc4f1a)


--------

With MR2023 it is now possible to debug the markers detected in the scene by writing all marker numbers and their relative distance to each other into the node log of the SMDistance node:
![grafik](https://user-images.githubusercontent.com/8138537/234114967-f610c472-fcd2-4c87-a3eb-5a92e0528868.png)

So in combination this is good for testing the scaling process:
![grafik](https://user-images.githubusercontent.com/8138537/234116473-cb87f8be-822e-4355-a649-ea932727dc10.png)

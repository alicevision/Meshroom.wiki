CCTAGs can now be used to scale a model. (MR v.2020)

**Notes on CCTAG Markers:** 
- cctag 3 markers https://github.com/alicevision/CCTag/tree/develop/markersToPrint
  note that cctag ids go from 0-31 https://github.com/alicevision/CCTag/issues/141 so 00001.pdf = cctag id 0
- cctag generator https://github.com/alicevision/CCTag/tree/develop/markersToPrint/generators
- cctag usage https://cctag.readthedocs.io/en/doc-first/markers/markers.html


**CCTAG scaling**
- Place two markers in your scene and capture the dataset (you should know the two marker IDs, as they can not be shown in the GUI at the moment)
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
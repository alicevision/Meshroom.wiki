CCTAGs can now be used to scale a model. (MR v.2020)

- Place two markers in your scene and capture the dataset (you should know the two marker IDs, as they can not be shown in the GUI at the moment)
Measure the distance between the to Marker centre points. (Best use a distance of 10, 20,..., 100, ... mm)

- Add the _SfMTranform_ node to the SFM output

- In _SfMTranform_ only select cctag3

- As _Transformation Method_ select _from_markers_ and add two markers. Insert the two marker IDs.

- Let´s assume the distance between _Marker0_ and _Marker1_ is 100mm.
  To scale the Model to this known size, set the _Marker1_ x-coord to 1 (1 -> 100mm) and the _Additional Scale_ to 1. (100*1).
  (The Coord. scale is 100mm per unit. In addition with the _Additional Scale_  (multiplicand) other distances can be set).
  The origin of the coordinate system is set in the centre of the first Marker.

![cctag](https://user-images.githubusercontent.com/8138537/96728148-1a3a4700-13b4-11eb-9caf-a1e4645a23d9.JPG)



- To apply the correct model orientation use a new _SfMTranform_ node with _Transformation Method_ [manual transformation](https://github.com/alicevision/meshroom/issues/256#issuecomment-709983331) or _Transformation Method_ "From_Single_Camera".

- CCTAGs can also be used to align two models using the SFMAlignment node

- Don´t forget to enable the DescriberType "CCTAG" in FeatureExtraction

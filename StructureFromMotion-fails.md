StructureFromMotion fails because not enough features were extracted from the image dataset.
To get more features:

- add AKAZE as DescriberType on FeatureExtraction, FeatureMatching and StructureFromMotion nodes
- DescriberPreset to High or Ultra in FeatureExtraction


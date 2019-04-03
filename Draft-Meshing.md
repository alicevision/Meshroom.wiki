As of version 2019.1.0 of meshroom, it is possible to do a reconstruction without using the depthmap (depthmap requires CUDA). It is much faster than depth map but the resulting mesh is low quality, so it is still recommended that the depthmap is used to generate the mesh if possible. This can be done using the following node configuration: ![image](https://user-images.githubusercontent.com/32775248/53656054-e55f0680-3c49-11e9-890b-e2a78305153e.PNG)

You should use the HIGH preset on the FeatureExtraction node to get enough density for the Meshing.

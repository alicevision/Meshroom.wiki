As of version 2019.1.0 of meshroom, it is possible to do a reconstruction without using the Depthmap node and thus without the need to use a Nvidia graphic card ([depthmap requires CUDA](https://github.com/alicevision/meshroom/wiki/Error:-This-program-needs-a-CUDA-Enabled-GPU)). It is much faster than depth map but the resulting mesh is low quality, so it is still recommended that the depthmap is used to generate the mesh if possible. 

To set up the node sequence for draft meshing do the following:
1. Delete the nodes `PrepareDenseScene`, `Depthmap` and `DepthmapFilter`
2. Connect `output` from `StructureFromMotion` to `input` on `Meshing`
3. Press the Auto-Layout button (located in the bottom left)

This is the resulting node sequence:

![](https://user-images.githubusercontent.com/32775248/63215416-eb747100-c11d-11e9-8f0b-62b673d284cd.png)

**You should use the HIGH preset on the FeatureExtraction node to get enough density for the Meshing.** See [Reconstruction-parameters](https://github.com/alicevision/meshroom/wiki/Reconstruction-parameters)

**Quality comparison:**

[Monstree dataset](https://github.com/alicevision/dataset_monstree)  
Default reconstruction = with DepthMap  
![mesh](https://user-images.githubusercontent.com/8138537/99301114-c2292000-284d-11eb-9377-2ee6637bc0fa.jpg)

Check draft reconstruction with the [41 images dataset](https://github.com/alicevision/dataset_monstree/tree/master/full) : https://skfb.ly/6YsKH  
If you have only a few images, not selecting AKAZE in the SFM node _can_ increase the point cloud density. Adjust Describer Preset in FeatureExtraction if necessary.


Update: The default draft meshing with the new 2021 release will give a more complete mode:

![draft21](https://user-images.githubusercontent.com/8138537/109703056-52893780-7b95-11eb-8e7a-633b9be621b9.jpg)

Note that enabling Akaze may lead to a worse result in this version with default settings (see https://github.com/alicevision/meshroom/issues/1314)

If that is the case, disconnect the Describer Type node connection between FeatureMatching and StructureFromMotion
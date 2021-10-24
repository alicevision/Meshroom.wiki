**Export sparse Pointcloud from StructureFromMotion node**

SfMData: sfm.abc

In the StructureFromMotion node setting you can change the _Inter File Extension_ to .ply (prior executing the node).

![1](https://user-images.githubusercontent.com/8138537/138589912-550d9708-34fd-437f-8e7b-ccb8a3f656fc.JPG)

To convert an existing sfm.abc (created by the StructutureFromMoion node by default) use the ConvertSfMFormat node.
![2](https://user-images.githubusercontent.com/8138537/138589913-e22112a9-0e0f-4a33-b72c-0f480e76a2df.JPG)





**Export Dense Pointcloud from the Meshing node**

To get a coloured pointcloud, select the option in the node menu.
![exportpcl1](https://user-images.githubusercontent.com/8138537/112762740-a60a6c00-9001-11eb-868e-2657034002b0.JPG)
To get the dense point cloud, open the Meshing node folder . You can drag and drop _densePointCloud.abc_ in the 3d viewer to view it.

**To convert the .abc file to another format (ply), add a new ConvertSfMFormat node (screenshot below).**

_unknown_ is required here to export the dense poincloud

![exportpcl2](https://user-images.githubusercontent.com/8138537/112762741-a73b9900-9001-11eb-88ee-2398b02e9ccc.JPG)

_By default all Views, Intrinsics, Extrinsics, Structures and Observations are included in the output. You can deselect the elements you do not need._ To get the point cloud only:
![scs](https://user-images.githubusercontent.com/8138537/128892509-4601b065-c990-47c0-bff7-f0680003a1aa.JPG)



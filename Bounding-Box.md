This feature is now available with the 2020 release. It can be used to crop the mesh.

0) You may want to apply the correct [model orientation](https://github.com/alicevision/meshroom/wiki/Model-orientation) first

1) compute all nodes (at least up to the Meshing node)

2) right-click on the Meshing node and select "Duplicate Nodes from Here"
(this is required to avoid the invalidation of the Meshing node. We need the Mesh as a reference to position the Bounding Box later)

![bb1](https://user-images.githubusercontent.com/8138537/98962062-88cb7a00-2506-11eb-8c1b-18de2ae9fb0a.JPG)

3) In the new Meshing2 node, enable the "Custom Bounding Box" checkbox

4) Double click on the Meshing2 node to load the Bounding box. It will be visible in the 3D Viewer.

![bb](https://user-images.githubusercontent.com/8138537/98961892-5883db80-2506-11eb-96aa-bb2f53ccf779.JPG)

5) Now you can use the original Meshing node as reference and adjust the Bounding box for the Meshing2 node.
It is recommended to disable the Bounding Box Gizmo once the Bounding box is positioned to avoid accidentally changes!

6) Compute the duplicated nodes with the adjusted bounding box. Disable the old Mesh to see your cropped results.

![bb3](https://user-images.githubusercontent.com/8138537/98962771-40608c00-2507-11eb-917e-52a9b2f0cb70.JPG)


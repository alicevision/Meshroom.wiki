# This error message on a computer with NVIDIA GPU

[error] This program needs a CUDA-Enabled GPU (with at least compute capability 2.0),
but Meshroom _is_ running on a computer with a NVIDIA GPU. 

Solution: update/reinstall your drivers
Details: #197  #182

# This Error message on a computer without NVIDIA GPU

The depth map computation is implemented with CUDA and requires an NVIDIA GPU.

#218 #260
[Request] Remove CUDA dependency [alicevision/#439](https://github.com/alicevision/AliceVision/issues/439)
> Currently, we have neither the interest nor the resources to do another implementation of the CUDA code to another GPU framework.
> If someone is willing to make this contribution, we will support and help for integration.[*](https://github.com/alicevision/AliceVision/issues/439#issuecomment-403820801)

Update: You will be able to use Meshroom without a Nvidia GPU with the upcomming Release 2019.1.0. From the release note: "Draft Meshing (no CUDA required): the result of the sparse reconstruction can now be directly meshed to get a 3D model preview without computing the depth maps."

# Can I use Meshroom with AMD/... video cards?
Yes, but you can only create the point cloud and **can not create a mesh**!

In the future, you´ll be able to distribute this process to an external computer/renderer supporting CUDA (not supported in Meshroom 2018.1, this feature will be included in the **next release**)
**Unfortunately there is no official MacOS release.**

To build Meshroom on MacOS, you should follow the precise explanation by Ryan Baumann [on his blog](https://ryanfb.github.io/etc/2018/08/17/alicevision_and_meshroom_on_mac_os_x.html). (outdated)

[Read this issue](https://github.com/alicevision/AliceVision/issues/1071) for more information and updates.

To fully utilize Meshroom, a NVIDIA CUDA-enabled GPU is recommended. Without a supported NVIDIA GPU only "Draft Meshing" can be used for 3D reconstruction.

**Note:**
CUDA 10.2 (Toolkit and NVIDIA driver) is the **last release to support macOS** for developing and running CUDA applications. Support for macOS will not be available starting with the next release of CUDA.
https://docs.nvidia.com/cuda/cuda-toolkit-release-notes/index.html 

**[Apple ditched Nvidia support](https://appleinsider.com/articles/19/02/14/video-nvidia-support-was-abandoned-in-macos-mojave-and-heres-why), so new Macs don`t have a Nvidia GPU and even NVIDIA eGPUs are not supported since MacOS 10.14 (Mojave).**

**In the future, Apple will switch to ARM CPUs, which will add an additional issue for building binaries, so an official MacOS build for Meshroom becomes even more unlikely.**
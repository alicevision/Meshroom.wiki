You don´t have a CUDA GPU or not enough Ressources?
Now you can run Meshroom on Google Colab (in CLI mode only, no GUI). The only thing you need is a Google Account.
(+ internet connection with a decent upload rate!)

**Note**: This solution is a user contribution and not officially supported.

Google Colab is a **free** to use Jupyter notebook, that allows you to use free **[Tesla K80 GPU](https://www.nvidia.com/en-gb/data-center/tesla-k80/) (24 GB of GDDR5 memory)** it also gives you a total of **12 GB of ram**, and you can use it up to **12 hours in row**(keep the browser tab open as it will reset sooner otherwise). [*](https://hackernoon.com/begin-your-deep-learning-project-for-free-free-gpu-processing-free-storage-free-easy-upload-b4dba18abebc)

----
GPU: 1xTesla K80 , having 2496 CUDA cores, compute 3.7,  12GB(11.439GB Usable) GDDR5  VRAM
(some sources state Google now uses Nvidia T4s)

CPU: 1xsingle core hyper threaded i.e(1 core, 2 threads) Xeon Processors @2.3Ghz (No Turbo Boost) , 45MB Cache

RAM: ~12.6 GB Available

Disk: ~320 GB Available 

For every 12hrs or so Disk, RAM, VRAM, CPU cache etc data that is on our alloted virtual machine will get erased
[*](https://colab.research.google.com/drive/151805XTDg--dgHb3-AXJCpnWaqRhop_2#scrollTo=vEWe-FHNDY3E)

----
Go to https://colab.research.google.com and login.

You can open this ready to use MeshroomColab Notebook [Version 2019.2](https://colab.research.google.com/gist/natowi/3044484ad0c98877692c399297e3ab7e/meshroomcolab.ipynb) / [Version 2025.1](https://colab.research.google.com/gist/erfto1/f4ef7ea8915df41f66c65618b9e45ea7/meshroomcolab.ipynb). If you have any questions, please go to the [MeshroomColab.ipynb 2019.1 GIST](https://gist.github.com/natowi/3044484ad0c98877692c399297e3ab7e) or [2025.1 Gist](https://gist.github.com/erfto1/f4ef7ea8915df41f66c65618b9e45ea7)
Before you can compute your own dataset, you HAVE to change under Runtime->Change Runtime the selector to GPU. Otherwise it won't work!

![gpu1](https://user-images.githubusercontent.com/8138537/60805184-ac96e700-a17f-11e9-8f1c-534432f88b86.JPG)
![gpu2](https://user-images.githubusercontent.com/8138537/60805183-ac96e700-a17f-11e9-8550-85e46c8a0c1f.JPG)

To write your own Colab notebook, read ([First steps with Colab](https://towardsdatascience.com/fast-ai-lesson-1-on-google-colab-free-gpu-d2af89f53604))

Here is another Colab [notebook](https://gist.github.com/donmahallem/22134574382b7bd8a67c1550734fcfc4) by [@donmahallem](https://github.com/alicevision/AliceVision/issues/439#issuecomment-509152177).

Here you can find a short overview of the [CLI-Parameters](https://github.com/alicevision/AliceVision/wiki/CLI-Parameters)


**If you have written a more sophisticated script, we kindly ask you to share it with the community.**

You can watch a video tutorial here: https://www.youtube.com/watch?v=xcN_UaZUKew

---

Here is a workflow shared by @vinayadatta

This solution was tested on **Google Colab** using a script from [AB3D-Studio](https://github.com/ab3d-studio/colab-notebooks). Download the _"RunMeshroom.ipynb"_ script file. You can check out the YouTube tutorial [here](https://youtu.be/xcN_UaZUKew) for the complete setup.

**Steps:**
1. Open your local Meshroom GUI and set up all the nodes and their parameters as per your desired requirements.
2. Save your file as _MyMESH.mg_ and copy it to your Google Drive (My Drive/Documents for example).
3. Open Google Colab, upload the notebook script _"RunMeshroom.ipynb"_ and follow the instructions to mount your google drive.
4. Copy your input files to your folder in Google Drive.
5. Copy the file paths of _MyMesh.mg_ and your input files from Colab and replace all the file paths inside your _MyMesh.mg_ file. You might have to be careful while doing this. Make sure you have completely replaced all the local paths to the Colab's reference paths. For example inputs > _path: "C:\Users\USER_NAME\Documents\"_ to _path: "/content/drive/My Drive/Documents/"_.
6. If you haven't set a custom output folder in your Publish Node, the output is saved in the default cache folder.

7. Now run this command under 'Meshing' after you have performed the above steps correctly:
`!./meshroom/Meshroom-2020.1.0/meshroom_compute --forceCompute /content/drive/My Drive/Documents/MyMesh.mg`

https://github.com/alicevision/meshroom/issues/851#issuecomment-727176535

**How to save Meshroom files of Google Colab, so you can run it afterwards (the 12 hour time limit)**

https://github.com/alicevision/meshroom/issues/767#issuecomment-736286949

https://github.com/alicevision/meshroom/issues/1218

https://medium.com/@aj7amigo/build-your-3d-models-with-ease-19078b50dcc



---

Alternative: https://www.reddit.com/r/Meshroom/comments/1kckj7d/meshroom_using_remote_gpu/ or https://www.linkedin.com/posts/nebulacloudplatform_photogrammetry-meshroom-alicevision-activity-7357677933710204928-hHjX

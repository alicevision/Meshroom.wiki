You don´t have a CUDA GPU or not enough Ressources?
Now you can run Meshroom on Google Colab (in CLI mode only, no GUI). The only thing you need is a Google Account.
(+ internet connection with a decent upload rate!)

**Note**: This solution is a user contribution and not officially supported. For questions and suggestions refer to the original [GIST](https://gist.github.com/donmahallem/22134574382b7bd8a67c1550734fcfc4)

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

Go to https://colab.research.google.com, login and create a new empty python3 notebook.
([First steps with Colab](https://towardsdatascience.com/fast-ai-lesson-1-on-google-colab-free-gpu-d2af89f53604))

You NEED to change under Runtime->Change Runtime the selector to GPU. Otherwise it won't work!

![gpu1](https://user-images.githubusercontent.com/8138537/60805184-ac96e700-a17f-11e9-8f1c-534432f88b86.JPG)
![gpu2](https://user-images.githubusercontent.com/8138537/60805183-ac96e700-a17f-11e9-8550-85e46c8a0c1f.JPG)

Here is a basic sample script by [@donmahallem](https://github.com/alicevision/AliceVision/issues/439#issuecomment-509152177) you can use to run Meshroom in the Colab Jupyter [notebook](https://gist.github.com/donmahallem/22134574382b7bd8a67c1550734fcfc4):

`!git clone https://github.com/alicevision/dataset_buddha`

`!wget -N https://github.com/alicevision/meshroom/releases/download/v2019.1.0/Meshroom-2019.1.0-linux.tar.gz`

`!mkdir meshroom`

`!tar xzf Meshroom-2019.1.0-linux.tar.gz -C ./meshroom`

`from google.colab import files`

`# optional upload for the meshfile`

`uploaded = files.upload()`

`for fn in uploaded.keys():`

  `print('User uploaded file "{name}" with length {length} bytes'.format(`
      `name=fn, length=len(uploaded[fn])))`

`for fn in uploaded.keys():`

  `print('User uploaded file "{name}" with length {length} bytes'.format(`
      `name=fn, length=len(uploaded[fn])))`

`!mkdir ./buddha_out`

`# use the --pipeline argument to provide a path to the meshfile you created `

`!./meshroom/Meshroom-2019.1.0/meshroom_photogrammetry --input ./dataset_buddha/buddha --output ./buddha_out`

`!tar -czvf meshbuddha.tar.gz ./buddha_out`

`files.download('meshbuddha.tar.gz')`

Link to Gist: https://gist.github.com/donmahallem/22134574382b7bd8a67c1550734fcfc4

**If you have written a more sophisticated script, we kindly ask you to share it with the community.**



**Colab File structure:**

![colabfiles1](https://user-images.githubusercontent.com/8138537/60806410-309e9e00-a183-11e9-85b5-242d586faa13.JPG)

![colabfiles2](https://user-images.githubusercontent.com/8138537/60806412-32686180-a183-11e9-8cf3-aa21f140b392.JPG)

![colabfiles3](https://user-images.githubusercontent.com/8138537/60806416-3300f800-a183-11e9-9b03-c2000cd5ba79.JPG)


**Download files:**

https://stackoverflow.com/questions/48774285/how-to-download-file-created-in-colaboratory-workspace

https://towardsdatascience.com/downloading-datasets-into-google-drive-via-google-colab-bcb1b30b0166
